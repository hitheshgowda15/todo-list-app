# To-Do List Application

A modern, responsive to-do list application with local storage functionality built with vanilla JavaScript, HTML, and CSS.

## Features

✅ **Add Tasks** - Easily add new tasks with Enter key or Add button
✅ **Mark Complete** - Check off tasks as you complete them
✅ **Delete Tasks** - Remove individual tasks or bulk operations
✅ **Filter Tasks** - View all, active, or completed tasks
✅ **Statistics** - Real-time count of total, active, and completed tasks
✅ **Local Storage** - Automatically saves all tasks to browser storage
✅ **Responsive Design** - Works seamlessly on desktop and mobile devices
✅ **No Dependencies** - Pure vanilla JavaScript, no frameworks required

## How to Use

### Installation

1. Clone the repository:
```bash
git clone https://github.com/hitheshgowda15/todo-list-app.git
cd todo-list-app
```

2. Open `index.html` in your web browser:
```bash
# Using Python 3
python -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Or simply double-click index.html in your file explorer
```

### Usage

1. **Add a Task**: Type your task in the input field and press Enter or click the "Add Task" button
2. **Complete a Task**: Check the checkbox next to the task to mark it as complete
3. **Delete a Task**: Click the "Delete" button to remove a task
4. **Filter Tasks**:
   - Click "All" to see all tasks
   - Click "Active" to see incomplete tasks
   - Click "Completed" to see finished tasks
5. **Clear Completed**: Click "Clear Completed" to remove all finished tasks
6. **Clear All**: Click "Clear All" to delete all tasks (with confirmation)

## Technical Details

### Local Storage Implementation

The application uses the browser's localStorage API to persist data:

```javascript
// Saving data
localStorage.setItem('todoListData', JSON.stringify(todos));

// Loading data
const todos = JSON.parse(localStorage.getItem('todoListData'));
```

### Data Structure

Each todo object contains:
```javascript
{
  id: Number,              // Unique timestamp-based ID
  text: String,            // Task description
  completed: Boolean,      // Completion status
  priority: String,        // 'high', 'medium', 'low'
  createdAt: String,       // Creation timestamp
  completedAt: String|null // Completion timestamp
}
```

### Class Structure

The app is organized using a `TodoApp` class with methods for:
- `addTodo()` - Add new tasks
- `toggleTodo(id)` - Mark as complete/incomplete
- `deleteTodo(id)` - Delete specific task
- `clearCompleted()` - Remove all completed tasks
- `clearAll()` - Delete all tasks
- `render()` - Update the UI
- `saveToStorage()` - Persist data to localStorage
- `loadFromStorage()` - Load data from localStorage

## Browser Support

Works on all modern browsers that support:
- ES6 JavaScript
- Local Storage API
- CSS Grid and Flexbox

**Tested on:**
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## File Structure

```
todo-list-app/
├── index.html          # HTML structure
├── styles.css          # CSS styling and animations
├── app.js              # JavaScript logic and class
└── README.md           # Documentation
```

## Customization

### Changing Storage Key
Edit the `storageKey` in `app.js`:
```javascript
this.storageKey = 'todoListData'; // Change this
```

### Modifying Colors
Edit CSS variables in `styles.css`:
```css
:root {
    --primary-color: #4f46e5;      /* Main color */
    --danger-color: #ef4444;       /* Delete button color */
    --success-color: #10b981;      /* Success state */
    /* ... more variables ... */
}
```

### Adding Priority Levels
The app already supports priority levels. You can:
1. Add priority selection in the input section
2. Modify the `addTodo()` method to capture priority
3. Style different priority levels in CSS

## Future Enhancement Ideas

- 🔔 Due dates and reminders
- 🏷️ Categories/Tags
- 🌙 Dark mode toggle
- ☁️ Cloud sync with backend
- 📱 PWA functionality
- 🔍 Search and filter
- 📊 Advanced statistics
- 🎨 Custom themes

## Performance Considerations

- **Efficient DOM Updates**: Only re-renders when data changes
- **HTML Escaping**: Prevents XSS attacks
- **Error Handling**: Try-catch for storage operations
- **Debounced Saves**: Storage updated after UI changes
- **Minimal Dependencies**: No external libraries

## Browser DevTools

To inspect stored data in Chrome/Firefox:
1. Open DevTools (F12)
2. Go to Application → Local Storage
3. Select your domain
4. Find `todoListData` key

## License

MIT License - Feel free to use and modify

## Support

For issues or suggestions, please open an issue on GitHub.

---

**Created with ❤️ by Hithesh Gowda**