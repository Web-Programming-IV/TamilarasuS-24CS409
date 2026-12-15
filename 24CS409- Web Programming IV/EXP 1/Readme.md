# EXPERIMENT 01

## Title
Introduction to MERN Stack.

## Aim
To study and understand the MERN Stack technology and its components (MongoDB, Express.js, React.js, and Node.js) and to create a basic full-stack web application using these technologies.

## Algorithm
1. Start the experiment.
2. Install Node.js and MongoDB on the system.
3. Create a new project folder.
4. Initialize the Node.js project using `npm init -y`.
5. Install Express.js and other required dependencies.
6. Create a React application for the frontend.
7. Connect the frontend with the backend using REST APIs.
8. Connect the backend with MongoDB to store and retrieve data.
9. Run the backend and frontend applications.
10. Verify that the application works successfully.
11. Stop the application.

## Software Required
1. MongoDB
2. Node.js
3. Express.js
4. React.js
5. Visual Studio Code
6. Google Chrome Web Browser

## Program

### Step 1: Create a Project Folder

Open VS Code terminal and execute:

```bash
mkdir mern-experiment
cd mern-experiment
npm init -y
```

### Step 2: Install Express.js and MongoDB Dependencies

```bash
npm install express mongoose cors
```

### Step 3: Create a Backend File

Create a file named `server.js` and type the following code:

```javascript
const express = require("express");
const mongoose = require("mongoose");
const cors = require("cors");

const app = express();

app.use(cors());
app.use(express.json());

mongoose.connect("mongodb://127.0.0.1:27017/mernDB")
.then(() => console.log("MongoDB Connected"))
.catch(err => console.log(err));

app.get("/", (req, res) => {
    res.send("Welcome to MERN Stack Application");
});

app.listen(5000, () => {
    console.log("Server running on port 5000");
});
```

### Step 4: Run the Backend Server

```bash
node server.js
```

### Step 5: Create the React Frontend

Open another terminal and execute:

```bash
npm create vite@latest frontend -- --template react
cd frontend
npm install
npm run dev
```

### Step 6: Display the MERN Stack Message in React

Replace the contents of `frontend/src/App.jsx` with the following code:

```jsx
function App() {
  return (
    <div>
      <h1>Welcome to MERN Stack</h1>
      <h2>MongoDB</h2>
      <h2>Express.js</h2>
      <h2>React.js</h2>
      <h2>Node.js</h2>
    </div>
  );
}

export default App;
```

## Output

The following outputs should be obtained:

1. VS Code showing the MERN project structure.
2. Terminal showing the MongoDB connection and backend server running.
3. Browser displaying the React application with the MERN Stack components.

**Screenshots to be attached:**
- Backend server execution.
- MongoDB connection successful.
- React frontend output in the browser.

## Result

Thus, the MERN Stack environment was successfully studied and a basic full-stack web application was created using MongoDB, Express.js, React.js, and Node.js.

## Date of Submission

DD/MM/YYYY