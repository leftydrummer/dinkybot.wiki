## Slash Commands

User-initiated commands that make the bot perform actions. All users can access by typing "/" followed by the command.

### `/gf`

**Description:** Posts the "GET FUCKED" image

**Usage:** `/gf`

### `/weird`

**Description:** Posts the "this is really weird" GIF 🦶

**Usage:** `/weird`

![image](https://github.com/leftydrummer/dinkybot/blob/main/assets/weird-optimized.gif)

### `/dy`

**Description:** Posts the "DINK YOURSELF" GIF

**Usage:** `/dy`

![image](https://github.com/leftydrummer/dinkybot/blob/main/assets/dy-optimized.gif)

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

### `/video-link`

**Description:** Processes links from video services (TikTok, Instagram, Youtube) into a nice inline video embed

**Usage:** `/video-link [private]`

This will present the user with a modal dialog where they can enter the link URL, the app will then attempt to extract and repost the link

Big thanks to the folks over at [yt-dlp](https://github.com/yt-dlp/yt-dlp)

### `/help`

**Description:** Show bot help info

**Usage:** `/help [private]`

**Parameters:**

- `private` (optional): If true, only you can see the response (default: true)

### `/debug-info`

**Description:** Shows some technical info about the bot and the hosting environment for debug purposes

**Usage:** `/debug-info [private]`

## Events
Occur in response to some type of trigger event 

### When *any* message gets posted

- Responds to messages containing "this is really weird" or "this is weird" with a GIF

### When a new member joins the server

- Sends a welcome message and GIF to the `intros` channel

## Tasks
Bot will execute these on a defined schedule

### Podcast Feed Check

- Checks the podcast RSS feed every 10 minutes
- Sends an embed to the podcast-chatter channel if there's a new episode
