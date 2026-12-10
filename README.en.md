L.M.P BOT

WhatsApp Sticker Bot · Termux · Windows · Linux

"Español" (README.md) | "English" (README.en.md)

A WhatsApp bot built with Node.js that allows you to create, customize, and convert stickers from images, videos, audio, and supported links.

Designed to run on Android through Termux, Windows, and Linux.

---

Table of Contents

- "Features" (#features)
- "Security and Privacy" (#security-and-privacy)
- "Commands" (#commands)
- "Owner Commands" (#owner-commands)
- "Stickers from Links" (#stickers-from-links)
- "Usage Limits and Performance" (#usage-limits-and-performance)
- "Installation on Android" (#installation-on-android-termux)
- "Installation on Windows" (#installation-on-windows)
- "Installation on Linux" (#installation-on-linux)
- "Owner Configuration" (#owner-configuration)
- "Troubleshooting" (#troubleshooting)
- "Logging Out of WhatsApp" (#logging-out-of-whatsapp)
- "Uninstallation" (#uninstallation)

---

Features

- Convert images and videos into stickers.
- Create animated stickers with sound.
- Download multimedia content from supported links.
- Convert stickers into images and videos.
- Extract audio from videos in MP3 format.
- Crop videos into a square format.
- Customize sticker pack names and authors.
- Owner-only command system.
- Configure bot availability in groups and private chats.
- Usage controls to reduce excessive requests.
- Process up to 3 videos simultaneously.
- Check for updates through GitHub with user authorization.

Security and Privacy

L.M.P BOT connects to WhatsApp through a linked device, similar to WhatsApp Web.

How it works

- The bot responds to supported commands.
- It does not publish statuses or send unsolicited messages.
- Owner commands are restricted to authorized phone numbers.
- Temporary files used during conversions are deleted.
- Your WhatsApp session remains stored locally.

External connections

The bot uses the services required for its operation:

- WhatsApp: connection and message reception.
- GitHub: version checks and updates.
- npm and package repositories: dependency installation.
- yt-dlp: downloading content from supported platforms.
- Instaloader: downloading public Instagram posts.

When a multimedia link is submitted, the bot retrieves the content from the corresponding service for processing.

Important files

File or folder| Purpose
"baileys_auth_info/"| WhatsApp session credentials.
"config/owners.json"| Authorized owner phone numbers.
"config/settings.json"| Bot settings and preferences.
"temp/"| Temporary files.

Important: Never share the "baileys_auth_info" folder. Anyone with access to its credentials could potentially use your WhatsApp session.

WhatsApp may restrict accounts that use unofficial automation. Using a secondary phone number is recommended if you do not want to risk your primary number.

---

Commands

Send commands in a WhatsApp chat together with the corresponding file, or reply to a message containing multimedia content.

Command| Description
"#menu"| Displays the command menu.
"#s"| Converts an image or video into a sticker.
"#s "text""| Creates a sticker with text.
"#s <link>"| Creates a sticker from a supported link.
"#s <link> completo"| Creates a sticker using the full video without cropping.
"#s+a"| Creates an animated video sticker with sound.
"#s+a <link>"| Creates a sticker with sound from a link.
"#toimg"| Converts a sticker into an image.
"#tomp4"| Converts an animated sticker into a video.
"#cmp3"| Extracts audio from a video as an MP3 file.
"#recortar" / "#r"| Crops a video to a 1:1 square format.
"#s-audio"| Adds or changes a sticker's audio.
"#sr"| Uses a sticker to react to a message.
"#s-name "pack" "author""| Changes a sticker's pack name and author.
"#s-name "pack""| Changes a sticker's pack name and removes the author.

---

Owner Commands

These commands are exclusively available to phone numbers registered in "config/owners.json".

The owner can use them even when the bot is disabled for other users.

Command| Description
"#menu-owner"| Displays the owner command menu.
"#grupos on/off"| Enables or disables the bot in groups.
"#privado on/off"| Enables or disables the bot in private chats.
"#limite on/off"| Enables or disables additional usage limits.
"#s-links on/off"| Allows or blocks sticker creation from links.
"#listagrupos"| Displays the groups where the bot is present.
"#permitir <number>"| Authorizes a group.
"#quitar <number>"| Removes a group's authorization.
"#paquete "name" "author""| Changes the sticker pack name and author.
"#paquete "name" +n"| Uses the sticker creator's name as the author.
"#paquete "name""| Sets a sticker pack without an author.
"#paquete reset"| Restores the default values.
"#duracion"| Displays the configured video sticker duration.
"#duracion <seconds>"| Changes the owner's video sticker duration, from 5 to 30 seconds.
"#duracion todos on/off"| Allows or prevents users from using the owner's duration.

The numbers used with "#permitir" and "#quitar" correspond to the group identifiers displayed by "#listagrupos".

You can also execute these commands directly inside the group without specifying its number.

If no groups are authorized, the bot works in all groups, depending on the general settings.

---

Stickers from Links

The bot supports creating stickers from multimedia links on:

- TikTok
- Facebook
- X (Twitter)
- YouTube
- Instagram
- Pinterest

Available modes

Square sticker

"#s <link>"

Downloads the video, removes black borders, and adapts it to a square format.

Full video

"#s <link> completo"

Keeps the entire video centered without cropping it.

Sticker with sound

"#s+a <link>"

Creates an animated sticker that preserves the video's audio.

Platform compatibility

Platform| Supported content
TikTok| Public videos.
Facebook| Supported videos.
X| Supported videos.
YouTube| Videos, Shorts, and "youtu.be" links.
Instagram| Public posts and Reels.
Pinterest| Video and image pins, including "pin.it" links.

Known restrictions:

- Instagram Stories and private accounts are not supported.
- For Instagram carousels, only the first multimedia item is used.
- YouTube channels and playlists are not supported.
- Pinterest boards are not supported.
- Links from unsupported websites are rejected.
- Videos can be up to 50 MB and 2 minutes long, except Instagram, which does not use the same duration check.

Optional dependencies

To download content from links, you need:

- "yt-dlp" (https://github.com/yt-dlp/yt-dlp)
- "Instaloader" (https://instaloader.github.io/)

Both dependencies are optional. All other bot features remain available without them.

On Termux, the "start.sh" installer attempts to install them if they are missing.

On Windows:

winget install yt-dlp.yt-dlp
pip install instaloader

On Linux:

pipx install "yt-dlp[default]"
pipx install instaloader

You can also place the executables in "bin/yt-dlp" and "bin/instaloader", or configure their paths using the "YTDLP_PATH" and "INSTALOADER_PATH" environment variables.

---

Usage Limits and Performance

The bot includes usage controls to prevent excessive requests and reduce the risk of overloading the system.

Usage limits

The limit of 10 commands every 10 seconds per user is always active.

The following additional limits can be enabled with "#limite on":

Control| Limit
Delay between commands| 1 second.
Delay between heavy conversions| 5 seconds.
Heavy conversions| 6 per minute.
Stickers per user| 15 per hour.
Commands per group| 25 every 10 seconds.
Commands per user| 10 every 10 seconds, always active.

Heavy conversions include "#s+a", "#tomp4", "#cmp3", "#recortar", and "#s <link>".

Limits are calculated using rolling time windows that gradually free up capacity. Limit notifications are sent at most once every 30 seconds per user.

The owner is exempt from these limits, and owner commands do not count toward group limits.

Even when additional limits are disabled, the bot retains its basic protection controls and a delay between outgoing messages and stickers.

Multimedia processing

- Up to 3 video conversions simultaneously.
- Additional conversions wait in the queue.
- The owner receives priority in the queue.
- Conversions exceeding 2 minutes are canceled.
- If more than 30 jobs are waiting, new requests are rejected.

Performance depends on your device, internet connection, and file size.

To improve performance on Termux, you can change the number of simultaneous conversions:

FFMPEG_MAX_CONCURRENT=5 bash start.sh

For devices with fewer resources:

FFMPEG_MAX_CONCURRENT=1 bash start.sh

Disabling battery optimization for Termux is recommended.

---

Installation on Android (Termux)

Requirements

- Android.
- "Termux" (https://github.com/termux/termux-app/releases).
- Internet connection.
- A WhatsApp account to link.

You can get Termux from "F-Droid" (https://f-droid.org/packages/com.termux/), "GitHub" (https://github.com/termux/termux-app/releases), or "Google Play" (https://play.google.com/store/apps/details?id=com.termux).

Installation

Open Termux and run:

pkg update -y && pkg upgrade -y -o Dpkg::Options::="--force-confnew" && pkg install -y git && git clone https://github.com/lmpstudios-dev/W-B.git ~/botstickers && cd ~/botstickers && bash start.sh

The first installation may take several minutes while the required dependencies are downloaded.

Linking WhatsApp

When the bot starts, select your preferred linking method:

1. Option "1": Pairing code.
2. Option "2": QR code.

Next, enter your personal phone number, which will be registered as the owner.

If you selected the pairing code method, you will also need to enter the WhatsApp number you want to link.

Enter phone numbers with their country code and without spaces.

Example:

+50212345678

The pairing code expires after a limited time. If it expires, request a new one.

Start the bot again

cd ~/botstickers && bash start.sh

You do not need to link WhatsApp again as long as you keep "baileys_auth_info".

Stop the bot

Press:

"CTRL + C"

If a message indicates that the bot will restart, press "CTRL + C" again before the countdown finishes.

If Termux closes but the process continues in the background:

pkill -f start.sh
pkill -f "node index.js"

---

Installation on Windows

Requirements

- Windows.
- "Node.js" (https://nodejs.org/) version 22 or newer.
- Git, if you want to install through the repository.
- FFmpeg.

Install FFmpeg

Open PowerShell or CMD:

winget install Gyan.FFmpeg

Download the project

You can download the repository from GitHub using Code → Download ZIP.

You can also use Git:

git clone https://github.com/lmpstudios-dev/W-B.git

Open the project folder and run:

iniciar.bat

The first execution will install the required dependencies.

Follow the on-screen instructions to link WhatsApp.

Stop the bot

Close the "iniciar.bat" window or press "CTRL + C".

If Windows asks whether you want to terminate the batch job, type "Y" and press Enter.

Start the bot again

Open "iniciar.bat".

You do not need to link WhatsApp again as long as you keep the session folder.

---

Installation on Linux

Requirements

- Node.js 22 or newer.
- Git.
- FFmpeg.
- Python and pipx if you want to use link downloads.

Clone the repository:

git clone https://github.com/lmpstudios-dev/W-B.git

Enter the project folder:

cd W-B

Start the bot:

bash start.sh

Follow the on-screen instructions to install dependencies and link WhatsApp.

---

Owner Configuration

The owner's phone number is requested during the first linking process and stored in:

config/owners.json

Change the owner on Termux

Stop the bot and run the following command, replacing the example number:

cd ~/botstickers && echo '["50212345678"]' > config/owners.json && bash start.sh

Change the owner on Windows

1. Stop the bot.
2. Open "config/owners.json".
3. Replace the previous number.
4. Save the file.
5. Start "iniciar.bat" again.

Multiple owners

You can register multiple phone numbers:

[
  "50212345678",
  "50287654321"
]

Use the country code and enter each number without spaces or additional symbols.

Default sticker pack

If you do not use "#paquete", stickers are created with:

- Pack: "GoodStickers"
- Author: the name of the person who creates the sticker.

If you change the pack using "#paquete", new stickers will use the configured values. Previously created stickers will not be modified.

---

Troubleshooting

Error: "dpkg was interrupted"

Run:

dpkg --configure -a

Then run the installation command again.

Error: "Failed to fetch"

The selected package server may be temporarily unavailable.

Run:

termux-change-repo

Select a server in North America or Europe, then try installing again.

The bot stops responding

Check that the process is still running and that WhatsApp maintains its linked session.

If you are using Android:

1. Open Settings.
2. Go to Apps.
3. Select Termux.
4. Open Battery settings.
5. Select Unrestricted.

You can also keep the Termux "wakelock" active through its notification.

Connection or session problems

If WhatsApp closed the session or the bot cannot connect, you can delete the local credentials and link again.

Warning: This deletes your saved session.

On Termux:

rm -rf ~/botstickers/baileys_auth_info
cd ~/botstickers && bash start.sh

On Windows, stop the bot and delete the "baileys_auth_info" folder.

The bot appears connected but does not respond

Some versions released before December 3, 2026 had message reception issues due to changes in WhatsApp.

Update the project and restart the bot. After updating, it may take a few minutes to catch up with pending messages.

---

Updating the Bot

The bot checks for new versions at startup and asks for your permission before downloading an update.

Termux

cd ~/botstickers && git pull

Then:

bash start.sh

Windows

If you installed using Git:

git pull

Then open "iniciar.bat".

If you installed using a ZIP file, download the new version and preserve your personal session and configuration files before replacing the previous folder.

Important: Do not accidentally share or delete "baileys_auth_info", "config/owners.json", or "config/settings.json" during an update.

---

Logging Out of WhatsApp

To disconnect the bot:

1. Open WhatsApp on your phone.
2. On Android, tap the three-dot menu. On iPhone, open Settings.
3. Go to Linked Devices.
4. Select the bot's linked device.
5. Tap Log Out.

After logging out, the bot will no longer be able to use that connection.

To use it again, you will need to link WhatsApp again.

---

Uninstallation

Android

1. Stop the bot.
2. Log out from WhatsApp.
3. Run:

rm -rf ~/botstickers

If you no longer use Node.js or FFmpeg for other projects, you can uninstall them:

pkg uninstall -y nodejs-lts ffmpeg

Windows

1. Stop the bot.
2. Log out from WhatsApp.
3. Delete the project folder.
4. Optionally uninstall Node.js and FFmpeg if you do not use them for other projects.

---

L.M.P BOT — L.M.P STUDIOS

Built to make creating and managing WhatsApp stickers easier.
