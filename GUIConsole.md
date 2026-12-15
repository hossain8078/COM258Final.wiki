`class  |  extends JFrame  |  implements ChatIF`

**What it is:** The Swing window client. It builds the window and reacts to clicks. All network work is done by ChatClient.

**Its job:** It is a ChatIF, so ChatClient calls its display, displayFileList, fileDownloaded and connectionChanged. It uses SwingWorker for slow work and SwingUtilities.invokeLater for updates that come from the network thread.

**Who uses it:** Run with `java GUIConsole` (main opens it with 127.0.0.1 and 5555).

| Field | Meaning |
| --- | --- |
| `client` | The ChatClient (null until Connect). |
| `selectedFile` | File chosen with Browse, waiting to be uploaded. |
| `hostTxF, portTxF, userTxF` | Text fields for host, port and user name. |
| `connectB, disconnectB, quitB` | Connection buttons. |
| `messageList, messageTxF, sendB` | Chat area, message box, Send button. |
| `browseB, uploadB, selectedFileLB, selectedSizeLB` | Upload part of the file panel. |
| `fileListModel, fileList` | The list of server files (JList with a DefaultListModel). |
| `refreshB, downloadB, openFolderB` | Download part of the file panel. |
| `statusBar` | JLabel at the bottom. |
| `timeFormat` | "HH:mm" for time stamps in the chat. |

## Method index

