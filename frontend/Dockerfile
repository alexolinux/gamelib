# Use an official Node.js runtime as a parent image
ARG NODE_VERSION=27.0.0-alpha.0.5.0-alpine3.25
FROM node:${NODE_VERSION}

# Set the working directory
WORKDIR /usr/src/app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install app dependencies
RUN npm install

# Copy the rest of the application's source code
COPY . .

# Build the app for production
RUN npm run build

# Expose the port the app runs on
EXPOSE 5173

# Define the command to run the app
CMD ["npm", "run", "dev"]
