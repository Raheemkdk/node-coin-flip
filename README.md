<img width="954" height="502" alt="image" src="https://github.com/user-attachments/assets/f721cfb5-a296-4e69-81c5-618ac300f162" />

Live Link: https://coinfliprk.netlify.app/

# Coin Flip Game

A simple full-stack coin flip game that allows users to choose heads or tails and compete against a randomly generated coin flip. The application uses Node.js to handle server-side logic and JavaScript to dynamically update the user interface.

## Features

- Choose between heads and tails.
- Generate a random coin flip outcome.
- Display whether the user wins or loses.
- Communicate with a backend API using the Fetch API.
- Dynamically update the DOM without refreshing the page.
- Interactive user interface with coin flip imagery.

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Node.js
- Fetch API
- JSON

## How It Works

1. The user enters heads or tails.
2. The user clicks the coin flip button.
3. The frontend sends a GET request to the backend API.
4. The server randomly generates a coin flip outcome.
5. The server compares the user's choice with the generated outcome.
6. The result is returned as JSON and displayed on the webpage.

## Installation

1. Clone or download the repository.
2. Navigate to the project directory:

```bash
cd node-coin-flip
```

3. Start the Node.js server:

```bash
node server.js
```

4. Open your browser and navigate to:

```
http://localhost:8000
```

## Future Improvements

- Add a scoreboard to track wins and losses.
- Add coin flip animations and sound effects.
- Implement input validation.
- Improve responsive design.
- Add game history and winning streaks.

## Author

Raheem Kadiku
