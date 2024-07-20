# Step 2: Set Up a Simple Full-Stack Application

## 1. Backend (Node.js)
- In the VSCode terminal, run the following commands:

` mkdir backend
  cd backend
  npm init -y
  npm install express`

Create a file named index.js in the backend directory and add the following code:

```const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;
app.get('/', (req, res) => {
  res.send('Hello, World!');
});
app.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}`);
});
```
Update the package.json script:

```{
  "name": "backend",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "description": "",
  "dependencies": {
    "express": "^4.19.2"
  }
}
```
Now, run the start command:

```
npm start
```
2. Frontend (React)
In the VSCode terminal, run the following commands:
```
cd ..
npx create-react-app frontend
```
Start the development server:
```
npm start
```
Modify the frontend/src/App.js file to fetch data from the backend:
```
import React, { useEffect, useState } from 'react';
import './App.css';

function App() {
  const [message, setMessage] = useState('');

  useEffect(() => {
    fetch('http://localhost:3000')
      .then(response => response.text())
      .then(data => setMessage(data));
  }, []);

  return (
    <div className="App">
      <header className="App-header">
        <p>{message}</p>
      </header>
    </div>
  );
}

export default App;
```
Commit and Push Changes to Git:
```
git add .
git commit -m "Set up basic backend and frontend applications, and added Docker support"
git push origin main
```