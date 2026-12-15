# EXPERIMENT 02

## Title

Building REST APIs with Express.js and MongoDB.

## Aim

To develop RESTful APIs using Express.js and MongoDB to perform basic CRUD (Create, Read, Update, and Delete) operations on a database.

## Algorithm

1. Start the experiment.
2. Create a Node.js project using `npm init -y`.
3. Install Express.js, Mongoose, and CORS packages.
4. Create an Express server.
5. Connect the application to MongoDB using Mongoose.
6. Create a schema and model for storing data.
7. Define REST API routes for CRUD operations.
8. Use POST method to insert new records.
9. Use GET method to retrieve records.
10. Use PUT method to update existing records.
11. Use DELETE method to remove records.
12. Test all API endpoints and verify the results.
13. Stop the server.

## Software Required

1. MongoDB
2. Node.js
3. Express.js
4. Mongoose
5. Visual Studio Code
6. Postman or Web Browser

## Program

### Step 1: Create a Project Folder

```bash
mkdir rest-api
cd rest-api
npm init -y
```

### Step 2: Install Required Packages

```bash
npm install express mongoose cors
```

### Step 3: Create a Server File

Create a file named `server.js` and type the following code:

```javascript
const express = require("express");
const mongoose = require("mongoose");
const cors = require("cors");

const app = express();

app.use(cors());
app.use(express.json());

mongoose.connect("mongodb://127.0.0.1:27017/studentDB")
.then(() => console.log("MongoDB Connected"))
.catch(err => console.log(err));

const Student = mongoose.model("Student", {
    name: String,
    department: String,
    age: Number
});

// CREATE - Add Student
app.post("/students", async (req, res) => {
    const student = new Student(req.body);
    await student.save();
    res.send("Student Added Successfully");
});

// READ - Get Students
app.get("/students", async (req, res) => {
    const students = await Student.find();
    res.json(students);
});

// UPDATE - Update Student
app.put("/students/:id", async (req, res) => {
    await Student.findByIdAndUpdate(req.params.id, req.body);
    res.send("Student Updated Successfully");
});

// DELETE - Delete Student
app.delete("/students/:id", async (req, res) => {
    await Student.findByIdAndDelete(req.params.id);
    res.send("Student Deleted Successfully");
});

app.listen(5000, () => {
    console.log("Server running on port 5000");
});
```

### Step 4: Run the Server

```bash
node server.js
```

### Step 5: Test REST API Endpoints

Use Postman to test the following API operations.

**1. POST – Add Student**

URL: `http://localhost:5000/students`

Method: POST

JSON Body:

```json
{
    "name": "Arun",
    "department": "CSE",
    "age": 20
}
```

**2. GET – View Students**

URL: `http://localhost:5000/students`

Method: GET

**3. PUT – Update Student**

URL: `http://localhost:5000/students/ID`

Method: PUT

JSON Body:

```json
{
    "name": "Arun Kumar",
    "department": "IT",
    "age": 21
}
```

Replace `ID` with the actual MongoDB document ID returned by the GET request.

**4. DELETE – Delete Student**

URL: `http://localhost:5000/students/ID`

Method: DELETE

Replace `ID` with the actual MongoDB document ID.

## Output

The following outputs should be obtained:

1. MongoDB connection successful.
2. Student record inserted successfully.
3. Student records displayed using GET API.
4. Student record updated successfully.
5. Student record deleted successfully.

**Screenshots to be attached:**
- Express server running in VS Code terminal.
- MongoDB database showing student records.
- Postman POST request output.
- Postman GET request output.
- Postman PUT request output.
- Postman DELETE request output.

## Result

Thus, RESTful APIs were successfully developed using Express.js and MongoDB, and CRUD operations (Create, Read, Update, and Delete) were performed successfully.

## Date of Submission

DD/MM/YYYY
