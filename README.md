# 🎮 Tic-Tac-Toe

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4-38BDF8?logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

A classic Tic-Tac-Toe game built with React and Vite, styled with Tailwind CSS — made as a hands-on project while learning React.

## 🧠 Mind Map

```
Game (root component)
│
├── State: history[], currentMove, xIsNext
│
├── Board
│   ├── Square × 9        → renders each cell, handles click
│   └── calculateWinner() → checks all win conditions
│
└── Move History
    └── jumpTo(move)      → time travel between past moves
```

## 📁 Folder Structure

```
tic-tac-toe/
├── public/
│   ├── favicon.svg
│   ├── icons.svg
│   └── screenshots/
│       └── demo.png
├── src/
│   ├── assets/
│   ├── App.jsx        # Game, Board & Square components
│   ├── index.css       # Tailwind entry
│   └── main.jsx        # App entry point
├── index.html
├── package.json
└── vite.config.js
```

## 📝 Overview

This project is a browser-based implementation of the Tic-Tac-Toe game. Two players (X and O) take turns marking a 3×3 grid, and the game announces a winner once a row, column, or diagonal is completed. It also keeps a full move history, letting you jump back to any previous move ("time travel").

## 📸 Demo

![Tic-Tac-Toe Demo](public/screenshots/demo.png)

## ✨ Features

- Classic 3×3 Tic-Tac-Toe gameplay for two players
- Automatic winner detection
- Turn indicator (shows whose move is next)
- Full move history with the ability to jump to any past move
- Clean, responsive UI styled with Tailwind CSS
- Fast dev experience powered by Vite

## ⚙️ Installation

1. Clone the repository
   ```bash
   git clone <repository-url>
   cd tic-tac-toe
   ```
2. Install dependencies
   ```bash
   npm install
   ```
3. Start the development server
   ```bash
   npm run dev
   ```
4. Open the URL shown in the terminal (usually `http://localhost:5173`)

## 🚀 Usage Guide

- Click any empty square to place the current player's mark (X or O).
- The status line above the board shows whose turn is next, or the winner once the game ends.
- Use the move list on the right to jump back to any earlier state of the game.
- Run `npm run build` to create a production build, or `npm run lint` to check code quality.

## 🤝 Contribution Guidelines

This is a personal practice project, but contributions are welcome:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes
4. Open a pull request

## 📄 License

This project is free to use for learning and personal purposes.

## 🙌 Credits / References

Built by **Shamsur Rahman Rifat** as a fun practice project while learning React.
