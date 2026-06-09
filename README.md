TinyWebServer
==============

TinyWebServer is a lightweight C++ web server intended for learning and experimenting with networking and concurrent programming techniques.

Features
- Thread pool for managing worker threads
- Non-blocking sockets with epoll (supports ET and LT)
- Configurable Reactor or Proactor event handling
- HTTP request parsing for GET and POST
- Connection timeout handling
- Synchronous and asynchronous logging modes
- Efficient static file serving (images, video, etc.)

Prerequisites
- Unix-like environment (Linux recommended)
- Optional: MySQL server for database-backed authentication

Quick start
1. (Optional) Create a database and user table if using database features:

    CREATE DATABASE yourdb;
    USE yourdb;
    CREATE TABLE user (
        username CHAR(50),
        passwd CHAR(50)
    ) ENGINE=InnoDB;

2. Adjust the database credentials in `main.cpp` if needed.

3. Build the project:

    sh ./build.sh

4. Run the server (default port 9006):

    ./server

Command-line options
- `-p` : port (default 9006)
- `-l` : logging mode (0 = sync, 1 = async)
- `-m` : trigger mode (0 = LT+LT, 1 = LT+ET, 2 = ET+LT, 3 = ET+ET)
- `-o` : graceful close (0 = off, 1 = on)
- `-s` : DB connection pool size (default 8)
- `-t` : thread pool size (default 8)
- `-c` : close logging (0 = on, 1 = off)
- `-a` : actor model (0 = Proactor, 1 = Reactor)

Example

    ./server -p 9007 -l 1 -m 0 -o 1 -s 10 -t 10 -c 1 -a 1

Notes
- For high-load tests, prefer asynchronous logging and disable excessive console output.
- The build script uses a POSIX shell; use Linux or WSL for best compatibility.

Support and license
- This repository is provided for educational purposes. See the `LICENSE` file for terms.
