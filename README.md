
# EldenGuesser

**Bachelor's Thesis Project — Sapienza University of Rome, 2026**

![Project](https://img.shields.io/badge/Project-Bachelor's_Thesis-8B1E3F?style=flat-square)
![Team](https://img.shields.io/badge/Team-3_developers-555555?style=flat-square)
[![Live Demo](https://img.shields.io/badge/Live-Demo-2EA44F?style=flat-square)](https://eldenguesser.alwaysdata.net/)

## Project overview

EldenGuesser is a web-based location guessing game inspired by GeoGuessr and set in the world of Elden Ring.

Developed as a university team project, it subsequently became the subject of my Bachelor's thesis, focusing on game logic and data persistence.

| Feature | Details |
|---|---|
| Locations | 94 |
| Interactive maps | 2 |
| Rounds per game | Up to 5 |
| Difficulty modes | 4 |
| Maximum score | 25,000 points |
| Team size | 3 developers |

<p align="center">
  <img src="assets/gameplay.png" alt="Gameplay interface and interactive map" width="85%">
</p>

<p align="center">
  <em>Gameplay interface, interactive map and round controls.</em>
</p>

## My contributions

My work focused on the game lifecycle, scoring system, data persistence and global leaderboard.

- Game state management and round progression.
- Randomized location selection using Fisher–Yates shuffle.
- Coordinate conversion and distance-based scoring.
- Asynchronous client-server communication.
- Transactional storage of game results in PostgreSQL.
- Global leaderboard, filtering and pagination.
- Functional testing and identification of score integrity limitations.

<p align="center">
  <img src="assets/game-results.png" alt="Game results and round history" width="75%">
</p>

<p align="center">
  <em>Final game summary and detailed round history.</em>
</p>

## System architecture

```mermaid
flowchart TD
    A["Browser / JavaScript"]
    B["Location dataset / JSON"]
    C["Game logic and scoring"]
    D["PHP backend"]
    E[("PostgreSQL")]
    F["Global leaderboard / XML"]
    G["Local storage"]

    B --> A
    A --> C
    C -->|JSON POST| D
    D -->|Transaction| E
    E --> D
    D -->|XML response| F
    F --> A
    C --> G
    G -.->|Local fallback| F
```

The browser handles gameplay and scoring, while the backend manages result persistence and leaderboard retrieval.

## Technical decisions

### Randomized location selection

The Fisher–Yates algorithm is used to shuffle eligible locations and prevent repeated locations within the same game.

### Distance-based scoring

The scoring system uses Euclidean distance and an exponential decay function normalized by the map diagonal.

This approach rewards accurate guesses while keeping scoring consistent with proportional changes in map scale.

<p align="center">
  <img src="assets/scoring-curve.png" alt="Normalized exponential scoring function" width="85%">
</p>

<p align="center">
  <em>Relationship between normalized distance error and round score.</em>
</p>

### Transactional data persistence

Game results and individual rounds are stored within a single PostgreSQL transaction.

Commit and rollback mechanisms ensure that incomplete database operations do not leave inconsistent game records.

### Asynchronous communication

The application exchanges JSON and XML data through asynchronous HTTP requests.

Leaderboard retrieval is coordinated with the completion of database transactions so that updated results can be displayed without reloading the entire page.

<p align="center">
  <img src="assets/leaderboard.png" alt="Global leaderboard and match details" width="80%">
</p>

<p align="center">
  <em>Global leaderboard with filtering, pagination and detailed match results. Player nicknames have been anonymized.</em>
</p>

### Data integrity and security considerations

During the thesis analysis, I identified limitations associated with trusting client-generated scores.

A proposed architectural improvement is to move score verification to the server, improving the integrity of stored results.

## Technology stack

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square)
![JSON](https://img.shields.io/badge/JSON-555555?style=flat-square)
![XML](https://img.shields.io/badge/XML-E34F26?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Future improvements

- Server-side score verification.
- Difficulty-specific leaderboard queries.
- Improved synchronization between game state and UI controls.

## Academic context

- **University:** Sapienza University of Rome
- **Degree:** Computer and Automation Engineering
- **Course:** Web Technologies and Systems
- **Academic year:** 2025–2026

## Repository scope

This repository is a technical showcase of my individual contribution to a collaborative academic project.

The original source code remains private and is not distributed through this repository.

The screenshots and technical illustrations are taken from my Bachelor's thesis.

## Disclaimer

EldenGuesser is an unofficial, non-commercial academic project developed for educational purposes.

This project is not affiliated with or endorsed by FromSoftware or Bandai Namco Entertainment.

Elden Ring and its associated intellectual property belong to their respective rights holders.

[Explore the live application](https://eldenguesser.alwaysdata.net/)
