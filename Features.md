## Slash Commands

User-initiated commands that make the bot perform actions. All users can access by typing "/" followed by the command.

### `/weird`

**Description:** Posts the "this is really weird" GIF 🦶

**Usage:** `/weird`

![image](https://github.com/leftydrummer/dinkybot/blob/main/assets/weird-optimized.gif)

### `/dy`

**Description:** Posts the "DINK YOURSELF" GIF

**Usage:** `/dy`

[![image](https://github.com/user-attachments/assets/8b06920e-d169-43ce-9952-93d52ef69573)](https://github.com/leftydrummer/dinkybot/blob/main/assets/dy-optimized.gif)

### `/latest-episode`

**Description:** Get the latest podcast episode

**Usage:** `/latest-episode [private]`

**Parameters:**

- `private` (optional): If true, only you can see the response (default: true)

### `/search-episodes`

**Description:** Search the podcast catalog by title

**Usage:** `/search-episodes <query> [private]`

**Parameters:**

- `query`: The search query for the episode title
- `private` (optional): If true, only you can see the response (default: true)

### `/help`

**Description:** Show bot help info

**Usage:** `/help [private]`

**Parameters:**

- `private` (optional): If true, only you can see the response (default: true)

## Events
Occur in response to some type of trigger event 

### When *any* message gets posted:

- Responds to messages containing "this is really weird" or "this is weird" with a GIF
- Replies with a joke if a message contains negative sentiment about Lord of the Rings

### When a new member joins the server:

- Sends a welcome message and GIF to the `intros` channel

## Tasks
Bot will execute these on a defined schedule

### Podcast Feed Check

- Checks the podcast RSS feed every 10 minutes
- Sends an embed to the podcast-chatter channel if there's a new episode

## Events

Things the bot does automatically in response to something occurring.

- **Ready alert** - Sends a "Hello World!" message to the channel `general` when the bot handshakes with Discord and comes online.
- **New member welcome** - Sends a welcome message and GIF to the `intros` channel when a new member joins the server.
<details>
<summary>Secret fun stuff 🤭</summary>

- **"This is weird" listener** - Automatically posts the "this is weird" GIF when a message in a channel contains "this is weird" or "this is really weird".
- **Anti-LOTR talk detection** - Posts a joke warning when a message contains negative sentiment about LOTR.
</details>
<br>
<footer>
Join the Dinky Podcast community to interact with DinkyBot and connect with fellow DINKs and SINKs!
</footer>