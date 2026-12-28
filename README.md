# Breakout - Survival
**Play it here:** <https://mcnealmichael.github.io/Breakout-Web-Version/>

A survival twist on the classic Breakout/Pong paddle game.  There are no bricks to break - your job is to keep every ball alive.  A new ball drops in every 15 seconds, and ball speed creeps up, so the longer you last, the harder it gets.  Miss a ball and it's gone, but you keep playing with the ones left.  The game ends only when the last ball drops, and the screen shows how long you survived, and shows your high score, which is saved locally in your browser.

### How to play
* **Arrow Keys** move the paddle on a computer
* **Mouse or finger drag** moves the paddle too - works on phones
* **R key or click/tap** restarts after game over

### How it was built
1. **Python + Pygame** - the original game, typed and debugged piece by piece
2. **Windows app** - packaged with PyInstaller; Messenger blocked the exe and Defender flagged the unsigned file
3. **Web version** - translated to HTML/CSS/JavaScript canvas, touch control, responsive layout, published to GitHub Pages

### Tech
* HTML5 canvas + vanilla JavaScript (no libraries)
* `requestAnimationFrame` game loop
* Pointer events for mouse/touch, with scaling for phone screens

### Possible next pieces
* Sound effects
* Global leaderboard
* Adding blocks and a points scoring system instead of time