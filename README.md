# Criminal Management System

A student-friendly desktop records application developed with **Java Swing** and **OOP**.
The project uses no database and no third-party runtime dependencies — all records are
stored locally using Java object serialization.

## Requirements

- JDK 8 or newer (`javac` and `java` on `PATH`, or `JAVA_HOME` set)
- Windows (build/run scripts are `.bat` files)

## Run on Windows

Clone the repository, then build and run from the project folder:

```powershell
git clone https://github.com/setanvir/Criminal-Management-system.git
Set-Location Criminal-Management-system
.\compile.bat
.\run.bat
```

> PowerShell does not support the Command Prompt-only `cd /d` syntax — use `Set-Location`.

- `compile.bat` compiles `src` into `bin` and packages `CrimeManagementJava-BirthDate-Logo.jar`.
- `run.bat` launches the compiled classes from `bin`, so an older open JAR will not prevent rebuilding.
- The app opens maximized. Demo login: **`admin` / `password`**.
- If the application was open during a rebuild, close it and run `.\run.bat` again.

## Features

- Data-driven dashboard with summary cards, the latest five criminal records, case-status bars,
  quick actions, and serialization-file information.
- Sidebar and menu navigation for Dashboard, Criminal Records, Case Records, Assignments,
  Reports, Settings, About, and Exit.
- Searchable `JTable` views, alternating row colors, empty-state messages, and CRUD forms.
- Calendar date pickers, radio buttons, and enum-backed selectors.
- Validation, duplicate-ID prevention, deletion confirmation, and relationship checks.
- Three local Java object-serialization files: `data/criminals.dat`, `data/cases.dat`,
  and `data/assignments.dat`.
- On first start, previous `.ser` records are migrated into the new `.dat` files when present.

## Project structure

```text
Criminal-Management-system/
├── All Documents/              # Project description, ERD, class diagram
├── src/
│   └── com/crimemanagement/
│       ├── assets/             # Application logo packaged into the JAR
│       ├── controller/         # Validation and record operations
│       ├── model/              # Serializable entities, Date, and enums
│       ├── repository/         # File serialization managers
│       ├── store/              # Serialization store helper
│       ├── ui/                 # Application entry point (MainApp) and DatePicker
│       ├── util/               # Shared UI theme, date, and validation helpers
│       └── view/               # Dashboard, reports, and record forms (Swing panels)
├── compile.bat                 # Build script
├── run.bat                     # Run script
└── README.md
```

Main class: `com.crimemanagement.ui.MainApp`

## Documentation

- [Project description](All%20Documents/project-description.md)
- [ERD](All%20Documents/erd.mmd)
- [Class diagram](All%20Documents/class-diagram.mmd)
- [Source document](All%20Documents/SOURCE_DOCUMENT.html)

The generated assignment PDF is kept in `All Documents` locally and excluded from Git.

## Persistence and privacy

Data is saved under `data/` relative to the application's working directory.
Those local records are ignored by Git. The included login is for classroom
demonstration only and is not suitable for real confidential case information.
