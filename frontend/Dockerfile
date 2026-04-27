FROM node:22 AS builder

# Create project folder
WORKDIR /application

# Create a fresh Vite React project INSIDE Docker
RUN npm create vite@latest frontend -- --template react

# Go inside the new project
WORKDIR /application/frontend

# Install dependencies
RUN npm install

# Copy your React code WITHOUT deleting Vite files
# (Only replace files that exist in src/)
COPY src ./src

# Expose Vite dev server port
EXPOSE 5173

# Start Vite development server
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
