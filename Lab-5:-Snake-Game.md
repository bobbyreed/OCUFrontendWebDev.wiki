# Part 1: Main Game Component and State Management

## Learning Objectives
After completing this section, you will be able to:
- Initialize and manage multiple state variables using the useState hook
- Understand when and why to lift state up
- Implement click handlers in React components
- Use TypeScript for type-safe React development

## Introduction
We'll begin by creating the main game component that manages the overall game state. This component demonstrates several key React concepts:
- Multiple state variables for different aspects of the game
- State lifting (the state is managed here and passed down)
- Click event handling
- Conditional rendering based on state

## Features
* Classic Snake gameplay.
* Built with React.js and HTML canvas.
* No third-party libraries used.
* TypeScript for type safety.
* Responsive design.
* Score tracking.
* Saves HighScore
* Game over screen with the option to restart.
* Keyboard controls for navigation.

## Getting Started
### Project Files
Navigate to lab files and download the directory labelled "Lab5Files." This already has a structure set up for us. 

Find the folder snake-game in the project files. We will be working from here. Let's get started with our setup. **Rename the Lab5files folder to `snake-game`.**

### File Structure
Here is what the file structure should look like for our completed app: 
The file structure for the app is as follows:
<br>
/src/...
- App.tsx
- index.css
- main.tsx
- vite-env.d.ts

/src/SnakesGame/...
- GameOverModal.tsx
- index.tsx
- PausedModal.tsx
- SnakesGame.tsx
- styles.css

/src/SnakesGame/SnakesBoard/...
- index.tsx
- Snake.ts
- SnakeBoard.tsx
- SnakesBoardStyle.css
- SnakeGame.ts


**Create any files that aren't already present in your project directory before moving forward.**

### Project Setup

* - Navigate to the project directory:
* - - cd snake-game
* - Install the required dependencies:

```
yarn install
or
npm install

yarn
Run the build script:

yarn build
Start the game by serving the build output:

yarn preview
NOTE: The development environment causes the components to re-render, causing the game logic for the canvas to be duplicated and appear buggy. That's why it's recommended to build the app and run the build output to avoid the re-renders.
```

## Game Controls
Use the arrow keys or W,A,S,D keys on your keyboard to control the snake's direction:

* ↑ (Up) or W - Move Up
* ↓ (Down) or S - Move Down
* ← (Left) or A - Move Left
* → (Right) or D - Move Right
* To Pause the game - Press esc or click anywhere the screen
## Implementation

Let's create `SnakesGame.tsx`:

```typescript
import { useState } from "react";
import SnakeBoard from "./SnakesBoard";
import GameOverModal from "./GameOverModal";
import PausedModal from "./PausedModal";
import "./styles.css";

// Key used to access high-score value from localStorage
export const HIGH_SCORE_KEY = "high-score";

export default function SnakesGame() {
  // Game state management
  const [score, setScore] = useState(0);          // Current game score
  const [isGameOver, setIsGameOver] = useState(false);  // Game over state
  const [isPlaying, setIsPlaying] = useState(false);    // Playing/paused state
  const [justStarted, setJustStarted] = useState(true); // New game state

  // Initialize high score in localStorage if it doesn't exist
  if (localStorage.getItem(HIGH_SCORE_KEY) === null) {
    localStorage.setItem(HIGH_SCORE_KEY, "0");
  }
  const highScore = Number(localStorage.getItem(HIGH_SCORE_KEY));

  // Click handler for the game container
  const handleBodyClick = () => {
    if (justStarted) {
      setIsPlaying(true);
      setJustStarted(false);
      setScore(0);
      return;
    }

    !isGameOver && setIsPlaying(!isPlaying);
  };

  return (
    <div id="snakes-game-container" onClick={handleBodyClick}>
      <h1 id="game-title">Snake Game</h1>
      <p className="high-score">High Score: {highScore}</p>

      {justStarted ? (
        <p className="new-game-hint">Click anywhere to start</p>
      ) : (
        <>
          <p className="score">
            <span>Score</span>
            <span>{score}</span>
          </p>
          <p className="pause-hint">
            <strong>PAUSE:</strong> Click Anywhere or Press <kbd>esc</kbd>
          </p>
        </>
      )}

      {!isGameOver && !justStarted && (
        <SnakeBoard
          isPlaying={isPlaying}
          setIsPlaying={setIsPlaying}
          externalScore={score}
          setScore={setScore}
          setIsGameOver={setIsGameOver}
        />
      )}

      {isGameOver && (
        <GameOverModal
          setIsGameOver={setIsGameOver}
          setIsPlaying={setIsPlaying}
          finalScore={score}
          setJustStarted={setJustStarted}
          setScore={setScore}
        />
      )}

      {justStarted
        ? ""
        : !isGameOver &&
          !isPlaying && <PausedModal setIsPlaying={setIsPlaying} />}
    </div>
  );
}
```

## Code Analysis

### State Management
This component uses four key state variables:
1. `score`: Tracks the current game score
   - Updated by the SnakeBoard component
   - Displayed in the UI
   - Used to determine high score

2. `isGameOver`: Controls game over state
   - Triggers the GameOverModal
   - Prevents further game play until reset

3. `isPlaying`: Controls the play/pause state
   - Toggles when clicking the game area
   - Can be controlled by child components

4. `justStarted`: Indicates a new game state
   - Shows different UI for new games
   - Reset when starting a new game

### Event Handling
The `handleBodyClick` function demonstrates several React patterns:
- Conditional logic based on state
- Multiple state updates in a single handler
- Early returns for specific conditions

