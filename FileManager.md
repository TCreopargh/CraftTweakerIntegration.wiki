Allows to read/write of files in minecraft folder for debug or documentation purposes.

Note: due to security reasons this is currently limited to your /dumps folder.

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

## Examples
``` ZenScript
events.onPlayerLoggedIn(function (event as crafttweaker.event.PlayerLoggedInEvent) {
    var player = event.player;
    Thread.create(function() {
        FileManager.writeToFile("test.txt", player.data.toJson());
        player.sendChat(FileManager.readFromFile("aaa.txt"));
    }).start();
});
```