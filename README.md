# OMI — Sri Lankan Card Game

**A responsive, browser-based implementation of the traditional Sri Lankan Omi card game.**

OMI brings the classic four-player card game to modern browsers, with artificial intelligence opponents, online multiplayer and local pass-and-play. The application is built as a self-contained HTML, CSS and JavaScript game, with a responsive interface for desktop computers, smartphones, foldables, tablets and smart displays.

**Current version:** V3.1 — Professional Main Menu & Settings

## Features

- **Single Player:** Play against three AI opponents with Easy, Medium and Hard difficulty levels.
- **Online Multiplayer:** Create or join a room using a room code and play with friends across up to four devices. AI players fill unoccupied seats.
- **Pass & Play:** Share one device between two, three or four human players, with AI filling any remaining seats and a privacy screen between human turns.
- **Responsive interface:** Adaptive game layouts for desktop, mobile, foldables, tablets and smart displays, including portrait and landscape layouts.
- **Professional main menu:** Dedicated game-mode selection and configuration screens.
- **Settings panel:** Choose between Emerald Green, Royal Blue and Classic Maroon themes, adjust sound volume, mute sounds, test audio, select single-tap or double-tap card controls and reduce animations.
- **Pause and resume:** Temporarily stop match progression and resume from the same point. In online games, the host controls pausing and resuming.
- **Last Trick:** Review the four cards from the most recently completed trick and identify the winning player.
- **Score tracking:** Live team scores, trick counts, bonus points and round summaries.
- **Local preferences and statistics:** Settings and single-player win/loss totals are stored in the browser using Local Storage.
- **Quick reactions:** Send emoji reactions during play.

## Game Modes

| Mode | Players | Connection required |
| --- | --- | --- |
| Single Player | 1 human + 3 AI players | No multiplayer connection |
| Online Multiplayer | Up to 4 humans, with AI filling empty seats | Internet connection |
| Pass & Play | 2–4 humans on one device, with AI as needed | No multiplayer connection |

## How to Play

1. Open the game and select a game mode from the main menu.
2. Choose the available settings, such as AI difficulty, player count or target score.
3. The game uses a 32-card deck consisting of ranks **7, 8, 9, 10, J, Q, K and A** in each of the four suits.
4. The designated trump caller receives the first four cards and selects a trump suit before the remaining cards are dealt.
5. Players take turns playing one card per trick. Follow the leading suit when possible; otherwise, any card may be played.
6. The highest trump card wins a trick if trump has been played. Otherwise, the highest card of the leading suit wins.
7. Each round consists of eight tricks. Team A competes against Team B to reach the target score.

### Scoring

| Round result | Points awarded |
| --- | ---: |
| Trump-calling team wins 5–7 tricks | 1 |
| Trump-calling team wins all 8 tricks (Kapothi) | 2 |
| Opposing team wins 5–7 tricks | 2 |
| Opposing team wins all 8 tricks (Kapothi) | 3 |
| Both teams win 4 tricks | 0; a bonus point carries forward to a later round with a winner |

The available offline target-score options are **Classic Omi (10 points)** and **Quick Match (5 points)**.

## Technologies Used

| Technology | Purpose |
| --- | --- |
| HTML5 | Game interface and page structure |
| CSS3 | Responsive layouts, themes and card animations |
| Vanilla JavaScript | Game engine, AI logic, event handling, scoring and state management |
| Web Audio API | Generated game sound effects and volume control |
| Canvas | Celebration effects |
| PeerJS / WebRTC | Peer-to-peer online multiplayer communication |
| Browser Local Storage | Persistent settings and single-player statistics |

The project does not require a custom application backend, database, player account or package installation. Online multiplayer depends on the external PeerJS signaling infrastructure and an internet connection; the PeerJS library is loaded from a CDN.

## Getting Started

### Run locally

1. Download the project HTML file.
2. Open `Omi_UI_V3_1_Professional_Settings.html` in a modern web browser.
3. Select **Single Player**, **Online Multiplayer**, or **Pass & Play**.

No Node.js server or build step is required. For consistent behavior when saving preferences and sharing online invitation links, serving the HTML file from a static web host is recommended.

For a web deployment, the HTML file may be renamed to `index.html` and placed in the root of a static hosting project, such as a GitHub Pages repository.

### Play online with friends

1. All players open the same version of OMI.
2. One player selects **Online Multiplayer** and enters a display name.
3. Select **Host Room** to create a room.
4. Share the room code with the other players.
5. Other players select **Join Room** and enter that code.
6. The host starts the match when everyone is ready.

A room with no joined guest expires after 10 minutes. Online play requires the host to remain connected and may be affected by network, firewall or browser WebRTC restrictions. Invite links should be shared from a publicly accessible hosted copy; a local file path is not a usable invitation link for another device.

## Controls

| Control | Action |
| --- | --- |
| Card tap / click | Play a legal card |
| 1× / 2× Tap | Choose immediate play or tap-to-select and tap again to play |
| Pause / Resume | Pause or continue the match (host-only in online play) |
| Last Trick | See the four previously played cards from the last completed trick |
| Settings | Change visual and audio preferences, card controls or return to the main menu |

## Project Status

The core Omi game, AI opponents, room-based multiplayer, responsive layout, main menu, settings, pause/resume and last-trick review are implemented.

The following improvements are planned:

- [x] Professional main menu
- [x] Professional settings panel
- [ ] AI game speed control
- [ ] Detailed match history and statistics
- [ ] Save and continue offline games
- [ ] Practice mode and card hints
- [ ] Improved online reconnection handling

The project is designed to continue without player accounts or a custom backend wherever practical. Match recovery after a host disconnects is not guaranteed, and online multiplayer still requires connectivity. Save & Continue is not yet implemented.

## Testing

Responsive layouts have been reviewed using desktop and device-emulation previews. Logic-level tests have been carried out for menu navigation, pause/resume, last-trick display, preferences and settings. Further live multi-device online testing and physical-device testing are recommended.