### State Lifting
Notice how state and state setters are passed to child components:
```typescript
<SnakeBoard
  isPlaying={isPlaying}
  setIsPlaying={setIsPlaying}
  externalScore={score}
  setScore={setScore}
  setIsGameOver={setIsGameOver}
/>
```
This is an example of "lifting state up" - managing state in a parent component and passing it down to children that need it.

## Exercises

1. State Management Practice:
   - Add a new state variable `difficulty` that can be "easy", "medium", or "hard"
   - Update the UI to display the current difficulty
   - Pass this to the SnakeBoard component

2. Event Handling Enhancement:
   - Add a double-click handler that immediately ends the current game
   - Ensure it only works when the game is actively playing

3. State Dependencies:
   - Add a useEffect hook that watches the score
   - When the score reaches multiples of 50, increase the game speed

## Common Pitfalls

1. State Updates:
   ```typescript
   // Wrong
   setScore(score + 10);
   if (score > 100) {  // Uses stale score value
     setIsGameOver(true);
   }

   // Right
   setScore(prevScore => {
     const newScore = prevScore + 10;
     if (newScore > 100) {
       setIsGameOver(true);
     }
     return newScore;
   });
   ```

2. Event Handler Binding:
   ```typescript
   // Wrong
   onClick={handleBodyClick()}  // Calls function immediately

   // Right
   onClick={handleBodyClick}    // Passes function reference
   ```
# Part 2: Snake Class and State Management

## Learning Objectives
After completing this section, you will be able to:
- Implement class-based state management in TypeScript
- Use getters and setters for controlled property access
- Understand encapsulation and data hiding principles
- Work with typed interfaces and custom types

## Introduction
The Snake class is the core model of our game, managing the snake's state and behavior. This implementation demonstrates object-oriented programming principles within a React application.

## Implementation

First, let's create the coordinate interface that our Snake class will use (`SnakeGame.ts`):

```typescript
// Define the structure for coordinates used throughout the game
export interface Coordinate {
  row: number;
  col: number;
}
```

Now, let's create the Snake class (`Snake.ts`):

```typescript
import { Coordinate } from "./SnakeGame";

// Define the possible movement directions for type safety
type SnakeMovements = "to right" | "to left" | "to bottom" | "to top";

export default class Snake {
  // Private properties for internal state management
  private movement: SnakeMovements;          // Current direction of movement
  private _headCoordinate: Coordinate;       // Position of snake's head
  private _bodyCoordinates: Coordinate[];    // Array of all body segment positions
  private allowMovementChange: boolean;      // Flag to prevent rapid movement changes
  
  // Public properties
  justAte: boolean;                         // Flag indicating if snake just consumed food
  readonly defaultlength: number;           // Initial length of the snake

  constructor() {
    // Initialize snake's starting state
    this.movement = "to right";             // Start moving right
    this._bodyCoordinates = [];             // Empty body array to be populated
    this.defaultlength = 3;                 // Start with 3 segments
    this._headCoordinate = {                // Invalid initial position, will be set on first access
      row: -1,
      col: -1,
    };
    this.allowMovementChange = true;        // Allow first movement change
    this.justAte = false;                   // Start without eating
  }

  // Get current snake length
  get length() {
    return this._bodyCoordinates.length;
  }

  // Get and initialize body coordinates if needed
  get bodyCoordinates() {
    if (this._bodyCoordinates.length === 0) {
      // Initialize snake body at start position
      const initialPoint: Coordinate = {
        row: 1,
        col: 1,
      };
      // Create default-length snake body
      for (let i = 1; i <= this.defaultlength; i++) {
        this._bodyCoordinates.push({
          row: initialPoint.row,
          col: initialPoint.col * i,
        });
      }
    }
    return this._bodyCoordinates;
  }

  // Protected setter for body coordinates
  private set bodyCoordinates(newSnakeCoords: Coordinate[]) {
    this._bodyCoordinates = newSnakeCoords;
  }

  // Get and initialize head coordinate if needed
  get headCoordinate() {
    if (this._headCoordinate.row < 0 || this._headCoordinate.col < 0) {
      // Set head to last body segment if not initialized
      this._headCoordinate = this.bodyCoordinates[this.length - 1];
    }
    return this._headCoordinate;
  }

  // Protected setter for head coordinate
  private set headCoordinate(newCoord: Coordinate) {
    this._headCoordinate = newCoord;
  }

  // Handle movement direction changes
  changeMovement(newMove: SnakeMovements) {
    // Prevent movement change if not allowed
    if (!this.allowMovementChange) {
      return;
    }

    // Prevent 180-degree turns by checking for opposing directions
    const rowOpposite =
      (newMove === "to bottom" && this.movement === "to top") ||
      (newMove === "to top" && this.movement === "to bottom");
    const columnOpposite =
      (newMove === "to right" && this.movement === "to left") ||
      (newMove === "to left" && this.movement === "to right");

    if (rowOpposite || columnOpposite) {
      // Ignore opposing movement requests
      return;
    }

    // Update movement direction and lock changes temporarily
    this.movement = newMove;
    this.allowMovementChange = false;
  }

  // Check if snake can eat food at given coordinate
  private canEat(nextHead: Coordinate, foodCoord: Coordinate) {
    return nextHead.col === foodCoord.col && nextHead.row === foodCoord.row;
  }

  // Move the snake and handle food consumption
  move(foodCoord: Coordinate) {
    // Calculate next head position
    let nextHead: Coordinate = { ...this.headCoordinate };

    // Update head position based on current movement direction
    switch (this.movement) {
      case "to right":
        nextHead = {
          ...nextHead,
          col: this.headCoordinate.col + 1,
        };
        break;
      case "to left":
        nextHead = {
          ...nextHead,
          col: this.headCoordinate.col - 1,
        };
        break;
      case "to top":
        nextHead = {
          ...nextHead,
          row: this.headCoordinate.row - 1,
        };
        break;
      case "to bottom":
        nextHead = {
          ...nextHead,
          row: this.headCoordinate.row + 1,
        };
        break;
      default:
        throw new Error(`Snake movement is invalid: ${this.movement}`);
    }

    if (this.canEat(nextHead, foodCoord)) {
      // Grow snake by adding new head without removing tail
      const newSnakeCoordinates = [...this.bodyCoordinates];
      this.headCoordinate = nextHead;
      newSnakeCoordinates.push(this.headCoordinate);
      this.bodyCoordinates = newSnakeCoordinates;
      this.allowMovementChange = true;
      this.justAte = true;
    } else {
      // Move snake by removing tail and adding new head
      const newSnakeCoordinates = this.bodyCoordinates.slice(1);
      this.headCoordinate = nextHead;
      newSnakeCoordinates.push(this.headCoordinate);
      this.bodyCoordinates = newSnakeCoordinates;
      this.allowMovementChange = true;
      this.justAte = false;
    }
  }
}
```

