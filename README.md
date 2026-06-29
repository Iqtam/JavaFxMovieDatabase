# MovieDatabase

A JavaFX desktop application for managing a movie database across multiple production companies. It uses a client-server architecture with Java sockets so companies can browse, search, add, and transfer movies in real time.

Demo: [YouTube](https://www.youtube.com/watch?v=_v6wEVlc0mw&t=206s)

---

## Features

- **Login** — Company-based authentication. Each production company logs in with its company name as both username and password.
- **View All Movies** — Table view of every movie owned by the logged-in company.
- **Add Movie** — Submit a new movie to the server (title, year, genres, running time, budget, revenue).
- **Search Movies** — Filter the company's movie list by:
  - Title
  - Release year
  - Genre
  - Running time
- **Total Profit** — View profit calculations (`revenue − budget`) across all owned movies.
- **Max Revenue** — Identify the movie(s) with the highest revenue.
- **Recent Movies** — Browse the most recently added entries.
- **Transfer Movie** — Transfer ownership of a movie to another company in real time over the socket connection.
- **Logout** — Return to the login screen without closing the app.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 11 |
| UI | JavaFX 17.0.2 (FXML) |
| Build | Gradle 7.5 |
| Networking | Java Sockets (port 33333) with Java serialization |
| UI Libraries | ControlsFX 11.1.1, FormsFX 11.5.0, BootstrapFX 0.4.0 |

---

## Project Structure

```
MovieDatabase-main/
├── src/main/
│   ├── java/
│   │   ├── sample/              # JavaFX client controllers
│   │   │   ├── Main.java        # Application entry point (JavaFX)
│   │   │   ├── LoginController.java
│   │   │   ├── HomeController.java
│   │   │   ├── AddMovieController.java
│   │   │   ├── AllMovieController.java
│   │   │   ├── SearchMovieController.java
│   │   │   ├── SearchByTitleController.java
│   │   │   ├── SearchByGenreController.java
│   │   │   ├── SearchByReleaseYearController.java
│   │   │   ├── SearchByRunningTimeController.java
│   │   │   ├── TotalProfitController.java
│   │   │   ├── MaxRevenueController.java
│   │   │   ├── RecentMovieController.java
│   │   │   └── ReadThread.java  # Client-side socket reader thread
│   │   ├── server/              # Server-side logic
│   │   │   ├── Server.java      # TCP server (port 33333)
│   │   │   ├── Movie.java       # Movie model (Serializable)
│   │   │   ├── TransferMovie.java
│   │   │   ├── ReadThreadServer.java
│   │   │   └── CloseThreadServer.java
│   │   └── util/
│   │       ├── NetworkUtil.java  # Socket I/O wrapper
│   │       └── LoginDTO.java     # Login/session data transfer object
│   └── resources/sample/        # FXML layouts and assets
├── movies.txt                   # Movie database (CSV, loaded at server start)
├── build.gradle
└── settings.gradle
```

---

## Data Format

Movies are stored in `movies.txt`, one record per line, comma-separated:

```
Title,ReleaseYear,Genre1,Genre2,Genre3,RunningTime(min),Company,Budget,Revenue
```

Example:
```
Toy Story,1995,Animation,Comedy,Family,81,Pixar Animation Studios,30000000,373554033
```

- `Genre2` and `Genre3` may be empty.
- `Budget` and `Revenue` are in USD (long integers).
- `Profit` is computed automatically as `Revenue − Budget`.

---

## Authentication

The server builds a user map from `movies.txt` at startup. Each distinct company name becomes a valid username, and the **password is the company name itself** (e.g., username `Pixar Animation Studios`, password `Pixar Animation Studios`).

---

## Getting Started

### Prerequisites

- Java 11 or later
- Gradle (or use the included `gradlew` wrapper)

### 1. Start the Server

The server must be running before any client connects.

```bash
# From the project root
./gradlew run --args="server"
```

Or run `server.Server.main()` directly from your IDE. The server reads `movies.txt` from the working directory and listens on **port 33333**.

### 2. Start the Client

```bash
./gradlew run
```

Or run `sample.Main.main()` from your IDE. The client connects to `127.0.0.1:33333`.

### Build a distributable

```bash
./gradlew jlink
# Output ZIP: build/distributions/app-<platform>.zip
```

---

## How It Works

1. **Server startup** — Reads `movies.txt`, builds an in-memory movie list and a company→password map.
2. **Client login** — Sends a `LoginDTO` over the socket. The server validates credentials, filters movies by company, and sends the list back.
3. **Add movie** — Client sends a `Movie` object to the server, which appends it to the in-memory list.
4. **Transfer movie** — Client sends a `TransferMovie` object. The server updates the movie's company field and forwards the object to the receiving company's socket if it is online.
5. **All views** — Data displayed comes from the `LoginDTO` that the server returned at login; the `AllMovieController` polls for incoming transfer updates every 500 ms and refreshes the table.
