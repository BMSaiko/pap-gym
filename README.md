# PAP Gym (Spump)

🇬🇧 English · [🇵🇹 Português](README.pt.md)

> Gym management: a WPF desktop app plus a promotional website.

| | |
|---|---|
| **Context** | Vocational course (PAP) — final project |
| **Year** | 2021/22 |
| **Team** | Final project (PAP), 12th grade |
| **Stack** | C# · .NET Framework 4.8 · WPF/XAML (MVVM) · MySQL · HTML · CSS |

![Home screen of the desktop app](img/App/homePage.PNG)

| Group classes | Training plan |
|---|---|
| ![Group classes list](img/App/aulasView.PNG) | ![Exercises of a training plan](img/App/VerPlanos.PNG) |

## What this project shows
- Desktop application architecture with **MVVM** on WPF.
- Relational modelling in MySQL (clients, teachers, rooms, modalities, exercises, classes) with diagrams in `img/`.
- End-to-end delivery: app, database, website and documented screens.

## Features
- Manage clients, teachers, rooms, modalities, exercises and group classes.
- Edit training plans; see the classes of the day and class schedules.
- Static HTML/CSS landing page with a registration form (`site/`).
- Screenshots of every screen and database diagrams in `img/`.

## Structure
| Path | Content |
|---|---|
| `spump/` | WPF solution (Visual Studio) |
| `site/` | Promotional website |
| `linux/` | Docker setup to run the app on Linux |
| `img/` | Screenshots, DB diagrams, attachments |

## Running

### Linux (Docker)
```sh
docker compose -f linux/compose.yaml up --build
```

Runs the real app under Wine with a MySQL database full of fictional data. Details in [Setup](docs/SETUP.md#linux-docker).

### Windows
1. Create a MySQL database `gym` on `localhost` (schema in the attachments).
2. Open `spump/spump.sln` in Visual Studio, restore NuGet packages and run.
3. The password is read from the `GYM_DB_PASSWORD` environment variable (`spump/spump/BD.cs`).

## Notes
- UI texts are in Portuguese.

## Documentation

- [Screenshots, icons and attachments](img/)
- [Architecture, data model and known issues](docs/ARCHITECTURE.md)
- [Setup and troubleshooting](docs/SETUP.md)
- [ADR 0001 — WPF, MVVM navigation, direct SQL](docs/adr/0001-wpf-mvvm-navigation-direct-sql.md)
- [Feature map and improvement roadmap](docs/FEATURE_MAP.md)
