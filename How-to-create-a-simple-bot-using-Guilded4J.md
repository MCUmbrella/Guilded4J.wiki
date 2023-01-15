# CAUTION!
**This tutorial is deprecated, the new version is on its way.**

<br>

> _**In this article, I assume you know the basics of IntelliJ Idea and have correctly [imported Guilded4J in your Maven project](https://github.com/MCUmbrella/Guilded4J/wiki/How-to-import-Guilded4J-to-your-Maven-project).**_<br>
You end up with a bot that sends "hi!" after someone sends "hello".<br>
Please note that this tutorial was written using G4J 0.9.2 and some function names may have minor changes in later versions. The IDE's auto-completion feature will help you.
# Step 1: Get your bot token and use it to create G4JClient
> [Watch video demo](https://user-images.githubusercontent.com/40854260/174706082-c646c284-7707-49f7-a9cc-d8374ae6c6d2.mp4)

- Go to the server **settings** page
- Click "**Bots**" on the left side and you will see all the bots on this server
- Click the **"three dot" button** to the right of a bot and then click "**Manage auth tokens**"
- Click "**Generate token**" and click "**Copy**", the token will be copied to clipboard
- Go to the IDE, initialize a G4JClient instance with the token you just copied:
```java
G4JClient client = new G4JClient("YOUR AUTH TOKEN"); // Modifiers have been omitted, add your own according to the actual situation of your code
```
Guilded4J consists of many separate components ([RestManagers](https://github.com/MCUmbrella/Guilded4J/blob/master/src/main/java/vip/floatationdevice/guilded4j/rest) for managing HTTP requests and [G4JWebSocketClient](https://github.com/MCUmbrella/Guilded4J/blob/master/src/main/java/vip/floatationdevice/guilded4j/G4JWebSocketClient.java) for managing WebSocket connections) and [G4JClient](https://github.com/MCUmbrella/Guilded4J/blob/master/src/main/java/vip/floatationdevice/guilded4j/G4JClient.java) merges these components together so that you don't have to manually create instances of them one by one. It is more suitable for use in situations with a wide range of operations (such as some multipurpose bots that combine management and entertainment). It is used in this article to make it easier for beginners.
# Step 2: Create event handler
> [Watch video demo](https://user-images.githubusercontent.com/40854260/174709349-030f4b57-8386-463b-8a89-da427ff5ad81.mp4)

Guilded4J uses [Guava](https://github.com/google/guava) event bus (com.google.common.eventbus.EventBus) to post events and register event handlers.<br>
Firstly you need to implement the event handling logic. This requires a class to hold the functions related to event handling. This class can be an internal class, a completely new class or a temporary class passed in place when the register function is called, and those functions need the `@Subscribe` annotation at the beginning to allow them to be registered later.<br>
The event handler code looks roughly like this:
```java
class EventHandler
{
  @Subscribe
  public void onXXXEvent(XXXEvent evt) // All supported events can be found in vip.floatationdevice.guilded4j.events
  {
    // Event handling codes here
  }

  // ... (uncertain number of event handling functions)
}
```
For example, if I want the bot to send "hi!" when someone sends "hello", then the event handling logic should be implemented like this:
```java
@Subscribe
public void onMessage(ChatMessageCreatedEvent event) // Listen to the event of receiving a new message
{
  if (event.getChatMessageObject().getContent().equals("hello")) // If the message is "hello"
    client.getChatMessageManager().createChannelMessage( // Send a message using the message manager
      event.getChatMessageObject().getChannelId(), // Send to the channel "hello" belongs to
      "hi!", // Send "hi!"
      null,  // Embed(s) to send. Currently not used
      null,  // UUID of the message(s) to reply to. Currently not used
      null,  // Whether to reply privately. Currently not used
      null   // Whether to reply silently. Currently not used
    );
}
```
# Setp 3: Register event handler and connect to the server
> [Watch video demo](https://user-images.githubusercontent.com/40854260/174712237-1608c145-0ae2-4f04-acc8-314430e1daf2.mp4)

The G4JClient has a built-in WebSocket client for connecting to Guilded server, and the event bus is built into the WebSocket client. You can access the WebSocket client through `client.ws` and the event bus through `client.ws.eventBus`.<br>
- The function to register the handler is `client.ws.eventBus.register(Object handler);` where `handler` is the class you just created that contains the event handling code. About unregistering, replace `register()` with `unregister()`.
- The functions that connect to the Guilded server are `client.ws.connect()` and `client.ws.connectBlocking()`. The function to close the WebSocket connection is obtained in the same way.<br>
The simplest code to register the handler and connect to the server looks like this:
```java
client.ws.eventBus.register(new EventHandler());
client.ws.connect();
```
> **TIP:**
> - Register your event handler before connecting to the server, otherwise you may miss the "Welcome Event" (even if the example in this article doesn't use it).
> - Function `connectBlock()` blocks the execution of the current thread until the connection succeeds or fails, but both of them will eventually run in a new thread after a successful connection. Your program won't exit until the thread where the WebSocket client is running exits.
# Step 4: Run your code and test its functionality
> [Watch video demo](https://user-images.githubusercontent.com/40854260/174712484-30ea76c8-e0c2-4e49-b767-aceb1d8ceb2e.mp4)

You are now ready to test. If there is no problem, your bot will send "hi!" when you send "hello" in a channel.

# Extra resources
## Source code of the example
<details><summary>/org/example/G4JTest.java</summary><p>

```java
package org.example;

import com.google.common.eventbus.Subscribe;
import vip.floatationdevice.guilded4j.G4JClient;
import vip.floatationdevice.guilded4j.event.ChatMessageCreatedEvent;

public class G4JTest
{
    public static G4JClient client = new G4JClient("gapi_PGJ6F/40IPiRRs7o+Bj32TwGGkeGkvXnHP7xdpQp/gendruHlD1KlK+67dewOZEvvuxD2Zg6lsFWQvDayeAcBg==");

    public static class EventHandler
    {
        @Subscribe
        public void onMessage(ChatMessageCreatedEvent event)
        {
            if(event.getChatMessageObject().getContent().equals("hello"))
                client.getChatMessageManager().createChannelMessage(
                        event.getChatMessageObject().getChannelId(),
                        "hi!",
                        null,
                        null,
                        null,
                        null
                );
        }
    }

    public static void main(String[] args)
    {
        client.ws.eventBus.register(new EventHandler());
        client.ws.connect();
    }
}
```

</p></details>
<details><summary>/pom.xml</summary><p>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>org.example</groupId>
    <artifactId>G4JTest</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <repositories>
        <repository>
            <id>floatationdevice</id>
            <url>https://maven.floatationdevice.vip/</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>vip.floatationdevice</groupId>
            <artifactId>guilded4j</artifactId>
            <version>0.9.2</version>
        </dependency>
    </dependencies>

</project>
```

</p></details>

## How to create runnable JAR file

https://stackoverflow.com/questions/1729054/including-dependencies-in-a-jar-with-maven