## Code Analysis

### Class Structure
The Snake class demonstrates several OOP principles:

1. **Encapsulation**:
   - Private properties (`_headCoordinate`, `_bodyCoordinates`) protect internal state
   - Public getters and setters control access to these properties
   - Private helper methods (`canEat`) handle internal logic

2. **State Management**:
   - Immutable updates to coordinates using spread operator
   - Controlled state modifications through setters
   - State validation in getters

3. **Type Safety**:
   - Use of TypeScript interfaces (`Coordinate`)
   - Custom type definitions (`SnakeMovements`)
   - Strict typing for all properties and methods

### Movement Logic
The movement system shows several important patterns:

1. **Direction Control**:
   ```typescript
   changeMovement(newMove: SnakeMovements) {
     if (!this.allowMovementChange) {
       return;
     }
     // ... direction validation ...
     this.movement = newMove;
     this.allowMovementChange = false;
   }
   ```
   - Prevents rapid direction changes
   - Validates movement to prevent illegal turns
   - Uses type-safe movement directions

2. **Movement Implementation**:
   ```typescript
   move(foodCoord: Coordinate) {
     let nextHead: Coordinate = { ...this.headCoordinate };
     // ... calculate new position ...
     if (this.canEat(nextHead, foodCoord)) {
       // Growth logic
     } else {
       // Movement logic
     }
   }
   ```
   - Immutable state updates
   - Separate growth and movement logic
   - Coordinate validation

## Exercises

1. State Management Enhancement:
   - Add a `speed` property that increases as the snake grows
   - Implement a method to reset the snake to its initial state
   - Add validation to prevent the snake from moving outside the game bounds

2. Movement System Extension:
   - Implement diagonal movement options
   - Add a method to calculate the snake's current direction
   - Create a method to predict the next N positions

3. Collision Detection:
   - Add a method to check if the snake will collide with itself
   - Implement a method to check if a move is legal
   - Create a method to find safe movement options

## Common Pitfalls

1. State Mutation:
   ```typescript
   // Wrong
   this._bodyCoordinates.push(newSegment);  // Directly mutates state

   // Right
   this.bodyCoordinates = [...this._bodyCoordinates, newSegment];  // Immutable update
   ```

2. Coordinate Handling:
   ```typescript
   // Wrong
   let nextHead = this.headCoordinate;  // Creates reference, not copy

   // Right
   let nextHead = { ...this.headCoordinate };  // Creates new object
   ```
# Part 3: Game Board and Canvas Rendering

## Learning Objectives
After completing this section, you will be able to:
- Work with React's useRef hook for canvas manipulation
- Handle keyboard events in React components
- Manage component lifecycle with useEffect
- Pass state and callbacks between components
- Work with HTML Canvas in React

## Introduction
The SnakeBoard component serves as the visual interface for our game, handling canvas rendering and user input. This component demonstrates important React concepts like refs, effects, and event handling.

## Implementation

Let's create `SnakeBoard.tsx`:

