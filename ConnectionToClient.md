`class  |  extends Thread  |  OCSF framework`

**What it is:** One object per connected client, living on the server. Each one is a thread that reads that one client's messages. It also owns that client's socket, so it is the only way to send to that client.

**Its job:** It stores information about its client in a HashMap (our server saves "userName" and "room" there). When the client leaves, the thread ends and it disappears from the ThreadGroup.

**Who uses it:** Created by AbstractServer.run(). Used by EchoServer to send to clients and read their info.

| Field | Meaning |
| --- | --- |
| `server` | The AbstractServer that created it. |
| `clientSocket` | The socket to this client. |
| `input / output` | Object streams to read from / write to this client. |
| `readyToStop` | true when the server closes this client on purpose. |
| `savedInfo` | HashMap for data about the client (userName, room). |

## Method index

- [`ConnectionToClient(ThreadGroup group, Socket clientSocket,`](#1-connectiontoclient)
- [`final synchronized public void sendToClient(Object msg) throws IOException`](#2-sendtoclient)
- [`final public void close() throws IOException`](#3-close)
- [`final public InetAddress getInetAddress()`](#4-getinetaddress)
- [`public String toString()`](#5-tostring)
- [`public void setInfo(String infoType, Object info)`](#6-setinfo)
- [`public Object getInfo(String infoType)`](#7-getinfo)
- [`final public void run()`](#8-run)
- [`private void closeAll() throws IOException`](#9-closeall)
- [`protected void finalizing()`](#10-finalizing)

## 1. ConnectionToClient()

Constructor (package-private) `ConnectionToClient(ThreadGroup group, Socket clientSocket,`

**What it does:** Set up the connection to one new client and start its thread.

```java
ConnectionToClient(ThreadGroup group, Socket clientSocket,
        AbstractServer server) throws IOException {
    super(group, (Runnable) null);
    // Initialize variables
    this.clientSocket = clientSocket;
    this.server = server;

    //Initialize the objects streams
    try {
        input = new ObjectInputStream(clientSocket.getInputStream());
        output = new ObjectOutputStream(clientSocket.getOutputStream());
    } catch (IOException ex) {
        try {
            closeAll();
        } catch (IOException exc) {
        }

        throw ex;  // Rethrow the exception.
    }

    readyToStop = false;
    start(); // Start the thread waits for data from the socket
}
```

**How it works, step by step**

1. `super(group, (Runnable) null)` makes this Thread a member of the server's ThreadGroup.
2. Saves the socket and the server.
3. Creates the ObjectInputStream first, then the ObjectOutputStream (opposite of the client, see AbstractClient.openConnection).
4. If that fails: closeAll() and throw the exception again.
5. readyToStop = false, then `start()`. Java now runs run() in this new thread.

## 2. sendToClient()

final synchronized `final synchronized public void sendToClient(Object msg) throws IOException`

**What it does:** Sends one object to this client.

```java
final synchronized public void sendToClient(Object msg) throws IOException {
    if (clientSocket == null || output == null) {
        throw new SocketException("socket does not exist");
    }

    // synchronized: several server threads (a broadcast and a file
    // download, say) may write to this same client at once.
    // reset(): see AbstractClient.sendToServer.
    output.reset();
    output.writeObject(msg);
    output.flush();
}
```

**How it works, step by step**

1. If the socket or output is null, throw SocketException.
2. `output.reset()`, `output.writeObject(msg)`, `output.flush()`.

**Why it matters:** synchronized because several server threads may send to the same client at the same time (for example a broadcast caused by client B while client A gets a download). reset() for the same reasons as sendToServer.

## 3. close()

final `final public void close() throws IOException`

**What it does:** The server closes this client.

```java
final public void close() throws IOException {
    readyToStop = true; // Set the flag that tells the thread to stop

    try {
        closeAll();
    } finally {
        server.clientDisconnected(this);
    }
}
```

**How it works, step by step**

1. readyToStop = true so run() does not report an error.
2. closeAll().
3. finally: call server.clientDisconnected(this).

**Why it matters:** Used by AbstractServer.close().

## 4. getInetAddress()

final `final public InetAddress getInetAddress()`

**What it does:** Returns the client's IP address.

```java
final public InetAddress getInetAddress() {
    return clientSocket == null ? null : clientSocket.getInetAddress();
}
```

**How it works, step by step**

1. Returns null if the socket is already closed, else clientSocket.getInetAddress().

## 5. toString()

Override `public String toString()`

**What it does:** Text that describes the client, for logs.

```java
public String toString() {
    return clientSocket == null ? null
            : clientSocket.getInetAddress().getHostName()
            + " (" + clientSocket.getInetAddress().getHostAddress() + ")";
}
```

**How it works, step by step**

1. Returns "hostname (ip address)", e.g. "localhost (127.0.0.1)".
2. Returns null if the socket is closed.

**Why it matters:** This is what you see in "Message received: ... from localhost (127.0.0.1)".

## 6. setInfo()

Public `public void setInfo(String infoType, Object info)`

**What it does:** Save a piece of information about this client.

```java
public void setInfo(String infoType, Object info) {
    savedInfo.put(infoType, info);
}
```

**How it works, step by step**

1. `savedInfo.put(infoType, info)`.

**Why it matters:** EchoServer: setInfo("userName", name) and setInfo("room", room).

## 7. getInfo()

Public `public Object getInfo(String infoType)`

**What it does:** Read a piece of information saved with setInfo.

```java
public Object getInfo(String infoType) {
    return savedInfo.get(infoType);
}
```

**How it works, step by step**

1. `return savedInfo.get(infoType);` (null if not saved).

## 8. run()

final  (thread body) `final public void run()`

**What it does:** The code of this client's thread: read its messages for the whole session.

```java
final public void run() {
    server.clientConnected(this);

    // This loop reads the input stream and responds to messages
    // from clients
    try {
        // The message from the client
        Object msg;

        while (!readyToStop) {
            // This block waits until it reads a message from the client
            // and then sends it for handling by the server
            msg = input.readObject();
            server.receiveMessageFromClient(msg, this);
        }
    } catch (IOException | ClassNotFoundException exception) {
        if (!readyToStop) {
            try {
                closeAll();
            } catch (IOException ex) {
            }

            server.clientException(this, exception);
        }
    }
}
```

**How it works, step by step**

1. Calls server.clientConnected(this) first.
2. Loop while readyToStop is false:
3. `msg = input.readObject();` waits for the next object from this client.
4. `server.receiveMessageFromClient(msg, this);` hands it to the server (synchronized).
5. When the client disconnects, readObject() throws an IOException. If we did not close it on purpose: closeAll() and server.clientException(this, exception).
6. The method ends, the thread dies, and it leaves the ThreadGroup, so it is no longer in getClientConnections().

## 9. closeAll()

private `private void closeAll() throws IOException`

**What it does:** Closes the socket and both streams.

```java
private void closeAll() throws IOException {
    try {
        // Close the socket
        if (clientSocket != null) {
            clientSocket.close();
        }

        // Close the output stream
        if (output != null) {
            output.close();
        }

        // Close the input stream
        if (input != null) {
            input.close();
        }
    } finally {
        // Set the streams and the sockets to NULL no matter what
        // Doing so allows, but does not require, any finalizers
        // of these objects to reclaim system resources if and
        // when they are garbage collected.
        output = null;
        input = null;
        clientSocket = null;
    }
}
```

**How it works, step by step**

1. Close socket, output, input if not null.
2. finally: set all to null.

## 10. finalizing()

protected `protected void finalizing()`

**What it does:** Old clean-up method.

```java
protected void finalizing() {
    try {
        closeAll();
    } catch (IOException e) {
    }
}
```

**How it works, step by step**

1. Calls closeAll() and ignores errors.

**Why it matters:** Note: it is named finalizing, not finalize, so Java never calls it. It is not used.