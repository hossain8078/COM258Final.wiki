`abstract class  |  implements Runnable  |  OCSF framework`

**What it is:** The server half of the OCSF framework. It listens on a port, accepts new clients, and creates one ConnectionToClient thread for each client.

**Its job:** Its run() method is the connection listener thread. It keeps all client threads in one ThreadGroup, which is how it knows the list of clients. It is abstract: EchoServer must write handleMessageFromClient.

**Who uses it:** Extended by EchoServer. ConnectionToClient calls receiveMessageFromClient and the client hooks.

| Field | Meaning |
| --- | --- |
| `serverSocket` | ServerSocket: waits for new connections on the port. |
| `connectionListener` | Thread: runs run() and accepts clients. |
| `port` | Port number (5555 by default). |
| `timeout = 500` | accept() waits at most 0.5 s, then the loop checks if it should stop. |
| `backlog = 10` | How many clients can wait in the queue to connect. |
| `clientThreadGroup` | ThreadGroup with all ConnectionToClient threads. |
| `readyToStop` | boolean: true when the listener should stop. |

## Method index

- [`public AbstractServer(int port)`](#1-abstractserver)
- [`final public void listen() throws IOException`](#2-listen)
- [`final public void stopListening()`](#3-stoplistening)
- [`final synchronized public void close() throws IOException`](#4-close)
- [`public void sendToAllClients(Object msg)`](#5-sendtoallclients)
- [`final public boolean isListening()`](#6-islistening)
- [`synchronized final public Thread[] getClientConnections()`](#7-getclientconnections)
- [`final public int getNumberOfClients()`](#8-getnumberofclients)
- [`final public int getPort()`](#9-getport)
- [`final public void setPort(int port)`](#10-setport)
- [`final public void setTimeout(int timeout)`](#11-settimeout)
- [`final public void setBacklog(int backlog)`](#12-setbacklog)
- [`final public void run()`](#13-run)
- [`protected void clientConnected(ConnectionToClient client)`](#14-clientconnected)
- [`synchronized protected void clientDisconnected(`](#15-clientdisconnected)
- [`synchronized protected void clientException(`](#16-clientexception)
- [`protected void listeningException(Throwable exception)`](#17-listeningexception)
- [`protected void serverStarted()`](#18-serverstarted)
- [`protected void serverStopped()`](#19-serverstopped)
- [`protected void serverClosed()`](#20-serverclosed)
- [`protected abstract void handleMessageFromClient(`](#21-handlemessagefromclient)
- [`final synchronized void receiveMessageFromClient(`](#22-receivemessagefromclient)

## 1. AbstractServer()

Constructor `public AbstractServer(int port)`

**What it does:** Creates the server object.

```java
public AbstractServer(int port) {
    this.port = port;

    this.clientThreadGroup
            = new ThreadGroup("ConnectionToClient threads");
}
```

**How it works, step by step**

1. Saves the port.
2. Creates the ThreadGroup "ConnectionToClient threads" that will hold every client thread.

**Why it matters:** It does not start listening yet. EchoServer calls listen() itself.

## 2. listen()

final `final public void listen() throws IOException`

**What it does:** Starts accepting clients.

```java
final public void listen() throws IOException {
    if (!isListening()) {
        if (serverSocket == null) {
            serverSocket = new ServerSocket(getPort(), backlog);
        }

        serverSocket.setSoTimeout(timeout);
        readyToStop = false;
        connectionListener = new Thread(this);
        connectionListener.start();
    }
}
```

**How it works, step by step**

1. If already listening, do nothing.
2. If there is no ServerSocket yet, create `new ServerSocket(port, backlog)`.
3. Set the 500 ms timeout on accept().
4. readyToStop = false.
5. Create `new Thread(this)` and start it. This is the listener thread; it runs run().

## 3. stopListening()

final `final public void stopListening()`

**What it does:** Stops accepting NEW clients.

```java
final public void stopListening() {
    readyToStop = true;
}
```

**How it works, step by step**

1. Sets readyToStop = true. The run() loop will end within 0.5 s.
2. Clients already connected stay connected.

## 4. close()

final synchronized `final synchronized public void close() throws IOException`

**What it does:** Shuts down the whole server.

```java
final synchronized public void close() throws IOException {
    if (serverSocket == null) {
        return;
    }
    stopListening();
    try {
        serverSocket.close();
    } finally {
        // Close the client sockets of the already connected clients
        Thread[] clientThreadList = getClientConnections();
        for (int i = 0; i < clientThreadList.length; i++) {
            try {
                ((ConnectionToClient) clientThreadList[i]).close();
            } // Ignore all exceptions when closing clients.
            catch (Exception ex) {
            }
        }
        serverSocket = null;
        serverClosed();
    }
}
```

**How it works, step by step**

1. If serverSocket is already null, return.
2. stopListening().
3. Close the ServerSocket.
4. finally: get all client threads and call close() on each (errors are ignored).
5. Set serverSocket = null and call the hook serverClosed().

## 5. sendToAllClients()

Public `public void sendToAllClients(Object msg)`

**What it does:** Sends one object to every connected client.

```java
public void sendToAllClients(Object msg) {
    Thread[] clientThreadList = getClientConnections();

    for (int i = 0; i < clientThreadList.length; i++) {
        try {
            ((ConnectionToClient) clientThreadList[i]).sendToClient(msg);
        } catch (Exception ex) {
        }
    }
}
```

**How it works, step by step**

1. getClientConnections() gives an array of all client threads.
2. For each one, cast it to ConnectionToClient and call sendToClient(msg).
3. If one client fails, the catch ignores it so the others still get the message.

**Why it matters:** EchoServer uses it for login, yell, and the upload notice + new file list.

## 6. isListening()

final `final public boolean isListening()`

**What it does:** Is the server listening?

```java
final public boolean isListening() {
    return (connectionListener != null);
}
```

**How it works, step by step**

1. Returns true if the listener thread is not null.

## 7. getClientConnections()

synchronized final `synchronized final public Thread[] getClientConnections()`

**What it does:** Returns an array of all connected clients.

```java
synchronized final public Thread[] getClientConnections() {
    Thread[] clientThreadList = new Thread[clientThreadGroup.activeCount()];

    clientThreadGroup.enumerate(clientThreadList);
    return clientThreadList;
}
```

**How it works, step by step**

1. Creates an array as big as `clientThreadGroup.activeCount()`.
2. `enumerate()` fills the array with the live threads in the group.
3. Each element is really a ConnectionToClient (the caller casts it).

**Why it matters:** synchronized so the list is not changed while it is being copied. A client that leaves later may still be in the array.

## 8. getNumberOfClients()

final `final public int getNumberOfClients()`

**What it does:** How many clients are connected?

```java
final public int getNumberOfClients() {
    return clientThreadGroup.activeCount();
}
```

**How it works, step by step**

1. return clientThreadGroup.activeCount();

## 9. getPort()

Getter `final public int getPort()`

**What it does:** Returns the port.

```java
final public int getPort() {
    return port;
}
```

**How it works, step by step**

1. return port;

## 10. setPort()

Setter `final public void setPort(int port)`

**What it does:** Changes the port (needs a restart).

```java
final public void setPort(int port) {
    this.port = port;
}
```

**How it works, step by step**

1. this.port = port;

## 11. setTimeout()

Setter `final public void setTimeout(int timeout)`

**What it does:** Changes the accept() timeout (needs a restart).

```java
final public void setTimeout(int timeout) {
    this.timeout = timeout;
}
```

**How it works, step by step**

1. this.timeout = timeout;

## 12. setBacklog()

Setter `final public void setBacklog(int backlog)`

**What it does:** Changes the backlog size (needs a restart).

```java
final public void setBacklog(int backlog) {
    this.backlog = backlog;
}
```

**How it works, step by step**

1. this.backlog = backlog;

## 13. run()

final  (thread body) `final public void run()`

**What it does:** The code of the listener thread: accept clients again and again.

```java
final public void run() {
    // call the hook method to notify that the server is starting
    serverStarted();

    try {
        // Repeatedly waits for a new client connection, accepts it, and
        // starts a new thread to handle data exchange.
        while (!readyToStop) {
            try {
                // Wait here for new connection attempts, or a timeout
                Socket clientSocket = serverSocket.accept();

                // When a client is accepted, create a thread to handle
                // the data exchange, then add it to thread group
                synchronized (this) {
                    ConnectionToClient c = new ConnectionToClient(
                            this.clientThreadGroup, clientSocket, this);
                }
            } catch (InterruptedIOException exception) {
                // This will be thrown when a timeout occurs.
                // The server will continue to listen if not ready to stop.
            }
        }

        // call the hook method to notify that the server has stopped
        serverStopped();
    } catch (IOException exception) {
        if (!readyToStop) {
            // Closing the socket must have thrown a SocketException
            listeningException(exception);
        } else {
            serverStopped();
        }
    } finally {
        readyToStop = true;
        connectionListener = null;
    }
}
```

**How it works, step by step**

1. Calls the hook serverStarted().
2. Loop while readyToStop is false:
3. `serverSocket.accept()` waits for a client. If 0.5 s pass with no client, it throws InterruptedIOException; the catch does nothing and the loop goes round again (so it can check readyToStop).
4. When a client arrives, it creates `new ConnectionToClient(clientThreadGroup, clientSocket, this)`. That constructor starts the new client thread.
5. After the loop: call serverStopped().
6. If a real IOException happens and we did not ask to stop: call listeningException().
7. finally: readyToStop = true and connectionListener = null.

## 14. clientConnected()

Hook `protected void clientConnected(ConnectionToClient client)`

**What it does:** A new client connected. Empty here.

```java
protected void clientConnected(ConnectionToClient client) {
}
```

**How it works, step by step**

1. Empty body.

**Why it matters:** EchoServer overrides it to set "guest" and "lobby".

## 15. clientDisconnected()

Hook (synchronized) `synchronized protected void clientDisconnected(`

**What it does:** A client was closed by the server. Empty here.

```java
synchronized protected void clientDisconnected(
        ConnectionToClient client) {
}
```

**How it works, step by step**

1. Empty body.

**Why it matters:** Called from ConnectionToClient.close(). EchoServer prints a log.

## 16. clientException()

Hook (synchronized) `synchronized protected void clientException(`

**What it does:** A client thread had an error. Empty here.

```java
synchronized protected void clientException(
        ConnectionToClient client, Throwable exception) {
}
```

**How it works, step by step**

1. Empty body.

**Why it matters:** This is what normally happens when a client disconnects: its readObject() fails. EchoServer prints "removed from session".

## 17. listeningException()

Hook `protected void listeningException(Throwable exception)`

**What it does:** The listener stopped because of an error. Empty.

```java
protected void listeningException(Throwable exception) {
}
```

**How it works, step by step**

1. Empty body.

## 18. serverStarted()

Hook `protected void serverStarted()`

**What it does:** The server started listening. Empty.

```java
protected void serverStarted() {
}
```

**How it works, step by step**

1. Empty body.

**Why it matters:** EchoServer prints the port.

## 19. serverStopped()

Hook `protected void serverStopped()`

**What it does:** The server stopped listening. Empty.

```java
protected void serverStopped() {
}
```

**How it works, step by step**

1. Empty body.

**Why it matters:** EchoServer prints a message.

## 20. serverClosed()

Hook `protected void serverClosed()`

**What it does:** The server was closed. Empty.

```java
protected void serverClosed() {
}
```

**How it works, step by step**

1. Empty body.

## 21. handleMessageFromClient()

Abstract method `protected abstract void handleMessageFromClient(`

**What it does:** What to do with each message from a client. EchoServer MUST write it.

```java
protected abstract void handleMessageFromClient(
        Object msg, ConnectionToClient client);
```

**How it works, step by step**

1. No body.

## 22. receiveMessageFromClient()

final synchronized  (package-private) `final synchronized void receiveMessageFromClient(`

**What it does:** The door that every client message goes through.

```java
final synchronized void receiveMessageFromClient(
        Object msg, ConnectionToClient client) {
    this.handleMessageFromClient(msg, client);
}
```

**How it works, step by step**

1. Just calls handleMessageFromClient(msg, client).

**Why it matters:** synchronized: if two clients send at the same time, their messages are handled one after the other, never at the same time. So EchoServer code is thread-safe without its own locks.