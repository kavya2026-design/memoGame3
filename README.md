# 🧠 Flask 3D Memory Game

A simple interactive **3D Memory Game** built using **Flask, HTML, Bootstrap, JavaScript, and Three.js**.

The player needs to find all matching pairs of cards with the minimum number of moves possible.

## 🚀 Technologies Used

* **Python**
* **Flask**
* **HTML5**
* **JavaScript**
* **Bootstrap 5**
* **Three.js**

## 📁 Project Structure

```text
session2/
│
├── app.py
│
├── templates/
│   └── index.html
│
└── README.md
```

## ✨ Features

* 3D-style memory cards
* 6 matching pairs
* Random card shuffling
* Move counter
* Matched-pair counter
* Success message when the game is completed
* Restart game button
* Responsive Bootstrap layout
* Three.js rendering for the cards
* Flask used to serve the web application

## ⚙️ How to Run

### 1. Open the project folder

Open the terminal and navigate to the project directory:

```bash
cd session2
```

### 2. Install Flask

If Flask is not already installed:

```bash
pip install flask
```

### 3. Run the Flask application

```bash
python app.py
```

### 4. Open the application

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## 🎮 How to Play

1. Click on any card to reveal its symbol.
2. Click on another card.
3. If both cards match, they remain visible.
4. If they do not match, they are hidden again.
5. Continue until all pairs are found.
6. The game displays a congratulations message when all pairs are matched.
7. Click **Restart Game** to start a new game.

## 📊 Game Information

| Feature      | Description                     |
| ------------ | ------------------------------- |
| Cards        | 12                              |
| Pairs        | 6                               |
| Move Counter | Counts every pair attempt       |
| Matching     | Matching symbols remain visible |
| Restart      | Starts a new shuffled game      |

## 🎯 Objective

The objective of the game is to **find all six matching pairs using as few moves as possible**.

## 📝 Notes

* Flask handles the backend and serves the HTML page.
* Bootstrap is used for the responsive user interface.
* JavaScript controls the g
