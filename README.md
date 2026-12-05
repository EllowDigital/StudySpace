<div align="center">

# Study Space Pro

**Plan smarter. Learn consistently.**

An offline-first desktop workspace for managing coursework, study plans, attendance and academic progress.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square)
![GUI](https://img.shields.io/badge/GUI-PySide6-41CD52?style=flat-square)
![Database](https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square)

</div>

---

## Overview

- Organize semesters, subjects, syllabus progress, assignments, exams and results.
- Track attendance, project milestones, study sessions, tasks, notes and resources.
- Review dashboard analytics, generate PDF reports and create or restore verified database backups.

## Quick start

Install Python 3.9+ and run the following in PowerShell:

```powershell
git clone https://github.com/EllowDigital/StudySpace.git
cd StudySpace
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe study_space.py
```

## Developer reference

| Command | Purpose |
| :--- | :--- |
| `python study_space.py --version` | Show the application version |
| `python study_space.py --check` | Check dependencies and database |
| `python study_space.py --selftest` | Run built-in automated tests |
| `python study_space.py --db PATH` | Select a database file |
| `python study_space.py --write-requirements` | Generate the dependency list |

`study_space.py` contains the application and self-tests. See [requirements.txt](requirements.txt) for dependencies, including PySide6, ReportLab and optional Indic PDF text shaping via uharfbuzz.

## Data and backups

Data, backups and logs remain local. Set `STUDY_SPACE_HOME` to select a data directory, or use `--db PATH`. By default, the app uses the directory containing the existing database or the application when writable, otherwise the per-user data directory. Database migrations are transactional and versioned, with a verified backup before pending upgrades.

Use test databases for development; never publish personal academic records, local databases or logs.

## Support

Report reproducible issues with your operating system, Python version and reproduction steps. See [Issues](https://github.com/EllowDigital/StudySpace/issues). No repository-wide license file was identified on the current branch; confirm reuse permissions with the maintainer.

---

<div align="center">
<sub>Developed by <a href="https://github.com/EllowDigital">EllowDigital</a></sub>
</div>
