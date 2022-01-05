# System manual

## Backend initialization
- Open a command line.
- First switch to the directory where docker-compose.yml resides.
- Type `docker build -t <dockername> .` or `sudo docker build -t <dockername> .` if you are working on a linux machine
- Type `docker-compose up` or `sudo docker-compose up` if you are working on a linux machine.
- The server starts working at http://127.0.0.1:8000 address