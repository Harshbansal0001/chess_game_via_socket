
---

# ♟️ Real-Time Chess Game

A real-time multiplayer chess game built with **Node.js**, **Socket.IO**, a **chess engine**, and **server-side rendering (SSR)**.
Players can join, challenge each other, and play interactive chess matches online with move validation and turn-based logic handled on the server.

---

## 🚀 Features

* Real-time gameplay with **WebSockets (Socket.IO)**
* **Move validation** using a chess engine (e.g., [chess.js](https://github.com/jhlywa/chess.js) / Stockfish integration)
* **Multiplayer support** – play against friends or random opponents
* **Server-Side Rendering (SSR)** for initial views (using templating engine like EJS/Handlebars/Pug)
* **Game state synchronization** between all clients
* Move history and status updates (check, checkmate, stalemate, etc.)
* Automatic disconnection handling

---

## 🛠️ Tech Stack

* **Backend:** Node.js, Express.js
* **Real-Time Communication:** Socket.IO
* **Chess Engine:** [Chess.js](https://github.com/jhlywa/chess.js) for rules & validation (optionally Stockfish for AI opponent)
* **Views (SSR):** EJS / Pug / Handlebars
* **Frontend:** Vanilla JS, HTML, CSS (or any CSS framework)

---

## 📂 Project Structure

```
chess-game/
│── public/             # Static files (CSS, JS, images)
│── views/              # Server-rendered templates (EJS/Pug/Handlebars)
│── routes/             # Express routes
│── src/
│   ├── engine/         # Chess engine integration (chess.js / Stockfish)
│   ├── sockets/        # Socket.IO event handlers
│   └── server.js       # Main server file
│── package.json
│── README.md
```

---

## ⚙️ Installation

1. Clone the repo:

   ```bash
   git clone https://github.com/your-username/chess-game.git
   cd chess-game
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the server:

   ```bash
   npm start
   ```

4. Open in browser:

   ```
   http://localhost:3000
   ```

---

## 🎮 How to Play

1. Open the game in your browser.
2. Create a new game room or join an existing one.
3. Invite a friend by sharing the room ID.
4. Play chess in real-time with move validation and server-enforced rules.

---



## 🔮 Future Improvements

* Add **AI opponent** mode (Stockfish integration)
* Player ranking & leaderboard
* Chat feature inside game rooms
* Persistent games with database support
* Mobile-friendly UI



