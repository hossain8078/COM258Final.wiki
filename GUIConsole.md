`class  |  extends JFrame  |  implements ChatIF`

**What it is:** The Swing window client. It looks like the Simple Chat GUI from the assignment, with the file transfer parts added under it. All network work is done by ChatClient.

**Its job:** It is a ChatIF, so ChatClient calls its display, displayUserList, displayFileList, fileDownloaded and connectionChanged. It uses SwingWorker for slow work and SwingUtilities.invokeLater for updates that come from the network thread.

**Who uses it:** Run with `java GUIConsole` (main opens it with localhost and 5555).

| Field | Meaning |
| --- | --- |
| `client` | The ChatClient (null until Login). |
| `selectedFile` | File chosen with Browse, waiting to be uploaded. |
| `messageList` | The chat area at the top. |
| `hostTxF, portTxF, userTxF, messageTxF` | Text boxes for Host, Port, User Id and Message. |
| `selectedFileLB` | Shows the name of the selected file. |
| `userListB, userCB, pmB, sendB` | User List button, user drop-down, PM and Send. |
| `loginB, logoffB, quitB` | Login, Logoff and Quit. |
| `browseB, uploadB` | Browse and Upload. |
| `fileListB, fileCB, saveB` | File List button, Server Files drop-down, and Save (download). |

## Method index

