# Pebble Home Assistant WS

Control your Home Assistant smart home directly from your Pebble smartwatch! This app uses WebSockets for real-time updates and control of your Home Assistant devices and entities.

Join our [Discord Discussion](#join-the-discussion) on the official [Rebble Discord](http://rebble.io/discord)

![pebble-ha-ws-logo-banner.png](pebble-ha-ws-logo-banner.png)

## Features

- **Voice Assistant** — Control your smart home using natural voice commands with support for multiple conversation agents (Assist, ChatGPT, and more)
- **Browse by Floor & Area** — Easily find entities organized by their assigned floors and areas
- **Browse by Label** — Filter and view entities by their Home Assistant labels
- **Favorites** — Mark frequently used entities for quick access
- **Pin to Main Menu** — Pin your most important entities directly to the main menu
- **Live Updates** — Entity states update instantly in real-time via WebSocket connection

Support
-------

If Home Assistant WS has been useful to you, consider supporting its development.
All of my projects are fully open-source and free — donations help cover time, tools, and ongoing maintenance.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/B0B51BM7C)
[![Donate with PayPal](https://www.paypalobjects.com/en_US/i/btn/btn_donate_SM.gif)](https://www.paypal.com/donate/?hosted_button_id=4VS2UQWDUALXA)


## Installation

#### Rebble App Store
You can find our app in the app store under [Home Assistant WS](https://apps.rebble.io/en_US/application/68dea5734be9cb0009429595)

#### Sideload

This is useful if you want to install a version not yet available on the app store for example.

1. **Download the app**:
   - Click the [Releases](https://github.com/skylord123/pebble-home-assistant-ws/releases) tab on the GitHub repository page
   - Press the `pebble.pbw` link under the release you want to start the download
   - The downloaded .pbw file is ready to be installed on your Pebble watch

2. **Install on your Pebble**:
   - **Android:** Use [rebble-sideloader](https://github.com/pebble-dev/rebble-sideloader) to side load the pbw file to your watch

If you need any assistance, feel free to join our [Discord Discussion](#join-the-discussion)

## Configuration

After installation, you'll need to configure the app to connect to your Home Assistant instance:

1. **Open the settings** for the app in the Pebble smartphone app
2. **Enter your Home Assistant details**:
   - **URL**: Your Home Assistant URL (e.g., `https://yourhomeassistant.duckdns.org`)
   - **Access Token**: A [Long-Lived Access Token](https://www.home-assistant.io/docs/authentication/) from Home Assistant
   - **Voice Confirmation**: Enable/disable voice command confirmation
   - **Enable Voice**: Turn on/off voice assistant functionality

On phone apps that can open the settings page from inside the watch app (the
Core Devices Pebble app 2.0 or newer), the page also has a **Connect**
button that checks the URL and token against Home Assistant before saving them,
and a **Find Entities** search for adding favorites and pinned entities. Other
phone apps open the same page from GitHub Pages and save the classic way; see
[config/README.md](config/README.md).

The Core Devices Pebble app (2.0 or newer) asks you to allow the internet and your local network when you install the app, so it can reach Home Assistant wherever it is. It asks about the rest the first time the app uses them: your location (for the weather and sunrise and sunset), the timeline, the watch microphone (for sending your voice to Home Assistant), and messages with the Android companion app if you use it. If Home Assistant cannot be reached after installing, check that the internet and local network are allowed for Home Assistant WS in the Pebble app.

### Home Assistant Setup Requirements

- Enable the [Conversation integration](https://www.home-assistant.io/integrations/conversation/) for voice control
- Optional: Configure additional conversation agents (like ChatGPT) for enhanced voice control

## Using the App

### Main Menu

- **Voice Assistant**: Access voice controls (if enabled)
- **Favorites**: View and control favorite entities
- **Areas**: Browse entities organized by room/area
- **All Entities**: Browse all available entities by type

### Voice Control

1. Select "Voice Assistant" from the main menu
2. Press the middle button to start dictation
3. Speak your command (e.g., "Turn on the kitchen lights" or "What's the temperature outside?")
4. View the response and scroll if needed using up/down buttons
5. Long-press the middle button to change conversation agents

#### Sending your voice to Home Assistant

On a Pebble Time 2, Core 2 Duo or Core Time Round running firmware 4.43 or newer, the watch can send your voice straight to Home Assistant instead of using the phone's dictation. Your pipeline's own speech-to-text (Whisper, Home Assistant Cloud, Speech-to-Phrase and so on) hears you, and there is no limit on how long you can talk.

It is on by default and is used whenever it can be. To make it work:

1. Use the Core Devices Pebble app 2.0 or newer. On versions before 2.0, also turn on its Plugins preview in the app's settings.
2. Allow the watch microphone when the Pebble app asks. If you said no, allow it for Home Assistant WS in the Pebble app and reopen the app.
3. Pick a pipeline that has a speech-to-text engine.

While it is listening the screen shows bars that move with your voice. Home Assistant ends the turn when you stop talking (never later than 15 seconds in). For longer dictation, pick a length under **Stop After a Pause Of** on the settings page and your phone ends the turn once you have been quiet that long instead, or set **Stop Listening** to **On SELECT** in the assistant settings to keep talking as long as you like and press the middle button when you are done. Back drops what you were saying. Anywhere it cannot work, such as an older watch, another phone app or a pipeline without speech-to-text, the phone's dictation is used exactly as before, and you can turn it off under **Speech** in the assistant settings or on the settings page.

#### Hearing the reply

A Pebble Time 2 or Core 2 Duo can read the assistant's reply out loud through its speaker, in the voice your pipeline's text-to-speech engine uses (Piper, Home Assistant Cloud and so on), so you can hear the answer without looking at the watch. Turn on **Read Aloud** in the assistant settings, or **Read replies aloud** on the settings page. The pipeline needs a text-to-speech engine.

The reply still shows on screen as it always has. The watch starts speaking as soon as the first sentence is written and keeps going while the rest of the reply is still on its way, so a long answer from an AI agent does not keep you waiting. Back stops the reply and leaves you in the conversation, and pressing the middle button stops it and listens for what you say next. Nothing plays while the watch speaker is muted or during Quiet Time. **Volume** in the assistant settings, or **Reply Volume** on the settings page, sets how loud replies are as a share of the watch's own speaker volume, and starts at 50%. When a reply cannot be read out, such as a pipeline without a voice, the conversation says why under it.

### Entity Control

- **Short press** on an entity to view its details and controls
- **Long press** on an entity to do its quick action, such as toggling a light or switch, running a script or scene, or pressing a button. An entity with no quick action, such as a sensor, opens its details instead.
- To swap the two, so a press does the quick action and a long press opens the details, set **Entity Press** to **Does quick action** under Entity Settings on the watch, or **Pressing an Entity** on the settings page
- For media players, use the dedicated control screen with volume and playback controls
- Add frequently used entities to favorites for quicker access

## Use your Home Assistant in other watch apps

Home Assistant WS comes with a plugin that lets other watchfaces and apps
show your Home Assistant and control it, using the connection you already
set up here. A watchface can show the living room temperature or whether
the garage door is closed, and an app can turn on a light, without either
of them ever seeing your Home Assistant address or token. Only what you
choose to share is shown.

### Turning it on

1. Use the Core Devices Pebble app 2.0 or newer. On versions before 2.0,
   also turn on **Plugins / permissions preview** (Settings → Plugins).
2. Set up Home Assistant WS as usual. If the Pebble app asked, allow it the
   internet and your local network.
3. Install a watchface or app that works with Home Assistant WS. The Pebble
   app asks you to allow it your location (the plugin asks this of every
   app, because it can also provide the watch's own weather), and asks
   again before it first controls anything.

### Sharing entities

Nothing is shared until you share it, except weather, which every app can
show.

- **On the watch:** open an entity and choose **Expose to Plugins**. Choose
  **Hide from Plugins** to stop.
- **On the settings page:** open **Shared with Other Apps**. Tap the share
  button next to an entity in **Find Entities**, or pick a room under
  **Share a whole area** and tap **Share all**. Each shared entity says
  what other apps can do with it. Drag them into the order you like:
  complications show entities by their place in this list.

Calendars and to-do lists can be shared one by one or all at once: under
**Calendars and to-do lists** on the settings page, tap a list's share
button, or tick **Share all calendars** or **Share all to-do lists**. On the
watch, open a single calendar or a to-do list and choose **Expose to
Plugins**. Other apps can then show your upcoming events and add items to
your lists.

### Custom values

Under **Custom values** on the same page you can share anything a Home
Assistant template can work out. Tap **Add a value**, give it a name, a
template and an optional unit, and the page shows what other apps will see.
For example, **Doors open**:

```jinja
{{ states.binary_sensor | selectattr('attributes.device_class', 'eq', 'door') | selectattr('state', 'eq', 'on') | list | count }}
```

**Start from an example** has a few more, such as who is home and how many
batteries are low. Home Assistant only renders templates for an
administrator, so custom values need a token from an administrator's
account.

### The assistant, reminders and weather on your phone

- **The assistant:** turn on **Share with Apps** (watch: Settings →
  Assistant; settings page: **Share with other apps** under Voice Assistant
  Settings). Other apps can then ask your assistant things, and in Index's
  settings you can pick Home Assistant WS as where a ring gesture or a
  typed message goes.
- **Reminders:** share a to-do list, such as your Shopping List, and pick
  Home Assistant WS as the place for reminders in Index's settings. "Add
  milk to the shopping list" then lands on that list. Anything that names
  no list goes on the first list you shared.
- **Weather:** pick Home Assistant WS under **Weather provider** in the
  Pebble app (Settings → Weather), and the watch's Weather app and timeline
  show Home Assistant's weather when you are near home.

### What other apps can and cannot do

Other apps can read what you shared and control it: turn lights and
switches on and off, set thermostats, open and close blinds, play music,
run scenes and lock locks. The Pebble app asks you before an app first
controls anything.

They cannot unlock a lock, disarm an alarm, or open a garage door, gate or
door, unless you turn on **Apps Can Unlock** (watch: Settings → Entity
Settings; settings page: **Let other apps unlock and open doors**). Even
then the Pebble app asks you once for each app that wants to. Index and its
assistant are not asked, so leave the switch off unless they may do it too.

Sharing the assistant reaches whatever you exposed to Assist in Home
Assistant, not only what you shared here, and it acts without asking on the
watch first.

### Privacy

- Other apps never see your Home Assistant address or token.
- Anything you have not shared stays hidden from them.
- People are shown by zone (Home, Away, Work), never by their location.
- Codes you saved for locks and alarms are never used for other apps.

If you build watch apps, the [developer guide](plugin/README.md) shows how
to use all this from yours, and the [speech kit](sdk/speech/README.md) lets
your app talk through the watch speaker in the wearer's assistant voice.

## Troubleshooting

- **Connection Issues**: Verify your Home Assistant URL and token are correct
- **Entity Not Responding**: Check that the entity is available in Home Assistant
- **Voice Commands Not Working**: Ensure the conversation integration is enabled in Home Assistant
- **App Crashes**: Try restarting your Pebble watch
- **Entity Changes Not Updating**: Adjust the refresh interval in settings

## Join the Discussion

To participate in our Discord community:
1. First join the [Rebble Discord server](http://rebble.io/discord)
2. Then access the [pebble-home-assistant-ws](https://discord.com/channels/221364737269694464/1356054710439903232) channel on that server

## Development

This app is built using Pebble.js and is open source. Contributions are welcome!

- **GitHub Repository**: [github.com/skylord123/pebble-home-assistant-ws](https://github.com/skylord123/pebble-home-assistant-ws)
- **Bug Reports**: Please use the GitHub issues page to report bugs
- **Feature Requests**: Feel free to suggest new features through GitHub issues

### Building From Source

This requires the pebble sdk. Go into the Pebble app on your phone and enable the Developer Connection. Use the "Server IP" in the sample below to install the app over the network to your watch.

```bash
# Clone the repository
git clone https://github.com/skylord123/pebble-home-assistant-ws.git
cd pebble-ha-ws

# Install dependencies
npm install

# Build the app
pebble build

# Install on your Pebble (when connected)
pebble install --logs --phone 192.168.1.100
```

## Motivation

I recently dusted off my Pebble watch and wanted to start using it again. Controlling Home Assistant was at the top of my list of wants for a smartwatch.

While other Home Assistant applications existed, none of them offered complete device control at the time this project started. The existing voice assistant (Snowy) didn't work with Home Assistant, and the Home Assistant conversation API was only accessible via WebSockets.

Converting the entire application to use WebSockets not only enabled voice control but also provided the benefits of live event updates and access to additional endpoints not available through the REST API.

## Acknowledgements

- Thanks to the Home Assistant team for their excellent API documentation
- Special thanks to the Pebble developer community for keeping the platform alive
- Thanks to all contributors who have helped improve this application

## License

This project is licensed under the MIT License - see the LICENSE file for details.
