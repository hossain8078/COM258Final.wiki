`interface`

**What it is:** A contract that says what a user interface must be able to do. Any class that "implements ChatIF" can be used as the screen for ChatClient.

**Its job:** ChatClient keeps a field `ChatIF clientUI`. It never knows if the screen is the text console or the Swing window. This is loose coupling and polymorphism.

**Who uses it:** Implemented by ClientConsole and GUIConsole. Called by ChatClient.

## Method index

- [`public abstract void display(String message);`](#1-display)
- [`default void displayFileList(List<String> files)`](#2-displayfilelist)
- [`default void displayUserList(List<String> users)`](#3-displayuserlist)
- [`default void fileDownloaded(String fileName, String savedPath)`](#4-filedownloaded)
- [`default void connectionChanged(boolean connected)`](#5-connectionchanged)

## 1. display()

Abstract method `public abstract void display(String message);`

**What it does:** Show one line of text to the user. Every UI must write this method.

```java
public abstract void display(String message);
```

**How it works, step by step**

1. It has no body here (abstract).
2. ClientConsole prints it with System.out.println.
3. GUIConsole adds it to the chat text area.

**Why it matters:** This is the original OCSF method. Every message from the server ends up here.

## 2. displayFileList()

Default method `default void displayFileList(List<String> files)`

**What it does:** Show the list of files that are on the server.

```java
default void displayFileList(List<String> files) {
    display("Files on server (" + files.size() + "):");
    for (String f : files) {
        display("  " + f);
    }
}
```

**How it works, step by step**

1. Has a body (default method, Java 8+).
2. Calls display() once for the title "Files on server (N):".
3. Then a for loop calls display() once for each file name.

**Why it matters:** ClientConsole does not write this method, so it uses this version. GUIConsole overrides it to fill its Server Files drop-down instead.

## 3. displayUserList()

Default method `default void displayUserList(List<String> users)`

**What it does:** Show the list of users who are online (the reply to who).

```java
default void displayUserList(List<String> users) {
    display("Users online (" + users.size() + "):");
    for (String u : users) {
        display("  " + u);
    }
}
```

**How it works, step by step**

1. Has a body (default method), so ClientConsole gets it for free.
2. Calls display() for the title "Users online (N):".
3. Then calls display() once for each user name.

**Why it matters:** GUIConsole overrides it to also fill the drop-down next to the User List button, so PM can use it.

## 4. fileDownloaded()

Default method `default void fileDownloaded(String fileName, String savedPath)`

**What it does:** Tell the user that a downloaded file was saved.

```java
default void fileDownloaded(String fileName, String savedPath) {
    display("Downloaded " + fileName + " to " + savedPath);
}
```

**How it works, step by step**

1. Calls display("Downloaded <name> to <path>").

**Why it matters:** Called by ChatClient.saveDownload after the file is written.

## 5. connectionChanged()

Default method `default void connectionChanged(boolean connected)`

**What it does:** Tell the UI that the connection opened (true) or closed (false).

```java
default void connectionChanged(boolean connected) {
}
```

**How it works, step by step**

1. The default body is empty: the text console does not need it.

**Why it matters:** GUIConsole overrides it to turn buttons on/off and clear the user and file drop-downs.