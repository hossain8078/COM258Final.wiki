`class  |  extends AbstractServer`

**What it is:** Our server logic and the server program (it has main). It decides what to do with every message from every client.

**Its job:** Keeps each client's name and room with setInfo on its ConnectionToClient. Sends chat to the right people (room, one user, or everybody). Saves uploads in the "uploads" folder and sends files back.

**Who uses it:** Started with `java EchoServer [port]`. Its handleMessageFromClient is called by ConnectionToClient threads (through receiveMessageFromClient).

| Field | Meaning |
| --- | --- |
| `DEFAULT_PORT` | 5555 |
| `UPLOAD_FOLDER` | "uploads" |
| `MAX_FILE_SIZE` | 50 MB (as int). |
| `uploadDir` | File object for the uploads folder. |

## Method index

- [`public EchoServer(int port)`](#1-echoserver)
- [`public void handleMessageFromClient(Object msg, ConnectionToClient client)`](#2-handlemessagefromclient)
- [`public void handleEnvelopeCommand(Envelope env, ConnectionToClient client)`](#3-handleenvelopecommand)
- [`private void handleUpload(Envelope env, ConnectionToClient client)`](#4-handleupload)
- [`private void handleDownload(Envelope env, ConnectionToClient client)`](#5-handledownload)
- [`public ArrayList<String> getUploadedFiles()`](#6-getuploadedfiles)
- [`public static String safeFileName(String name)`](#7-safefilename)
- [`public static String formatSize(long bytes)`](#8-formatsize)
- [`public void sendDirectlyToClient(Object message, ConnectionToClient client)`](#9-senddirectlytoclient)
- [`public ArrayList<String> getUsers()`](#10-getusers)
- [`public void sendToAClient(Object msg, String user)`](#11-sendtoaclient)
- [`public void sendToAllClientsInRoom(Object msg, ConnectionToClient client)`](#12-sendtoallclientsinroom)
- [`protected void serverStarted()`](#13-serverstarted)
- [`protected void serverStopped()`](#14-serverstopped)
- [`public static void main(String[] args)`](#15-main)
- [`protected void clientConnected(ConnectionToClient client)`](#16-clientconnected)
- [`protected void clientDisconnected(ConnectionToClient client)`](#17-clientdisconnected)
- [`synchronized protected void clientException(`](#18-clientexception)

## 1. EchoServer()

Constructor `public EchoServer(int port)`

**What it does:** Prepares the server and starts listening.

```java
public EchoServer(int port) {

    super(port);

    uploadDir = new File(UPLOAD_FOLDER);
    if (!uploadDir.exists() && !uploadDir.mkdirs()) {
        System.out.println("ERROR - Could not create folder " + uploadDir.getAbsolutePath());
    }
    System.out.println("Uploaded files are stored in " + uploadDir.getAbsolutePath());

    try {
        this.listen(); //Start listening for connections
    } catch (Exception ex) {
        System.out.println("ERROR - Could not listen for clients!");
    }

}
```

**How it works, step by step**

1. `super(port)`: AbstractServer constructor.
2. Creates the File for "uploads". If it does not exist, mkdirs() creates it; if that fails, print an error.
3. Prints where files will be stored.
4. Calls listen(). If it fails (for example the port is already used), print "Could not listen for clients!".

## 2. handleMessageFromClient()

Override `public void handleMessageFromClient(Object msg, ConnectionToClient client)`

**What it does:** Handles EVERY message from any client.

```java
public void handleMessageFromClient(Object msg, ConnectionToClient client) {
    System.out.println("Message received: " + msg + " from " + client);

    if (msg instanceof Envelope) {

        Envelope env = (Envelope) msg;
        handleEnvelopeCommand(env, client);
    } else if (msg != null) {
        String userName = String.valueOf(client.getInfo("userName"));
        this.sendToAllClientsInRoom(userName + ": " + msg, client);
    }
}
```

**How it works, step by step**

1. Prints "Message received: <msg> from <client>".
2. If msg is an Envelope: call handleEnvelopeCommand(env, client).
3. Else (a String): read this client's userName and send "userName: msg" with sendToAllClientsInRoom.

**Why it matters:** This is the abstract method from AbstractServer that we must write.

## 3. handleEnvelopeCommand()

Public `public void handleEnvelopeCommand(Envelope env, ConnectionToClient client)`

**What it does:** The big if / else if that handles each command.

```java
public void handleEnvelopeCommand(Envelope env, ConnectionToClient client) {
    String command = env.getCommand();
    if (command == null) {
        return;
    }

    if (command.equals("login")) {
        String userName = env.getArg1();
        userName = (userName == null) ? "" : userName.trim();
        if (userName.isEmpty()) {
            userName = "guest";
        }
        client.setInfo("userName", userName);
        client.setInfo("room", "lobby");
        this.sendToAllClients(userName + " has just joined.");
    } else if (command.equals("join")) {
        client.setInfo("room", env.getArg1());
        this.sendDirectlyToClient("You are now in " + env.getArg1(), client);

    } else if (command.equals("pm")) {
        String user = env.getArg1();
        String msg = env.getArg2().toString();

        msg = "From " + client.getInfo("userName") + ": " + msg.trim();
        this.sendToAClient(msg, user);
    } else if (command.equals("yell")) {
        this.sendToAllClients(client.getInfo("userName") + " yelled: " + env.getArg1());
    } else if (command.equals("who")) {
        ArrayList<String> users = getUsers();
        env.setArg2(users);
        this.sendDirectlyToClient(env, client);

    } else if (command.equals("#ftpUpload")) {
        handleUpload(env, client);

    } else if (command.equals("#ftplist")) {
        // Reply with the list of file names currently in uploads/
        Envelope reply = new Envelope("#ftplist", null, getUploadedFiles());
        this.sendDirectlyToClient(reply, client);

    } else if (command.equals("#ftpget")) {
        handleDownload(env, client);
    }
}
```

**How it works, step by step**

1. Read the command; if null, stop.
2. login: clean the name (empty -> "guest"), setInfo userName and room = "lobby", sendToAllClients("<name> has just joined.").
3. join: setInfo("room", arg1), reply "You are now in <room>" to the sender.
4. pm: make "From <sender>: <text>" and sendToAClient(msg, targetUser).
5. yell: sendToAllClients("<sender> yelled: <text>").
6. who: getUsers(), put the list in arg2 of the SAME Envelope, send it back to the sender.
7. #ftpUpload: handleUpload.
8. #ftplist: reply new Envelope("#ftplist", null, getUploadedFiles()) to the sender.
9. #ftpget: handleDownload.

## 4. handleUpload()

private `private void handleUpload(Envelope env, ConnectionToClient client)`

**What it does:** Saves an uploaded file in the uploads folder.

```java
private void handleUpload(Envelope env, ConnectionToClient client) {
    String fileName = safeFileName(env.getArg1());
    if (fileName == null) {
        sendDirectlyToClient("Upload failed: invalid file name.", client);
        return;
    }
    if (!(env.getArg2() instanceof byte[])) {
        sendDirectlyToClient("Upload failed: no file data received.", client);
        return;
    }

    byte[] data = (byte[]) env.getArg2();
    if (data.length > MAX_FILE_SIZE) {
        sendDirectlyToClient("Upload failed: " + fileName + " is larger than 50 MB.", client);
        return;
    }

    File target = new File(uploadDir, fileName);
    try {
        Files.write(target.toPath(), data); // creates or overwrites the file
    } catch (IOException ex) {
        System.out.println("ERROR - Could not save " + target + ": " + ex.getMessage());
        sendDirectlyToClient("Upload failed: the server could not save " + fileName + ".", client);
        return;
    }

    System.out.println("Saved " + target.getAbsolutePath() + " (" + data.length + " bytes)");
    sendDirectlyToClient("Upload complete: " + fileName + " (" + formatSize(data.length) + ")", client);

    // Tell everyone a new file is available
    sendToAllClients(client.getInfo("userName") + " uploaded " + fileName);
    // Send every client the updated list so their file lists refresh
    sendToAllClients(new Envelope("#ftplist", null, getUploadedFiles()));
}
```

**How it works, step by step**

1. safeFileName(arg1). If null: reply "Upload failed: invalid file name".
2. If arg2 is not a byte[]: reply "no file data received".
3. If data.length > 50 MB: reply "larger than 50 MB".
4. `Files.write(new File(uploadDir, fileName).toPath(), data)` creates or overwrites the file. On error: reply "could not save".
5. Prints "Saved ..." on the server.
6. Replies to the sender: "Upload complete: name (size)".
7. sendToAllClients("<user> uploaded <name>").
8. sendToAllClients(new Envelope("#ftplist", null, getUploadedFiles())) so every file list refreshes.

**Why it matters:** The checks never trust the client: name cleaned, type checked, size checked again.

## 5. handleDownload()

private `private void handleDownload(Envelope env, ConnectionToClient client)`

**What it does:** Sends a file from the uploads folder to the client who asked.

```java
private void handleDownload(Envelope env, ConnectionToClient client) {
    String fileName = safeFileName(env.getArg1());
    File source = (fileName == null) ? null : new File(uploadDir, fileName);

    if (source == null || !source.isFile()) {
        sendDirectlyToClient("Download failed: " + env.getArg1() + " is not on the server.", client);
        return;
    }

    try {
        byte[] data = Files.readAllBytes(source.toPath());
        sendDirectlyToClient(new Envelope("#ftpget", fileName, data), client);
        System.out.println("Sent " + fileName + " (" + data.length + " bytes) to " + client);
    } catch (IOException ex) {
        sendDirectlyToClient("Download failed: the server could not read " + fileName + ".", client);
    }
}
```

**How it works, step by step**

1. safeFileName(arg1), then File in uploadDir.
2. If the name is bad or the file does not exist: reply "Download failed: <name> is not on the server".
3. `Files.readAllBytes()` reads the file into a byte[].
4. Reply `new Envelope("#ftpget", fileName, data)` to that client only.
5. Print "Sent ..." on the server. On read error: reply "could not read".

## 6. getUploadedFiles()

Public `public ArrayList<String> getUploadedFiles()`

**What it does:** Returns the names of the files in uploads, sorted.

```java
public ArrayList<String> getUploadedFiles() {
    ArrayList<String> names = new ArrayList<>();
    File[] files = uploadDir.listFiles();
    if (files != null) {
        for (File f : files) {
            if (f.isFile()) {
                names.add(f.getName());
            }
        }
    }
    Collections.sort(names, String.CASE_INSENSITIVE_ORDER);
    return names;
}
```

**How it works, step by step**

1. New empty ArrayList.
2. uploadDir.listFiles() gives the folder content (null if the folder is missing).
3. Add the name of each item that is a file (skip folders).
4. Sort A to Z, ignoring upper/lower case.
5. Return the list.

**Why it matters:** ArrayList is Serializable, so it can travel in arg2.

## 7. safeFileName()

static `public static String safeFileName(String name)`

**What it does:** Makes a file name safe (path traversal protection).

```java
public static String safeFileName(String name) {
    if (name == null) {
        return null;
    }
    name = name.trim();
    int slash = Math.max(name.lastIndexOf('/'), name.lastIndexOf('\\'));
    name = name.substring(slash + 1);
    name = name.replaceAll("[:*?\"<>|]", "_");
    if (name.isEmpty() || name.equals(".") || name.equals("..")) {
        return null;
    }
    return name;
}
```

**How it works, step by step**

1. If name is null, return null.
2. Trim spaces.
3. Find the last "/" or "\" and keep only what comes after it. "../../secret.txt" becomes "secret.txt".
4. Replace any of  : * ? " < > |  with "_".
5. If the result is empty, "." or "..", return null.
6. Else return the clean name.

**Why it matters:** static so ChatClient can use it too, without an EchoServer object.

## 8. formatSize()

static `public static String formatSize(long bytes)`

**What it does:** Turns a number of bytes into nice text.

```java
public static String formatSize(long bytes) {
    if (bytes < 1024) {
        return bytes + " B";
    } else if (bytes < 1024 * 1024) {
        return String.format("%.1f KB", bytes / 1024.0);
    }
    return String.format("%.1f MB", bytes / (1024.0 * 1024.0));
}
```

**How it works, step by step**

1. Less than 1024: "123 B".
2. Less than 1 MB: "12.3 KB" (divide by 1024, 1 decimal).
3. Else: "1.2 MB".

**Why it matters:** Used in "Upload complete" and by the GUI to show the chosen file size.

## 9. sendDirectlyToClient()

Public `public void sendDirectlyToClient(Object message, ConnectionToClient client)`

**What it does:** Sends one object to one client.

```java
public void sendDirectlyToClient(Object message, ConnectionToClient client) {
    try {
        client.sendToClient(message);
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

**How it works, step by step**

1. client.sendToClient(message).
2. On error, print the stack trace (does not crash the server).

## 10. getUsers()

Public `public ArrayList<String> getUsers()`

**What it does:** Returns the names of all users online.

```java
public ArrayList<String> getUsers() {

    ArrayList<String> users = new ArrayList<>();
    Thread[] clientThreadList = getClientConnections();

    for (int i = 0; i < clientThreadList.length; i++) {

        ConnectionToClient c2c = (ConnectionToClient) clientThreadList[i];
        Object user = c2c.getInfo("userName");
        if (user != null) {
            users.add(user.toString());
        }

    }
    return users;
}
```

**How it works, step by step**

1. Gets all client threads with getClientConnections().
2. For each, getInfo("userName"); if not null, add it to the list.
3. Return the list.

**Why it matters:** Used by "who".

## 11. sendToAClient()

Public `public void sendToAClient(Object msg, String user)`

**What it does:** Sends a message to the client(s) with a given user name.

```java
public void sendToAClient(Object msg, String user) {
    Thread[] clientThreadList = getClientConnections();

    for (int i = 0; i < clientThreadList.length; i++) {
        try {
            ConnectionToClient target = (ConnectionToClient) clientThreadList[i];
            Object thisUser = target.getInfo("userName");
            if (thisUser != null && thisUser.toString().equals(user)) {
                target.sendToClient(msg);
            }
        } catch (Exception ex) {
            ex.printStackTrace();
        }
    }
}
```

**How it works, step by step**

1. Loop over all clients.
2. If their userName equals the target name, sendToClient(msg).
3. Errors for one client are printed and the loop continues.

**Why it matters:** Used by "pm". If two users have the same name, both get it.

## 12. sendToAllClientsInRoom()

Public `public void sendToAllClientsInRoom(Object msg, ConnectionToClient client)`

**What it does:** Sends a message to everybody in the same room as the sender.

```java
public void sendToAllClientsInRoom(Object msg, ConnectionToClient client) {
    Thread[] clientThreadList = getClientConnections();
    String room = String.valueOf(client.getInfo("room"));

    for (int i = 0; i < clientThreadList.length; i++) {
        try {
            ConnectionToClient target = (ConnectionToClient) clientThreadList[i];
            String targetRoom = String.valueOf(target.getInfo("room"));
            if (targetRoom.equals(room)) {
                target.sendToClient(msg);
            }
        } catch (Exception ex) {
            ex.printStackTrace();
        }
    }
}
```

**How it works, step by step**

1. Read the sender's room.
2. Loop over all clients.
3. If their room is the same, sendToClient(msg). The sender is included, so they see their own message.

**Why it matters:** This is how rooms work for normal chat.

## 13. serverStarted()

Hook override `protected void serverStarted()`

**What it does:** Server started listening.

```java
protected void serverStarted() {
    System.out.println("Server listening for connections on port " + getPort());
}
```

**How it works, step by step**

1. Prints "Server listening for connections on port 5555".

## 14. serverStopped()

Hook override `protected void serverStopped()`

**What it does:** Server stopped listening.

```java
protected void serverStopped() {
    System.out.println("Server has stopped listening for connections.");
}
```

**How it works, step by step**

1. Prints "Server has stopped listening for connections."

## 15. main()

static `public static void main(String[] args)`

**What it does:** Starts the server program.

```java
public static void main(String[] args) {
    int port = DEFAULT_PORT;

    try {
        port = Integer.parseInt(args[0]);
    } catch (Exception ex) {
        port = DEFAULT_PORT; //Set port to 5555
    }

    EchoServer sv = new EchoServer(port);

}
```

**How it works, step by step**

1. port = 5555.
2. Try to read args[0] as the port. If there is no argument or it is not a number, the catch keeps 5555.
3. `new EchoServer(port)`. The constructor starts listening; the listener thread keeps the program alive.

## 16. clientConnected()

Hook override `protected void clientConnected(ConnectionToClient client)`

**What it does:** A new client connected.

```java
protected void clientConnected(ConnectionToClient client) {

    // Defaults so a client that never sends "login" can still chat
    client.setInfo("userName", "guest");
    client.setInfo("room", "lobby");
    System.out.println("<Client Connected:" + client + ">");

}
```

**How it works, step by step**

1. setInfo("userName", "guest") and setInfo("room", "lobby") as defaults.
2. Prints "<Client Connected: ...>".

**Why it matters:** Defaults mean a client is never in a null room, even before login arrives.

## 17. clientDisconnected()

Hook override `protected void clientDisconnected(ConnectionToClient client)`

**What it does:** The server closed a client.

```java
protected void clientDisconnected(ConnectionToClient client) {

    System.out.println("<Client disconnected:" + client + ">");

}
```

**How it works, step by step**

1. Prints "<Client disconnected: ...>".

## 18. clientException()

Hook override (synchronized) `synchronized protected void clientException(`

**What it does:** A client's connection broke (the normal way a client leaves).

```java
synchronized protected void clientException(
        ConnectionToClient client, Throwable exception) {

    System.out.println("<Client disconnected:" + client + " was removed from session>");
}
```

**How it works, step by step**

1. Prints "<Client disconnected: ... was removed from session>".