```typescript
import { useRef, useEffect } from "react";
import { SnakeGameEngine } from "./SnakeGame";
import "./SnakesBoardStyles.css";

// Define the props interface for type safety
interface SnakeGameBoard {
  isPlaying: boolean;                 // Controls game pause state
  setIsPlaying: React.Dispatch<React.SetStateAction<boolean>>;  // Function to update pause state
  externalScore: number;              // Current game score
  setScore: React.Dispatch<React.SetStateAction<number>>;       // Function to update score
  setIsGameOver: React.Dispatch<React.SetStateAction<boolean>>; // Function to end game
}

export default function SnakeBoard({
  isPlaying,
  setIsPlaying,
  externalScore,
  setScore,
  setIsGameOver,
}: SnakeGameBoard) {
  // Refs for canvas and rendering context
  const canvasRef = useRef<HTMLCanvasElement | null>(null);
  const context = useRef<CanvasRenderingContext2D | null>(null);

  // Ref for game engine instance
  const snakes = useRef<SnakeGameEngine | null>(null);

  // Define canvas size
  const canvasSidesLength = 500; // 500px square canvas

  // Setup effect - runs once on component mount
  useEffect(() => {
    // Validate canvas ref
    if (canvasRef.current === null) {
      throw new Error("canvasRef is not used");
    }

    // Initialize canvas dimensions
    canvasRef.current.width = canvasSidesLength;
    canvasRef.current.height = canvasSidesLength;
    
    // Get rendering context
    context.current = canvasRef.current.getContext("2d");

    if (context.current) {
      const ctx = context.current;
      
      // Initialize game engine with all necessary props
      snakes.current = new SnakeGameEngine(
        ctx,
        canvasSidesLength,
        externalScore,
        setScore,
        setIsGameOver,
        isPlaying
      );
      const snakeGame = snakes.current;

      // Setup keyboard event handlers
      window.onkeydown = (e) => {
        switch (e.key) {
          case "w":           // W key for up
          case "ArrowUp":     // Up arrow for up
            snakeGame.snake.changeMovement("to top");
            break;
          case "s":           // S key for down
          case "ArrowDown":   // Down arrow for down
            snakeGame.snake.changeMovement("to bottom");
            break;
          case "d":           // D key for right
          case "ArrowRight":  // Right arrow for right
            snakeGame.snake.changeMovement("to right");
            break;
          case "a":           // A key for left
          case "ArrowLeft":   // Left arrow for left
            snakeGame.snake.changeMovement("to left");
            break;
          case "Escape":      // Escape key to toggle pause
            setIsPlaying((prevIsPlaying) => {
              return !prevIsPlaying;
            });
            break;
          default:
            break;
        }
      };
    }

    // Cleanup function to remove refs on unmount
    return () => {
      canvasRef.current = null;
      context.current = null;
      snakes.current = null;
    };
  }, []); // Empty dependency array means this runs once on mount

  // Effect to handle game animation state changes
  useEffect(() => {
    if (snakes.current) {
      snakes.current.animate(isPlaying);
    }
  }, [isPlaying]); // Re-run when isPlaying changes

  return (
    <div>
      <canvas id="game-canvas" ref={canvasRef}></canvas>
    </div>
  );
}
```

And its associated CSS (`SnakesBoardStyles.css`):

```css
#game-canvas {
  display: block;
  outline: 10px solid #61a3ba;
  margin-inline: auto;
  margin-block: 1.5rem;
  background-color: white;
}
```

## Code Analysis

### React Hooks Usage

1. **useRef**:
   ```typescript
   const canvasRef = useRef<HTMLCanvasElement | null>(null);
   const context = useRef<CanvasRenderingContext2D | null>(null);
   const snakes = useRef<SnakeGameEngine | null>(null);
   ```
   - Used for mutable references that don't trigger re-renders
   - Maintains references to DOM elements and class instances
   - Provides type safety with TypeScript generics

2. **useEffect**:
   ```typescript
   useEffect(() => {
     // Setup code
     return () => {
       // Cleanup code
     };
   }, []);
   ```
   - Handles component lifecycle events
   - Manages side effects like event listeners
   - Provides cleanup functionality

### Event Handling

1. **Keyboard Controls**:
   ```typescript
   window.onkeydown = (e) => {
     switch (e.key) {
       case "w":
       case "ArrowUp":
         snakeGame.snake.changeMovement("to top");
         break;
       // ... other cases
     }
   };
   ```
   - Handles multiple key options for each direction
   - Updates game state through the engine
   - Includes pause functionality

2. **Animation Control**:
   ```typescript
   useEffect(() => {
     if (snakes.current) {
       snakes.current.animate(isPlaying);
     }
   }, [isPlaying]);
   ```
   - Responds to play/pause state changes
   - Manages game animation loop
   - Controlled through props

### Canvas Management

1. **Canvas Setup**:
   ```typescript
   canvasRef.current.width = canvasSidesLength;
   canvasRef.current.height = canvasSidesLength;
   context.current = canvasRef.current.getContext("2d");
   ```
   - Sets explicit dimensions
   - Obtains rendering context
   - Prepares for game rendering

## Exercises

1. Event Handling Enhancement:
   - Add touch/swipe controls for mobile devices
   - Implement WASD key alternatives
   - Add a key to instantly end the game

2. Canvas Improvements:
   - Add a grid overlay option
   - Implement a background pattern
   - Add visual effects when the snake eats food

3. Game Controls:
   - Add a speed control system
   - Implement a pause animation
   - Create a debug mode toggle

## Common Pitfalls

1. Effect Dependencies:
   ```typescript
   // Wrong
   useEffect(() => {
     // Using props or state without dependencies
   }, []); 

   // Right
   useEffect(() => {
     // Include used props/state in dependencies
   }, [isPlaying, externalScore]); 
   ```

2. Event Listener Cleanup:
   ```typescript
   // Wrong
   useEffect(() => {
     window.onkeydown = handleKeyPress;
   }, []);

   // Right
   useEffect(() => {
     window.onkeydown = handleKeyPress;
     return () => {
       window.onkeydown = null;
     };
   }, []);
   ```
# Part 4: Game Engine and Core Logic

## Learning Objectives
After completing this section, you will be able to:
- Implement a game engine using TypeScript classes
- Manage complex state transitions and game logic
- Work with Canvas rendering techniques
- Handle collision detection and boundary checking
- Implement game scoring and difficulty progression

## Introduction
The SnakeGameEngine class is the heart of our game, managing game state, rendering, and core game mechanics. This implementation shows how to structure complex game logic while maintaining clean separation of concerns. SnakeGameEngine can be found in `SnakeGame.ts`

