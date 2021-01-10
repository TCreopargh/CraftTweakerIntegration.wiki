The Connection class allows retrieving data from the internet. Due to security concerns you can currently only get raw text from a web page.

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
String readToString() | gets all of the raw text from the requested URL. Returns null if caught exception.

## Example
``` ZenScript
var str as string = Connection.openUrl("https://pastebin.com/raw/zPSmcnJE")
   .setConnectTimeout(4000)
   .setReadTimeout(4000)
   .readToString();
```