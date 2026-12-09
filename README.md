# Two Tab Communication

A simple collection game with communication between browser tabs. Move the player around the arena, collect the yellow points, and track your score on the Top 10 leaderboard. You can also send messages to other open game tabs.

## Getting Started

Serve the files using a local web server. For example, run this command from the project directory if Python is installed:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in your browser. You can also use the VS Code Live Server extension.

An internet connection is required to load jQuery, which is used by the messaging form.

## How to Play

- Use **W**, **A**, **S**, and **D** to move the red player.
- Collect the yellow square to earn points.
- Your score and the Top 10 leaderboard are stored in the browser's `localStorage`.
- Enter a message and press **Send** to send it to other open game tabs.

## Cross-Tab Communication

Open the game in two or more tabs in the same browser and from the same origin (for example, `http://localhost:8000`). Tabs exchange messages and score updates using `localStorage`; this does not connect players across different devices or browsers.

Each tab gets a randomly generated player ID. The leaderboard is stored locally in the browser and can be cleared from the browser console with:

```js
localStorage.removeItem("two_tab_ranking");
```

## Project Files

- `index.html` — page structure and game logic.
- `styles.css` — styles for the arena, score display, and leaderboard.
- `getting_point.mp3` — sound effect played when collecting a point.
- `assets/js.png` — page icon.
