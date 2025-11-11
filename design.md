# To-Do List Application - Design Documentation

## Design Philosophy
Clean, minimal, and intuitive interface focusing on usability and visual appeal.

## Visual Design

### Color Palette
- **Primary Colors**
  - Purple gradient: `#667eea` to `#764ba2`
  - Primary button: `#667eea`
  - Primary hover: `#5568d3`

- **Neutral Colors**
  - Background white: `#ffffff`
  - Task background: `#f8f9fa`
  - Task hover: `#e9ecef`
  - Text dark: `#333333`
  - Text muted: `#6c757d`
  - Border: `#e0e0e0`

- **Accent Colors**
  - Delete button: `#dc3545`
  - Delete hover: `#c82333`

### Typography
- **Font Family**: System font stack
  - `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif`

- **Font Sizes**
  - Title (h1): 28px
  - Input/Buttons: 15px
  - Task text: 15px
  - Delete button: 13px

### Spacing
- Container padding: 30px
- Input/button gap: 10px
- Task gap: 10px
- Task padding: 15px
- Element gaps: 12px

### Layout

#### Container
- Max width: 500px
- Centered on screen (flexbox)
- White background with border-radius: 15px
- Box shadow for depth: `0 20px 60px rgba(0, 0, 0, 0.3)`

#### Input Section
- Flexbox layout
- Text input takes remaining space
- Button fixed width (auto-sized)
- Consistent padding and border-radius

#### Task List
- Vertical stack with gaps
- Each task is a flex container
- Items aligned center
- Checkbox → Text → Delete button

## Component Design

### 1. Input Field
- **States**: Default, Focus
- Border color changes on focus
- Smooth transitions (0.3s)
- Placeholder text guides user

### 2. Add Button
- **States**: Default, Hover, Active
- Color changes on hover
- Scale effect on click (0.98)
- Bold font weight for emphasis

### 3. Task Item
- **States**: Default, Hover, Completed
- Background color changes on hover
- Completed tasks show:
  - Reduced opacity (0.6)
  - Strikethrough text
  - Muted text color

### 4. Checkbox
- Native styled checkbox
- Custom accent color matching theme
- 22px × 22px size

### 5. Delete Button
- Red color indicates destructive action
- Smaller size (secondary action)
- Hover feedback

### 6. Empty State
- Centered text
- Muted color
- Generous padding
- Hidden when tasks exist

## Interaction Design

### User Flows

#### Adding a Task
1. User types in input field
2. User clicks "Add" or presses Enter
3. Validation checks for empty input
4. Task appears in list
5. Task saved to localStorage
6. Input field clears

#### Completing a Task
1. User clicks checkbox
2. Task style updates immediately
3. Text gets strikethrough
4. Opacity reduces
5. State saved to localStorage

#### Deleting a Task
1. User clicks delete button
2. Task removes immediately
3. Changes saved to localStorage
4. If last task, empty state appears

### Animations & Transitions
- All transitions: 0.3s ease
- Hover effects on interactive elements
- Scale effect on button press
- Smooth opacity changes

## Architecture

### Data Structure
```javascript
tasks = [
  {
    text: "Task description",
    completed: false
  }
]
```

### Key Functions
- **loadTasks()**: Loads tasks from localStorage on app initialization
- **saveTasks()**: Saves tasks array to localStorage as JSON
- **render()**: Updates UI based on tasks array
- **addTask()**: Adds new task to array, saves to localStorage, and re-renders
- **toggleTask(index)**: Toggles completion status, saves to localStorage
- **deleteTask(index)**: Removes task from array, saves to localStorage
- **escapeHtml()**: Prevents XSS attacks

### Data Persistence
- **Storage Key**: `todoListTasks`
- **Format**: JSON stringified array of task objects
- **Timing**: Automatic save on every data mutation (add, toggle, delete)
- **Loading**: Tasks loaded once on application initialization
- **Error Handling**: Try-catch blocks prevent localStorage errors from breaking the app

### Security
- HTML escaping on all user input
- No eval() or innerHTML with user content
- Textual content rendered safely

## Responsive Design
- Full width on mobile (with padding)
- Max width constraint on desktop
- Flexible input sizing
- Touch-friendly button sizes (44px minimum)

## Accessibility Considerations
- Semantic HTML elements
- Native form controls
- Keyboard support (Enter key)
- Sufficient color contrast
- Touch targets sized appropriately

## Browser Compatibility
- Modern CSS (flexbox, gradients)
- ES6 JavaScript (arrow functions, template literals)
- localStorage API (supported in all modern browsers)
- No polyfills required for modern browsers
