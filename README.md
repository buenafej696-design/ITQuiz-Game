
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sliding Puzzle</title>
<style>
  body {
    font-family: Arial, sans-serif;
    text-align: center;
    background-color: #f0f0f0;
  }
  #puzzle {
    display: grid;
    grid-template-columns: repeat(3, 100px);
    grid-gap: 5px;
    justify-content: center;
    margin: 20px auto;
  }
  .tile {
    width: 100px;
    height: 100px;
    background-color: #3498db;
    color: white;
    font-size: 32px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    border-radius: 5px;
  }
  .tile:hover {
    background-color: #2980b9;
  }
  #message {
    font-size: 20px;
    margin-top: 20px;
    color: green;
  }
  button {
    padding: 10px 20px;
    font-size: 16px;
    cursor: pointer;
    background-color: #2ecc71;
    color: white;
    border: none;
    border-radius: 5px;
  }
  button:hover {
    background-color: #27ae60;
  }
</style>
</head>
<body>

<h1>Sliding Puzzle</h1>
<div id="puzzle"></div>
<div id="message"></div>
<br>
<button onclick="startGame()">Restart</button>

<script>
let tiles = [];
let emptyIndex = 8;

function createTiles() {
  tiles = [...Array(8).keys()].map(n => n + 1);
  tiles.push(null); // empty space
  shuffle(tiles);
  render();
}

function shuffle(array) {
  for (let i = array.length - 2; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [array[i], array[j]] = [array[j], array[i]];
  }
}

function render() {
  const puzzleDiv = document.getElementById('puzzle');
  puzzleDiv.innerHTML = '';
  tiles.forEach((value, index) => {
    const tile = document.createElement('div');
    tile.className = 'tile';
    if (value === null) {
      tile.style.visibility = 'hidden';
    } else {
      tile.textContent = value;
      tile.addEventListener('click', () => moveTile(index));
    }
    puzzleDiv.appendChild(tile);
  });
}

function moveTile(index) {
  const validMoves = [
    emptyIndex - 1, emptyIndex + 1, // left, right
    emptyIndex - 3, emptyIndex + 3  // up, down
  ];
  if (validMoves.includes(index)) {
    [tiles[index], tiles[emptyIndex]] = [tiles[emptyIndex], tiles[index]];
    emptyIndex = index;
    render();
    checkWin();
  }
}

function checkWin() {
  const winning = [...Array(8).keys()].map(n => n + 1);
  if (winning.every((val, i) => val === tiles[i])) {
    document.getElementById('message').textContent = '🎉 You Win!';
  } else {
    document.getElementById('message').textContent = '';
  }
}

function startGame() {
  createTiles();
  document.getElementById('message').textContent = '';
}

window.onload = startGame;
</script>

</body>
</html>
