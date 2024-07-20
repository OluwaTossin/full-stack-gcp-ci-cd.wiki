## Backend (Node.js)
- In the VSCode terminal, run the following commands:

` mkdir backend
  cd backend
  npm init -y
  npm install express`
![image](https://github.com/user-attachments/assets/e9c08b8f-3ad3-48c5-b40f-da7a7676676f)
![image](https://github.com/user-attachments/assets/b3202d20-3774-40ec-a5ae-be6cce21c3e2)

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
![image](https://github.com/user-attachments/assets/3c4d58bd-969e-45df-8bf7-2b348d0da470)
![image](https://github.com/user-attachments/assets/987e05dc-176e-47b1-b6e4-ce55aeefc3cc)

2. Frontend (React)
In the VSCode terminal, run the following commands:
```
cd ..
npx create-react-app frontend
```
![image](https://github.com/user-attachments/assets/77e6931f-9d1d-49c0-97b4-9848de4dc400)

Start the development server:
```
npm start
```
![image](https://github.com/user-attachments/assets/24d618ab-d2cb-42e1-b986-21d84b0a141d)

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

[Previous: Step 1: Create a Git Repository](./Step-1:-Create-a-Git-Repository)

[Next: Step 3: Containerize the Application](./Step-3:-Containerize-the-Application)