`class  |  implements ChatIF`

**What it is:** The text (command line) client. The user types lines; messages are printed with "> ".

**Its job:** A simple ChatIF screen. It uses the default ChatIF methods for the file list, downloads and connection changes.

**Who uses it:** Run with `java ClientConsole [host] [port] [userName]`.

| Field | Meaning |
| --- | --- |
| `DEFAULT_PORT` | 5555 |
| `client` | The ChatClient it uses. |

## Method index

- [`public static void main(String[] args)`](#1-main)
- [`public ClientConsole(String host, int port)`](#2-clientconsole)
- [`public ClientConsole(String host, int port, String userName)`](#3-clientconsole)
- [`public void accept()`](#4-accept)
- [`public void display(String message)`](#5-display)

## 1. main()

static `public static void main(String[] args)`

**What it does:** Starts the text client.

```java
public static void main(String[] args) {
    String host = "";
    int port = 0;  //The port number
    String userName = "";

    try {
        host = args[0];
        System.out.println("host: " + host);
        port = Integer.parseInt(args[1]);
        System.out.println("port: " + port);

    } catch (ArrayIndexOutOfBoundsException e) {
        host = "localhost";
        port = DEFAULT_PORT;
    }

    try {
        userName = args[2];
        System.out.println("User Name: " + userName);
    } catch (ArrayIndexOutOfBoundsException e) {

        //userName = "anonymous";
        userName = JOptionPane.showInputDialog("Enter User Name:");
    }

    ClientConsole chat = new ClientConsole(host, port, userName);
    chat.accept();  //Wait for console data
}
```

**How it works, step by step**

1. Try to read host = args[0] and port = args[1]. If they are missing (ArrayIndexOutOfBoundsException), use "localhost" and 5555.
2. Try to read userName = args[2]. If missing, show a JOptionPane input box "Enter User Name:".
3. Create `new ClientConsole(host, port, userName)`.
4. Call accept() to read the keyboard.

## 2. ClientConsole()

Constructor `public ClientConsole(String host, int port)`

**What it does:** Creates the console and a ChatClient without login.

```java
public ClientConsole(String host, int port) {
    try {
        client = new ChatClient(host, port, this);
    } catch (IOException exception) {
        System.out.println("Error: Can't setup connection!!!!"
                + " Terminating client.");
        System.exit(1);
    }
}
```

**How it works, step by step**

1. `client = new ChatClient(host, port, this)`. "this" is the ChatIF.
2. If it cannot connect: print an error and System.exit(1).

## 3. ClientConsole()

Constructor `public ClientConsole(String host, int port, String userName)`

**What it does:** Creates the console and a ChatClient with login.

```java
public ClientConsole(String host, int port, String userName) {
    try {
        client = new ChatClient(host, port, this, userName);
    } catch (IOException exception) {
        System.out.println("Error: Can't setup connection!!!!"
                + " Terminating client.");
        System.exit(1);
    }
}
```

**How it works, step by step**

1. `client = new ChatClient(host, port, this, userName)`.
2. If it cannot connect: print an error and System.exit(1).

## 4. accept()

Public `public void accept()`

**What it does:** Reads the keyboard forever and sends each line.

```java
public void accept() {
    try {
        BufferedReader fromConsole
                = new BufferedReader(new InputStreamReader(System.in));
        String message;

        while (true) {
            message = fromConsole.readLine();
            client.handleMessageFromClientUI(message);
        }
    } catch (Exception ex) {
        System.out.println("Unexpected error while reading from console!");
        ex.printStackTrace();
    }
}
```

**How it works, step by step**

1. Makes a BufferedReader on System.in.
2. Loop forever: readLine() waits for the user to press Enter.
3. Gives the line to client.handleMessageFromClientUI(message).
4. If an error happens, print it (the loop ends).

**Why it matters:** This runs on the main thread. Messages from the server are printed at the same time by the reader thread.

## 5. display()

ChatIF method `public void display(String message)`

**What it does:** Prints a message.

```java
public void display(String message) {
    System.out.println("> " + message);
}
```

**How it works, step by step**

1. System.out.println("> " + message).