# Server Admin on Your Phone

If you run a HearthShelf server, you can manage most of it from the mobile app. Open **More → Settings → Server Admin**.

You see Server Admin when your account on the connected server is an **admin** or **root** account. It always acts on the server you're connected to right now, and it needs a live connection. It doesn't work in offline mode.

## What you can do

The home screen shows how your server is doing: how many people are online, how many are listening, your libraries, your last backup, and any task that failed. Tap a tile to jump to that section.

| Section | What it's for |
| --- | --- |
| **Stats** | Server and library totals, and when people listen |
| **Listening sessions** | What's been played, across everyone |
| **Tasks** | Run background jobs and read their logs |
| **RSS feeds** | See open feeds and close them |
| **Users** | Invite people, add accounts, edit permissions, reset passwords, turn accounts off |
| **Service accounts** | Accounts and tokens for other apps |
| **API keys** | Create and revoke keys |
| **Libraries** | Scan, reorder, add folders, and change library settings |
| **Tags and genres** | Rename or remove them everywhere at once |
| **General** | Server name, scanner options, and date format |
| **Backups** | Run, download, and restore backups, and set a schedule |
| **Community** | Sharing defaults, notes, clubs, and usage reports |
| **Notifications** | Which server alerts are on |
| **Email** | E-reader devices, and a test email |
| **HearthShelf Connect** | Connection health, and a port check |
| **Integrations** | Request and catalog services |
| **QuestGiver** | Turn recommendations and Discover on or off |

## What stays on the web

A few jobs are safer on a bigger screen. They appear in Server Admin as rows that open the [WebApp](/webapp/overview):

- **Authentication.** A wrong setting here can lock everyone out, including you.
- **Pairing, disconnecting, and resetting the service account.** These can cut off the connection your phone is using.
- **SMTP email setup and QuestGiver provider setup.** These are long forms you fill in once.
- **The Queue and Series debuggers.** These are detailed tools for tracking down a problem.

The web page opens on the server selected there, so check it's the one you meant.

## Staying safe

The more damage an action can do, the harder the app makes it:

- **Easy to undo**, like starting a scan: it just happens.
- **Risky**, like turning off a user: the app asks you first and names who it affects.
- **Can't be undone**, like deleting a library or restoring a backup: you have to type what it affects, such as the library's name or the backup's date, before the button works.

The app won't let you turn off or delete your own account, or delete the root account.

If your phone loses its connection in the middle of a change, the app says it couldn't confirm the change, then reloads so you can see what happened. It won't try again by itself.

If you're on your home network and the connection isn't encrypted, the app warns you before you send a password or token.

## Restoring a backup

A restore replaces your server's data and restarts it, so everyone is disconnected for a moment. The app shows **Server restarting** and reconnects once your server is back. It's safe to leave the app while this happens.

See [Restore](/data/restore) for what a restore brings back.
