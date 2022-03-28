# CAUTION!
**This page is outdated. G4JDebugger still exists but has been moved out of the 'main' code directory. You need some other ways to launch it.**

I'll update this page sooner or later.
# Intro
Guilded4J now has a built-in debugger(aka G4JDebugger). It looks like an interactive console chat interface using Linux commands. You can launch the debugger by using a shell command like this:<br>
`java -cp guilded4j-1.0-SNAPSHOT-jar-with-dependencies.jar vip.floatationdevice.guilded4j.G4JDebugger`<br>
# Logging in
If this is the first run it will ask you to enter your API token.
![Guilded4J login](https://user-images.githubusercontent.com/40854260/129574944-c57f1edb-ffc8-47e8-9ff0-9d466317159d.png)<br>
After that the debugger will attempt to open socket connection to Guilded. If no problems it will print 'logged in' and now you can use the G4JDebugger command line.
![Guilded4J logged in](https://user-images.githubusercontent.com/40854260/129575421-9561977d-ef6f-4f00-b019-b7e28c62fbf5.png)<br>
### NOTE:
- G4JDebugger will save your token and last used channel UUID to an **unencrypted** file called 'G4JSession.dat' under your shell's workdir. It is used to quickly restore login information at the next debugger launch. Please keep this file safe. If you no longer need it, please delete it at the first opportunity.
# Interacting
Before doing most of operations you may need to specify a target channel UUID. Copy it from Guilded client and use `cd <UUID>` to change the target UUID.
![cd](https://user-images.githubusercontent.com/40854260/129578794-e012a87c-101a-43c2-9575-aab59017da1f.png)
## Receive and send text messages
Incoming text messages will automatically printed to console in this format:<br>`[TIME] [CHANNEL ID] (MESSAGE ID) <USER ID> CONTENT`<br>
To send a text message you need to specify a text channel and type `send <CONTENT>`.
![receive and send text msgs](https://user-images.githubusercontent.com/40854260/129578137-215b7473-c20a-48c1-a436-3fc9165f81de.png)
## Close socket connection
Guilded API uses Websocket to send you events and you send HTTP requests to do any operations so disconnecting from websocket will only prevent you from receiving any events(such as receiving messages) without preventing you from sending actions to the Guilded server.<br>
Usage: `disconnect`<br>
![disconnected](https://user-images.githubusercontent.com/40854260/129580572-8ba07fe5-b864-4e88-b58b-fb6a3092db63.png)
![msg sent after disconnecting](https://user-images.githubusercontent.com/40854260/129580611-5f39e4e4-e1ea-436c-b14a-2c53cbdef77f.png)
## Other functions
G4JDebugger can perform most of the operations that Guilded4J implements. Type `help` to see the G4JDebugger command list:
![help](https://user-images.githubusercontent.com/40854260/129578335-9e844a4a-a4b8-47b4-bee1-0f5615ad6ff6.png)