- [`public GUIConsole(String host, int port)`](#1-guiconsole)
- [`private JLabel label(String text)`](#2-label)
- [`private void addListeners()`](#3-addlisteners)
- [`private void login()`](#4-login)
- [`private void sendPrivateMessage()`](#5-sendprivatemessage)
- [`private void browse()`](#6-browse)
- [`private void upload()`](#7-upload)
- [`private void refreshFileList()`](#8-refreshfilelist)
- [`private void download()`](#9-download)
- [`private void quit()`](#10-quit)
- [`public void send(String message)`](#11-send)
- [`public void display(String message)`](#12-display)
- [`public void displayUserList(final List<String> users)`](#13-displayuserlist)
- [`public void displayFileList(final List<String> files)`](#14-displayfilelist)
- [`public void fileDownloaded(String fileName, String savedPath)`](#15-filedownloaded)
- [`public void connectionChanged(final boolean connected)`](#16-connectionchanged)
- [`public void connectToServer(String host, int port, String userName) throws IOException`](#17-connecttoserver)
- [`private boolean isConnected()`](#18-isconnected)
- [`private void updateControls(boolean connected)`](#19-updatecontrols)
- [`public static void main(String[] args)`](#20-main)

## 1. GUIConsole()

Constructor `public GUIConsole(String host, int port)`

**What it does:** Builds the whole window in the same layout as the Simple Chat GUI from the assignment. It does not connect yet.

```java
public GUIConsole(String host, int port) {
    super("Simple Chat GUI");

    hostTxF.setText(host);
    portTxF.setText(String.valueOf(port));

    setDefaultCloseOperation(JFrame.DO_NOTHING_ON_CLOSE);
    setSize(350, 600);
    setLocationRelativeTo(null);
    setLayout(new BorderLayout());

    // Top: the chat messages
    messageList.setEditable(false);
    messageList.setLineWrap(true);
    messageList.setWrapStyleWord(true);
    add(new JScrollPane(messageList), BorderLayout.CENTER);

    // Bottom: the same text boxes and buttons as the Simple Chat GUI
    JPanel chatPanel = new JPanel(new GridLayout(0, 2, 5, 5));
    chatPanel.add(label("Host:"));
    chatPanel.add(hostTxF);
    chatPanel.add(label("Port:"));
    chatPanel.add(portTxF);
    chatPanel.add(label("User Id:"));
    chatPanel.add(userTxF);
    chatPanel.add(label("Message:"));
    chatPanel.add(messageTxF);
    chatPanel.add(userListB);
    chatPanel.add(userCB);
    chatPanel.add(pmB);
    chatPanel.add(sendB);
    chatPanel.add(loginB);
    chatPanel.add(logoffB);
    chatPanel.add(browseB);
    chatPanel.add(saveB);
    chatPanel.add(quitB);
    chatPanel.add(new JLabel());

    // Under it: the new file transfer parts
    JPanel filePanel = new JPanel(new GridLayout(0, 2, 5, 5));
    filePanel.add(label("Selected File:"));
    filePanel.add(selectedFileLB);
    filePanel.add(uploadB);
    filePanel.add(fileListB);
    filePanel.add(label("Server Files:"));
    filePanel.add(fileCB);

    JPanel bottom = new JPanel(new BorderLayout(0, 5));
    bottom.add(chatPanel, BorderLayout.NORTH);
    bottom.add(new JSeparator(), BorderLayout.CENTER);
    bottom.add(filePanel, BorderLayout.SOUTH);
    add(bottom, BorderLayout.SOUTH);

    addListeners();
    updateControls(false);
    setVisible(true);
}
```

**How it works, step by step**

1. super("Simple Chat GUI") sets the window title. Put the host and port in the text fields.
2. DO_NOTHING_ON_CLOSE: the X button does not close by itself; our WindowListener calls quit() instead.
3. Size 350 x 600, centered, BorderLayout.
4. CENTER: the chat JTextArea (not editable, word wrap) inside a JScrollPane.
5. chatPanel is a GridLayout with 2 columns, the same rows as the picture: Host, Port, User Id, Message, then User List + user drop-down, PM + Send, Login + Logoff, Browse + Save, Quit.
6. filePanel is another 2 column GridLayout for the new file parts: Selected File name, Upload + File List, Server Files drop-down.
7. Both panels go in one bottom panel with a JSeparator between them, added SOUTH.
8. addListeners(), updateControls(false), setVisible(true).

**Why it matters:** GridLayout makes every cell the same size, so the two columns line up like the Simple Chat GUI.

## 2. label()

private `private JLabel label(String text)`

**What it does:** Makes a label that sits on the right side of its cell, next to its text box.

```java
private JLabel label(String text) {
    return new JLabel(text, SwingConstants.RIGHT);
}
```

**How it works, step by step**

1. new JLabel(text, SwingConstants.RIGHT).

## 3. addListeners()

private `private void addListeners()`

**What it does:** Connects every button and event to a method.

```java
private void addListeners() {
    loginB.addActionListener(e -> login());
    logoffB.addActionListener(e -> send("#logoff"));
    quitB.addActionListener(e -> quit());
    addWindowListener(new WindowAdapter() {
        @Override
        public void windowClosing(WindowEvent e) {
            quit();
        }
    });

    // Send with the button or the Enter key
    ActionListener sendAction = e -> {
        String text = messageTxF.getText();
        if (!text.trim().isEmpty()) {
            send(text);
            messageTxF.setText("");
        }
    };
    sendB.addActionListener(sendAction);
    messageTxF.addActionListener(sendAction);

    userListB.addActionListener(e -> send("#who"));
    pmB.addActionListener(e -> sendPrivateMessage());
    browseB.addActionListener(e -> browse());
    uploadB.addActionListener(e -> upload());
    fileListB.addActionListener(e -> refreshFileList());
    saveB.addActionListener(e -> download());
    fileCB.addActionListener(e -> updateControls(isConnected()));
}
```

**How it works, step by step**

1. Login -> login(). Logoff -> send("#logoff"). Quit -> quit().
2. Window closing -> quit().
3. One ActionListener for Send: if the text is not empty, send(text) and clear the box. Used by the Send button AND by Enter in the Message box.
4. User List -> send("#who"). PM -> sendPrivateMessage().
5. Browse -> browse(), Upload -> upload(), File List -> refreshFileList(), Save -> download().
6. Choosing a file in Server Files -> updateControls() (so Save turns on).

**Why it matters:** Uses lambdas (e -> method()) to keep it short.

## 4. login()

private `private void login()`

**What it does:** The Login button. Reads the host, port and User Id and connects.

```java
private void login() {
    final String host = hostTxF.getText().trim();
    final String userName = userTxF.getText().trim();
    final int port;
    try {
        port = Integer.parseInt(portTxF.getText().trim());
    } catch (NumberFormatException ex) {
        display("The port must be a number, for example 5555.");
        return;
    }
    if (userName.isEmpty()) {
        display("Please enter a User Id.");
        return;
    }

    loginB.setEnabled(false);
    display("Connecting to " + host + ":" + port + "...");

    // Opening a socket can take a moment, so do it off the Swing thread
    new SwingWorker<Void, Void>() {
        @Override
        protected Void doInBackground() throws Exception {
            connectToServer(host, port, userName);
            return null;
        }

        @Override
        protected void done() {
            try {
                get();
                refreshFileList();
            } catch (Exception ex) {
                display("Could not connect to " + host + ":" + port + ". Is the server running?");
                updateControls(false);
            }
        }
    }.execute();
}
```

**How it works, step by step**

1. Read host, User Id and port. If the port is not a number, show a message and stop.
2. If the User Id is empty, show a message and stop.
3. Turn Login off and show "Connecting to ..." in the chat.
4. SwingWorker: doInBackground() calls connectToServer() off the Swing thread, so the window does not freeze.
5. done(): if it worked, ask for the file list. If it failed, show "Could not connect" and reset the buttons.

**Why it matters:** Opening a socket can take time; the SwingWorker keeps the GUI responsive.

## 5. sendPrivateMessage()

private `private void sendPrivateMessage()`

**What it does:** The PM button. Sends the Message box text only to the user chosen in the user drop-down.

```java
private void sendPrivateMessage() {
    String user = (String) userCB.getSelectedItem();
    String text = messageTxF.getText().trim();
    if (user == null) {
        display("Press User List first, then choose a user.");
        return;
    }
    if (text.isEmpty()) {
        display("Type a message, then press PM.");
        return;
    }
    send("#pm " + user + " " + text);
    display("To " + user + ": " + text);
    messageTxF.setText("");
}
```

**How it works, step by step**

1. Get the chosen user and the message text.
2. If no user is chosen, ask to press User List first. If the text is empty, ask for a message.
3. send("#pm " + user + " " + text). ChatClient turns it into a "pm" Envelope.
4. Show "To user: text" in our own chat and clear the box.

**Why it matters:** Keeps the private message feature of the original chat.

## 6. browse()

private `private void browse()`

**What it does:** The Browse button (requirement 1).

```java
private void browse() {
    JFileChooser chooser = new JFileChooser();
    if (selectedFile != null) {
        chooser.setCurrentDirectory(selectedFile.getParentFile());
    }
    if (chooser.showOpenDialog(this) == JFileChooser.APPROVE_OPTION) {
        selectedFile = chooser.getSelectedFile();
        selectedFileLB.setText(selectedFile.getName());
        selectedFileLB.setToolTipText(selectedFile.getAbsolutePath());
        updateControls(isConnected());
    }
}
```

**How it works, step by step**

1. Make a JFileChooser. If we picked a file before, open in the same folder.
2. showOpenDialog: if the user clicks Open, keep the file in selectedFile (stored locally by the client).
3. Show the file name in the Selected File label, with the full path as a tooltip.
4. updateControls() so Upload turns on.

## 7. upload()

private `private void upload()`

**What it does:** The Upload button (requirement 2). Sends the selected file to the server in the background.

```java
private void upload() {
    if (selectedFile == null || !isConnected()) {
        return;
    }
    final File file = selectedFile;
    uploadB.setEnabled(false);
    display("Uploading " + file.getName() + "...");

    new SwingWorker<Void, Void>() {
        @Override
        protected Void doInBackground() throws Exception {
            client.uploadFile(file);
            return null;
        }

        @Override
        protected void done() {
            try {
                get();
            } catch (Exception ex) {
                Throwable cause = ex.getCause() != null ? ex.getCause() : ex;
                display("Upload failed: " + cause.getMessage());
            }
            updateControls(isConnected());
        }
    }.execute();
}
```

**How it works, step by step**

1. Stop if no file is selected or we are not connected.
2. Turn Upload off and show "Uploading ...".
3. SwingWorker: client.uploadFile(file) turns the file into a byte[] and sends Envelope("#ftpUpload", file name, bytes).
4. done(): if there was an error, show "Upload failed". Then updateControls().

**Why it matters:** The server saves the file in uploads/ and sends the new file list to everyone.

## 8. refreshFileList()

private `private void refreshFileList()`

**What it does:** The File List button (requirement 3). Asks the server for the files in uploads/.

```java
private void refreshFileList() {
    if (!isConnected()) {
        return;
    }
    try {
        client.requestFileList();
    } catch (IOException ex) {
        display("Could not reach the server.");
    }
}
```

**How it works, step by step**

1. If connected, client.requestFileList() sends Envelope("#ftplist").
2. The reply comes back later in displayFileList().

## 9. download()

private `private void download()`

**What it does:** The Save button (requirement 4). Downloads the file chosen in Server Files.

```java
private void download() {
    String fileName = (String) fileCB.getSelectedItem();
    if (fileName == null || !isConnected()) {
        return;
    }
    try {
        client.requestFile(fileName);
        display("Downloading " + fileName + "...");
    } catch (IOException ex) {
        display("Could not reach the server.");
    }
}
```

**How it works, step by step**

1. Get the chosen file name from the Server Files drop-down. Stop if none or not connected.
2. client.requestFile(fileName) sends Envelope("#ftpget", fileName).
3. Show "Downloading ...". The file arrives later and ChatClient saves it in downloads/.

## 10. quit()

private `private void quit()`

**What it does:** The Quit button and the window X.

```java
private void quit() {
    if (client != null) {
        client.quit(); // closes the connection and exits
    }
    System.exit(0);
}
```

**How it works, step by step**

1. If we have a client, client.quit() closes the connection.
2. System.exit(0).

## 11. send()

public `public void send(String message)`

**What it does:** Passes text from the GUI to the ChatClient.

```java
public void send(String message) {
    if (client == null) {
        display("Not connected. Press Login first.");
        return;
    }
    client.handleMessageFromClientUI(message);
}
```

**How it works, step by step**

1. If there is no client yet, show "Not connected. Press Login first."
2. Otherwise client.handleMessageFromClientUI(message).

## 12. display()

public `public void display(String message)`

**What it does:** Adds a line to the chat. Safe to call from the network thread.

```java
public void display(String message) {
    final String line = message + "\n";
    SwingUtilities.invokeLater(() -> {
        messageList.append(line);
        messageList.setCaretPosition(messageList.getDocument().getLength());
    });
}
```

**How it works, step by step**

1. Add a new line to the message.
2. SwingUtilities.invokeLater: append it to the JTextArea and scroll to the bottom.

**Why it matters:** Only the Swing thread may change Swing components, so invokeLater is needed.

## 13. displayUserList()

public `public void displayUserList(final List<String> users)`

**What it does:** Called by ChatClient when the who reply comes back.

```java
public void displayUserList(final List<String> users) {
    ChatIF.super.displayUserList(users); // also show the names in the chat
    SwingUtilities.invokeLater(() -> {
        userCB.removeAllItems();
        for (String u : users) {
            userCB.addItem(u);
        }
        updateControls(isConnected());
    });
}
```

**How it works, step by step**

1. ChatIF.super.displayUserList(users) also prints the names in the chat.
2. invokeLater: clear the user drop-down and add every name.
3. updateControls() so PM turns on.

## 14. displayFileList()

public `public void displayFileList(final List<String> files)`

**What it does:** Called by ChatClient when the #ftplist reply comes back.

```java
public void displayFileList(final List<String> files) {
    SwingUtilities.invokeLater(() -> {
        Object selected = fileCB.getSelectedItem();
        fileCB.removeAllItems();
        for (String f : files) {
            fileCB.addItem(f);
        }
        if (selected != null) {
            fileCB.setSelectedItem(selected);
        }
        display(files.size() + (files.size() == 1 ? " file" : " files") + " on the server.");
        updateControls(isConnected());
    });
}
```

**How it works, step by step**

1. invokeLater: remember the chosen file, clear the Server Files drop-down and add every file name.
2. Choose the same file again if it is still there.
3. Show "N files on the server." and updateControls().

## 15. fileDownloaded()

public `public void fileDownloaded(String fileName, String savedPath)`

**What it does:** Called after a download is saved.

```java
public void fileDownloaded(String fileName, String savedPath) {
    display("Downloaded " + fileName + " to " + savedPath);
}
```

**How it works, step by step**

1. Show "Downloaded name to path" in the chat.

## 16. connectionChanged()

public `public void connectionChanged(final boolean connected)`

**What it does:** Called when the connection opens or closes.

```java
public void connectionChanged(final boolean connected) {
    SwingUtilities.invokeLater(() -> {
        if (!connected) {
            userCB.removeAllItems();
            fileCB.removeAllItems();
        }
        updateControls(connected);
    });
}
```

**How it works, step by step**

1. invokeLater: if disconnected, clear both drop-downs.
2. updateControls(connected).

## 17. connectToServer()

public `public void connectToServer(String host, int port, String userName) throws IOException`

**What it does:** Makes the ChatClient, which connects and logs in.

```java
public void connectToServer(String host, int port, String userName) throws IOException {
    client = new ChatClient(host, port, this, userName);
}
```

**How it works, step by step**

1. client = new ChatClient(host, port, this, userName).

## 18. isConnected()

private `private boolean isConnected()`

**What it does:** True if we have a client and it is connected.

```java
private boolean isConnected() {
    return client != null && client.isConnected();
}
```

**How it works, step by step**

1. client != null && client.isConnected().

## 19. updateControls()

private `private void updateControls(boolean connected)`

**What it does:** Turns on only the buttons that make sense right now.

```java
private void updateControls(boolean connected) {
    hostTxF.setEnabled(!connected);
    portTxF.setEnabled(!connected);
    userTxF.setEnabled(!connected);
    loginB.setEnabled(!connected);
    logoffB.setEnabled(connected);
    sendB.setEnabled(connected);
    messageTxF.setEnabled(connected);
    userListB.setEnabled(connected);
    userCB.setEnabled(connected);
    pmB.setEnabled(connected && userCB.getItemCount() > 0);
    uploadB.setEnabled(connected && selectedFile != null);
    fileListB.setEnabled(connected);
    fileCB.setEnabled(connected);
    saveB.setEnabled(connected && fileCB.getSelectedItem() != null);
}
```

**How it works, step by step**

1. Host, Port, User Id and Login only work when NOT connected.
2. Logoff, Send, Message, User List and File List only work when connected.
3. PM needs a user in the drop-down, Upload needs a selected file, Save needs a chosen server file.

## 20. main()

static `public static void main(String[] args)`

**What it does:** Starts the GUI client.

```java
public static void main(String[] args) {
    new GUIConsole("localhost", EchoServer.DEFAULT_PORT);
}
```

**How it works, step by step**

1. new GUIConsole("localhost", EchoServer.DEFAULT_PORT).
