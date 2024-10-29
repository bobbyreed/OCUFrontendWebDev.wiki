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

# Building a Task Tracker with React - Part 2/3

## Challenge 2: Component Separation and Props

### Understanding Component Separation
In React, it's best practice to break down complex UIs into smaller, reusable components. This follows the Single Responsibility Principle - each component should do one thing well.

Currently, our `TaskList` component is handling both:
1. The overall list structure
2. Individual task display

Let's separate these concerns by creating a dedicated `TaskItem` component.

### Detailed Instructions

1. First, create a new `TaskItem` component above your `TaskList`:
```javascript
function TaskItem({ title, priority }) {
  return (
    <div className="task-item">
      <h3>{title}</h3>
      <p>Priority: {priority}</p>
    </div>
  );
}
```

Note the destructured props in the parameters. This is equivalent to:
```javascript
function TaskItem(props) {
  return (
    <div className="task-item">
      <h3>{props.title}</h3>
      <p>Priority: {props.priority}</p>
    </div>
  );
}
```

2. Update your `TaskList` component to use `TaskItem`:
```javascript
export default function TaskList() {
  return (
    <div className="task-list">
      <TaskItem 
        title="Complete React Lab" 
        priority="High" 
      />
      <TaskItem 
        title="Study Components" 
        priority="Medium" 
      />
      <TaskItem 
        title="Practice Coding" 
        priority="High" 
      />
    </div>
  );
}
```

### Understanding Props
Props (short for properties) are React's way of passing data from parent to child components. They:
- Are read-only
- Can be any JavaScript value (strings, numbers, objects, functions)
- Flow one way (parent to child)

