# COM258Final – Java chat and file transfer

I use this page to trace how a request moves between the client and the server. For example, when I select a file to download, I start with `ChatClient` and check how `EchoServer` handles the request.

## Classes and interface

Click a name below or in the sidebar to see its section in the HTML source. To read the formatted guide, download the [HTML file](https://github.com/hossain8078/COM258Final/blob/main/Every%20class%20and%20method%20explained.html) and open it in your browser.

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

## How the download works

1. `ChatClient.requestFileList()` sends the server an `Envelope` with the command `#ftplist`.
2. When the server replies, `handleEnvelopeFromServer()` passes the file names to `displayFileList()`.
3. Once I select a file, `requestFile(fileName)` sends `#ftpget` with the file name.
4. `saveDownload()` checks the file name and byte array, saves the file in the `downloads` folder and displays the location.

## Upload limit

If I select a file larger than 50 MB, `ChatClient.uploadFile()` rejects it before calling `Files.readAllBytes()`. This keeps the client from loading the entire file into memory.