```typescript
import Snake from "./Snake";

// Define the possible cell states in the game grid
type Cell = "snake" | "food" | null;

// Interface for coordinate positions
export interface Coordinate {
  row: number;
  col: number;
}

export class SnakeGameEngine {
  // Private instance variables for game state
  private context: CanvasRenderingContext2D;      // Canvas context for rendering
  private boardSidesLength: number;               // Size of the game board
  private numOfRowsAndCols: number;               // Grid dimensions
  private _gameBoard: Cell[][];                   // Game board state matrix
  private _foodCoordinate: Coordinate;            // Current food position
  private readonly staggerFrame: number;          // Controls game speed
  private currentFrameCount: number;              // Current frame counter

  // Score and game state management
  private externalScore: number;                  // Current game score
  private setScore: React.Dispatch<React.SetStateAction<number>>;
  private setIsGameOver: React.Dispatch<React.SetStateAction<boolean>>;
  private internalPlayState: boolean;             // Playing/paused state

  // Snake instance
  snake: Snake;                                   // The player's snake

  constructor(
    context: CanvasRenderingContext2D,
    boardSidesLength: number,
    externalScore: number,
    setScore: React.Dispatch<React.SetStateAction<number>>,
    setIsGameOver: React.Dispatch<React.SetStateAction<boolean>>,
    isPlaying: boolean
  ) {
    // Initialize rendering context and board dimensions
    this.context = context;
    this.boardSidesLength = boardSidesLength;
    
    // Create new snake instance
    this.snake = new Snake();
    
    // Initialize food position (invalid position triggers random placement)
    this._foodCoordinate = {
      row: -1,
      col: -1,
    };

    // Set up game board configuration
    this.numOfRowsAndCols = 26;                 // 26x26 grid
    this._gameBoard = [];                       // Empty game board initially
    
    // Set up scoring system
    this.externalScore = externalScore;
    this.setScore = setScore;
    this.setIsGameOver = setIsGameOver;

    // Initialize animation control
    this.currentFrameCount = 0;
    this.staggerFrame = 8;                      // Update every 8 frames
    
    // Set initial play state
    this.internalPlayState = isPlaying;
  }

  // Calculate current score based on snake length
  get score() {
    if (this.snake.length === 0) {
      return 0;
    }
    return this.snake.length * 10 - this.snake.defaultlength * 10;
  }

  // Initialize or get current game board
  private get gameBoard(): Cell[][] {
    if (this._gameBoard.length === 0) {
      // Create empty game board if not initialized
      const nRows = this.numOfRowsAndCols;
      const nCols = this.numOfRowsAndCols;

      for (let i = 0; i < nRows; i++) {
        this._gameBoard.push(Array.from(Array(nCols)).fill(null));
      }
    }

    return this._gameBoard;
  }

  // Set new game board state
  private set gameBoard(newGameBoard: Cell[][]) {
    this._gameBoard = newGameBoard;
  }

  // Get current food position or generate new one
  private get foodCoordinate() {
    // Helper function to check if food position overlaps with snake
    const foodCoordInSnakeCoords = (foodRow: number, foodCol: number) => {
      const match = this.snake.bodyCoordinates.find((snakeCoord) => {
        return snakeCoord.col === foodCol && snakeCoord.row === foodRow;
      });
      return match !== undefined;
    };

    // Generate new food position if needed
    if (this._foodCoordinate.row < 0 || this._foodCoordinate.col < 0) {
      let randRow = Math.floor(Math.random() * this.numOfRowsAndCols);
      let randCol = Math.floor(Math.random() * this.numOfRowsAndCols);

      // Ensure food doesn't spawn on snake
      while (foodCoordInSnakeCoords(randRow, randCol)) {
        randRow = Math.floor(Math.random() * this.numOfRowsAndCols);
        randCol = Math.floor(Math.random() * this.numOfRowsAndCols);
      }

      this._foodCoordinate = {
        row: randRow,
        col: randCol,
      };
    }

    return this._foodCoordinate;
  }

  // Set new food position
  private set foodCoordinate(newCoord: Coordinate) {
    // Helper function to check if food position overlaps with snake
    const foodCoordInSnakeCoords = (foodRow: number, foodCol: number) => {
      const match = this.snake.bodyCoordinates.find((snakeCoord) => {
        return snakeCoord.col === foodCol && snakeCoord.row === foodRow;
      });
      return match !== undefined;
    };

    // Generate random position if invalid coordinates provided
    if (newCoord.row < 0 || newCoord.col < 0) {
      let randRow = Math.floor(Math.random() * this.numOfRowsAndCols);
      let randCol = Math.floor(Math.random() * this.numOfRowsAndCols);

      // Ensure food doesn't spawn on snake
      while (foodCoordInSnakeCoords(randRow, randCol)) {
        randRow = Math.floor(Math.random() * this.numOfRowsAndCols);
        randCol = Math.floor(Math.random() * this.numOfRowsAndCols);
      }

      this._foodCoordinate = {
        row: randRow,
        col: randCol,
      };
    } else {
      this._foodCoordinate = newCoord;
    }
  }

  // Render the game grid
  private generateGrid() {
    // Calculate cell dimensions
    const cellWidth = this.boardSidesLength / this.numOfRowsAndCols;
    const cellHeight = this.boardSidesLength / this.numOfRowsAndCols;

    // Draw each cell
    this.gameBoard.forEach((row, rowIndex) => {
      row.forEach((cell, colIndex) => {
        // Set cell color based on content
        switch (cell) {
          case "snake":
            this.context.fillStyle = "#A2C579";  // Green for snake
            break;
          case "food":
            this.context.fillStyle = "salmon";    // Salmon for food
            break;
          case null:
            this.context.fillStyle = "white";     // White for empty cells
            break;
        }
        // Draw the cell
        this.context.fillRect(
          colIndex * cellWidth,
          rowIndex * cellHeight,
          cellWidth,
          cellHeight
        );
      });
    });
  }

  // Update food position on the board
  private setFoodOnBoard() {
    // Reset food position if snake just ate
    if (this.snake.justAte) {
      this.foodCoordinate = {
        row: -1,
        col: -1,
      };
    }

    // Place food on board
    this.gameBoard[this.foodCoordinate.row][this.foodCoordinate.col] = "food";
  }

  // Update snake position on the board
  private setSnakeOnBoard() {
    // Clear board and add snake positions
    const newBoard = this.gameBoard.map((row) => row.fill(null));
    this.snake.bodyCoordinates.forEach((snakeCoord) => {
      newBoard[snakeCoord.row][snakeCoord.col] = "snake";
    });
    this.gameBoard = newBoard;
  }

  // Update and render game state
  private renderBoard() {
    this.setSnakeOnBoard();
    this.setFoodOnBoard();
    this.generateGrid();
  }

  // Check if snake has hit the boundaries
  private snakeIsOutOfBounds() {
    const snakeHead = this.snake.headCoordinate;
    const boundingArea = {
      min: 0,
      max: this.numOfRowsAndCols - 1,
    };
    
    // Check if snake head is outside game bounds
    const rowOutOfBounds =
      snakeHead.row > boundingArea.max || snakeHead.row < boundingArea.min;
    const columnOutOfBounds =
      snakeHead.col > boundingArea.max || snakeHead.col < boundingArea.min;

    return rowOutOfBounds || columnOutOfBounds;
  }

  // Check if snake has collided with itself
  private snakeHitsBody() {
    const snakeBody = this.snake.bodyCoordinates.slice(
      0,
      this.snake.length - 1
    );
    const snakeHead = this.snake.headCoordinate;
    
    // Check if head position matches any body position
    const match = snakeBody.find((bodyCoord) => {
      const matchingRow = bodyCoord.row === snakeHead.row;
      const matchingCol = bodyCoord.col === snakeHead.col;
      return matchingRow && matchingCol;
    });

    return match !== undefined;
  }

  // Check for game over conditions
  private isGameOver() {
    return this.snakeHitsBody() || this.snakeIsOutOfBounds();
  }

  // Main game animation loop
  animate(isPlaying: boolean) {
    this.internalPlayState = isPlaying;

    // Control update frequency
    if (this.currentFrameCount < this.staggerFrame) {
      this.currentFrameCount++;
    } else {
      this.currentFrameCount = 0;

      // Update score if needed
      if (this.externalScore !== this.score) {
        this.setScore(this.score);
      }

      // Check for game over
      if (this.isGameOver()) {
        this.setIsGameOver(true);
        return;
      }

      // Clear canvas and update game state
      this.context.clearRect(
        0,
        0,
        this.boardSidesLength,
        this.boardSidesLength
      );
      this.renderBoard();
      this.snake.move(this.foodCoordinate);
    }

    // Continue animation if game is playing
    this.internalPlayState &&
      requestAnimationFrame(() => this.animate(this.internalPlayState));
  }
}
```

