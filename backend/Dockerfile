#Base image
FROM node:20

#sets working directory inside the container for any commands following it like COPY, RUN, CMD
WORKDIR /backend/

#Copies new files or directories from <src> and adds them to the filesystem of the container at the path <dest>
COPY package*.json ./

#Executes any commands in a new layer on top of the current image and commits the result.
#Node Package Manager, it installs dependencies listed in package.json and backend
RUN npm install
 
COPY . .

#service listens on this port
EXPOSE 3000

# Environment variables for database connection
# env makes variables available to all subsequent instructions in the build stage
ENV DB_HOST=mysql
ENV DB_USER=backend
ENV DB_NAME=user_db

#Lets you define the default program that is run once you start the container based on this image. Only once CMD is allowed per Dockerfile.
#start instead of server.js to match package.json if file name server.js is different or changed
CMD ["npm", "start"]