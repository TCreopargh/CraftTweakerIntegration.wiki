Allows to read/write of files in minecraft folder for debug or documentation purposes.

Note: due to security reasons this is currently limited to some of the folders in your .minecraft folder.

The whitelisted folders include:
    "dumps",
    "config",
    "scripts",
    "resources",
    "ctintegration",
    "crash-reports",
    "logs"

Importing class
```ZenScript
import mods.ctintegration.file.FileManager;
```

## Methods
Method | Description
--- | ---
static String readFromFile(String relativePath, String charset) | Reads from a file to a string. Path is relative to your /dumps folder. Returns null if caught exception.
static String readFromFile(String relativePath) | Default charset is UTF-8
static boolean writeToFile(String relativePath, String content, String charset) | Writes a string to a file. Will rewrite the original file if there is one. Returns false if caught exception.
static boolean writeToFile(String relativePath, String content) | Default charset is UTF-8
static String[] getFileList(String directoryPath) | Get the list of files under the given directory
static boolean isAllowed(String path) |  Returns if you have the permission to access the file path
static boolean isFileExist(String relativePath) | Returns if a file exists, always false if no permission
static boolean isDirectory(String relativePath) | Returns if the path is a directory, returns false and logs an error if no permission

## Examples
``` ZenScript
events.onPlayerLoggedIn(function (event as crafttweaker.event.PlayerLoggedInEvent) {
    var player = event.player;
    Thread.create(function() {
        FileManager.writeToFile("dumps/test.txt", player.data.toJson());
        player.sendChat(FileManager.readFromFile("dumps/aaa.txt"));
    }).start();
});
```