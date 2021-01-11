Exposes Java thread methods.
Importing class
```ZenScript
import mods.ctintegration.thread.Thread
```
The CTThread below is called mods.ctintegration.thread.Thread in CraftTweaker.
## Methods
Method | Description
--- | ---
static void sleep(long time) | Suspends the current thread for a number of milliseconds
static CTThread create(IRunnable action) | Returns a Thread object
static CTThread create(String name, IRunnable action) | 
void run() | Note: same as run method in Java, this does not start a thread. Use start() to run threads.
void start() | Starts a thread
boolean isDeamon() | for all methods below, please refer to Java thread methods for usage
void setDeamon(boolean deamon) |
String getName() |
void setName(String name) |
long getId() | 
boolean isAlive() |
int getPriority() |
void setPriority(int priority) |
void interrupt() |
boolean isInterrrupted() |

## Examples

```ZenScript
events.onPlayerLoggedIn(function (event as crafttweaker.event.PlayerLoggedInEvent) {
    // This sends a message to the player 1 second after they join the game
    Thread.create(function() {
        Thread.sleep(1000);
        player.sendChat("aaa");
    }).start();
});
```

