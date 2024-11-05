# Advanced React Concepts Through Game Development Lab

## Table of Contents
1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Part 1: Foundation and State Management](#part-1-foundation-and-state-management)
   - [Basic Setup](#11-basic-setup)
   - [Understanding Core Dependencies](#12-understanding-core-dependencies)
   - [State Management](#13-state-management)
4. [Part 2: Event Handling and Custom Hooks](#part-2-event-handling-and-custom-hooks)
5. [Part 3: React Router Integration](#part-3-react-router-integration)
6. [Part 4: Advanced Concepts and Integration](#part-4-advanced-concepts-and-integration)
7. [Lab Exercises](#lab-exercises)
8. [Bonus Challenges](#bonus-challenges)
9. [Assessment Criteria](#assessment-criteria)
10. [Resources](#resources)

## Overview
In this lab, you'll build and enhance a Snake game while learning advanced React concepts. The base game implementation is based on Tamas Szikszai's excellent tutorial ["Building Snake with React Native Game Engine"](https://medium.com/@tamasszikszai/building-snake-with-react-native-game-engine-bbc8abfdebda). We'll use this foundation to explore and implement advanced React patterns and best practices.

This lab extends the original tutorial by diving deep into:
- Modern React state management approaches
- Advanced event handling patterns
- Custom hooks development
- Routing and navigation
- Component lifecycle management
- Performance optimization techniques

## Prerequisites
- Basic understanding of React and JavaScript
- Node.js and npm installed
- Familiarity with terminal/command line
- Code editor of choice

## Part 1: Foundation and State Management

### 1.1 Basic Setup

First, let's create our project and install the necessary dependencies:

```bash
# Create a new React project
npx create-react-app react-snake-game
cd react-snake-game

# Install required dependencies
npm install react-native-game-engine react-router-dom
```

### 1.2 Understanding Core Dependencies

#### React Native Game Engine
The react-native-game-engine library provides a game loop and entity-component system for building games. Let's explore its key concepts:

```javascript
// src/components/GameEngine.js
import { GameEngine } from 'react-native-game-engine';

// The GameEngine component expects:
// 1. entities: An object containing all game objects
// 2. systems: An array of functions that update game state
// 3. running: A boolean to control the game loop

// Example basic setup
const entities = {
    head: {
        position: [0, 0],
        renderer: <Head />  // A React component
    }
};

const systems = [
    (entities, { time, dispatch }) => {
        // This function runs every frame
        // Update game state here
        return entities;
    }
];

// Usage in your game component
function Game() {
    return (
        <GameEngine
            systems={systems}    // Array of system functions
            entities={entities}  // Object containing game entities
            running={true}      // Controls game loop
            onEvent={(e) => {   // Handle game events
                console.log(e);
            }}
        />
    );
}
```

Key Concepts:
1. Entities: Game objects with properties and a renderer
2. Systems: Functions that update game state each frame
3. Events: Communication between the game and React components

#### React Router DOM
React Router enables navigation between different views in our application. Here's how it works:

```javascript
// src/App.js
import { 
    BrowserRouter as Router,
    Route,
    Switch,
    Link,
    useHistory,
    useLocation
} from 'react-router-dom';

// Basic router setup with game-specific routes
function App() {
    return (
        // Router wrapper provides routing context
        <Router>
            {/* Navigation menu */}
            <nav>
                {/* Link components create clickable navigation */}
                <Link to="/">Home</Link>
                <Link to="/game">Play Game</Link>
            </nav>

            {/* Switch ensures only one route renders at a time */}
            <Switch>
                {/* Route components define URL paths and their components */}
                <Route exact path="/" component={Home} />
                <Route path="/game" component={Game} />
                {/* Example of a route with parameters */}
                <Route path="/leaderboard/:difficulty" component={Leaderboard} />
            </Switch>
        </Router>
    );
}

// Example of a component using router features
function Game() {
    // useHistory hook provides programmatic navigation
    const history = useHistory();
    // useLocation hook gives access to current URL info
    const location = useLocation();

    const handleGameOver = () => {
        // Navigate to game over screen
        history.push('/game-over');
    };

    return (
        <div>
            {/* Game content */}
        </div>
    );
}
```

Key Concepts:
1. Router Context: Wraps your app to enable routing
2. Routes: Define URL paths and their corresponding components
3. Navigation: Both declarative (Link) and programmatic (useHistory)
4. URL Parameters: Dynamic routing based on URL values

### 1.3 State Management

#### Exercise 1: Converting Function Components to Class Components

Create a new file `src/components/Head.js`:

```javascript
// src/components/Head.js

import React from 'react';
import { View } from 'react-native';

// Original Functional Component
// This simple component renders the snake's head at a given position
const HeadFunctional = ({ position, size }) => {
    return (
        <View style={{
            width: size,
            height: size,
            backgroundColor: 'red',
            position: 'absolute',
            left: position[0] * size,  // Calculate X position
            top: position[1] * size    // Calculate Y position
        }} />
    );
};

// Converting to Class Component to demonstrate state management
// This version adds position tracking functionality
class Head extends React.Component {
    // Initialize state in constructor
    constructor(props) {
        super(props);
        this.state = {
            // Track previous position for animation purposes
            lastPosition: props.position,
            // Track movement history
            positionHistory: [props.position]
        };
    }

    // Lifecycle method to update state when props change
    componentDidUpdate(prevProps) {
        // Only update if position has changed
        if (prevProps.position !== this.props.position) {
            this.setState(prevState => ({
                lastPosition: prevProps.position,
                // Keep track of last 5 positions
                positionHistory: [
                    this.props.position,
                    ...prevState.positionHistory
                ].slice(0, 5)
            }));
        }
    }

    render() {
        const { position, size } = this.props;
        
        return (
            <View style={{
                width: size,
                height: size,
                backgroundColor: 'red',
                position: 'absolute',
                left: position[0] * size,
                top: position[1] * size,
                // Add transition for smooth movement
                transition: 'all 0.1s ease-in-out'
            }} />
        );
    }
}

export default Head;
```

After implementing this component, you can use it in your game like this:

```javascript
// src/components/Game.js
import Head from './Head';

// Inside your game component:
<Head 
    position={[10, 10]}  // Starting position
    size={20}           // Size in pixels
/>
```

What we've learned:
- Class components maintain their own state using this.state
- Constructor initializes state and binds methods
- componentDidUpdate handles prop changes
- State updates are merged, not replaced
- Class components provide lifecycle methods

#### Exercise 2: Implementing useState Hook

Create a new file `src/components/GameScore.js`:

```javascript
// src/components/GameScore.js

import React, { useState, useEffect } from 'react';

const GameScore = ({ onScoreChange }) => {
    // Initialize state using useState hook
    const [score, setScore] = useState(0);
    const [highScore, setHighScore] = useState(
        // Initialize from localStorage if available
        parseInt(localStorage.getItem('highScore')) || 0
    );
    
    // Track combo multiplier for bonus points
    const [comboMultiplier, setComboMultiplier] = useState(1);
    
    // Timer for combo system
    const [lastScoreTime, setLastScoreTime] = useState(Date.now());

    // Effect to handle high score updates
    useEffect(() => {
        // Update high score if current score is higher
        if (score > highScore) {
            setHighScore(score);
            // Store in localStorage for persistence
            localStorage.setItem('highScore', score.toString());
        }
        
        // Notify parent component of score changes
        onScoreChange?.(score);
    }, [score, highScore, onScoreChange]);

    // Effect to handle combo multiplier decay
    useEffect(() => {
        const comboTimer = setInterval(() => {
            // Reset combo if no points scored recently
            if (Date.now() - lastScoreTime > 3000) {
                setComboMultiplier(1);
            }
        }, 1000);

        // Cleanup timer on component unmount
        return () => clearInterval(comboTimer);
    }, [lastScoreTime]);

    // Function to add points with combo system
    const addPoints = (basePoints) => {
        const now = Date.now();
        
        // Update combo multiplier based on timing
        if (now - lastScoreTime < 1500) {
            setComboMultiplier(prev => Math.min(prev + 0.5, 4));
        } else {
            setComboMultiplier(1);
        }
        
        // Calculate final points with combo
        const points = Math.floor(basePoints * comboMultiplier);
        
        // Update score and timestamp
        setScore(prev => prev + points);
        setLastScoreTime(now);
    };

    return (
        <div className="score-board">
            <h2>Current Score: {score}</h2>
            <h3>High Score: {highScore}</h3>
            <div className="combo-display">
                {comboMultiplier > 1 && (
                    <span>Combo: x{comboMultiplier.toFixed(1)}</span>
                )}
            </div>
        </div>
    );
};

export default GameScore;
```

To use this component in your game:

```javascript
// src/components/Game.js
import GameScore from './GameScore';

function Game() {
    const handleScoreChange = (newScore) => {
        console.log('Score updated:', newScore);
    };

    return (
        <div>
            <GameScore onScoreChange={handleScoreChange} />
            {/* Other game components */}
        </div>
    );
}
```
## Part 2: Event Handling and Custom Hooks

### 2.1 Enhanced Event Handling

In a game, handling user input effectively is crucial. We'll implement multiple input methods and create a flexible control system.

```javascript

// src/hooks/useKeyboardControls.js
import { useEffect, useCallback } from 'react';

const useKeyboardControls = (onDirectionChange) => {
    // useCallback "memoizes" (caches) this function between renders
    // Without memoization, a new function would be created on every render,
    // potentially causing unnecessary re-renders of child components
    // and recreation of event listeners
    const handleKeyPress = useCallback((event) => {
        // Prevent default arrow key behavior (scrolling the page)
        // This ensures game controls don't interfere with page navigation
        // and provides a better gaming experience
        if (event.key.startsWith('Arrow')) {
            event.preventDefault();
        }

        // Key mapping structure:
        // This can be expanded by:
        // 1. Adding more cases for additional keys
        // 2. Supporting different key configurations
        // 3. Adding alternate control schemes
        // Example: case 'Space': for pause/resume
        switch(event.key) {
            case 'ArrowUp':
            case 'w':    // WASD control scheme
            case 'W':
                onDirectionChange({ x: 0, y: -1 });
                break;
            // ... rest of the cases
        }
    }, [onDirectionChange]);
case 'ArrowDown':
            case 's':
            case 'S':
                onDirectionChange({ x: 0, y: 1 });
                break;
            case 'ArrowLeft':
            case 'a':
            case 'A':
                onDirectionChange({ x: -1, y: 0 });
                break;
            case 'ArrowRight':
            case 'd':
            case 'D':
                onDirectionChange({ x: 1, y: 0 });
                break;
            default:
                break; }
    }, [onDirectionChange]); // Only recreate if onDirectionChange changes
    // Set up and clean up event listeners
    useEffect(() => {
        window.addEventListener('keydown', handleKeyPress);
        // Cleanup to prevent memory leaks
        return () => window.removeEventListener('keydown', handleKeyPress);
    }, [handleKeyPress]);
};

export default useKeyboardControls;
```

```javascript
// src/components/TouchControls.js
const TouchControls = ({ onDirectionChange }) => {
    // Detailed style explanations
    const buttonStyle = {
        width: '60px',          // Fixed width for consistent button size
        height: '60px',         // Square shape for visual balance
        borderRadius: '30px',   // Circular buttons (half of width/height)
        backgroundColor: '#4CAF50',  // Green color for visibility
        border: 'none',         // Remove default button border
        color: 'white',         // Text color for contrast
        fontSize: '24px',       // Large, readable arrow symbols
        touchAction: 'manipulation', // Optimize touch behavior, prevent zooming
        userSelect: 'none',     // Prevent text selection while touching
        margin: '5px',          // Space between buttons
        display: 'flex',        // Enable flexbox for centering
        alignItems: 'center',   // Center content vertically
        justifyContent: 'center', // Center content horizontally
        boxShadow: '0 4px 8px rgba(0,0,0,0.1)',  // Subtle 3D effect
        transition: 'transform 0.1s ease-in-out'   // Smooth press animation
    };

    // Container styles with detailed grid layout
    return (
        <div style={{
            position: 'absolute',   // Position relative to viewport
            bottom: '20px',         // Distance from bottom
            left: '50%',            // Center horizontally
            transform: 'translateX(-50%)',  // Perfect centering
            display: 'grid',        // Grid layout for button positioning
            gridTemplateAreas: `    // Define D-pad layout
                '. up .'            // Empty space, up button, empty space
                'left . right'      // Left button, empty space, right button
                '. down .'          // Empty space, down button, empty space
            `,
            gap: '10px',           // Space between grid cells
            padding: '10px'         // Padding around entire control pad
        }}>
            {/* ... buttons implementation */}
        </div>
    );
};
```

### 2.2 Custom Hooks Development

#### Understanding Custom Hooks

Custom hooks are a powerful feature in React that allows you to:
1. Extract component logic into reusable functions
2. Share stateful logic between components
3. Create cleaner, more maintainable code

Custom hooks are JavaScript functions that:
- Must start with the word "use" (e.g., useGameState)
- Can call other hooks (useState, useEffect, etc.)
- Can maintain their own state
- Can share logic between multiple components

Here's a progression of how we build custom hooks:

1. Basic Hook Structure:
```javascript
// Basic custom hook template
const useCustomHook = (initialValue) => {
    // State management
    const [state, setState] = useState(initialValue);
    
    // Side effects
    useEffect(() => {
        // Effect logic
    }, [/* dependencies */]);
    
    // Custom functions
    const updateState = () => {
        // Update logic
    };
    
    // Return values and functions
    return {
        state,
        updateState
    };
};
```

2. Adding Functionality:
```javascript
// Enhanced hook with specific functionality
const useCounter = (initialValue = 0) => {
    const [count, setCount] = useState(initialValue);
    
    const increment = () => setCount(prev => prev + 1);
    const decrement = () => setCount(prev => prev - 1);
    const reset = () => setCount(initialValue);
    
    return { count, increment, decrement, reset };
};
```

3. Combining Multiple Hooks:
```javascript
// Complex hook combining multiple pieces of functionality
const useGameFeature = () => {
    const { count, increment } = useCounter(0);
    const [isActive, setIsActive] = useState(false);
    
    useEffect(() => {
        // Connect counter and active state
        if (isActive) {
            increment();
        }
    }, [isActive, increment]);
    
    return { count, isActive, setIsActive };
};
```

Now, let's create our game-specific hooks:

```javascript
// src/hooks/useGameState.js
const useGameState = (initialConfig = {}) => {
    // Game state with detailed structure
    const [gameState, setGameState] = useState({
        status: 'READY',  // Game status FSM (Finite State Machine)
        score: 0,        // Current game score
        speed: initialConfig.speed || 1,  // Game speed (configurable)
        grid: initialConfig.grid || {     // Game board dimensions
            width: 20,
            height: 20
        },
        snake: {         // Snake properties
            head: [10, 10],  // Starting position
            tail: [],        // Array of tail segments
            direction: { x: 1, y: 0 }  // Initial direction (right)
        },
        food: [15, 15]  // Food position
    });

```


    // History for undo feature - store last 10 states
    const [history, setHistory] = useState([]);
    
    // Memoized state updaters
    const updateScore = useCallback((newScore) => {
        setGameState(prev => ({
            ...prev,
            score: newScore
        }));
    }, []);

    const updateSnake = useCallback((newHead, newTail) => {
        setGameState(prev => {
            const newState = {
                ...prev,
                snake: {
                    ...prev.snake,
                    head: newHead,
                    tail: newTail
                }
            };
            
            // Add to history
            setHistory(prevHistory => [
                ...prevHistory.slice(-9),
                { ...prev }
            ]);
            
            return newState;
        });
    }, []);

    // Game status management
    const startGame = useCallback(() => {
        setGameState(prev => ({
            ...prev,
            status: 'PLAYING'
        }));
    }, []);

    const pauseGame = useCallback(() => {
        setGameState(prev => ({
            ...prev,
            status: 'PAUSED'
        }));
    }, []);

    const endGame = useCallback(() => {
        setGameState(prev => ({
            ...prev,
            status: 'GAME_OVER'
        }));
    }, []);

    // Undo last move (if possible)
    const undoMove = useCallback(() => {
        if (history.length > 0) {
            const lastState = history[history.length - 1];
            setGameState(lastState);
            setHistory(prev => prev.slice(0, -1));
            return true;
        }
        return false;
    }, [history]);

    // Collision detection
    const checkCollision = useCallback(() => {
        const head = gameState.snake.head;
        const grid = gameState.grid;

        // Check wall collision
        if (head[0] < 0 || head[0] >= grid.width ||
            head[1] < 0 || head[1] >= grid.height) {
            return true;
        }

        // Check self collision
        return gameState.snake.tail.some(segment =>
            segment[0] === head[0] && segment[1] === head[1]
        );
    }, [gameState.snake.head, gameState.snake.tail, gameState.grid]);

    return {
        gameState,
        updateScore,
        updateSnake,
        startGame,
        pauseGame,
        endGame,
        undoMove,
        checkCollision
    };
};

export default useGameState;
```

#### Game Loop Hook

Create a new file `src/hooks/useGameLoop.js`:

```javascript
// src/hooks/useGameLoop.js
import { useEffect, useRef, useCallback } from 'react';

const useGameLoop = (onTick, fps = 10) => {
    // Reference for animation frame
    const frameRef = useRef();
    // Track last update time
    const lastUpdateRef = useRef(0);
    // Calculate frame interval based on FPS
    const frameInterval = 1000 / fps;

    // Game loop function
    const gameLoop = useCallback((timestamp) => {
        // Calculate time since last update
        const deltaTime = timestamp - lastUpdateRef.current;

        // Update if enough time has passed
        if (deltaTime >= frameInterval) {
            onTick(deltaTime);
            lastUpdateRef.current = timestamp;
        }

        // Schedule next frame
        frameRef.current = requestAnimationFrame(gameLoop);
    }, [onTick, frameInterval]);

    // Set up and clean up game loop
    useEffect(() => {
        frameRef.current = requestAnimationFrame(gameLoop);
        
        return () => {
            if (frameRef.current) {
                cancelAnimationFrame(frameRef.current);
            }
        };
    }, [gameLoop]);
};

export default useGameLoop;
```

### 2.3 Implementing Game Controls

Now let's tie everything together in our main Game component:

```javascript
// src/components/Game.js
import React, { useCallback } from 'react';
import { useHistory } from 'react-router-dom';
import useKeyboardControls from '../hooks/useKeyboardControls';
import useGameState from '../hooks/useGameState';
import useGameLoop from '../hooks/useGameLoop';
import TouchControls from './TouchControls';

const Game = () => {
    const history = useHistory();
    const {
        gameState,
        updateScore,
        updateSnake,
        startGame,
        pauseGame,
        endGame,
        checkCollision
    } = useGameState();

    // Handle direction changes
    const handleDirectionChange = useCallback(({ x, y }) => {
        if (gameState.status === 'PLAYING') {
            // Prevent 180-degree turns
            const currentDir = gameState.snake.direction;
            if (Math.abs(x) !== Math.abs(currentDir.x) ||
                Math.abs(y) !== Math.abs(currentDir.y)) {
                updateSnake(gameState.snake.head, gameState.snake.tail, { x, y });
            }
        }
    }, [gameState.status, gameState.snake, updateSnake]);

    // Set up keyboard controls
    useKeyboardControls(handleDirectionChange);

    // Game loop logic
    useGameLoop((deltaTime) => {
        if (gameState.status !== 'PLAYING') return;

        // Move snake
        const head = [...gameState.snake.head];
        head[0] += gameState.snake.direction.x;
        head[1] += gameState.snake.direction.y;

        // Check collisions
        if (checkCollision()) {
            endGame();
            history.push(`/game-over/${gameState.score}`);
            return;
        }

        // Update snake position
        updateSnake(head, gameState.snake.tail);
    }, gameState.speed * 5); // Adjust speed

    return (
        <div className="game-container">
            {/* Game board rendering */}
            <div className="game-board">
                {/* Render snake and food components */}
            </div>
            
            {/* Touch controls for mobile */}
            <TouchControls onDirectionChange={handleDirectionChange} />
            
            {/* Game status display */}
            <div className="game-status">
                <p>Score: {gameState.score}</p>
                <p>Status: {gameState.status}</p>
            </div>
            
            {/* Game controls */}
            <div className="game-controls">
                <button onClick={startGame}>Start</button>
                <button onClick={pauseGame}>Pause</button>
            </div>
        </div>
    );
};

export default Game;
```
# Common Hook Issues and Solutions

## 1. Infinite Loop in useEffect
### Symptom:
```javascript
// Component keeps re-rendering endlessly
useEffect(() => {
    setCount(count + 1);
}, [count]);  // Problem: count dependency causes infinite updates
```

### Solution:
```javascript
// Use functional update to avoid dependency on count
useEffect(() => {
    setCount(prevCount => prevCount + 1);
}, []);  // Empty dependency array
```

### Prevention Tips:
- Use the dependency array ESLint warnings as guidance
- Use functional updates for state changes based on previous state
- Consider if the effect really needs to run on every change

## 2. Stale Closures
### Symptom:
```javascript
function GameComponent() {
    const [score, setScore] = useState(0);
    
    useEffect(() => {
        const timer = setInterval(() => {
            // Problem: timer always sees initial score value
            setScore(score + 1);
        }, 1000);
        
        return () => clearInterval(timer);
    }, []); // Missing dependency
}
```

### Solution:
```javascript
function GameComponent() {
    const [score, setScore] = useState(0);
    
    useEffect(() => {
        const timer = setInterval(() => {
            // Solution: Use functional update
            setScore(prevScore => prevScore + 1);
        }, 1000);
        
        return () => clearInterval(timer);
    }, []); // Empty dependency array is now correct
}
```

## 3. Race Conditions with Async Operations
### Symptom:
```javascript
function GameComponent() {
    const [gameState, setGameState] = useState(null);
    
    useEffect(() => {
        let isMounted = true;
        
        async function fetchGameState() {
            const response = await fetchData();
            // Problem: Component might be unmounted
            setGameState(response);
        }
        
        fetchGameState();
    }, []);
}
```

### Solution:
```javascript
function GameComponent() {
    const [gameState, setGameState] = useState(null);
    
    useEffect(() => {
        let isMounted = true;
        
        async function fetchGameState() {
            const response = await fetchData();
            // Only update if component is still mounted
            if (isMounted) {
                setGameState(response);
            }
        }
        
        fetchGameState();
        
        // Cleanup function
        return () => {
            isMounted = false;
        };
    }, []);
}
```

## 4. Issues with Object/Array Dependencies
### Symptom:
```javascript
// Hook re-runs unnecessarily because position object is recreated each render
useEffect(() => {
    checkCollision();
}, [{ x: snake.x, y: snake.y }]);  // New object each time
```

### Solution:
```javascript
// Use individual primitives as dependencies
useEffect(() => {
    checkCollision();
}, [snake.x, snake.y]);  // Stable primitive values
```

## 5. Memory Leaks in useEffect
### Symptom:
```javascript
function GameLoop() {
    useEffect(() => {
        const gameLoop = setInterval(() => {
            // Game logic
        }, 100);
        // Problem: Missing cleanup
    }, []);
}
```

### Solution:
```javascript
function GameLoop() {
    useEffect(() => {
        const gameLoop = setInterval(() => {
            // Game logic
        }, 100);
        
        // Cleanup function prevents memory leaks
        return () => {
            clearInterval(gameLoop);
        };
    }, []);
}
```

## 6. Custom Hook Order Violations
### Symptom:
```javascript
function GameComponent() {
    if (isGameActive) {
        // Problem: Conditional hook call
        useGameLoop();
    }
}
```

### Solution:
```javascript
function GameComponent() {
    // Always call hook
    useGameLoop(isGameActive);
}

// Move conditional logic inside the hook
function useGameLoop(isActive) {
    useEffect(() => {
        if (!isActive) return;
        
        // Game loop logic
    }, [isActive]);
}
```

## Debugging Techniques

1. Use the React DevTools Profiler:
```javascript
// Add display names to custom hooks for better debugging
useGameLoop.displayName = 'useGameLoop';
```

2. Add Debug Logging:
```javascript
function useGameState() {
    useEffect(() => {
        console.log('Game state changed:', gameState);
    }, [gameState]);
}
```

3. Custom Hook Testing:
```javascript
// Create test wrapper for hooks
function renderHook(hook) {
    let result;
    function TestComponent() {
        result = hook();
        return null;
    }
    render(<TestComponent />);
    return result;
}

// Usage
test('useGameState', () => {
    const { result } = renderHook(() => useGameState());
    expect(result.current.score).toBe(0);
});
```

## Common Error Messages and Solutions

1. "Cannot update a component while rendering a different component":
```javascript
// Problem
const Child = ({ onMount }) => {
    useEffect(() => {
        onMount();  // Directly calling parent state setter
    }, []);
};

// Solution
const Child = ({ onMount }) => {
    useEffect(() => {
        // Delay state update to next tick
        setTimeout(onMount, 0);
    }, []);
};
```

2. "Too many re-renders":
```javascript
// Problem
const [count, setCount] = useState(0);
setCount(count + 1);  // Called during render

// Solution
const [count, setCount] = useState(0);
useEffect(() => {
    setCount(count + 1);
}, []);  // Only run once after mount
```

Remember:
- Always follow the Rules of Hooks
- Use the React DevTools for debugging
- Check dependency arrays carefully
- Clean up side effects
- Test hooks in isolation
- Use ESLint with `eslint-plugin-react-hooks`

# Part 3: React Router Integration

> **Important**: Each code block starts with a comment showing its file location in the project structure. Create any necessary folders and save each file exactly where indicated.

## 3.1 Setting up the Navigation Structure

First, we'll create the main navigation container that will:
- Define all possible routes in our game
- Wrap everything in necessary context providers
- Handle route protection and redirection
- Provide a clean URL structure for all game states

```javascript
// src/App.js - Main application container and routing setup
import React from 'react';
import { 
    BrowserRouter as Router,
    Route,
    Switch,
    Redirect
} from 'react-router-dom';

// Import screen components...

const App = () => {
    return (
        <SettingsProvider>
            <GameStateProvider>
                <Router>
                    <div className="game-container" style={{
                        width: '100vw',        // Use full viewport width
                        height: '100vh',       // Use full viewport height
                        backgroundColor: '#000', // Dark background for game
                        display: 'flex',       // Use flexbox for centering
                        justifyContent: 'center', // Center horizontally
                        alignItems: 'center',  // Center vertically
                        overflow: 'hidden',    // Prevent scrolling
                        position: 'relative'   // Context for absolute positioning
                    }}>
                        <Switch>
                            {/* Routes defined here */}
                        </Switch>
                    </div>
                </Router>
            </GameStateProvider>
        </SettingsProvider>
    );
};
```

## 3.2 Implementing Game Screens

### Main Menu Screen
The main menu serves as the entry point to our game. It provides:
- Game start option
- Access to tutorial
- Settings configuration
- High scores viewing

```javascript
// src/screens/MainMenu.js - Main menu interface
import React from 'react';
import { useHistory } from 'react-router-dom';

const MainMenu = () => {
    const history = useHistory();

    return (
        <div className="main-menu" style={{
            display: 'flex',           // Use flexbox for layout
            flexDirection: 'column',   // Stack elements vertically
            alignItems: 'center',      // Center items horizontally
            gap: '20px',              // Space between elements
            padding: '2rem',          // Inner spacing
            backgroundColor: '#1a1a1a', // Slightly lighter than background
            borderRadius: '10px',      // Rounded corners
            boxShadow: '0 0 20px rgba(0,0,0,0.5)', // Subtle glow effect
        }}>
            <h1 style={{
                color: '#fff',         // White text
                fontSize: '2.5rem',    // Large title
                marginBottom: '2rem',  // Space below title
                textShadow: '0 0 10px #fff' // Glowing text effect
            }}>Snake Game</h1>
            
            <div className="menu-options" style={{
                display: 'flex',           // Flexbox for buttons
                flexDirection: 'column',   // Stack buttons vertically
                gap: '15px',              // Space between buttons
                width: '100%',            // Full container width
                maxWidth: '300px'         // Maximum width for buttons
            }}>
                {/* Menu buttons implementation */}
            </div>
        </div>
    );
};
```

### Game Over Screen
The game over screen appears when a player loses and:
- Displays the final score
- Updates high scores
- Offers options to replay or return to menu
- Shows achievement notifications

```javascript
// src/screens/GameOver.js - Game over screen implementation
import React, { useEffect } from 'react';
import { useHistory, useParams } from 'react-router-dom';

const GameOver = () => {
    const history = useHistory();
    const { score } = useParams();

    return (
        <div className="game-over" style={{
            position: 'absolute',      // Float above game board
            top: '50%',               // Center vertically
            left: '50%',              // Center horizontally
            transform: 'translate(-50%, -50%)', // Perfect centering
            backgroundColor: 'rgba(0,0,0,0.9)', // Semi-transparent background
            padding: '2rem',          // Inner spacing
            borderRadius: '15px',     // Rounded corners
            textAlign: 'center',      // Center text content
            color: '#fff',            // White text
            backdropFilter: 'blur(5px)' // Blur effect behind panel
        }}>
            {/* Game over content implementation */}
        </div>
    );
};
```
# Part 4: Advanced Concepts and Integration

> **Important**: Each code block starts with a comment showing its file location in the project structure. Create any necessary folders and save each file exactly where indicated.

## 4.1 Game Theme Context

The theme system allows for dynamic visual customization of the game. By implementing this, we learn:
- How to use Context for global state management
- How to implement theme switching functionality
- How to structure theme data for easy maintenance
- How to provide type-safe theme access throughout the app

```javascript
// src/contexts/ThemeContext.js - Theme management system
import React, { createContext, useContext, useState, useCallback } from 'react';

// Define our theme options with semantic color naming
// This makes it easy to add new themes or modify existing ones
const themes = {
    classic: {
        snake: '#4CAF50',      // Traditional green for nostalgia
        food: '#FF5722',       // High-contrast orange for visibility
        background: '#1a1a1a', // Dark background to reduce eye strain
        grid: '#333333'        // Subtle grid for depth perception
    },
    neon: {
        snake: '#00ff00',      // Bright green for high visibility
        food: '#ff00ff',       // Contrasting pink for clear objectives
        background: '#000000', // Black background for maximum contrast
        grid: '#1a1a1a'       // Very subtle grid for depth without distraction
    },
    retro: {
        snake: '#98FB98',      // Pale green for CRT monitor aesthetic
        food: '#FFB6C1',       // Soft pink for retro feel
        background: '#2F4F4F', // Dark slate for old-school vibe
        grid: '#465555'        // Slightly lighter grid for subtle guidance
    }
};

// Create context for theme management
const ThemeContext = createContext();

// Provider component that wraps our app
export const ThemeProvider = ({ children }) => {
    // Track current theme with state
    const [currentTheme, setCurrentTheme] = useState('classic');

    // Memoized theme switching function to prevent unnecessary rerenders
    const toggleTheme = useCallback(() => {
        // Get all available theme names
        const themeKeys = Object.keys(themes);
        // Find current theme's position in list
        const currentIndex = themeKeys.indexOf(currentTheme);
        // Calculate next theme (cycling back to start if at end)
        const nextIndex = (currentIndex + 1) % themeKeys.length;
        // Update theme
        setCurrentTheme(themeKeys[nextIndex]);
    }, [currentTheme]);

    return (
        <ThemeContext.Provider value={{
            theme: themes[currentTheme],     // Current theme colors
            currentThemeName: currentTheme,  // Name of current theme
            toggleTheme                      // Theme switching function
        }}>
            {children}
        </ThemeContext.Provider>
    );
};

// Custom hook for easy theme access
export const useTheme = () => useContext(ThemeContext);
```

## 4.2 Game Settings Management

The settings system provides persistent user preferences and gameplay customization. This demonstrates:
- Complex state management with useReducer
- Local storage integration
- Settings synchronization across sessions
- Type-safe settings updates

```javascript
// src/contexts/SettingsContext.js - Game settings management
import React, { createContext, useContext, useReducer, useEffect } from 'react';

// Define default settings with explanatory comments
const initialSettings = {
    difficulty: 'normal',    // Controls game speed and scoring multiplier
    gridSize: 'medium',     // Affects playable area dimensions
    soundEnabled: true,     // Toggles all game sound effects
    vibrationEnabled: true, // Controls haptic feedback on mobile
    controlScheme: 'arrows' // Determines input method (arrows/wasd/touch)
};

// Reducer for predictable state updates
const settingsReducer = (state, action) => {
    switch (action.type) {
        case 'UPDATE_SETTING':
            // Single setting update
            return {
                ...state,
                [action.setting]: action.value
            };
        case 'RESET_SETTINGS':
            // Reset all settings to default
            return initialSettings;
        default:
            return state;
    }
};

// Create context for settings management
const SettingsContext = createContext();

// Provider component for settings management
export const SettingsProvider = ({ children }) => {
    // Use reducer for complex state management
    const [settings, dispatch] = useReducer(settingsReducer, initialSettings);

    // Load saved settings on mount
    useEffect(() => {
        // Retrieve settings from local storage
        const savedSettings = localStorage.getItem('snakeGameSettings');
        if (savedSettings) {
            // Parse and restore saved settings
            dispatch({ 
                type: 'MULTIPLE_UPDATES', 
                settings: JSON.parse(savedSettings) 
            });
        }
    }, []); // Empty dependency array - only run on mount

    // Save settings changes automatically
    useEffect(() => {
        // Persist current settings to localStorage
        localStorage.setItem('snakeGameSettings', JSON.stringify(settings));
    }, [settings]); // Run whenever settings change

    return (
        <SettingsContext.Provider value={{ settings, dispatch }}>
            {children}
        </SettingsContext.Provider>
    );
};

// Custom hook for easy settings access
export const useSettings = () => useContext(SettingsContext);
```
[Previous sections remain the same...]

## 4.3 Achievement System

The achievement system tracks player progress and provides rewards. This demonstrates:
- Complex state persistence
- Event-based triggers
- UI overlay management
- Toast notification patterns

```javascript
// src/features/Achievements.js - Achievement tracking system
import React, { createContext, useContext, useState, useEffect } from 'react';

// Define achievement structure with clear categories and requirements
const ACHIEVEMENTS = {
    FIRST_APPLE: {
        id: 'first_apple',         // Unique identifier
        title: 'First Bite',       // Display name
        description: 'Eat your first apple', // Player-facing description
        icon: '🍎',                // Visual representation
        condition: (state) => state.applesEaten > 0 // Unlock condition
    },
    SPEED_DEMON: {
        id: 'speed_demon',
        title: 'Speed Demon',
        description: 'Reach length 10 in under 30 seconds',
        icon: '⚡',
        condition: (state) => state.length >= 10 && state.timeElapsed < 30000
    },
    // Additional achievements...
};

const AchievementContext = createContext();

export const AchievementProvider = ({ children }) => {
    // Track unlocked achievements with timestamps
    const [unlockedAchievements, setUnlockedAchievements] = useState(
        // Load previous achievements from localStorage with error handling
        (() => {
            try {
                return JSON.parse(localStorage.getItem('snakeAchievements')) || {};
            } catch (error) {
                console.error('Error loading achievements:', error);
                return {};
            }
        })()
    );

    // Manage achievement notifications
    const [notification, setNotification] = useState(null);

    // Achievement unlocking logic
    const unlockAchievement = (achievementId) => {
        // Prevent duplicate unlocks
        if (!unlockedAchievements[achievementId]) {
            // Update achievement state
            setUnlockedAchievements(prev => ({
                ...prev,
                [achievementId]: {
                    unlockedAt: Date.now(),
                    // Store additional metadata if needed
                    gameState: getCurrentGameState()
                }
            }));
            
            // Trigger notification
            setNotification({
                achievement: ACHIEVEMENTS[achievementId],
                timestamp: Date.now()
            });

            // Play achievement sound if enabled
            playAchievementSound();
        }
    };

    // Clean up notifications after display
    useEffect(() => {
        if (notification) {
            // Auto-hide notification after 3 seconds
            const timer = setTimeout(() => {
                setNotification(null);
            }, 3000);

            return () => clearTimeout(timer);
        }
    }, [notification]);

    return (
        <AchievementContext.Provider value={{
            achievements: ACHIEVEMENTS,
            unlockedAchievements,
            unlockAchievement,
            // Additional utility functions
            checkAchievement: (id) => Boolean(unlockedAchievements[id]),
            getUnlockTime: (id) => unlockedAchievements[id]?.unlockedAt
        }}>
            {children}
            {/* Achievement notification overlay */}
            {notification && (
                <div style={{
                    position: 'absolute',      // Float above game content
                    top: '20px',              // Top margin for visibility
                    right: '20px',            // Right alignment
                    backgroundColor: 'rgba(0,0,0,0.8)', // Semi-transparent background
                    color: '#fff',            // White text for contrast
                    padding: '15px',          // Internal spacing
                    borderRadius: '10px',     // Rounded corners
                    animation: 'slideIn 0.5s', // Entrance animation
                    zIndex: 1000,             // Ensure visibility
                    maxWidth: '300px',        // Width constraint
                    boxShadow: '0 2px 10px rgba(0,0,0,0.3)', // Subtle shadow
                    transition: 'all 0.3s ease' // Smooth transitions
                }}>
                    <h3>{notification.achievement.title}</h3>
                    <p>{notification.achievement.description}</p>
                    <span className="icon">{notification.achievement.icon}</span>
                </div>
            )}
        </AchievementContext.Provider>
    );
};

// Custom hook for achievement system access
export const useAchievements = () => useContext(AchievementContext);
```

## Common Pitfalls and Troubleshooting

### 1. Theme System Issues
- **Symptom**: Theme doesn't update immediately
  ```javascript
  // Wrong
  setTheme(newTheme);
  applyThemeChanges();  // Might use old theme

  // Right
  setTheme(newTheme);
  useEffect(() => {
      applyThemeChanges();
  }, [currentTheme]);
  ```

### 2. Settings Persistence
- **Symptom**: Settings reset on page refresh
  ```javascript
  // Wrong
  localStorage.setItem('settings', settings);  // Object won't stringify properly

  // Right
  localStorage.setItem('settings', JSON.stringify(settings));
  ```

### 3. Achievement Triggers
- **Symptom**: Achievements trigger multiple times
  ```javascript
  // Wrong
  useEffect(() => {
      if (condition) unlockAchievement(id);
  });  // Missing dependency array

  // Right
  useEffect(() => {
      if (condition) unlockAchievement(id);
  }, [condition, id]);  // Proper dependency array
  ```

## Conclusion: Putting It All Together

This advanced section has demonstrated several key React patterns:

1. **State Management Patterns**
   - Context for global state
   - Reducers for complex state
   - Local storage integration

2. **Component Architecture**
   - Provider pattern
   - Component composition
   - Custom hooks

3. **Best Practices**
   - Performance optimization
   - Error handling
   - Code organization

## Features to Add
### 1. Multiplayer Support
Create a real-time multiplayer version where players compete in the same game area.
**Getting Started:**
- Look into WebSocket connections using Socket.io or Firebase Realtime Database
- Start with a simple "ghost" mode where you see other players but can't collide
- Implement game state synchronization one feature at a time (position, score, collisions)

### 2. Replay System
Allow players to save and watch replays of their best games.
**Getting Started:**
- Record player moves and timestamps rather than full game state
- Create a simple JSON structure for storing move history
- Implement basic playback controls (play, pause, speed up/down)

### 3. Custom Game Modes
Create different variations of the classic snake game.
**Getting Started:**
- Start with a simple variation like "maze mode" with obstacles
- Add a configuration object for mode-specific rules
- Create a mode selection screen with previews

### 4. Social Features
Add friend lists, leaderboards, and challenge systems.
**Getting Started:**
- Implement basic user authentication
- Create a simple friends list using localStorage
- Add a global high score table

### 5. Power-up System
Add collectible items that give temporary benefits.
**Getting Started:**
- Create one basic power-up like "speed boost"
- Use a timer system for power-up duration
- Add visual indicators for active power-ups

### 6. Level Editor
Allow players to create and share their own game layouts.
**Getting Started:**
- Create a grid-based editor with simple wall placement
- Implement level save/load using JSON
- Add basic validation for playable levels

### 7. Achievement System Expansion
Create a comprehensive achievement system with rewards.
**Getting Started:**
- Design a simple achievement tree with dependencies
- Add persistent progress tracking
- Create visual notifications for unlocks

### 8. Different Snake Skins
Allow players to unlock and use different snake appearances.
**Getting Started:**
- Create a basic skin system using different colors
- Add simple pixel art patterns for the snake
- Implement a skin selection menu

### 9. Sound Effects System
Add dynamic sound effects and background music.
**Getting Started:**
- Implement basic movement sounds
- Add collision and power-up sound effects
- Create a simple music manager with volume control

### 10. Mobile Touch Controls
Optimize the game for mobile devices with touch controls.
**Getting Started:**
- Implement swipe detection for direction changes
- Add touch-friendly UI elements
- Create responsive layouts for different screen sizes

### 11. Daily Challenges
Create daily unique challenges for players.
**Getting Started:**
- Generate a daily seed for random level generation
- Create a simple scoring system for challenges
- Implement a daily rewards system

### 12. Statistics Dashboard
Create a detailed stats tracking system for player performance.
**Getting Started:**
- Track basic metrics like average score and play time
- Create simple data visualizations using charts
- Add performance trending over time

### 13. AI Snake Opponent
Create an AI opponent that players can practice against.
**Getting Started:**
- Implement basic pathfinding to food
- Add simple collision avoidance
- Create different AI difficulty levels

### 14. Game Modifiers
Add toggleable modifications that change game rules.
**Getting Started:**
- Create a "wraparound edges" modifier
- Add a "speed increases over time" modifier
- Implement a modifier selection menu

### Final Tips
- Always consider mobile responsiveness
- Implement proper error boundaries
- Add loading states
- Consider accessibility
- Write tests for critical features
- Document your custom hooks
- Use TypeScript for better type safety

## Resources
- React Documentation: https://reactjs.org/docs
- React Router Documentation: https://reactrouter.com/
- Original Snake Game Tutorial: https://medium.com/@tamasszikszai/building-snake-with-react-native-game-engine-bbc8abfdebda