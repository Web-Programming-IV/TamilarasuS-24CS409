# EXPERIMENT 03

## Title

Building the Frontend with React.

## Aim

To develop an interactive and user-friendly frontend application using React.js and understand the concepts of components, JSX, and rendering in React.

## Algorithm

1. Start the experiment.
2. Create a new React application using Vite.
3. Install the required dependencies.
4. Open the project in Visual Studio Code.
5. Create a React component using JSX.
6. Design the frontend using HTML elements and CSS.
7. Add headings, input fields, buttons, and other UI elements.
8. Use React state to manage user input.
9. Render the React application in the browser.
10. Verify the frontend application.
11. Stop the application.

## Software Required

1. Node.js
2. React.js
3. Visual Studio Code
4. Web Browser (Google Chrome)
5. Vite

## Program

### Step 1: Create a React Application

Open VS Code terminal and execute:

```bash
npm create vite@latest react-frontend -- --template react
```

### Step 2: Navigate to the Project Folder

```bash
cd react-frontend
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Open the Project in VS Code

```bash
code .
```

### Step 5: Create the React Component

Open `src/App.jsx` and replace the existing code with the following:

```jsx
import React, { useState } from "react";

function App() {
  const [name, setName] = useState("");

  return (
    <div style={{
      textAlign: "center",
      marginTop: "100px",
      fontFamily: "Arial"
    }}>

      <h1>Student Registration</h1>

      <input
        type="text"
        placeholder="Enter your name"
        value={name}
        onChange={(e) => setName(e.target.value)}
      />

      <br /><br />

      <button onClick={() => alert("Welcome " + name)}>
        Submit
      </button>

      <h2>Welcome to React.js</h2>

    </div>
  );
}

export default App;
```

### Step 6: Run the React Application

Execute the following command:

```bash
npm run dev
```

### Step 7: Open the Application

Open the URL displayed in the terminal, usually:

`http://localhost:5173/`

The React frontend application will be displayed in the browser.

## Output

The following outputs should be obtained:

1. React application created successfully using Vite.
2. Student Registration heading displayed in the browser.
3. Input field displayed to enter the student's name.
4. Submit button displayed on the webpage.
5. Welcome message displayed when the Submit button is clicked.

**Screenshots to be attached:**

- React project structure in VS Code.
- React development server running in the terminal.
- Student Registration page displayed in the browser.
- Welcome alert after clicking the Submit button.

## Result

Thus, the frontend application was successfully developed using React.js with JSX components, input fields, buttons, and state management.

## Date of Submission

DD/MM/YYYY
