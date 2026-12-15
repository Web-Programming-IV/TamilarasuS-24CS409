# EXPERIMENT 04

## Title

User Authentication with JWT.

## Aim

To implement secure user authentication using JSON Web Token (JWT) in a MERN Stack application and understand user registration, login, password encryption, and token-based authentication.

## Algorithm

1. Start the experiment.
2. Create a Node.js project.
3. Install Express.js, Mongoose, Bcrypt.js, JSON Web Token, and CORS packages.
4. Create an Express server.
5. Connect the application to MongoDB using Mongoose.
6. Create a User schema with name, email, and password fields.
7. Implement the user registration API.
8. Encrypt the password using Bcrypt.js before storing it.
9. Implement the login API to verify user credentials.
10. Generate a JWT token after successful login.
11. Verify the JWT token using authentication middleware.
12. Test the registration and login APIs using Postman.
13. Stop the server.

## Software Required

1. MongoDB
2. Node.js
3. Express.js
4. Mongoose
5. JSON Web Token (JWT)
6. Bcrypt.js
7. Visual Studio Code
8. Postman

## Program

### Step 1: Create a Project Folder

Open VS Code terminal and execute:

```bash
mkdir jwt-auth
cd jwt-auth
npm init -y
```

### Step 2: Install Required Packages

```bash
npm install express mongoose bcryptjs jsonwebtoken cors
```

### Step 3: Create a Server File

Create a file named `server.js` and type the following code:

```javascript
const express = require("express");
const mongoose = require("mongoose");
const bcrypt = require("bcryptjs");
const jwt = require("jsonwebtoken");
const cors = require("cors");

const app = express();

app.use(cors());
app.use(express.json());

const SECRET_KEY = "mysecretkey";

mongoose.connect("mongodb://127.0.0.1:27017/userDB")
.then(() => console.log("MongoDB Connected"))
.catch(err => console.log(err));

const User = mongoose.model("User", {
    name: String,
    email: String,
    password: String
});

// User Registration
app.post("/register", async (req, res) => {
    const { name, email, password } = req.body;

    const hashedPassword = await bcrypt.hash(password, 10);

    const user = new User({
        name,
        email,
        password: hashedPassword
    });

    await user.save();

    res.send("User Registered Successfully");
});

// User Login
app.post("/login", async (req, res) => {
    const { email, password } = req.body;

    const user = await User.findOne({ email });

    if (!user) {
        return res.status(400).send("User Not Found");
    }

    const validPassword = await bcrypt.compare(
        password,
        user.password
    );

    if (!validPassword) {
        return res.status(400).send("Invalid Password");
    }

    const token = jwt.sign(
        { id: user._id },
        SECRET_KEY,
        { expiresIn: "1h" }
    );

    res.json({
        message: "Login Successful",
        token: token
    });
});

// Authentication Middleware
function verifyToken(req, res, next) {
    const token = req.headers.authorization;

    if (!token) {
        return res.status(401).send("Access Denied");
    }

    try {
        const verified = jwt.verify(
            token.replace("Bearer ", ""),
            SECRET_KEY
        );

        req.user = verified;
        next();
    } catch (error) {
        res.status(400).send("Invalid Token");
    }
}

// Protected Route
app.get("/profile", verifyToken, (req, res) => {
    res.send("Welcome! You are authenticated.");
});

app.listen(5000, () => {
    console.log("Server running on port 5000");
});
```

### Step 4: Run the Server

```bash
node server.js
```

### Step 5: Test User Registration Using Postman

URL: `http://localhost:5000/register`

Method: POST

JSON Body:

```json
{
    "name": "Arun",
    "email": "arun@gmail.com",
    "password": "123456"
}
```

Expected Output:

```text
User Registered Successfully
```

### Step 6: Test User Login Using Postman

URL: `http://localhost:5000/login`

Method: POST

JSON Body:

```json
{
    "email": "arun@gmail.com",
    "password": "123456"
}
```

Expected Output:

```json
{
    "message": "Login Successful",
    "token": "generated_jwt_token"
}
```

The actual token will be generated automatically.

### Step 7: Test Protected Route

URL: `http://localhost:5000/profile`

Method: GET

In Postman, select Authorization → Bearer Token and paste the JWT token received after login.

Expected Output:

```text
Welcome! You are authenticated.
```

## Output

The following outputs should be obtained:

1. MongoDB connection successful.
2. User registration completed successfully.
3. User login completed successfully.
4. JWT token generated after successful login.
5. Protected route accessed successfully using the JWT token.
6. Invalid login credentials rejected.

**Screenshots to be attached:**

- VS Code showing the JWT authentication program.
- Terminal showing the server running and MongoDB connected.
- Postman user registration output.
- Postman login output with generated JWT token.
- Postman protected route output.

## Result

Thus, user authentication was successfully implemented using JSON Web Token (JWT), Express.js, and MongoDB. User registration, password encryption, login verification, and token-based authentication were performed successfully.

## Date of Submission

DD/MM/YYYY
