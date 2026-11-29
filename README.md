# Study Space Pro

Study Space Pro is an offline-first desktop application for organizing academic work. It brings coursework, study planning, attendance, and academic progress into one place, with data stored locally in SQLite.

## Features

- Organize academic structure, semesters, subjects, and syllabus progress.
- Track assignments, exams, results, attendance, and project milestones.
- Plan study sessions and tasks, and keep notes and learning resources together.
- Review progress with dashboard summaries and analytics.
- Generate PDF reports.
- Create and restore verified database backups.

## Technology

- Python 3.9+
- PySide6 (Qt 6) for the desktop interface
- SQLite for local data storage
- ReportLab for PDF reports
- uharfbuzz for optional Hindi and Indic text shaping in PDFs

## Getting started

### Requirements

Install Python 3.9 or newer. A virtual environment is recommended.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

### Run the application

```powershell
python study_space.py
```

## Command-line options

```text
python study_space.py --version
python study_space.py --check
python study_space.py --selftest
python study_space.py --db "C:\path\to\study_space_pro.db"
python study_space.py --write-requirements
```

- `--version` prints the application version.
- `--check` reports dependency status and checks the database.
- `--selftest` runs the built-in automated test suite.
- `--db PATH` selects a database file.
- `--write-requirements` writes the application's dependency list to `requirements.txt`.

## Data and backups

The database, backups, and log are stored locally. By default, the application uses the directory containing the existing database or the application when that directory is writable; otherwise, it uses the per-user data directory. Set `STUDY_SPACE_HOME` to choose a data directory, or pass `--db PATH` to select a database file directly.

Database upgrades are versioned and transactional. Before applying pending upgrades to an existing database, the application creates a verified backup.

## Development

Run the built-in tests with:

```powershell
python study_space.py --selftest
```

The application and its self-tests are maintained in `study_space.py`. Runtime dependencies are listed in `requirements.txt`.
