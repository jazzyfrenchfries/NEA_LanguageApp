# French Learning Application 🇫🇷

A web-based French learning application developed as part of my A-Level Computer Science NEA. The application provides an interactive platform for users to practise and improve their French through vocabulary, verb conjugation, and listening comprehension exercises.

---


## Features

The application includes several interactive learning features:

- **User Registration and Login** – Users can create accounts and securely log in.
- **Vocabulary Practice** – Users can test their knowledge of French vocabulary through interactive questions.
- **Verb Conjugation** – Exercises covering different French verbs, pronouns, and tenses.
- **Listening Comprehension** – Audio-based exercises that test users' understanding of spoken French.
- **Hints and Answer Options** – Supporting information and answer choices to assist with learning.
- **Score Tracking** – Records users' exercise results and overall scores.
- **Leaderboard** – Allows users to compare their total scores with other users.

---

##  Technologies Used

| Technology | Purpose |
| :--- | :--- |
| **C#** | Main programming language |
| **.NET 9** | Application framework |
| **Blazor** | Interactive web interface |
| **Blazor Interactive Server** | Server-side interactivity |
| **Microsoft SQL Server** | Relational database |
| **Microsoft.Data.SqlClient** | Database connectivity |
| **HTML and CSS** | Page structure and styling |
| **BootstrapBlazor** | UI components |
| **Blazored.Toast** | Notification messages |
| **Blazored.Modal** | Modal dialogs |
| **Blazored.LocalStorage** | Browser local storage |

---

## 📸 Screenshots

<!-- Add screenshots to the Screenshots folder in your repository and update the filenames below. -->

| Home Page | Vocabulary |
| :---: | :---: |
| ![Home Page](Screenshots/home.png) | ![Vocabulary](Screenshots/vocabulary.png) |

| Conjugation | Listening |
| :---: | :---: |
| ![Conjugation](Screenshots/conjugation.png) | ![Listening](Screenshots/listening.png) |

| Leaderboard |
| :---: |
| ![Leaderboard](Screenshots/leaderboard.png) |

---
##  Database Structure

The application uses Microsoft SQL Server to store user information, exercise questions, and scores. The database consists of five main tables:

| Table | Description |
| :--- | :--- |
| **`Users`** | Stores usernames, email addresses, password hashes, and total scores. |
| **`UserScores`** | Records exercise attempts, results, and completion dates. |
| **`VocabularyBank`** | Stores French vocabulary, English translations, hints, and categories. |
| **`ConjugationBank`** | Stores French verbs, pronouns, tenses, and correct conjugations. |
| **`ListeningBank`** | Stores audio file paths, correct answers, transcripts, and hints. |

### Database Relationships
- Each user has a unique `UserID`.
- Each user can have multiple associated records in `UserScores`.
- `UserScores.UserID` references `Users.UserID` through a foreign key.
- Exercise questions are stored separately in their respective question banks.

---

##  Installation and Setup

Follow these instructions to run the application locally.

### Prerequisites
Before you begin, ensure you have the following installed on your machine:
- [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- [Microsoft SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) (or SQL Server Express / LocalDB)
- An IDE such as [Visual Studio 2022](https://visualstudio.microsoft.com/) (v17.12+) or [VS Code](https://code.visualstudio.com/)

### Step-by-Step Setup

1. **Clone the repository**
   
3. **Set up the Database**
   - Open SQL Server Management Studio (SSMS) or your preferred SQL tool.
   - Create a new database (e.g., `FrenchLearningDB`).
   - Run the provided SQL script (e.g., `Database/schema.sql`) to create the required tables (`Users`, `UserScores`, `VocabularyBank`, `ConjugationBank`, `ListeningBank`) and seed initial question data.

4. **Configure the Connection String**
   - Open `appsettings.json` in the root of the project.
   - Update the `DefaultConnection` string to match your local SQL Server instance:
   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Server=localhost;Database=FrenchLearningDB;Trusted_Connection=True;TrustServerCertificate=True;"
     }
   }
   ```

5. **Restore Dependencies & Run the Application**
   ```bash
   dotnet restore
   dotnet run
   ```
   - Open your browser and navigate to the local URL shown in the terminal (typically `https://localhost:5001` or `http://localhost:5000`).
