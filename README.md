# Simple Todo List App

A simple Node.js todo list application built with Express.js.

## Features

- ✅ Add new todos
- ✅ Mark todos as complete/incomplete
- ✅ Edit existing todos
- ✅ Delete todos
- ✅ Filter todos (All, Active, Completed)
- ✅ Clear all completed todos
- ✅ Real-time statistics
- 📱 Responsive design

## Installation

1. Navigate to the project directory:
   ```bash
   cd "C:\Users\souji\OneDrive\Desktop\Learning\Projects\Docker\simple-to-do-list"
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

## Usage

1. Start the server:
   ```bash
   npm start
   ```

2. Open your browser and go to: http://localhost:3000

## API Endpoints

- `GET /api/todos` - Get all todos
- `POST /api/todos` - Add a new todo
- `PUT /api/todos/:id` - Update a todo
- `DELETE /api/todos/:id` - Delete a todo

## Project Structure

```
simple-to-do-list/
├── package.json          # Node.js dependencies
├── server.js             # Express server
├── README.md             # This file
└── public/               # Static files
    ├── index.html        # Main HTML page
    ├── style.css         # CSS styles
    └── script.js         # Frontend JavaScript
```

## Technologies Used

- **Backend**: Node.js, Express.js
- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Storage**: In-memory (resets on server restart)

## License

MIT License
