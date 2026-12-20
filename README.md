# 🎯 Guess Game

A number guessing game with two modes: play solo against the computer, or create a room and take turns guessing against a friend in real time.

**▶ Live preview:** https://edward05010.github.io/number-guessing/

---

## ✨ Features

### Single Player
- The computer picks a secret number from 1 to 100
- "Too low" / "Too high" hints after every guess
- Attempt counter
- Reset button for a fresh number
- Press **Enter** to submit a guess

### Multiplayer
- **Create a room** and get a 5-character room code
- **Join a room** by typing a friend's code
- Turn-based play, with a "Your turn" / "Opponent's turn" indicator
- Both players see each guess and its result instantly
- Winner announcement when someone guesses the number
- **Play Again** to restart in the same room, or **Quit** to leave
- Press **Enter** to submit a guess

---

## 🛠️ Tech Stack

| Layer      | Technology                                         |
| ---------- | -------------------------------------------------- |
| Frontend   | HTML, CSS, vanilla JavaScript (ES modules)         |
| Real-time  | Firebase Realtime Database (v10.7.1, loaded via CDN) |
| Hosting    | _(add yours, e.g. Firebase Hosting, Netlify, GitHub Pages)_ |

No build step and no framework, just static files.

---

## 📁 Project Structure

```
guess-game/
├── index.html          # Mode select, single player and multiplayer screens
├── style.css           # Styles
├── singleplayer.js     # Single player logic
├── multiplayer.js      # Room creation, joining, turns, win handling
├── firebase.js         # Firebase setup and exports
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/Edward05010/number-guessing.git
cd guess-game
```

### 2. Set up Firebase (needed for multiplayer)

1. Go to the [Firebase Console](https://console.firebase.google.com/) and create a project.
2. Add a **Web app** and copy its config object.
3. Open **Build → Realtime Database** and create a database.
4. Paste your config into `firebase.js`, replacing the existing `firebaseConfig`.

### 3. Set the database rules

In **Realtime Database → Rules**, use something like this so only individual rooms can be read or written, and nobody can list every room:

```json
{
  "rules": {
    "rooms": {
      "$room": {
        ".read": true,
        ".write": true
      }
    }
  }
}
```

> Databases created in "test mode" have rules that **expire after 30 days**, after which all reads and writes fail. If multiplayer suddenly stops working, check your rules first.

### 4. Run it locally

The multiplayer code uses ES modules, which **don't work when you open the file directly** (`file://`). Serve it with a local server instead:

```bash
npx serve
```

or use the **Live Server** extension in VS Code. Then open the address it prints.

---

## 🎮 How to Play Multiplayer

1. Player 1 clicks **Multiplayer → Create Room** and shares the room code.
2. Player 2 clicks **Multiplayer**, types the code, and clicks **Join**.
3. Players take turns guessing a number between 1 and 100. Player 1 goes first.
4. The first player to guess the secret number wins.
5. Choose **Play Again** for a new round, or **Quit** to leave. If the room creator quits, the room is deleted.

---

## 🗃️ Database Structure

Each room is stored at `rooms/{ROOM_CODE}`:

```json
{
  "secret": 42,
  "turn": 1,
  "lastGuess": null,
  "lastResult": "",
  "winner": null,
  "status": "playing"
}
```

| Field        | Description                                       |
| ------------ | ------------------------------------------------- |
| `secret`     | The number to guess (1 to 100)                    |
| `turn`       | Whose turn it is (`1` or `2`)                     |
| `lastGuess`  | The most recent guess                             |
| `lastResult` | "Too low", "Too high", or "Correct"               |
| `winner`     | Player number who won, or `null`                  |
| `status`     | `playing` or `finished`                           |

---

## 🧰 Troubleshooting

| Problem                          | Fix                                                                   |
| -------------------------------- | --------------------------------------------------------------------- |
| Multiplayer buttons do nothing   | Serve the project over `http://` (not `file://`) and check the console |
| "Room not found"                 | Check the code, since the room may have been deleted when the host quit |
| Multiplayer stopped working      | Your Firebase rules may have expired, so update them                  |
| Can't connect to Firebase        | Check `firebaseConfig` and that `databaseURL` matches your database   |

---

## 🗺️ Roadmap

- [ ] Add screenshots or a demo GIF
- [ ] Limit rooms to two players
- [ ] Keep the secret number hidden from players' browsers
- [ ] Difficulty levels (custom number range)
- [ ] Best score tracking

---

## 👤 Author

**Vedant Chavan**
GitHub: [@Edward05010](https://github.com/Edward05010)

---

## 📄 License

This project is licensed under the ISC License.
