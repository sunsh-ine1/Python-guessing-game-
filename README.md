# Python-guessing-game-
<!DOCTYPE html>
<html>
<head>
    <title>Python Number Guessing Game</title>
    <script src="https://cdn.jsdelivr.net/pyodide/v0.25.1/full/pyodide.js"></script>
    <style>
        body { 
            font-family: Arial; 
            max-width: 500px; 
            margin: 50px auto; 
            text-align: center;
            background: #f5f5f5;
        }
        .card {
            background: white;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }
        input, button { 
            padding: 12px; 
            font-size: 18px; 
            margin: 10px;
            border-radius: 8px;
            border: 2px solid #ddd;
        }
        button { 
            background: #4CAF50; 
            color: white; 
            cursor: pointer; 
            border: none;
        }
        button:hover { background: #45a049; }
        #message { 
            font-size: 20px; 
            margin: 20px 0; 
            min-height: 30px;
            font-weight: bold;
        }
        .win { color: green; }
        .hint { color: #ff9800; }
        .error { color: red; }
        #attempts { color: #666; }
    </style>
</head>
<body>
    <div class="card">
        <h1>🎯 Guess the Number</h1>
        <p>I'm thinking of a number between 1 and 100</p>
        
        <input type="number" id="guessInput" placeholder="Enter your guess" min="1" max="100">
        <button onclick="makeGuess()">Guess</button>
        <button onclick="newGame()">New Game</button>
        
        <div id="message">Loading Python...</div>
        <div id="attempts">Attempts: 0</div>
    </div>

    <script>
        let pyodide;
        let gameReady = false;

        // Load Pyodide and Python code
        async function main() {
            pyodide = await loadPyodide();
            
            // Define the game logic in Python
            await pyodide.runPythonAsync(`
import random

class GuessGame:
    def __init__(self):
        self.new_game()
    
    def new_game(self):
        self.number = random.randint(1, 100)
        self.attempts = 0
        return "New game started! Guess 1-100"
    
    def guess(self, num):
        self.attempts += 1
        
        if num < self.number:
            return f"Too Low! Try higher", False
        elif num > self.number:
            return f"Too High! Try lower", False
        else:
            return f"Correct! You won in {self.attempts} attempts!", True

game = GuessGame()
            `);
            
            document.getElementById('message').innerHTML = 'Game ready! Enter your guess';
            gameReady = true;
        }
        
        main();

        // JS function called by button - runs Python code
        async function makeGuess() {
            if (!gameReady) return;
            
            const input = document.getElementById('guessInput');
            const guess = parseInt(input.value);
            
            if (!guess || guess < 1 || guess > 100) {
                document.getElementById('message').innerHTML = '<span class="error">Enter 1-100</span>';
                return;
            }
            
            // Run Python function and get result
            const result = await pyodide.runPythonAsync(`game.guess(${guess})`);
            const [msg, won] = result.toJs();
            
            const msgDiv = document.getElementById('message');
            if (won) {
                msgDiv.innerHTML = `<span class="win">${msg}</span>`;
            } else {
                msgDiv.innerHTML = `<span class="hint">${msg}</span>`;
            }
            
            // Update attempts
            const attempts = await pyodide.runPythonAsync(`game.attempts`);
            document.getElementById('attempts').innerHTML = `Attempts: ${attempts}`;
            
            input.value = '';
            input.focus();
        }
        
        async function newGame() {
            if (!gameReady) return;
            await pyodide.runPythonAsync(`game.new_game()`);
            document.getElementById('message').innerHTML = 'New game! Guess 1-100';
            document.getElementById('attempts').innerHTML = 'Attempts: 0';
            document.getElementById('guessInput').value = '';
        }
        
        // Press Enter to guess
        document.getElementById('guessInput').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') makeGuess();
        });
    </script>
</body>
</html>