## Code Analysis

### Game State Management

1. **Board State**:
   ```typescript
   private _gameBoard: Cell[][];
   ```
   - Uses a 2D array to track game state
   - Each cell can be snake, food, or empty
   - Updated each frame

2. **Score System**:
   ```typescript
   get score() {
     if (this.snake.length === 0) {
       return 0;
     }
     return this.snake.length * 10 - this.snake.defaultlength * 10;
   }
   ```
   - Calculates score based on snake length
   - Subtracts initial length from calculation
   - Updates external score state

### Collision Detection

1. **Boundary Checking**:
   ```typescript
   private snakeIsOutOfBounds() {
     const snakeHead = this.snake.headCoordinate;
     const boundingArea = {
       min: 0,
       max: this.numOfRowsAndCols - 1,
     };
     // ... boundary checks
   }
   ```
   - Checks snake position against board boundaries
   - Uses head position for collision detection

2. **Self Collision**:
   ```typescript
   private snakeHitsBody() {
     const snakeBody = this.snake.bodyCoordinates.slice(
       0,
       this.snake.length - 1
     );
     // ... collision detection
   }
   ```
   - Checks if snake head hits its own body
   - Excludes head from body check

### Animation System

1. **Frame Control**:
   ```typescript
   animate(isPlaying: boolean) {
     if (this.currentFrameCount < this.staggerFrame) {
       this.currentFrameCount++;
     } else {
       // Update game state
     }
   }
   ```
   - Controls game speed through frame counting
   - Allows for speed adjustments

## Exercises

1. Game Enhancement:
   - Add difficulty levels that affect game speed
   - Implement power-ups that appear randomly
   - Add obstacles on the game board

2. Scoring System:
   - Create a combo system for quick food collection
   - Add time-based score multipliers
   - Implement different food types worth different points

3. Visual Improvements:
   - Add grid lines to the game board
   - Implement snake color changes based on length
   - Add visual effects when collecting food

## Common Pitfalls

1. State Updates:
   ```typescript
   // Wrong
   this.gameBoard[row][col] = "snake";  // Direct mutation

   // Right
   const newBoard = this.gameBoard.map(row => [...row]);
   newBoard[row][col] = "snake";
   this.gameBoard = newBoard;
   ```

2. Animation Loop:
   ```typescript
   // Wrong
   setInterval(() => this.animate(), 1000 / 60);

   // Right
   requestAnimationFrame(() => this.animate(this.internalPlayState));
   ```
# Part 5: Modal Components and Game State Feedback

## Learning Objectives
After completing this section, you will be able to:
- Create reusable modal components in React
- Manage game state transitions
- Handle conditional rendering
- Work with localStorage for persistent data
- Implement click handlers for modal interactions

## Introduction
Modal components provide crucial user feedback for game states like pausing and game over. This section demonstrates how to create effective modal interfaces while managing game state transitions.

## Implementation

