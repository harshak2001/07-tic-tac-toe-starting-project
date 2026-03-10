# Tic-Tac-Toe React Practice Project

This is a practice project built while following the Udemy course **React - The Complete Guide** by Maximilian Schwarzmüller. The project implements a classic Tic-Tac-Toe game using modern React concepts and best practices.

## Features

- Functional React components
- State management with hooks
- Component splitting and single responsibility
- Prop-based data flow and state lifting
- Game logic for win/draw detection
- Turn log and move history
- Responsive UI

## Project Structure

```
├── index.html
├── package.json
├── vite.config.js
├── public/
├── src/
│   ├── App.jsx
│   ├── index.css
│   ├── index.jsx
│   ├── assets/
│   ├── components/
│   │   ├── GameBoard.jsx
│   │   ├── GameOver.jsx
│   │   ├── Log.jsx
│   │   └── Player.jsx
│   ├── Revision/
│   │   └── essentials-deep-dive/
│   └── utils/
│       └── winningCombinations.js
```

## How to Run

1. **Install dependencies:**
   ```bash
   npm install
   ```
2. **Start the development server:**
   ```bash
   npm run dev
   ```
3. Open your browser and navigate to the local server URL (usually `http://localhost:5173/`).

## Learning Goals

- Practice React fundamentals: components, props, state, and events
- Understand state lifting and prop drilling
- Implement game logic in a React-friendly way
- Use functional state updates and immutable data patterns
- Build a clean, maintainable component structure

## Credits

- Based on the [React - The Complete Guide (Udemy)](https://www.udemy.com/course/react-the-complete-guide-incl-redux/) by Maximilian Schwarzmüller
- Project and code for personal learning and practice only

---

Feel free to explore, modify, and experiment with the code to deepen your understanding of React!
