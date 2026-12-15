`class  |  implements Serializable`

**What it is:** A small "box" that carries one command between the client and the server. It has three parts: command (what to do), arg1 (a text value, like a name) and arg2 (any data, like a list or the bytes of a file).

**Its job:** Every special request and many replies travel inside an Envelope: login, join, pm, yell, who, #ftpUpload, #ftplist, #ftpget. Normal chat text is sent as a plain String, not an Envelope.

**Who uses it:** Created by ChatClient (requests) and EchoServer (replies). Read by EchoServer.handleEnvelopeCommand and ChatClient.handleEnvelopeFromServer.

| Field | Meaning |
| --- | --- |
| `command` | String: the name of the command, e.g. "pm" or "#ftpget". |
| `arg1` | String: first value, e.g. a user name, room name or file name. |
| `arg2` | Object: any data, e.g. the pm text, an ArrayList of names, or a byte[] with a file. |
| `serialVersionUID = 1L` | Version number of the class for serialization. Both sides must have the same version. |

## Method index

- [`public Envelope(String command, String arg1, Object arg2)`](#1-envelope)
- [`public Envelope(String command, String arg1)`](#2-envelope)
- [`public Envelope()`](#3-envelope)
- [`public String getCommand()`](#4-getcommand)
- [`public void setCommand(String command)`](#5-setcommand)
- [`public String getArg1()`](#6-getarg1)
- [`public void setArg1(String arg1)`](#7-setarg1)
- [`public Object getArg2()`](#8-getarg2)
- [`public void setArg2(Object arg2)`](#9-setarg2)
- [`public String toString()`](#10-tostring)

## 1. Envelope()

Constructor `public Envelope(String command, String arg1, Object arg2)`

**What it does:** Makes a full Envelope with all three parts.

```java
public Envelope(String command, String arg1, Object arg2) {
    this.command = command;
    this.arg1 = arg1;
    this.arg2 = arg2;
}
```

**How it works, step by step**

1. Takes command, arg1 and arg2 as parameters.
2. Saves each one into the field with the same name (`this.command = command`, and so on).

**Why it matters:** Used for replies with data, e.g. `new Envelope("#ftpget", fileName, data)` and for uploads.

## 2. Envelope()

Constructor `public Envelope(String command, String arg1)`

**What it does:** Makes an Envelope that has no data part.

```java
public Envelope(String command, String arg1) {
    this.command = command;
    this.arg1 = arg1;
    this.arg2 = null;
}
```

**How it works, step by step**

1. Saves command and arg1.
2. Sets arg2 to null.

**Why it matters:** Used for small requests: `new Envelope("#ftplist", null)`, `new Envelope("#ftpget", fileName)` and yell.

## 3. Envelope()

Constructor `public Envelope()`

**What it does:** Makes an empty Envelope.

```java
public Envelope() {
}
```

**How it works, step by step**

1. Does nothing. All fields stay null.
2. The caller fills them later with the setters.

**Why it matters:** ChatClient uses this for "pm" and "who".

## 4. getCommand()

Getter `public String getCommand()`

**What it does:** Returns the command.

```java
public String getCommand() {
    return command;
}
```

**How it works, step by step**

1. return command;

## 5. setCommand()

Setter `public void setCommand(String command)`

**What it does:** Changes the command.

```java
public void setCommand(String command) {
    this.command = command;
}
```

**How it works, step by step**

1. this.command = command;

## 6. getArg1()

Getter `public String getArg1()`

**What it does:** Returns arg1.

```java
public String getArg1() {
    return arg1;
}
```

**How it works, step by step**

1. return arg1;

## 7. setArg1()

Setter `public void setArg1(String arg1)`

**What it does:** Changes arg1.

```java
public void setArg1(String arg1) {
    this.arg1 = arg1;
}
```

**How it works, step by step**

1. this.arg1 = arg1;

## 8. getArg2()

Getter `public Object getArg2()`

**What it does:** Returns arg2 (as Object, so the caller must cast it).

```java
public Object getArg2() {
    return arg2;
}
```

**How it works, step by step**

1. return arg2;
2. The caller casts it, e.g. `(byte[]) env.getArg2()` or `(List<String>) env.getArg2()`.

## 9. setArg2()

Setter `public void setArg2(Object arg2)`

**What it does:** Changes arg2.

```java
public void setArg2(Object arg2) {
    this.arg2 = arg2;
}
```

**How it works, step by step**

1. this.arg2 = arg2;

**Why it matters:** The server uses `env.setArg2(users)` in the "who" command to put the user list into the same Envelope before sending it back.

## 10. toString()

Override `public String toString()`

**What it does:** Gives a short readable text of the Envelope for the server log.

```java
public String toString() {
    String data;
    if (arg2 instanceof byte[]) {
        data = ((byte[]) arg2).length + " bytes";
    } else {
        data = String.valueOf(arg2);
    }
    return "Envelope[" + command + ", " + arg1 + ", " + data + "]";
}
```

**How it works, step by step**

1. If arg2 is a byte[] (a file), it does not print the bytes. It prints only the size, like "2048 bytes".
2. Otherwise it turns arg2 into text with String.valueOf.
3. Returns "Envelope[command, arg1, data]".

**Why it matters:** EchoServer prints every message it gets. Without this, printing a 50 MB file would fill the console with garbage.