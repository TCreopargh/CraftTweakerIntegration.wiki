The Connection class allows retrieving data from the internet. 

Importing class
``` ZenScript
import mods.ctintegration.net.Connection;
```
## Methods
Method|Description
---|---
static Connection openUrl(String urlString) | Returns a Connection instance with the given URL. Returns null if caught exception.
Connection setConnectTimeout(int timeout) | Default timeout is 5000 if you don't set this. Don't set it too high.
Connection setReadTimeout(int timeout) | Sets the read timeout, default is 5000
Connection setRequestProperty(String key, String value) | Don't use this if you have no idea what it is
String readToString(String charset) | gets all of the raw text from the requested URL. Returns null if caught exception.
String readToString() | Default charset is UTF-8
Connection setDoInput(boolean doInput) | For methods without description, refer to [HttpURLConnection](https://docs.oracle.com/javase/7/docs/api/java/net/HttpURLConnection.html) in Java for their usages.
Connection setDoOutput(boolean doOutput) |
Connection addRequestProperty(String key, String value) |
Connection setRequestMethod(String method) |
Connection setFixedLengthStreamingMode(int length) |
Connection setUseCaches(boolean useCaches) |
Connection setInstanceFollowRedirects(boolean instanceFollowRedirects) |
Connection post(IData data) | Sends a post request if Request Method is "POST". the IData here should not contain nested maps or arrays, and it must be a DataMap. Charset is UTF-8
Connection post(IData data, String charset) | Uses a different charset than UTF-8
Connection connect() |
Connection disconnect() |
Connection writeString(String str) | Writes string to the output stream of the connection. Encoding is UTF-8.
Connection writeString(String str, String charset) | assigns the encoding method.
int getResponseCode() |
String readToStringAndDisconnect() | Disconnects after reading.
String readToStringAndDisconnect(String charset) | 

## Example
``` ZenScript
var str as string = Connection.openUrl("https://pastebin.com/raw/zPSmcnJE")
   .setConnectTimeout(4000)
   .setReadTimeout(4000)
   .readToString();
```
Post request example:
Note: you are meant to use your own website to proceed post requests, if you make post request to other websites you will very likely get error 403 or read timeouts.
``` ZenScript
events.onPlayerLoggedIn(function (event as crafttweaker.event.PlayerLoggedInEvent) {
    var player = event.player;
    Thread.create(function() {  //Make sure to put your connections in threads because if you don't it will suspend the server for a while.
        var response = Connection.openUrl("http://example.com/test.php") 
        .setRequestMethod("POST")
        .setDoInput(true)
        .setDoOutput(true)
        .setUseCaches(false)
        .setInstanceFollowRedirects(false)
        .post({
            id: "234424",
            num: 23456
        })
        .readToString();
        player.sendChat(response + "\n:D");
    }).start();
});
```