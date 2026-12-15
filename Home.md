# COM258Final · Java chat and file transfer

Start with **ChatClient** to follow a user action or **EchoServer** to see how the server responds.

[Open the interactive guide (owner access)](https://com258-guide-8078.alamgircanb.chatgpt.site) · [View the HTML source](https://github.com/hossain8078/COM258Final/blob/main/Every%20class%20and%20method%20explained.html)

Anyone with repository access can download the raw HTML file from GitHub and open it in a browser. Search for `upload` to find the file transfer methods. Each entry includes Java code and a step-by-step explanation.

## Class and interface index

The links jump to the corresponding sections in the HTML source.

| Type | Responsibility | Entries |
| --- | --- | ---: |
| [Envelope](https://github.com/hossain8078/COM258Final/blob/main/Every%20class%20and%20method%20explained.html#L60) | Carries a command and its arguments between client and server. | 10 |
| [ChatIF](https://github.com/hossain8078/COM258Final/blob/main/Every%20class%20and%20method%20explained.html#L89) | Defines how a client reports messages and file events to its interface. | 4 |
| [AbstractClient](https://github.com/hossain8078/COM258Final/blob/main/Every%20class%20and%20method%20explained.html#L97) | Opens the connection and listens for replies. | 16 |
| [AbstractServer](https://github.com/hossain8078/COM258Final/blob/main/Every%20class%20and%20method%20explained.html#L218) | Accepts connections and manages the connected clients. | 22 |
| [ConnectionToClient](https://github.com/hossain8078/COM258Final/blob/main/Every%20class%20and%20method%20explained.html#L332) | Tracks one connection and its user and room information. | 10 |
| [ChatClient](https://github.com/hossain8078/COM258Final/blob/main/Every%20class%20and%20method%20explained.html#L438) | Processes user input, server replies and file transfers. | 17 |
| [EchoServer](https://github.com/hossain8078/COM258Final/blob/main/Every%20class%20and%20method%20explained.html#L670) | Handles client commands and routes messages. | 18 |
| [ClientConsole](https://github.com/hossain8078/COM258Final/blob/main/Every%20class%20and%20method%20explained.html#L900) | Reads terminal input and displays responses. | 5 |
| [GUIConsole](https://github.com/hossain8078/COM258Final/blob/main/Every%20class%20and%20method%20explained.html#L959) | Provides the graphical chat and file controls. | 19 |

## Follow a file download

1. **Request the list.** `ChatClient.requestFileList()` sends an `Envelope` with the command `#ftplist`.
2. **Display the choices.** `handleEnvelopeFromServer()` passes the returned names to `displayFileList()`.
3. **Request one file.** `requestFile(fileName)` sends `#ftpget` with the selected name.
4. **Save the reply.** `saveDownload()` checks the filename and byte array, writes the file under `downloads`, then tells the interface where it was saved.

## Try tracing an upload

What happens if you select a file larger than 50 MB? Find `ChatClient.uploadFile()` and compare the size check with the call to `Files.readAllBytes()`. The client rejects an oversized file before loading it into memory.