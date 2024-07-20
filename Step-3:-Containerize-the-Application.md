## 1. Backend Dockerfile
- In the `backend` directory, create a file named `Dockerfile` and add the following code:
  ```dockerfile
  FROM node:14
  WORKDIR /app
  COPY package*.json ./
  RUN npm install
  COPY . .
  EXPOSE 3000
  CMD ["npm", "start"]
  ```
2. Frontend Dockerfile
In the frontend directory, create a file named Dockerfile and add the following code:
 ```
FROM node:14
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
 ```
