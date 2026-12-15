`abstract class  |  implements Runnable  |  OCSF framework`

**What it is:** The client half of the OCSF framework. It does all the low-level network work for a client: open a socket to the server, send objects, and keep reading objects from the server in its own thread.

**Its job:** It is abstract: it does not know what to do with a message. A subclass (our ChatClient) must write handleMessageFromServer. It implements Runnable, so the object itself is given to `new Thread(this)`; that thread runs run() and is called the client reader thread.

**Who uses it:** Extended by ChatClient. Its methods are used by ChatClient and GUIConsole.

| Field | Meaning |
| --- | --- |
| `clientSocket` | Socket: the TCP connection to the server. |
| `output` | ObjectOutputStream: writes objects to the server. |
| `input` | ObjectInputStream: reads objects from the server. |
| `clientReader` | Thread: the reader thread that runs run(). |
| `readyToStop` | boolean: true when we close on purpose, so the loop stops without an error. |
| `host, port` | Where the server is. |

## Method index

- [`public AbstractClient(String host, int port)`](#1-abstractclient)
- [`final public void openConnection() throws IOException`](#2-openconnection)
- [`final synchronized public void sendToServer(Object msg) throws IOException`](#3-sendtoserver)
- [`final public void closeConnection() throws IOException`](#4-closeconnection)
- [`final public boolean isConnected()`](#5-isconnected)
- [`final public int getPort()`](#6-getport)
- [`final public void setPort(int port)`](#7-setport)
- [`final public String getHost()`](#8-gethost)
- [`final public void setHost(String host)`](#9-sethost)
- [`final public InetAddress getInetAddress()`](#10-getinetaddress)
- [`final public void run()`](#11-run)
- [`protected void connectionClosed()`](#12-connectionclosed)
- [`protected void connectionException(Exception exception)`](#13-connectionexception)
- [`protected void connectionEstablished()`](#14-connectionestablished)
- [`protected abstract void handleMessageFromServer(Object msg);`](#15-handlemessagefromserver)
- [`private void closeAll() throws IOException`](#16-closeall)

## 1. AbstractClient()

Constructor `public AbstractClient(String host, int port)`

**What it does:** Creates the client object and remembers where the server is.

```java
public AbstractClient(String host, int port) {
    // Initialize variables
    this.host = host;
    this.port = port;
}
```

**How it works, step by step**

1. Saves host and port in the fields.
2. It does NOT connect. Connecting is done later by openConnection().

## 2. openConnection()

final `final public void openConnection() throws IOException`

**What it does:** Connects to the server and starts the reader thread.

```java
final public void openConnection() throws IOException {
    // Do not do anything if the connection is already open
    if (isConnected()) {
        return;
    }

    //Create the sockets and the data streams
    try {
        clientSocket = new Socket(host, port);
        output = new ObjectOutputStream(clientSocket.getOutputStream());
        input = new ObjectInputStream(clientSocket.getInputStream());
    } catch (IOException ex) // All three of the above must be closed when there is a failure
    // to create any of them
    {
        try {
            closeAll();
        } catch (Exception exc) {
        }

        throw ex; // Rethrow the exception.
    }

    clientReader = new Thread(this);  //Create the data reader thread
    readyToStop = false;
    clientReader.start();  //Start the thread
}
```

**How it works, step by step**

1. If isConnected() is already true, it returns at once (nothing to do).
2. `new Socket(host, port)` opens the TCP connection.
3. Creates the ObjectOutputStream first, then the ObjectInputStream.
4. If any of these fail, the catch calls closeAll() to clean up, then throws the exception again so the caller knows it failed.
5. Creates `new Thread(this)`. "this" is the client, which is a Runnable, so the thread will run our run() method.
6. Sets readyToStop = false and calls start(). Now the reader thread is waiting for messages.

**Why it matters:** Output before input: the ObjectInputStream constructor waits to read a small header from the other side. The client writes its header first, the server reads first, so they never both wait (no deadlock).

## 3. sendToServer()

final synchronized `final synchronized public void sendToServer(Object msg) throws IOException`

**What it does:** Sends one object (a String or an Envelope) to the server. This is the only way to send.

```java
final synchronized public void sendToServer(Object msg) throws IOException {
    if (clientSocket == null || output == null) {
        throw new SocketException("socket does not exist");
    }

    // synchronized: the GUI thread (chat) and a background upload thread
    // may both send at the same time; their bytes must not interleave.
    // reset(): clears the stream's cache of already-written objects, so a
    // re-sent object is written fresh (not as a back-reference) and large
    // byte[] file payloads are not kept in memory for the whole session.
    output.reset();
    output.writeObject(msg);
    output.flush();
}
```

**How it works, step by step**

1. If there is no socket or no output stream, throw a SocketException ("socket does not exist").
2. `output.reset()` clears the stream's memory of old objects.
3. `output.writeObject(msg)` turns the object into bytes (serialization) and writes them.
4. `output.flush()` pushes the bytes out now, not later.

**Why it matters:** synchronized: only one thread at a time can send, so the bytes of two objects never mix (the GUI thread and the upload thread can send at the same time). reset(): otherwise the stream would send a "same as before" reference for a re-sent object and would keep every file byte[] in memory forever.

## 4. closeConnection()

final `final public void closeConnection() throws IOException`

**What it does:** Disconnects from the server on purpose.

```java
final public void closeConnection() throws IOException {
    // Prevent the thread from looping any more
    readyToStop = true;

    try {
        closeAll();
    } finally {
        // Call the hook method
        connectionClosed();
    }
}
```

**How it works, step by step**

1. Sets readyToStop = true. This tells the reader thread "this is not an error".
2. Calls closeAll() to close the socket and streams.
3. In finally (always runs) it calls the hook connectionClosed().

**Why it matters:** Used by #logoff and #quit.

## 5. isConnected()

final `final public boolean isConnected()`

**What it does:** Tells us if we are connected.

```java
final public boolean isConnected() {
    return clientReader != null && clientReader.isAlive();
}
```

**How it works, step by step**

1. Returns true if the reader thread exists AND is still alive.

**Why it matters:** When the connection closes, run() ends and the thread dies, so this becomes false.

## 6. getPort()

Getter `final public int getPort()`

**What it does:** Returns the port.

```java
final public int getPort() {
    return port;
}
```

**How it works, step by step**

1. return port;

## 7. setPort()

Setter `final public void setPort(int port)`

**What it does:** Changes the port for the NEXT connection.

```java
final public void setPort(int port) {
    this.port = port;
}
```

**How it works, step by step**

1. this.port = port;
2. Has no effect on a connection that is already open.

**Why it matters:** Used by #setPort.

## 8. getHost()

Getter `final public String getHost()`

**What it does:** Returns the host.

```java
final public String getHost() {
    return host;
}
```

**How it works, step by step**

1. return host;

## 9. setHost()

Setter `final public void setHost(String host)`

**What it does:** Changes the host for the NEXT connection.

```java
final public void setHost(String host) {
    this.host = host;
}
```

**How it works, step by step**

1. this.host = host;

**Why it matters:** Used by #setHost.

## 10. getInetAddress()

final `final public InetAddress getInetAddress()`

**What it does:** Returns the internet address of the socket.

```java
final public InetAddress getInetAddress() {
    return clientSocket.getInetAddress();
}
```

**How it works, step by step**

1. return clientSocket.getInetAddress();

## 11. run()

final  (thread body) `final public void run()`

**What it does:** The code of the reader thread. It waits for messages from the server for the whole session. Never call it yourself.

```java
final public void run() {
    connectionEstablished();

    // The message from the server
    Object msg;

    // Loop waiting for data
    try {
        while (!readyToStop) {
            // Get data from Server and send it to the handler
            // The thread waits indefinitely at the following
            // statement until something is received from the server
            msg = input.readObject();

            // Concrete subclasses do what they want with the
            // msg by implementing the following method
            handleMessageFromServer(msg);
        }
    } catch (Exception exception) {
        if (!readyToStop) {
            try {
                closeAll();
            } catch (Exception ex) {
            }

            connectionException(exception);
        }
    } finally {
        clientReader = null;
    }
}
```

**How it works, step by step**

1. Calls the hook connectionEstablished() first.
2. Loops while readyToStop is false.
3. `msg = input.readObject();` The thread stops and waits here until an object comes from the server.
4. Calls handleMessageFromServer(msg). ChatClient decides what to do.
5. If an exception happens (server closed, network lost) and we did NOT ask to stop: closeAll() and call the hook connectionException(exception).
6. If we DID ask to stop (readyToStop true), the exception is expected and ignored.
7. finally: clientReader = null, so isConnected() becomes false.

**Why it matters:** This is the Template Method: the steps are fixed (final), and our code is plugged in through handleMessageFromServer and the hooks.

## 12. connectionClosed()

Hook `protected void connectionClosed()`

**What it does:** Called after closeConnection(). Empty here.

```java
protected void connectionClosed() {
}
```

**How it works, step by step**

1. Empty body. A subclass can override it.

**Why it matters:** ChatClient overrides it to tell the UI it is disconnected.

## 13. connectionException()

Hook `protected void connectionException(Exception exception)`

**What it does:** Called when the reader thread gets an error that we did not expect (server lost). Empty here.

```java
protected void connectionException(Exception exception) {
}
```

**How it works, step by step**

1. Empty body.

**Why it matters:** ChatClient overrides it to show "connection lost".

## 14. connectionEstablished()

Hook `protected void connectionEstablished()`

**What it does:** Called when the reader thread starts (connection is ready). Empty here.

```java
protected void connectionEstablished() {
}
```

**How it works, step by step**

1. Empty body.

**Why it matters:** ChatClient overrides it to tell the UI it is connected.

## 15. handleMessageFromServer()

Abstract method `protected abstract void handleMessageFromServer(Object msg);`

**What it does:** What to do with each message from the server. The subclass MUST write it.

```java
protected abstract void handleMessageFromServer(Object msg);
```

**How it works, step by step**

1. No body. ChatClient writes it.

## 16. closeAll()

private `private void closeAll() throws IOException`

**What it does:** Closes the socket and both streams.

```java
private void closeAll() throws IOException {
    try {
        //Close the socket
        if (clientSocket != null) {
            clientSocket.close();
        }
        //Close the output stream
        if (output != null) {
            output.close();
        }

        //Close the input stream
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

1. If clientSocket is not null, close it.
2. If output is not null, close it.
3. If input is not null, close it.
4. finally: set all three to null, even if a close threw an error.

**Why it matters:** Used by openConnection (on failure), closeConnection and run (on error).