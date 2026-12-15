# EXPERIMENT 05

## Title

Form Validation and Error Handling in React.

## Aim

To develop a form using React.js with proper form validation and error handling to ensure that users enter valid information before submitting the form.

## Algorithm

1. Start the experiment.
2. Create a new React application using Vite.
3. Install the required dependencies.
4. Open the project in Visual Studio Code.
5. Create a React component using JSX.
6. Design a registration form with name, email, and password fields.
7. Use React state to store user input.
8. Validate the name, email, and password fields.
9. Display error messages for invalid inputs.
10. Display a success message when all inputs are valid.
11. Run the React application in the browser.
12. Stop the application.

## Software Required

1. Node.js
2. React.js
3. Visual Studio Code
4. Vite
5. Google Chrome Web Browser

## Program

### Step 1: Create a React Application

Open VS Code terminal and execute:

```bash
npm create vite@latest form-validation -- --template react
```

### Step 2: Navigate to the Project Folder

```bash
cd form-validation
```

### Step 3: Install Required Dependencies

```bash
npm install
```

### Step 4: Create the React Component

Open `src/App.jsx` and replace the existing code with the following:

```jsx
import React, { useState } from "react";

function App() {
  const [form, setForm] = useState({
    name: "",
    email: "",
    password: ""
  });

  const [errors, setErrors] = useState({});
  const [message, setMessage] = useState("");

  const handleChange = (e) => {
    setForm({
      ...form,
      [e.target.name]: e.target.value
    });
  };

  const handleSubmit = (e) => {
    e.preventDefault();

    let newErrors = {};

    if (!form.name.trim()) {
      newErrors.name = "Name is required";
    }

    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
      newErrors.email = "Enter a valid email";
    }

    if (form.password.length < 6) {
      newErrors.password =
        "Password must contain at least 6 characters";
    }

    setErrors(newErrors);

    if (Object.keys(newErrors).length === 0) {
      setMessage("Registration Successful!");
      setForm({
        name: "",
        email: "",
        password: ""
      });
    } else {
      setMessage("");
    }
  };

  return (
    <div style={{
      textAlign: "center",
      marginTop: "50px",
      fontFamily: "Arial"
    }}>
      <h1>Student Registration Form</h1>

      <form onSubmit={handleSubmit}>
        <input
          type="text"
          name="name"
          placeholder="Enter Name"
          value={form.name}
          onChange={handleChange}
        />
        <p style={{ color: "red" }}>{errors.name}</p>

        <input
          type="text"
          name="email"
          placeholder="Enter Email"
          value={form.email}
          onChange={handleChange}
        />
        <p style={{ color: "red" }}>{errors.email}</p>

        <input
          type="password"
          name="password"
          placeholder="Enter Password"
          value={form.password}
          onChange={handleChange}
        />
        <p style={{ color: "red" }}>{errors.password}</p>

        <button type="submit">Register</button>
      </form>

      <h3 style={{ color: "green" }}>{message}</h3>
    </div>
  );
}

export default App;
```

### Step 5: Run the React Application

Execute the following command:

```bash
npm run dev
```

### Step 6: Open the Application

Open the URL displayed in the terminal, usually:

`http://localhost:5173/`

Enter the student details and click the Register button to test the form validation.

## Output

The following outputs should be obtained:

1. Student registration form displayed successfully.
2. Error message displayed when the name is empty.
3. Error message displayed when an invalid email is entered.
4. Error message displayed when the password contains fewer than 6 characters.
5. Registration successful message displayed when all inputs are valid.

**Screenshots to be attached:**

- React form displayed in the browser.
- Error messages for invalid inputs.
- Successful registration message.
- VS Code showing the React program.
- Terminal showing the React development server running.

## Result

Thus, form validation and error handling were successfully implemented using React.js. User inputs were validated, error messages were displayed for invalid data, and successful registration was confirmed when all fields contained valid information.

## Date of Submission

DD/MM/YYYY