### Common Props Pitfalls
1. Trying to modify props directly (they're read-only)
2. Forgetting curly braces for non-string props:
```javascript
// ❌ Wrong:
<TaskItem number=1 /> 
// ✅ Correct:
<TaskItem number={1} />
```
3. Inconsistent prop naming conventions

## Adding State Management

Now that we have our component structure, let's make it dynamic with state management. We'll start with the `useState` hook.

### Using the useState Hook

1. First, import useState:
```javascript
import { useState } from 'react';
```

(And yes, you really need to import it! If you hear your components screaming "useState is not defined" in the console, this is probably why. We've all spent at least 10 minutes debugging only to realize we forgot this line. Don't ask me how I know... 😅)

2. Update `TaskList` to manage tasks as state:
```javascript
export default function TaskList() {
  const [tasks, setTasks] = useState([
    { id: 1, title: "Complete React Lab", priority: "High" },
    { id: 2, title: "Study Components", priority: "Medium" },
    { id: 3, title: "Practice Coding", priority: "High" }
  ]);

  return (
    <div className="task-list">
      {tasks.map(task => (
        <TaskItem 
          key={task.id}
          title={task.title} 
          priority={task.priority} 
        />
      ))}
    </div>
  );
}
```

### Understanding useState
- `useState` returns an array with two elements:
  1. The current state value
  2. A function to update the state
- We use array destructuring to assign these to variables
- React re-renders the component when state changes

### Challenge 3: Adding Task Creation
Now it's your turn! Create a form to add new tasks:

1. Create a new component called `AddTask`
2. Use state to manage the form inputs
3. Add a function in `TaskList` to add new tasks
4. Pass this function as a prop to `AddTask`

Here's a starter template:
```javascript
function AddTask({ onAdd }) {
  const [title, setTitle] = useState('');
  const [priority, setPriority] = useState('Medium');

  // Your code here
}
```

### Class Component Alternative
For comparison, here's how we'd manage state in a class component:

```javascript
import React, { Component } from 'react';

class TaskList extends Component {
  state = {
    tasks: [
      { id: 1, title: "Complete React Lab", priority: "High" },
      { id: 2, title: "Study Components", priority: "Medium" },
      { id: 3, title: "Practice Coding", priority: "High" }
    ]
  };

  addTask = (task) => {
    this.setState(prevState => ({
      tasks: [...prevState.tasks, { ...task, id: prevState.tasks.length + 1 }]
    }));
  };

  render() {
    return (
      <div className="task-list">
        {this.state.tasks.map(task => (
          <TaskItem 
            key={task.id}
            title={task.title} 
            priority={task.priority} 
          />
        ))}
      </div>
    );
  }
}
```

### State Management Best Practices
1. Never modify state directly
2. State updates may be asynchronous
3. State updates are merged in class components
4. Lift state up to the lowest common ancestor
5. Use controlled components for forms

### Exercise: Implement Task Deletion
Add the ability to delete tasks:

1. Add a delete button to `TaskItem`
2. Create a delete function in `TaskList`
3. Pass the delete function down to `TaskItem`
4. Update state when a task is deleted

Hint: Use filter() to create a new array without the deleted task.

[End of Part 2]

# Building a Task Tracker with React - Part 3/3

## Forms and Error Handling

### Creating the Task Form with API Integration

```javascript
function AddTaskForm({ onAdd }) {
  // State for form data, loading, and errors
  const [formData, setFormData] = useState({
    title: '',
    priority: 'Medium',
    dueDate: '',
  });
  const [isSubmitting, setIsSubmitting] = useState(false);  // Track submission state
  const [apiError, setApiError] = useState(null);          // Store API errors
  const [fieldErrors, setFieldErrors] = useState({});      // Store validation errors

  // Simulate an API call (replace with your actual API call)
  const submitToApi = async (taskData) => {
    // This simulates an API call that might fail
    const response = await fetch('/api/tasks', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(taskData)
    });

    if (!response.ok) {
      // Parse error response
      const error = await response.json();
      throw new Error(error.message || 'Failed to create task');
    }

    return response.json();
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    
    // Clear any previous errors
    setApiError(null);
    setFieldErrors({});

    // Validate form data
    const validationErrors = validateForm(formData);
    if (Object.keys(validationErrors).length > 0) {
      setFieldErrors(validationErrors);
      return;
    }

    try {
      // Show loading state
      setIsSubmitting(true);
      
      // Attempt submission
      await submitToApi(formData);
      
      // If successful, clear form and notify parent
      setFormData({
        title: '',
        priority: 'Medium',
        dueDate: '',
      });
      onAdd(formData);
      
    } catch (error) {
      // Handle different types of errors appropriately
      if (error.name === 'ValidationError') {
        // Backend validation errors (field-specific)
        setFieldErrors(error.fields);
      } else if (error.name === 'NetworkError') {
        // Network-related errors
        setApiError('Unable to connect to the server. Please check your connection.');
      } else {
        // Generic error fallback
        setApiError(error.message || 'An unexpected error occurred.');
      }
    } finally {
      // Always turn off loading state
      setIsSubmitting(false);
    }
  };

  return (
    <form onSubmit={handleSubmit} className="add-task-form">
      {/* Show API-level errors at the top of the form */}
      {apiError && (
        <div className="error-message" role="alert">
          {apiError}
        </div>
      )}

      <div className="form-group">
        <label htmlFor="title">
          Task Title:
          <span className="required">*</span>
        </label>
        <input
          id="title"
          name="title"
          type="text"
          value={formData.title}
          onChange={handleChange}
          disabled={isSubmitting}
          className={fieldErrors.title ? 'input-error' : ''}
          aria-invalid={fieldErrors.title ? 'true' : 'false'}
        />
        {fieldErrors.title && (
          <span className="error-text" role="alert">
            {fieldErrors.title}
          </span>
        )}
      </div>

      <button 
        type="submit" 
        disabled={isSubmitting}
        className={isSubmitting ? 'submitting' : ''}
      >
        {isSubmitting ? 'Adding Task...' : 'Add Task'}
      </button>
    </form>
  );
}
```

### Error Handling Utilities

```javascript
// Define specific error types
class ValidationError extends Error {
  constructor(fields) {
    super('Validation Failed');
    this.name = 'ValidationError';
    this.fields = fields;
  }
}

class NetworkError extends Error {
  constructor(message = 'Network request failed') {
    super(message);
    this.name = 'NetworkError';
  }
}

// Utility to handle API responses
const handleApiResponse = async (response) => {
  if (!response.ok) {
    const data = await response.json().catch(() => ({}));
    
    switch (response.status) {
      case 400:
        throw new ValidationError(data.errors || {});
      case 401:
        throw new Error('Please log in to continue.');
      case 403:
        throw new Error('You don\'t have permission to perform this action.');
      case 404:
        throw new Error('The requested resource was not found.');
      case 429:
        throw new Error('Please wait before trying again.');
      case 500:
        throw new Error('An unexpected error occurred. Please try again later.');
      default:
        throw new Error(data.message || 'Something went wrong.');
    }
  }

  return response.json();
};
```

## Implementing Filtering and Sorting

### Basic Filtering Implementation

```javascript
function TaskList() {
  // State for tasks and filters
  const [tasks, setTasks] = useState([
    /* ... your existing tasks ... */
  ]);
  
  // Filter states
  const [filters, setFilters] = useState({
    priority: 'all',        // 'all', 'high', 'medium', 'low'
    status: 'all',         // 'all', 'completed', 'active'
    searchQuery: '',       // Text search
  });

  // Memoized filtered tasks
  const filteredTasks = useMemo(() => {
    return tasks
      .filter(task => {
        if (filters.priority === 'all') return true;
        return task.priority.toLowerCase() === filters.priority;
      })
      .filter(task => {
        if (filters.status === 'all') return true;
        return filters.status === 'completed' ? task.completed : !task.completed;
      })
      .filter(task => {
        if (!filters.searchQuery) return true;
        return task.title.toLowerCase()
          .includes(filters.searchQuery.toLowerCase());
      });
  }, [tasks, filters]);

  // Handler for filter changes
  const handleFilterChange = (filterType, value) => {
    setFilters(prev => ({
      ...prev,
      [filterType]: value
    }));
  };

  return (
    <div className="task-list-container">
      <div className="filters">
        <select
          value={filters.priority}
          onChange={(e) => handleFilterChange('priority', e.target.value)}
          aria-label="Filter by priority"
        >
          <option value="all">All Priorities</option>
          <option value="high">High Priority</option>
          <option value="medium">Medium Priority</option>
          <option value="low">Low Priority</option>
        </select>

        <select
          value={filters.status}
          onChange={(e) => handleFilterChange('status', e.target.value)}
          aria-label="Filter by status"
        >
          <option value="all">All Tasks</option>
          <option value="active">Active</option>
          <option value="completed">Completed</option>
        </select>

        <input
          type="search"
          placeholder="Search tasks..."
          value={filters.searchQuery}
          onChange={(e) => handleFilterChange('searchQuery', e.target.value)}
          aria-label="Search tasks"
        />
      </div>

      <div className="task-counter" role="status">
        Showing {filteredTasks.length} of {tasks.length} tasks
      </div>

      {/* Task list rendering */}
    </div>
  );
}
```

### Adding Sorting Functionality

```javascript
function TaskList() {
  // Add sort state
  const [sortConfig, setSortConfig] = useState({
    key: 'createdAt',     // What we're sorting by
    direction: 'desc'     // 'asc' or 'desc'
  });

  // Sorting function
  const sortTasks = (tasks) => {
    return [...tasks].sort((a, b) => {
      switch (sortConfig.key) {
        case 'title':
          return sortConfig.direction === 'asc'
            ? a.title.localeCompare(b.title)
            : b.title.localeCompare(a.title);
        
        case 'priority': {
          const priorityMap = { low: 1, medium: 2, high: 3 };
          const priorityA = priorityMap[a.priority.toLowerCase()];
          const priorityB = priorityMap[b.priority.toLowerCase()];
          return sortConfig.direction === 'asc'
            ? priorityA - priorityB
            : priorityB - priorityA;
        }

        case 'dueDate':
          if (!a.dueDate) return sortConfig.direction === 'asc' ? 1 : -1;
          if (!b.dueDate) return sortConfig.direction === 'asc' ? -1 : 1;
          return sortConfig.direction === 'asc'
            ? new Date(a.dueDate) - new Date(b.dueDate)
            : new Date(b.dueDate) - new Date(a.dueDate);

        case 'createdAt':
        default:
          return sortConfig.direction === 'asc'
            ? a.id - b.id
            : b.id - a.id;
      }
    });
  };

  // Combine filtering and sorting
  const filteredAndSortedTasks = useMemo(() => {
    return sortTasks(filteredTasks);
  }, [filteredTasks, sortConfig]);

  // Handle sort changes
  const handleSort = (key) => {
    setSortConfig(prev => ({
      key,
      direction: prev.key === key && prev.direction === 'desc' 
        ? 'asc' 
        : 'desc'
    }));
  };
}
```

### Final Styling

```css
/* Filters and sorting */
.filters {
  display: flex;
  gap: 1rem;
  margin-bottom: 1rem;
  padding: 1rem;
  background: #f5f5f5;
  border-radius: 4px;
  flex-wrap: wrap;
}

.filters select,
.filters input {
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 0.9rem;
  min-width: 150px;
}

.filters input[type="search"] {
  flex-grow: 1;
  min-width: 200px;
}

/* Sort controls */
.sort-controls {
  display: flex;
  gap: 0.5rem;
  align-items: center;
  margin-bottom: 1rem;
  flex-wrap: wrap;
}

.sort-button {
  padding: 0.4rem 0.8rem;
  background: #fff;
  border: 1px solid #ddd;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.9rem;
}

.sort-button.active {
  background: #e3f2fd;
  border-color: #2196f3;
  color: #1976d2;
}

/* Error states */
.error-message {
  background-color: #fff3f3;
  border: 1px solid #ffcdd2;
  color: #d32f2f;
  padding: 0.75rem;
  border-radius: 4px;
  margin-bottom: 1rem;
}

.input-error {
  border-color: #d32f2f !important;
  background-color: #fff8f8;
}

.error-text {
  color: #d32f2f;
  font-size: 0.875rem;
  margin-top: 0.25rem;
}
```

## Final Notes and Next Steps

### Possible Enhancements
1. Add keyboard navigation
2. Implement drag-and-drop reordering
3. Add task categories or tags
4. Implement data persistence with localStorage
5. Add due date notifications
6. Create task priority visualization

### Common Pitfalls to Watch For
1. Forgetting to handle loading and error states
2. Not implementing proper form validation
3. Missing accessibility features
4. Performance issues with large lists
5. Not handling edge cases in sorting/filtering

[End of Lab]