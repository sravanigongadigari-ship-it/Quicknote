# 📝 Quick-Note Application

A single-page note-taking app with Python Flask backend and SQLite database.

## Project Structure
```
quicknote/
├── app.py              # Flask backend
├── requirements.txt    # Dependencies
├── notes.db            # SQLite database (auto-created)
└── templates/
    └── index.html      # Frontend UI
```

## Setup & Run

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Run the app
```bash
python app.py
```

### 3. Open in browser
```
http://localhost:5000
```

## Features
- ✅ Write and save notes
- ✅ View all saved notes in real time
- ✅ Edit existing notes
- ✅ Delete notes
- ✅ Notes stored in SQLite database
- ✅ Ctrl+Enter shortcut to save

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/notes` | Get all notes |
| POST | `/notes` | Create a new note |
| PUT | `/notes/<id>` | Update a note |
| DELETE | `/notes/<id>` | Delete a note |
