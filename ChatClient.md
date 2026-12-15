`class  |  extends AbstractClient`

**What it is:** Our client logic. It sits in the middle: the UI talks to it, and it talks to the server.

**Its job:** Going out: it turns what the user typed into a String (chat) or an Envelope (command) and sends it. Coming in: it reads what the server sent and tells the UI what to show. It also reads files for upload and saves files from downloads.

**Who uses it:** Created by GUIConsole.connectToServer and ClientConsole. Its handleMessageFromServer is called by the reader thread in AbstractClient.

| Field | Meaning |
| --- | --- |
| `MAX_FILE_SIZE` | 50 MB (as long). Biggest file it will upload. |
| `DOWNLOAD_FOLDER` | "downloads": where downloaded files are saved. |
| `clientUI` | The ChatIF screen (GUIConsole or ClientConsole). |
| `userName` | The user name sent at login. |

## Method index

- [`public String getUserName()`](#1-getusername)
- [`public void setUserName(String userName)`](#2-setusername)
- [`public ChatClient(String host, int port, ChatIF clientUI)`](#3-chatclient)
- [`public ChatClient(String host, int port, ChatIF clientUI, String userName)`](#4-chatclient)
- [`private void login() throws IOException`](#5-login)
- [`public void handleMessageFromServer(Object msg)`](#6-handlemessagefromserver)
- [`public void handleEnvelopeFromServer(Envelope env)`](#7-handleenvelopefromserver)
- [`public void uploadFile(File file) throws IOException`](#8-uploadfile)
- [`public void requestFileList() throws IOException`](#9-requestfilelist)
- [`public void requestFile(String fileName) throws IOException`](#10-requestfile)
- [`private void saveDownload(String fileName, byte[] data)`](#11-savedownload)
- [`public void handleMessageFromClientUI(String message)`](#12-handlemessagefromclientui)
- [`public void quit()`](#13-quit)
- [`public void connectionClosed()`](#14-connectionclosed)
- [`public void handleClientCommand(String message)`](#15-handleclientcommand)
- [`protected void connectionEstablished()`](#16-connectionestablished)
- [`protected void connectionException(Exception exception)`](#17-connectionexception)

## 1. getUserName()

Getter `public String getUserName()`

**What it does:** Returns the user name.

```java
public String getUserName() {
    return userName;
}
```

**How it works, step by step**

1. return userName;

## 2. setUserName()

Setter `public void setUserName(String userName)`

**What it does:** Changes the user name.

```java
public void setUserName(String userName) {
    this.userName = userName;
}
```

**How it works, step by step**

1. this.userName = userName;

## 3. ChatClient()

Constructor `public ChatClient(String host, int port, ChatIF clientUI)`

**What it does:** Creates the client and connects, without login.

```java
public ChatClient(String host, int port, ChatIF clientUI)
        throws IOException {
    super(host, port); //Call the superclass constructor
    this.clientUI = clientUI;
    openConnection();
}
```

**How it works, step by step**

1. `super(host, port)` runs the AbstractClient constructor.
2. Saves the UI.
3. openConnection() connects and starts the reader thread.

**Why it matters:** Not used by our GUI, kept from the original code.

## 4. ChatClient()

Constructor `public ChatClient(String host, int port, ChatIF clientUI, String userName)`

**What it does:** Creates the client, connects and logs in. This is the one we use.

```java
public ChatClient(String host, int port, ChatIF clientUI, String userName)
        throws IOException {
    super(host, port); //Call the superclass constructor
    this.clientUI = clientUI;
    setUserName(userName);
    openConnection();
    login();
}
```

**How it works, step by step**

1. `super(host, port)`.
2. Saves the UI and the user name.
3. openConnection(): socket + streams + reader thread.
4. login(): sends the user name to the server.

**Why it matters:** If the server is not running, openConnection throws IOException and the GUI shows "Could not connect".

## 5. login()

private `private void login() throws IOException`

**What it does:** Tells the server who we are.

```java
private void login() throws IOException {
    System.out.println("User Name: " + userName);
    Envelope env = new Envelope("login", userName, "");
    sendToServer(env);
}
```

**How it works, step by step**

1. Prints the user name on the console.
2. Builds `new Envelope("login", userName, "")`.
3. sendToServer(env).

## 6. handleMessageFromServer()

Override `public void handleMessageFromServer(Object msg)`

**What it does:** Called by the reader thread for EVERY object from the server.

```java
public void handleMessageFromServer(Object msg) {

    if (msg instanceof Envelope) {
        handleEnvelopeFromServer((Envelope) msg);
    } else {
        clientUI.display(msg.toString());
    }
}
```

**How it works, step by step**

1. If the object is an Envelope: call handleEnvelopeFromServer.
2. Otherwise it is text: `clientUI.display(msg.toString())`.

**Why it matters:** This is the abstract method from AbstractClient that we must write.

## 7. handleEnvelopeFromServer()

Public `public void handleEnvelopeFromServer(Envelope env)`

**What it does:** Handles command replies from the server.

```java
public void handleEnvelopeFromServer(Envelope env) {
    String command = env.getCommand();
    if (command == null) {
        return;
    }

    if (command.equals("who")) {

        ArrayList<String> users = (ArrayList<String>) env.getArg2();
        clientUI.display("Users online (" + users.size() + "):");
        for (int i = 0; i < users.size(); i++) {

            clientUI.display("  " + users.get(i));
        }

    } else if (command.equals("#ftplist")) {
        // arg2 holds the names of the files in the server's uploads folder
        List<String> files = (List<String>) env.getArg2();
        clientUI.displayFileList(files);

    } else if (command.equals("#ftpget")) {
        // arg1 = file name, arg2 = file contents
        saveDownload(env.getArg1(), (byte[]) env.getArg2());
    }

}
```

**How it works, step by step**

1. Reads the command. If null, stop.
2. "who": arg2 is an ArrayList of names. Display "Users online (N):" and each name.
3. "#ftplist": arg2 is a List of file names. Call clientUI.displayFileList(files).
4. "#ftpget": arg1 is the file name, arg2 is the byte[]. Call saveDownload.

**Why it matters:** @SuppressWarnings("unchecked") hides the compiler warning for casting Object to a List.

## 8. uploadFile()

Public `public void uploadFile(File file) throws IOException`

**What it does:** Uploads one file to the server.

```java
public void uploadFile(File file) throws IOException {
    if (file == null || !file.isFile()) {
        throw new FileNotFoundException("Choose a file first.");
    }
    if (file.length() > MAX_FILE_SIZE) {
        throw new IOException(file.getName() + " is larger than 50 MB.");
    }

    byte[] data = Files.readAllBytes(file.toPath()); // File -> byte[]
    Envelope env = new Envelope("#ftpUpload", file.getName(), data);
    sendToServer(env);
}
```

**How it works, step by step**

1. If the file is null or not a real file: throw FileNotFoundException("Choose a file first.").
2. If file.length() is more than 50 MB: throw IOException.
3. `Files.readAllBytes(file.toPath())` reads the whole file into a byte[].
4. Builds `new Envelope("#ftpUpload", file.getName(), data)`. Only the name, not the full path.
5. sendToServer(env).

**Why it matters:** The size check comes BEFORE reading, so a huge file fails fast without using memory.

## 9. requestFileList()

Public `public void requestFileList() throws IOException`

**What it does:** Asks the server for the list of uploaded files.

```java
public void requestFileList() throws IOException {
    sendToServer(new Envelope("#ftplist", null));
}
```

**How it works, step by step**

1. `sendToServer(new Envelope("#ftplist", null));`

## 10. requestFile()

Public `public void requestFile(String fileName) throws IOException`

**What it does:** Asks the server to send one file.

```java
public void requestFile(String fileName) throws IOException {
    sendToServer(new Envelope("#ftpget", fileName));
}
```

**How it works, step by step**

1. `sendToServer(new Envelope("#ftpget", fileName));`

## 11. saveDownload()

private `private void saveDownload(String fileName, byte[] data)`

**What it does:** Saves a file that came from the server.

```java
private void saveDownload(String fileName, byte[] data) {
    String safeName = EchoServer.safeFileName(fileName);
    if (safeName == null || data == null) {
        clientUI.display("Download failed: the server sent an invalid file.");
        return;
    }

    File folder = new File(DOWNLOAD_FOLDER);
    folder.mkdirs();
    File target = new File(folder, safeName);

    try {
        Files.write(target.toPath(), data); // byte[] -> File
        clientUI.fileDownloaded(safeName, target.getAbsolutePath());
    } catch (IOException e) {
        clientUI.display("Download failed: could not save " + safeName + " (" + e.getMessage() + ")");
    }
}
```

**How it works, step by step**

1. Cleans the name with `EchoServer.safeFileName(fileName)`.
2. If the name is bad or there are no bytes: display "Download failed" and stop.
3. Makes the "downloads" folder (mkdirs does nothing if it exists).
4. `Files.write(target.toPath(), data)` writes the bytes to the file.
5. Calls clientUI.fileDownloaded(name, full path).
6. If writing fails: display "Download failed: could not save ...".

**Why it matters:** safeFileName here protects the user's computer from a bad server sending a name like "../../x".

## 12. handleMessageFromClientUI()

Public `public void handleMessageFromClientUI(String message)`

**What it does:** Called by the UI with every line the user sends.

```java
public void handleMessageFromClientUI(String message) {

    if (message == null || message.trim().isEmpty()) {
        return;
    }

    if (message.charAt(0) == '#') {

        handleClientCommand(message.trim());

    } else {
        try {
            sendToServer(message);
        } catch (IOException e) {
            clientUI.display("Could not send message: not connected to the server.");
        }
    }
}
```

**How it works, step by step**

1. If the text is null or only spaces, do nothing.
2. If the first character is "#": it is a command, call handleClientCommand(message.trim()).
3. Otherwise it is chat: sendToServer(message) as a plain String.
4. If sending fails: display "Could not send message: not connected".

## 13. quit()

Public `public void quit()`

**What it does:** Closes the connection and ends the program.

```java
public void quit() {
    try {
        closeConnection();
    } catch (IOException e) {
    }
    System.exit(0);
}
```

**How it works, step by step**

1. closeConnection() (errors ignored).
2. System.exit(0).

**Why it matters:** Used by #quit and the GUI Quit button / window close.

## 14. connectionClosed()

Hook override `public void connectionClosed()`

**What it does:** Runs after we disconnect on purpose.

```java
public void connectionClosed() {

    System.out.println("Connection closed");
    clientUI.connectionChanged(false);

}
```

**How it works, step by step**

1. Prints "Connection closed".
2. clientUI.connectionChanged(false).

**Why it matters:** Overrides the empty hook in AbstractClient.

## 15. handleClientCommand()

Public `public void handleClientCommand(String message)`

**What it does:** Decides what each "#" command does.

```java
public void handleClientCommand(String message) {

    if (message.equals("#quit")) {
        clientUI.display("Shutting Down Client");
        quit();

    } else if (message.equals("#logoff")) {
        clientUI.display("Disconnecting from server");
        try {
            closeConnection();
        } catch (IOException e) {
        };

    } else if (message.indexOf("#setHost") == 0) {

        if (isConnected()) {
            clientUI.display("Cannot change host while connected");
        } else {
            setHost(message.substring(8).trim());
        }

    } else if (message.indexOf("#setPort") == 0) {

        if (isConnected()) {
            clientUI.display("Cannot change port while connected");
        } else {
            setPort(Integer.parseInt(message.substring(8).trim()));
        }

    } else if (message.equals("#login")) {

        if (isConnected()) {
            clientUI.display("already connected");
        } else {

            try {

                openConnection();
                login();
            } catch (IOException e) {
                clientUI.display("failed to connect to server.");
            }
        }
    } else if (message.indexOf("#ftpUpload") == 0) {
        // Text-console version: #ftpUpload <path to file>
        String path = message.substring("#ftpUpload".length()).trim();
        try {
            uploadFile(new File(path));
            clientUI.display("Uploading " + new File(path).getName() + "...");
        } catch (IOException e) {
            clientUI.display("Upload failed: " + e.getMessage());
        }

    } else if (message.indexOf("#ftplist") == 0) {
        try {
            requestFileList();
        } catch (IOException e) {
            clientUI.display("Not connected to the server.");
        }

    } else if (message.indexOf("#ftpget") == 0) {
        // #ftpget <file name>
        String fileName = message.substring("#ftpget".length()).trim();
        if (fileName.isEmpty()) {
            clientUI.display("Usage: #ftpget <file name>");
            return;
        }
        try {
            requestFile(fileName);
        } catch (IOException e) {
            clientUI.display("Not connected to the server.");
        }

    } else {
        Envelope env = null;

        if (message.indexOf("#join") == 0 && message.indexOf(" ") > 0) {
            String command = "join";
            String arg
                    = message.substring(message.indexOf(" "), message.length());
            arg = arg.trim();
            env = new Envelope(command, arg, "");
        } else if (message.indexOf("#pm") == 0 && message.split(" ").length >= 3) {
            String command = "pm";
            String args[] = message.split(" ");
            String arg1 = args[1];

            env = new Envelope();
            env.setCommand(command);
            env.setArg1(arg1);

            String arg2 = message.substring(message.indexOf(arg1) + arg1.length(), message.length());
            env.setArg2(arg2);
        } else if (message.indexOf("#yell") == 0 && message.indexOf(" ") > 0) {
            String command = "yell";
            String arg1 = message.substring(message.indexOf(" "), message.length());
            arg1 = arg1.trim();
            env = new Envelope(command, arg1);
        } else if (message.indexOf("#who") == 0) {
            env = new Envelope();
            env.setCommand("who");
        }

        if (env == null) {
            clientUI.display("Unknown command: " + message);
            return;
        }

        try {
            sendToServer(env);
        } catch (Exception e) {
            clientUI.display("Not connected to the server.");
        }
    }
}
```

**How it works, step by step**

1. A long if / else if chain on the text:
2. #quit: display "Shutting Down Client", then quit().
3. #logoff: display "Disconnecting", closeConnection().
4. #setHost <h>: if connected, show an error; else setHost(text after "#setHost").
5. #setPort <p>: if connected, show an error; else setPort(Integer.parseInt(...)).
6. #login: if already connected, say so; else openConnection() and login().
7. #ftpUpload <path>: uploadFile(new File(path)) and show "Uploading ..." or the error.
8. #ftplist: requestFileList().
9. #ftpget <name>: if no name, show "Usage: #ftpget <file name>"; else requestFile(name).
10. Otherwise it builds an Envelope: #join <room> -> ("join", room, ""). #pm <user> <text> -> command "pm", arg1 = user, arg2 = rest of the text. #yell <text> -> ("yell", text). #who -> command "who".
11. If no Envelope was made: display "Unknown command". Else sendToServer(env).

**Why it matters:** substring(8) cuts off "#setHost" / "#setPort" (8 letters). indexOf("#pm") == 0 means "the text starts with #pm".

## 16. connectionEstablished()

Hook override `protected void connectionEstablished()`

**What it does:** Runs when the reader thread starts.

```java
protected void connectionEstablished() {
    clientUI.connectionChanged(true);
}
```

**How it works, step by step**

1. clientUI.connectionChanged(true).

**Why it matters:** So the GUI enables its buttons.

## 17. connectionException()

Hook override `protected void connectionException(Exception exception)`

**What it does:** Runs when the server connection is lost unexpectedly.

```java
protected void connectionException(Exception exception) {
    System.out.println("The connection to the server has been lost. Please try again");
    clientUI.display("The connection to the server has been lost.");
    clientUI.connectionChanged(false);
}
```

**How it works, step by step**

1. Prints a message on the console.
2. display("The connection to the server has been lost.").
3. clientUI.connectionChanged(false).