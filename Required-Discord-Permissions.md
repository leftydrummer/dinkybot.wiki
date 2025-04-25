### 🛠 Required Permissions

The link above will present the user with an authorization flow, inviting the bot to the server and requesting the following permissions be granted to it. These are necessary for the bot to function properly, and I've tried to break them down below for transparency. 

#### View Channels
- Allows the bot to read the list of channels in a server.
- Needs visibility into server channels in order to be able to send messages.

#### Send Messages
- Allows the bot to post messages in text channels.
- Needed in order to be able to post any content into a channel (GIFs, messages, etc).

#### Attach Files
- Allows the bot to attach and upload files in messages.
- This is needed for things like posting GIFs as the bot works by attaching them to a message and uploading.

#### Use Application Commands
- Grants the bot permission to use slash commands.
- Required to be able to have the bot register and use slash commands.

#### Message Content 
- Allows the bot to read the actual content of messages in the server.
- Needed in order to be able to respond to the content of messages, for example to do something in response to a particular phrase being used.
- ⚠️ NOTE: This is a sensitive permission because it technically grants access to user-created data. We do not store or use this info in any other way than immediately processing the message to see if it contains a trigger phrase.  
<hr>