First, let's create the GameOverModal component (`GameOverModal.tsx`):

```typescript
import { HIGH_SCORE_KEY } from "./SnakesGame";

// Define props interface for type safety
interface GameOverModal {
  finalScore: number;                                              // Final score to display
  setIsGameOver: React.Dispatch<React.SetStateAction<boolean>>;    // Function to update game over state
  setIsPlaying: React.Dispatch<React.SetStateAction<boolean>>;     // Function to update playing state
  setJustStarted: React.Dispatch<React.SetStateAction<boolean>>;   // Function to reset game state
  setScore: React.Dispatch<React.SetStateAction<number>>;          // Function to reset score
}

export default function GameOverModal({
  finalScore,
  setIsGameOver,
  setIsPlaying,
  setJustStarted,
  setScore,
}: GameOverModal) {
  // Handler to reset game state when modal is clicked
  const handleGameReset = () => {
    setIsGameOver(false);    // Clear game over state
    setIsPlaying(true);      // Start new game
    setJustStarted(true);    // Reset to initial state
    setScore(0);             // Reset score to 0
  };

  // Get and check high score
  const currentHighScore = Number(localStorage.getItem(HIGH_SCORE_KEY));
  const highScoreBeaten = finalScore > currentHighScore;
  
  // Update high score if beaten
  if (highScoreBeaten) {
    localStorage.setItem(HIGH_SCORE_KEY, finalScore.toString());
  }

  return (
    <div id="game-over-modal-container" onClick={handleGameReset}>
      <div id="game-over-modal">
        <h2>Game Over</h2>
        <p className="final-score">
          Your Final Score: <span>{finalScore}</span>
        </p>
        {/* Show congratulations message if high score was beaten */}
        {highScoreBeaten && finalScore > 0 && (
          <p className="congratulate">🏆 You beat the high score! 🏆</p>
        )}
        <p className="click-dir">(Click anywhere to continue)</p>
      </div>
    </div>
  );
}
```

Next, let's create the PausedModal component (`PausedModal.tsx`):

```typescript
// Define props interface for type safety
interface PausedModalProps {
  setIsPlaying: React.Dispatch<React.SetStateAction<boolean>>;  // Function to toggle play state
}

export default function PausedModal({ setIsPlaying }: PausedModalProps) {
  return (
    <div
      id="paused-modal-container"
      // Toggle play state when clicked
      onClick={() => setIsPlaying((prevIsPlaying) => !prevIsPlaying)}
    >
      <div id="paused-modal">
        <h2>Paused</h2>
        <p className="click-dir">(Click anywhere to continue)</p>
      </div>
    </div>
  );
}
```

And the associated CSS for both modals (`styles.css`):

```css
/* Game Over Modal Styles */
#game-over-modal-container {
  position: fixed;
  inset: 0;                          /* Cover entire viewport */
  outline: 1px solid red;
  background-color: #a2c579;
  cursor: pointer;
}

#game-over-modal {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);   /* Center modal */
  background-color: white;
  width: 700px;
  height: 300px;
  display: grid;
  place-content: center;
  text-align: center;
  border-radius: 10px;
  box-shadow: 0 0 10px 5px black, 0 0 100px 10px black;
}

#game-over-modal > h2 {
  font-size: 4em;
}

.final-score {
  font-size: 1.3em;
}

.final-score > span {
  font-weight: 900;
  font-size: 2rem;
}

.congratulate {
  margin-block: 0.5rem;
  font-size: 1.5rem;
  background-color: #61a3ba;
  color: white;
  padding-inline: 0.5rem;
  font-weight: 900;
  border-radius: 1rem;
}

/* Paused Modal Styles */
#paused-modal-container {
  position: fixed;
  inset: 0;
  background-color: hsla(0, 0%, 10%, 0.7);  /* Semi-transparent overlay */
  cursor: pointer;
}

#paused-modal {
  width: 500px;
  height: 300px;
  background-color: #61a3ba;
  color: white;
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  display: grid;
  place-content: center;
  border-radius: 1rem;
  text-align: center;
}

#paused-modal > h2 {
  font-size: 3rem;
}

#paused-modal > .click-dir {
  color: white;
}

.click-dir {
  color: hsl(0, 0%, 30%);
  font-style: italic;
  font-size: 1.3rem;
}
```

## Code Analysis

### State Management

1. **Game Reset Logic**:
   ```typescript
   const handleGameReset = () => {
     setIsGameOver(false);    // Clear game over state
     setIsPlaying(true);      // Start new game
     setJustStarted(true);    // Reset to initial state
     setScore(0);             // Reset score
   };
   ```
   - Resets multiple state variables
   - Ensures clean game state for new game
   - Called on modal click

2. **High Score Management**:
   ```typescript
   const currentHighScore = Number(localStorage.getItem(HIGH_SCORE_KEY));
   const highScoreBeaten = finalScore > currentHighScore;
   if (highScoreBeaten) {
     localStorage.setItem(HIGH_SCORE_KEY, finalScore.toString());
   }
   ```
   - Uses localStorage for persistence
   - Converts between string and number
   - Updates only when beaten

### Modal Design Patterns

1. **Full Screen Overlay**:
   ```css
   #game-over-modal-container {
     position: fixed;
     inset: 0;
     /* ... */
   }
   ```
   - Covers entire viewport
   - Prevents interaction with game
   - Provides visual feedback

2. **Centered Content**:
   ```css
   #game-over-modal {
     position: absolute;
     top: 50%;
     left: 50%;
     transform: translate(-50%, -50%);
     /* ... */
   }
   ```
   - Centers modal content
   - Maintains responsive positioning
   - Uses CSS transform for smooth rendering