- [`public GUIConsole(String host, int port)`](#1-guiconsole)
- [`private void addListeners()`](#2-addlisteners)
- [`private void connectPressed()`](#3-connectpressed)
- [`private void browse()`](#4-browse)
- [`private void upload()`](#5-upload)
- [`private void refreshFileList()`](#6-refreshfilelist)
- [`private void download()`](#7-download)
- [`private void openDownloadsFolder()`](#8-opendownloadsfolder)
- [`private void quit()`](#9-quit)
- [`public void send(String message)`](#10-send)
- [`public void display(String message)`](#11-display)
- [`public void displayFileList(final List<String> files)`](#12-displayfilelist)
- [`public void fileDownloaded(String fileName, String savedPath)`](#13-filedownloaded)
- [`public void connectionChanged(final boolean connected)`](#14-connectionchanged)
- [`public void connectToServer(String host, int port, String userName) throws IOException`](#15-connecttoserver)
- [`private boolean isConnected()`](#16-isconnected)
- [`private void updateControls(boolean connected)`](#17-updatecontrols)
- [`private void setStatus(String text)`](#18-setstatus)
- [`public static void main(String[] args)`](#19-main)

## 1. GUIConsole()

Constructor `public GUIConsole(String host, int port)`

**What it does:** Builds the whole window. It does not connect yet.

```java
public GUIConsole(String host, int port) {
    super("Simple Chat GUI");

    hostTxF.setText(host);
    portTxF.setText(String.valueOf(port));

    setDefaultCloseOperation(JFrame.DO_NOTHING_ON_CLOSE);
    setSize(800, 500);
    setLocationRelativeTo(null);
    setLayout(new BorderLayout(5, 5));

    // Top: connection
    JPanel top = new JPanel(new FlowLayout(FlowLayout.LEFT));
    top.add(new JLabel("Host:"));
    top.add(hostTxF);
    top.add(new JLabel("Port:"));
    top.add(portTxF);
    top.add(new JLabel("User Name:"));
    top.add(userTxF);
    top.add(connectB);
    top.add(disconnectB);
    top.add(quitB);

    // Center: chat
    messageList.setEditable(false);
    messageList.setLineWrap(true);
    messageList.setWrapStyleWord(true);
    JPanel messageRow = new JPanel(new BorderLayout(5, 5));
    messageRow.add(new JLabel("Message:"), BorderLayout.WEST);
    messageRow.add(messageTxF, BorderLayout.CENTER);
    messageRow.add(sendB, BorderLayout.EAST);
    JPanel chat = new JPanel(new BorderLayout(5, 5));
    chat.add(new JScrollPane(messageList), BorderLayout.CENTER);
    chat.add(messageRow, BorderLayout.SOUTH);

    // Right: file transfer
    JPanel files = new JPanel(new GridLayout(5, 1, 5, 5));
    files.add(new JLabel("File Transfer"));
    files.add(selectedFileLB);
    files.add(selectedSizeLB);
    files.add(browseB);
    files.add(uploadB);
    fileList.setSelectionMode(ListSelectionModel.SINGLE_SELECTION);
    JPanel serverFiles = new JPanel(new BorderLayout(5, 5));
    serverFiles.add(new JLabel("Files on the server:"), BorderLayout.NORTH);
    serverFiles.add(new JScrollPane(fileList), BorderLayout.CENTER);
    JPanel serverButtons = new JPanel(new GridLayout(3, 1, 5, 5));
    serverButtons.add(refreshB);
    serverButtons.add(downloadB);
    serverButtons.add(openFolderB);
    serverFiles.add(serverButtons, BorderLayout.SOUTH);

    JPanel right = new JPanel(new BorderLayout(5, 5));
    right.add(files, BorderLayout.NORTH);
    right.add(serverFiles, BorderLayout.CENTER);
    right.setPreferredSize(new Dimension(220, 0));

    add(top, BorderLayout.NORTH);
    add(chat, BorderLayout.CENTER);
    add(right, BorderLayout.EAST);
    add(statusBar, BorderLayout.SOUTH);

    addListeners();
    updateControls(false);
    setVisible(true);
}
```

**How it works, step by step**

1. super("Simple Chat GUI") sets the title. Put host and port in the text fields.
2. DO_NOTHING_ON_CLOSE: the X button does not close by itself; our WindowListener calls quit() instead.
3. Size 800 x 500, centered, BorderLayout.
4. Top panel (FlowLayout): Host, Port, User Name, Connect, Disconnect, Quit.
5. Center panel: the chat JTextArea (not editable, word wrap) in a JScrollPane, and under it "Message:", the text field and Send.
6. Right panel: "File Transfer", the selected file name and size, Browse, Upload; then "Files on the server" JList with Refresh, Download, Open downloads folder.
7. Add the panels NORTH, CENTER, EAST, and the status bar SOUTH.
8. addListeners(), updateControls(false), setVisible(true).

## 2. addListeners()

private `private void addListeners()`

**What it does:** Connects every button and event to a method.

```java
private void addListeners() {
    connectB.addActionListener(e -> connectPressed());
    disconnectB.addActionListener(e -> send("#logoff"));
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

    browseB.addActionListener(e -> browse());
    uploadB.addActionListener(e -> upload());
    refreshB.addActionListener(e -> refreshFileList());
    downloadB.addActionListener(e -> download());
    openFolderB.addActionListener(e -> openDownloadsFolder());

    // Double-click a file to download it
    fileList.addMouseListener(new MouseAdapter() {
        @Override
        public void mouseClicked(MouseEvent e) {
            if (e.getClickCount() == 2 && fileList.getSelectedValue() != null) {
                download();
            }
        }
    });
    fileList.addListSelectionListener(e -> updateControls(isConnected()));
}
```

**How it works, step by step**

1. Connect -> connectPressed(). Disconnect -> send("#logoff"). Quit -> quit().
2. Window closing -> quit().
3. One ActionListener for Send: if the text is not empty, send(text) and clear the box. Used by the Send button AND by Enter in the text field.
4. Browse -> browse(), Upload -> upload(), Refresh -> refreshFileList(), Download -> download(), Open folder -> openDownloadsFolder().
5. Double-click on a file in the list -> download().
6. Selecting a file in the list -> updateControls() (so Download turns on).

**Why it matters:** Uses lambdas (e -> method()) to keep it short.

## 3. connectPressed()

private `private void connectPressed()`

**What it does:** The Connect button.

```java
private void connectPressed() {
    final String host = hostTxF.getText().trim();
    final String userName = userTxF.getText().trim();
    final int port;
    try {
        port = Integer.parseInt(portTxF.getText().trim());
    } catch (NumberFormatException ex) {
        setStatus("The port must be a number, for example 5555.");
        return;
    }
    if (userName.isEmpty()) {
        setStatus("Please enter a user name.");
        userTxF.requestFocusInWindow();
        return;
    }

    connectB.setEnabled(false);
    setStatus("Connecting to " + host + ":" + port + "...");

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
                setStatus("Connected to " + host + ":" + port + " as " + userName + ".");
                refreshFileList();
            } catch (Exception ex) {
                setStatus("Could not connect to " + host + ":" + port + ". Is the server running?");
                updateControls(false);
            }
        }
    }.execute();
}
```

**How it works, step by step**

1. Read host, user, and port from the fields.
2. If the port is not a number: status message and stop.
3. If the user name is empty: status message, focus the field, stop.
4. Disable Connect; status "Connecting...".
5. Start a SwingWorker. doInBackground() (background thread) calls connectToServer(host, port, userName).
6. done() (back on the Swing thread): get() throws if connecting failed. Success: status "Connected ..." and refreshFileList(). Failure: status "Could not connect ... Is the server running?" and updateControls(false).

**Why it matters:** SwingWorker so the window does not freeze while the socket opens.

## 4. browse()

private `private void browse()`

**What it does:** The Browse button: choose a file.

```java
private void browse() {
    JFileChooser chooser = new JFileChooser();
    chooser.setDialogTitle("Choose a file to upload");
    if (selectedFile != null) {
        chooser.setCurrentDirectory(selectedFile.getParentFile());
    }
    if (chooser.showOpenDialog(this) == JFileChooser.APPROVE_OPTION) {
        selectedFile = chooser.getSelectedFile();
        selectedFileLB.setText(selectedFile.getName());
        selectedFileLB.setToolTipText(selectedFile.getAbsolutePath());
        selectedSizeLB.setText(EchoServer.formatSize(selectedFile.length())
                + "  |  " + selectedFile.getParent());
        setStatus("Selected " + selectedFile.getName() + ". Press Upload to send it to the server.");
        updateControls(isConnected());
    }
}
```

**How it works, step by step**

1. Make a JFileChooser with a title.
2. If a file was chosen before, start in its folder.
3. If the user clicks Open (APPROVE_OPTION): save it in selectedFile.
4. Show the name (tooltip = full path), and size + folder using EchoServer.formatSize.
5. Status "Selected ... Press Upload", then updateControls (Upload turns on).

## 5. upload()

private `private void upload()`

**What it does:** The Upload button: send the chosen file in the background.

```java
private void upload() {
    if (selectedFile == null || !isConnected()) {
        return;
    }
    final File file = selectedFile;
    uploadB.setEnabled(false);
    setStatus("Uploading " + file.getName() + "...");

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
                setStatus("Sent " + file.getName() + " to the server.");
            } catch (Exception ex) {
                Throwable cause = ex.getCause() != null ? ex.getCause() : ex;
                setStatus("Upload failed: " + cause.getMessage());
                display("Upload failed: " + cause.getMessage());
            }
            updateControls(isConnected());
        }
    }.execute();
}
```

**How it works, step by step**

1. If no file or not connected, do nothing.
2. Disable Upload; status "Uploading ...".
3. SwingWorker: doInBackground() calls client.uploadFile(file) (reads the file and sends it).
4. done(): get() to check for an error. Success: status "Sent ... to the server". Error: show the real cause in the status bar and the chat.
5. updateControls().

**Why it matters:** The server reply "Upload complete" and the new file list arrive later through display() and displayFileList().

## 6. refreshFileList()

private `private void refreshFileList()`

**What it does:** The Refresh button.

```java
private void refreshFileList() {
    if (!isConnected()) {
        return;
    }
    try {
        client.requestFileList();
    } catch (IOException ex) {
        setStatus("Could not reach the server.");
    }
}
```

**How it works, step by step**

1. If not connected, do nothing.
2. client.requestFileList() (sends #ftplist).
3. On error: status "Could not reach the server."

## 7. download()

private `private void download()`

**What it does:** The Download button (or double-click).

```java
private void download() {
    String fileName = fileList.getSelectedValue();
    if (fileName == null || !isConnected()) {
        return;
    }
    try {
        client.requestFile(fileName);
        setStatus("Downloading " + fileName + "...");
    } catch (IOException ex) {
        setStatus("Could not reach the server.");
    }
}
```

**How it works, step by step**

1. Take the selected file name from the list. If none or not connected, stop.
2. client.requestFile(fileName) (sends #ftpget).
3. Status "Downloading ...".

**Why it matters:** The file arrives later; ChatClient saves it and calls fileDownloaded().

## 8. openDownloadsFolder()

private `private void openDownloadsFolder()`

**What it does:** Opens the downloads folder in the computer's file explorer.

```java
private void openDownloadsFolder() {
    File folder = new File(ChatClient.DOWNLOAD_FOLDER);
    folder.mkdirs();
    try {
        Desktop.getDesktop().open(folder);
    } catch (Exception ex) {
        setStatus("Downloads folder: " + folder.getAbsolutePath());
    }
}
```

**How it works, step by step**

1. new File("downloads"), mkdirs() so it exists.
2. Desktop.getDesktop().open(folder).
3. If the computer does not support it, show the path in the status bar.

## 9. quit()

private `private void quit()`

**What it does:** Quit button / closing the window.

```java
private void quit() {
    if (client != null) {
        client.quit(); // closes the connection and exits
    }
    System.exit(0);
}
```

**How it works, step by step**

1. If there is a client: client.quit() (closes the connection and exits).
2. System.exit(0) (for the case with no client).

## 10. send()

Public `public void send(String message)`

**What it does:** Sends what the user typed to ChatClient.

```java
public void send(String message) {
    if (client == null) {
        display("Not connected. Press Connect first.");
        return;
    }
    client.handleMessageFromClientUI(message);
}
```

**How it works, step by step**

1. If client is null: display "Not connected. Press Connect first."
2. Else client.handleMessageFromClientUI(message).

**Why it matters:** So commands like #who, #pm, #join, #ftplist also work from the message box.

## 11. display()

ChatIF method `public void display(String message)`

**What it does:** Adds one line to the chat area.

```java
public void display(String message) {
    final String line = "[" + timeFormat.format(new Date()) + "]  " + message + "\n";
    SwingUtilities.invokeLater(() -> {
        messageList.append(line);
        messageList.setCaretPosition(messageList.getDocument().getLength());
    });
}
```

**How it works, step by step**

1. Builds "[HH:mm]  message" with a new line.
2. SwingUtilities.invokeLater: on the Swing thread, append the line and move the caret to the end (auto scroll).

**Why it matters:** invokeLater because this is usually called from the network reader thread, and Swing must only be changed on the Swing thread.

## 12. displayFileList()

ChatIF override `public void displayFileList(final List<String> files)`

**What it does:** Shows the list of server files in the JList.

```java
public void displayFileList(final List<String> files) {
    SwingUtilities.invokeLater(() -> {
        String selected = fileList.getSelectedValue();
        fileListModel.clear();
        for (String f : files) {
            fileListModel.addElement(f);
        }
        if (selected != null) {
            fileList.setSelectedValue(selected, true);
        }
        setStatus(files.size() + (files.size() == 1 ? " file" : " files") + " on the server.");
        updateControls(isConnected());
    });
}
```

**How it works, step by step**

1. invokeLater:
2. Remember which file is selected.
3. Clear the list model and add every file name.
4. Select the remembered file again (if it is still there).
5. Status "N files on the server" (1 file / N files).
6. updateControls().

## 13. fileDownloaded()

ChatIF override `public void fileDownloaded(String fileName, String savedPath)`

**What it does:** A download finished.

```java
public void fileDownloaded(String fileName, String savedPath) {
    display("Downloaded " + fileName + " to " + savedPath);
    SwingUtilities.invokeLater(() -> setStatus("Saved " + fileName + " to " + savedPath));
}
```

**How it works, step by step**

1. display("Downloaded <name> to <path>").
2. invokeLater: status "Saved <name> to <path>".

## 14. connectionChanged()

ChatIF override `public void connectionChanged(final boolean connected)`

**What it does:** Connection opened or closed.

```java
public void connectionChanged(final boolean connected) {
    SwingUtilities.invokeLater(() -> {
        updateControls(connected);
        if (!connected) {
            fileListModel.clear();
            setStatus("Disconnected.");
        }
    });
}
```

**How it works, step by step**

1. invokeLater: updateControls(connected).
2. If disconnected: clear the file list and status "Disconnected."

## 15. connectToServer()

Public `public void connectToServer(String host, int port, String userName) throws IOException`

**What it does:** Creates the ChatClient (connect + login).

```java
public void connectToServer(String host, int port, String userName) throws IOException {
    client = new ChatClient(host, port, this, userName);
}
```

**How it works, step by step**

1. `client = new ChatClient(host, port, this, userName);`
2. Throws IOException if the server cannot be reached.

**Why it matters:** Called from the SwingWorker in connectPressed. A new ChatClient is made every time you press Connect.

## 16. isConnected()

private `private boolean isConnected()`

**What it does:** Helper: are we connected?

```java
private boolean isConnected() {
    return client != null && client.isConnected();
}
```

**How it works, step by step**

1. client != null && client.isConnected().

## 17. updateControls()

private `private void updateControls(boolean connected)`

**What it does:** Turns buttons on or off so only sensible actions are possible.

```java
private void updateControls(boolean connected) {
    hostTxF.setEnabled(!connected);
    portTxF.setEnabled(!connected);
    userTxF.setEnabled(!connected);
    connectB.setEnabled(!connected);
    disconnectB.setEnabled(connected);
    sendB.setEnabled(connected);
    messageTxF.setEnabled(connected);
    uploadB.setEnabled(connected && selectedFile != null);
    refreshB.setEnabled(connected);
    downloadB.setEnabled(connected && fileList.getSelectedValue() != null);
}
```

**How it works, step by step**

1. Host, port, user fields and Connect: on only when NOT connected.
2. Disconnect, Send, message box, Refresh: on only when connected.
3. Upload: connected AND a file is chosen.
4. Download: connected AND a server file is selected.

## 18. setStatus()

private `private void setStatus(String text)`

**What it does:** Changes the status bar text.

```java
private void setStatus(String text) {
    statusBar.setText(text);
}
```

**How it works, step by step**

1. statusBar.setText(text).

## 19. main()

static `public static void main(String[] args)`

**What it does:** Starts the GUI client.

```java
public static void main(String[] args) {
    new GUIConsole("127.0.0.1", EchoServer.DEFAULT_PORT);
}
```

**How it works, step by step**

1. `new GUIConsole("127.0.0.1", EchoServer.DEFAULT_PORT);`