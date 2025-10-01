# 🎮 React Board Game

A simple **turn-based board game** built with React.  
This project is intended as an **educational example** to demonstrate the core concepts of React in practice.

##  Features
- Two-player turn-based gameplay  
- Dynamic game board rendering  
- Player name editing  
- Win / draw detection  
- Move logging  
- Restart (rematch) option  

##  React Concepts Demonstrated
- **Components** – reusable building blocks (`GameBoard`, `Player`, `GameOver`, `Log`)  
- **Props** – passing data between components (e.g. active player, board state)  
- **State (`useState`)** – managing dynamic data such as moves and player names  
- **Derived state** – functions like `deriveActivePlayer`, `deriveWinner` for computed values  
- **Conditional rendering** – showing winner/draw messages or active player highlighting  
- **Event handling** – updating state when players click on the board or edit their names  

##  Installation & Run
```bash
# Clone repository
git clone <your-repo-url>

# Install dependencies
npm install

# Start development server
npm start
