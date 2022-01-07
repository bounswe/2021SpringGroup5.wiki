# System manual

## Backend initialization
- Open a command line.
- First switch to the directory where docker-compose.yml resides.
- Type `docker build -t <dockername> .` or `sudo docker build -t <dockername> .` if you are working on a linux machine
- Type `docker-compose up` or `sudo docker-compose up` if you are working on a linux machine.
- The server starts working at http://127.0.0.1:8000 address

## Frontend initialization
System requirements: Linux, Windows or Macos operating system and a web browser (Google Chrome recommended)
- In a web browser (recommended Google Chrome), navigate to https://nodejs.org/en/download/ and download Node.js to your local computer.
- Allow cookies in the web browser
- Navigate to the frontend/app folder in the project folder.
- Run the command: `npm install` which installs all required packages.
- Run the command `npm start` which starts the application in the localhost:8000.
