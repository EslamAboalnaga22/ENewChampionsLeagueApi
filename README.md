# ⚽ UEFA Champions League New Format Simulator API

**NewChampionsLeagueApi** is a comprehensive backend engine designed to simulate the entire journey of the UEFA Champions League under its new format. From the initial automated draw of 36 teams to the crowning of the champion in the grand final, this API manages the complex logic of the modern football era.

---

## 🎥 Project Showcase

Check out my LinkedIn post to see the project in action:

🔗 [View Project on LinkedIn](https://lnkd.in/p/enkMuQRv)

---

## 🚀 Core Functionality

- **Automated League Draw:** Input all 36 participating teams with their rank and let the API generate the full fixture list according to the new league phase regulations.
- **Dynamic League Table:** A centralized table that tracks points, goals scored, goals conceded, and goal difference in real-time as match results are entered.
- **Match Management:** Endpoints to input match scores, which automatically update the standings and team statistics.
- **Knockout Stage Transition:** Once the league phase concludes, the API intelligently handles the transition to the knockout rounds (Play-offs and Round of 16).
- **Tournament Progression:** Manages the bracket from the Round of 16, Quarter-finals, and Semi-finals, all the way to the Final.

---

## ✨ Key Features

- **New Format Logic:** Implements the Swiss-style league system replacing the old group stage.
- **Scalable Architecture:** Built with high performance to process multiple simulations and data updates simultaneously.
- **Real-time Statistics:** Instant calculation of team rankings and qualification status.

---

## 🛠️ Tech Stack & Architecture

- **Framework:** .NET Web API (C#)
- **Architecture:** Clean Architecture (Separation of Concerns)
- **Design Patterns:** - **CQRS (Command Query Responsibility Segregation):** Separating read and write operations for optimized performance.
  - **MediatR:** Implementing the Mediator pattern to decouple in-process messaging and handle commands/queries.
- **Data Access:** - **Entity Framework Core:** Object-Relational Mapper (ORM).
  - **SQL Server:** Robust relational database for tournament data persistence.
- **Mapping:** **AutoMapper** for seamless object-to-object mapping between entities and DTOs.
- **Documentation:** **Swagger UI** for interactive API exploration and testing.

---

## 🏁 How it Works

1. **Initialization:** Add 36 teams with their to the system.
2. **The Draw:** Trigger the draw engine to create the league phase schedule.
3. **Gameplay:** Submit match results through the API.
4. **Final Standings:** The system determines the top 8 (direct qualification) and the next 16 (play-offs).
5. **Knockout:** Move through the bracket until a winner is determined.

---

## 📸 Screenshots
### Api Endpoints
![Api 1](screenshots/API/API-CL1.png) 
![Api 2](screenshots/API/API-CL2.png)
![Api 3](screenshots/API/API-CL3.png)

### Part 1 [ Gropus ]
![Intro 1](screenshots/Groups/Intro-Part1.png)

### Teams
![Teams](screenshots/Groups/Teams.png)

### Matches For Ever Pot
![Pot1](screenshots/Groups/Pot1-Matches.png)
![Pot2](screenshots/Groups/Pot2-Matches.png)
![Pot3](screenshots/Groups/Pot3-Matches.png)
![Pot4](screenshots/Groups/Pot4-Matches.png)

### Matches With Results
![Matches With Results](screenshots/Groups/Group-Matches-With-Results.png)


| Table Before Matches | Table After Matches |
|----------------------|---------------------|
| ![Table Before Matches](screenshots/Groups/TableInStart.png) | ![Table After Matches](screenshots/Groups/TableAllMatches.png) |

### Part 2 [ Knockouts ]
![Intro 2](screenshots/Groups/Intro-Part2.png)

| Knockout-Matches-No-Result | Knockout-Matches-With-Result |
|----------------------------|------------------------------|
| ![Knockout-Matches-No-Result](screenshots/Knockout/Knockout-Playoff-Matches-No-Result.png) | ![Knockout-Matches-With-Result](screenshots/Knockout/Knockout-Playoff-Matches-With-Result.png) |

| RoundOf16-Matches-No-Result | RoundOf16-Matches-With-Result |
|-----------------------------|-------------------------------|
| ![RoundOf16-Matches-No-Result](screenshots/Knockout/RoundOf16-Matches-No-Result.png) | ![RoundOf16-Matches-With-Result](screenshots/Knockout/RoundOf16-Matches-With-Result.png) |

| Quarterfinals-Matches-No-Result | Quarterfinals-Matches-With-Result |
|-----------------------------|-------------------------------|
| ![Quarterfinals-Matches-No-Result](screenshots/Knockout/Quarterfinals-Matches-No-Result.png) | ![Quarterfinals-Matches-No-Result](screenshots/Knockout/Quarterfinals-Matches-With-Result.png) |

| Semifinals-Matches-No-Result | Semifinals-Matches-With-Result |
|------------------------------|--------------------------------|
| ![Semifinals-Matches-No-Result](screenshots/Knockout/Semifinals-Matches-No-Result.png) | ![Semifinals-Matches-With-Result](screenshots/Knockout/Semifinals-Matches-With-Result.png) |

| Final-Match-No-Result | Final-Match-With-Result |
|-----------------------|-------------------------|
| ![Final-Match-No-Result](screenshots/Knockout/Final-Match-No-Result.png) | ![Final-Match-With-Result](screenshots/Knockout/Final-Match-With-Result.png) |



---

## 👨‍💻 Author
**Eslam Mohamed**
* LinkedIn: [@Eslam Aboalnaga](www.linkedin.com/in/eslam-aboalnaga)
