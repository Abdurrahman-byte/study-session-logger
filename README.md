📚 Study Session Logger (Python CLI App)

A simple command-line Python application that tracks and logs study sessions using timestamps and saves them permanently using JSON file storage.



📌 Overview

The Study Session Logger helps users track their study habits by recording the exact date and time each study session begins.

Each session is stored in memory and can be saved or loaded later using a JSON file, making it useful for tracking productivity over time.



✨ Features

* ⏱️ Record study session timestamps automatically
* 📋 View all recorded study sessions
* 💾 Save sessions to a JSON file
* 📂 Load previously saved sessions
* 🔄 Persistent session history
* 📊 Track total number of sessions
* 🚪 Exit with session summary



🛠️ Technologies Used

* Python 3
* datetime module
* JSON file handling
* File I/O operations
* Loops and conditional logic



🚀 How to Run

1. Clone the repository

```bash id="c8k2ld"
git clone https://github.com/Abdurrahman-byte/study-session-logger.git
```

2. Navigate into the project folder

```bash id="m1q9sd"
cd study-session-logger
```

3. Run the program

```bash id="p7x1lm"
python main.py
```



🧠 How It Works

When the program runs, it shows a menu:

```text id="k9q1aa"
--- Study Session Logger ---
1. Start Study Sessions
2. Show Sessions
3. Save Sessions
4. Load Sessions
5. Quit
```

Menu Options:

* **1** → Starts a new study session and logs the current timestamp

* **2** → Displays all recorded sessions
* **3** → Saves sessions to a JSON file
* **4** → Loads previously saved sessions
* **5** → Exits the program



📂 Project Structure

```text id="z1m8qp"
study-session-logger/
│
├── main.py
├── session_logger.json
└── README.md
```



🧠 Concepts Practiced

This project helped reinforce:

* Working with datetime in Python
* Logging real-time events
* File handling with JSON
* Persistent data storage
* Menu-driven applications
* List manipulation and indexing
* Basic productivity tracking logic



🔮 Future Improvements

* 📊 Add session duration tracking (start/end time)
* 📅 Group sessions by day or week
* 📈 Show productivity statistics
* 🧑 Add user profiles
* 📉 Export sessions to CSV for analysis
* 🎨 Build a GUI version (Tkinter or web app)
* 🔔 Add reminders for study sessions



⚠️ Known Limitations

* Only logs start time (no duration tracking yet)
* No automatic session timer
* No multiple user support
* Simple list-based storage structure



👨‍💻 Author

Abdurrahman
Python Developer | AI/ML Enthusiast



⭐ Project Goal

This project was built to practice working with datetime, file handling, and persistent data storage while creating a simple productivity tracking tool.