## Exercises

1. Modal Enhancement:
   - Add animation for modal appearance/disappearance
   - Implement keyboard controls for modal dismissal
   - Add a replay button that shows the last game

2. High Score Features:
   - Add a high score list with dates
   - Implement a name entry system
   - Add social sharing buttons

3. State Management:
   - Add a difficulty selector in the pause menu
   - Create a settings modal
   - Implement a statistics tracking system

## Common Pitfalls

1. State Updates in Modals:
   ```typescript
   // Wrong
   onClick={() => {
     setIsPlaying(true);
     setScore(0);
   }}

   // Right
   onClick={handleGameReset}  // Use a function that handles all state updates
   ```

2. Modal Styling:
   ```css
   /* Wrong */
   #game-over-modal {
     top: 200px;     /* Fixed positioning */
     left: 300px;
   }

   /* Right */
   #game-over-modal {
     top: 50%;       /* Responsive positioning */
     left: 50%;
     transform: translate(-50%, -50%);
   }
   ```

## Next Steps
Now that we've completed all components, try putting everything together and testing the game.

## Possible Feature Adds

1. Power-Up System
Description: Introduce special items that temporarily enhance the snake's abilities - for example, temporary invincibility, score multipliers, or speed boosts that appear randomly on the board.

Narrative: Start by considering how we can extend our existing Cell type in SnakeGame.ts. Currently, cells can be "snake", "food", or null. We'll want to add power-up types and then create new visual and behavioral effects for when the snake collects them.

First steps:
- Modify the Cell type to include power-ups: `type Cell = "snake" | "food" | "power-speed" | "power-invincible" | "power-score" | null`
- Create a PowerUp class that manages duration and effects of active power-ups
- Add power-up rendering logic in the generateGrid method using distinct colors/shapes

2. Progressive Difficulty
Description: As the player's score increases, gradually make the game more challenging by adding obstacles, increasing speed, or making food appear in more difficult locations.

Narrative: This builds on our existing SnakeGameEngine class. We'll want to create a difficulty scaling system that responds to the player's score, making the game increasingly challenging but fair.

First steps:
- Add a calculateDifficulty method to SnakeGameEngine that returns a difficulty multiplier based on score
- Modify the staggerFrame property to decrease (speed up) based on difficulty
- Implement logic to make food spawn preferentially in challenging locations at higher difficulties

3. Achievement System
Description: Create unlockable achievements for various milestones (score thresholds, survival time, power-up usage) that persist across sessions using localStorage.

Narrative: We'll build upon our existing localStorage implementation for high scores to create a more comprehensive achievement tracking system. This teaches important concepts about state persistence and user engagement.

First steps:
- Create an Achievement interface: `interface Achievement { id: string; name: string; description: string; unlocked: boolean; }`
- Add an AchievementManager class to handle checking and unlocking achievements
- Implement localStorage persistence for achievement progress

4. Multiplayer Mode
Description: Allow two players to control different snakes on the same board using different key sets (WASD and arrow keys).

Narrative: This will teach important concepts about managing multiple game entities and handling concurrent inputs. We'll need to modify our existing Snake class to support multiple instances.

First steps:
- Create a second Snake instance with different starting position and controls
- Modify collision detection to handle snake-to-snake interactions
- Update the score display to show both players' scores

5. Animation Effects
Description: Add smooth transitions and visual effects for snake movement, food collection, and power-ups using CSS animations and canvas techniques.

Narrative: We can enhance the visual appeal by adding animations. This is a great way to learn about combining CSS animations with canvas rendering.

First steps:
- Add a particle system class for food collection effects
- Implement snake segment transition animations
- Create a pulsing effect for power-ups

6. Sound System
Description: Add sound effects and background music with volume controls, using the Web Audio API for an immersive experience.

Narrative: This introduces students to audio programming in web applications while enhancing the game experience. We'll create a sound manager that handles all audio operations.

First steps:
- Create an AudioManager class that loads and caches sound effects
- Add basic sound effects for movement, food collection, and game over
- Implement a volume control UI component

7. Replay System
Description: Record game moves and allow players to replay their best (or worst) games, with ability to pause and rewind.

Narrative: This teaches important concepts about state management and game serialization. We'll need to track and store all game actions for playback.

First steps:
- Create a GameAction interface: `interface GameAction { type: "move" | "eat" | "die"; timestamp: number; state: GameState }`
- Implement a GameRecorder class that stores game actions
- Add replay controls UI with play/pause/rewind functionality

Remember, students, these features build upon the core concepts you've learned in the main tutorial. Each one introduces new programming patterns and React concepts. I encourage you to attempt them in order of complexity - perhaps start with the Animation Effects or Progressive Difficulty systems before tackling more complex features like the Replay System or Multiplayer Mode.

The beauty of these enhancements is that they help you understand how real-world games are built, layer by layer. Don't hesitate to reach out with questions as you implement these features. What interests you most about these potential enhancements?

## Final Integration

To complete the lab, ensure all components are properly exported and imported:

1. Check all imports in each file
2. Verify state management flow
3. Test all game states:
   - Initial state
   - Playing state
   - Paused state
   - Game over state
4. Verify high score persistence
5. Test keyboard and mouse controls

Remember that modal components play a crucial role in user experience and game flow. They should be both functional and visually appealing while maintaining good performance and accessibility standards.


**Disclaimer:** This lab material was developed in collaboration with Anthropic's Claude (version 3.5) in November 2024. 
The original tutorial concept is based on Menard Maranan's article ["I built a Snake Game in React"](https://dev.to/menard_codes/i-built-a-snake-game-in-react-48b6), expanded and modified through AI-assisted curriculum development.