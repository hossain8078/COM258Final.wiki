# COM258Final – Java chat and file transfer

I use this page to trace how a request moves between the client and the server. For example, when I select a file to download, I start with `ChatClient` and check how `EchoServer` handles the request.

## Classes and interface

Select a class or interface to see its fields, method signatures and Java code. I included notes on how each method works.

| Type | Responsibility | Entries |
| --- | --- | ---: |
| [Envelope](https://github.com/hossain8078/COM258Final/wiki/Envelope) | Carries a command and its arguments between client and server. | 10 |
| [ChatIF](https://github.com/hossain8078/COM258Final/wiki/ChatIF) | Defines how a client reports messages and file events to its interface. | 5 |
| [AbstractClient](https://github.com/hossain8078/COM258Final/wiki/AbstractClient) | Opens the connection and listens for replies. | 16 |
| [AbstractServer](https://github.com/hossain8078/COM258Final/wiki/AbstractServer) | Accepts connections and manages the connected clients. | 22 |
| [ConnectionToClient](https://github.com/hossain8078/COM258Final/wiki/ConnectionToClient) | Tracks one connection and its user and room information. | 10 |
| [ChatClient](https://github.com/hossain8078/COM258Final/wiki/ChatClient) | Processes user input, server replies and file transfers. | 17 |
| [EchoServer](https://github.com/hossain8078/COM258Final/wiki/EchoServer) | Handles client commands and routes messages. | 18 |
| [ClientConsole](https://github.com/hossain8078/COM258Final/wiki/ClientConsole) | Reads terminal input and displays responses. | 5 |
| [GUIConsole](https://github.com/hossain8078/COM258Final/wiki/GUIConsole) | Provides the graphical chat and file controls in the Simple Chat GUI layout. | 20 |

## How the download works

1. `ChatClient.requestFileList()` sends the server an `Envelope` with the command `#ftplist`.
2. When the server replies, `handleEnvelopeFromServer()` passes the file names to `displayFileList()`.
3. Once I choose a file in Server Files and press Save, `requestFile(fileName)` sends `#ftpget` with the file name.
4. `saveDownload()` checks the file name and byte array, saves the file in the `downloads` folder and displays the location.

## Upload limit

If I select a file larger than 50 MB, `ChatClient.uploadFile()` rejects it before calling `Files.readAllBytes()`. This keeps the client from loading the entire file into memory.