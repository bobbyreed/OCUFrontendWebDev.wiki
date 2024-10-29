# Building a Task Tracker with React - Part 1/3

## Learning Objectives
By the end of this lab, students will be able to:

### Component Basics
- Create and structure React components using JSX
- Understand the difference between functional and class components
- Implement proper component file structure and naming conventions
- Style components using CSS classes and inline styles

### State Management
- Initialize and update component state using the useState hook
- Create and manage state in class components using setState
- Implement state lifting to share data between components
- Distinguish between and implement controlled vs. uncontrolled components
- Apply proper state management patterns for form handling

### Event Handling
- Attach and handle user events in React components
- Work with React's synthetic event system
- Properly bind event handlers in class components
- Implement event delegation patterns
- Pass event handlers as props between components

## Introduction
In this lab, we'll build an interactive task tracking application with React. This project will teach you essential React concepts while creating a practical tool that could be used in real-world scenarios. You'll learn how to manage state, handle user events, and create reusable components.

If some concepts seem challenging at first, don't worry! Learning React is a journey, and this lab is designed to help you understand core concepts through practical application.

## Lab Sections:
1. **Setup and Overview**: Creating the project structure and understanding components
2. **Building the Basic Interface**: Creating and styling components
3. **Adding Interactivity**: Implementing state and event handling
4. **Advanced Features**: Adding persistence and filtering capabilities

## Prerequisites
- Basic understanding of HTML and JavaScript
- Familiarity with functions, arrays, and objects
- Node.js installed on your computer

## Setup for the Lab

1. Create a new React project:
```bash
npx create-react-app task-tracker
cd task-tracker
```

2. Clean up the initial files:
```bash
cd src
# For Mac/Linux:
rm -f *
# For Windows:
del *
```

3. Create the following files in your src directory:
- `index.js`
- `App.js`
- `styles.css`

4. Copy this starter code for each file:

**index.js**:
```javascript
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import './styles.css';
import App from './App';

const root = createRoot(document.getElementById('root'));
root.render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

**App.js**:
```javascript
export default function TaskItem() {
  return (
    <div className="task-item">
      <h3>Complete React Lab</h3>
      <p>Priority: High</p>
    </div>
  );
}
```

**styles.css**:
```css
.task-item {
  background: #f4f4f4;
  padding: 1rem;
  margin: 0.5rem 0;
  border-radius: 4px;
  cursor: pointer;
}

.task-item h3 {
  margin: 0;
  color: #333;
}

.task-item p {
  margin: 5px 0;
  color: #666;
}
```

## Understanding Components and Styling

### Component Analysis
Let's examine the `App.js` code in detail:

```javascript
export default function TaskItem() {  // 1
  return (                           // 2
    <div className="task-item">      // 3
      <h3>Complete React Lab</h3>    // 4
      <p>Priority: High</p>          // 5
    </div>
  );
}
```

Line-by-line explanation:
1. We define a functional component named `TaskItem`. The `export default` makes this component available for import in other files.
2. Every React component must return JSX (or null).
3. The outer `div` has a `className` attribute - this is React's way of setting HTML classes.
4. The `h3` element contains our task title.
5. The `p` element contains our priority level.

### CSS Styling Explanation
Let's break down the CSS in `styles.css`:

```css
.task-item {
  background: #f4f4f4;    /* Light grey background */
  padding: 1rem;          /* 16px spacing inside the box */
  margin: 0.5rem 0;       /* 8px spacing above and below */
  border-radius: 4px;     /* Rounded corners */
  cursor: pointer;        /* Hand cursor on hover */
}

.task-item h3 {
  margin: 0;             /* Remove default heading margin */
  color: #333;           /* Dark grey text */
}

.task-item p {
  margin: 5px 0;         /* Small spacing above/below paragraph */
  color: #666;           /* Medium grey text */
}
```

This CSS creates:
- A card-like container for each task with a light grey background
- Consistent spacing using rem units (relative to root font size)
- A visual hierarchy with different text colors
- Interactive feel with the pointer cursor
- Clean typography with controlled margins

### Component Best Practices
When creating React components:
1. Use PascalCase for component names (e.g., `TaskItem`)
2. Keep components focused on a single responsibility
3. Use semantic HTML elements inside your JSX
4. Maintain consistent spacing and indentation
5. Use className instead of class for CSS classes

## Challenge 1: Creating Multiple Tasks

Now that you understand the component structure and styling, your first challenge is to create a `TaskList` component that displays multiple tasks. You'll need to:

1. Create a new component named `TaskList`
2. Create multiple task items within the component
3. Use proper JSX structure to display them in a list

Here's how to get started:

1. First, rename your current component:
```javascript
export default function TaskList() {
  // Your code will go here
}
```

2. Think about how you'll structure multiple tasks. Remember:
   - JSX requires a parent element
   - You can use fragments (`<>...</>`) to avoid extra divs
   - Each task should maintain the same structure

Your completed page should look like this:
```
┌────────────────────────┐
│ Complete React Lab     │
│ Priority: High         │
├────────────────────────┤
│ Study Components       │
│ Priority: Medium       │
├────────────────────────┤
│ Practice Coding        │
│ Priority: High         │
└────────────────────────┘
```

### Common Pitfalls to Avoid
1. Forgetting to wrap multiple elements in a parent container
2. Inconsistent use of className
3. Missing the export default statement
4. Incorrect component naming (must start with capital letter)

[End of Part 1]