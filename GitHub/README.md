# CPlusingo - Learn C++ with a Medieval Twist

CPlusingo is an interactive, gamified platform for learning C++ programming. It features a medieval village interface, daily quests, and a code playground.

## Features

- **Interactive Lessons:** Learn C++ concepts through a visual map.
- **Gamified Experience:** Earn XP, complete quests, and unlock new levels.
- **Code Playground:** Write and run C++ code directly in the browser (simulated).
- **Game Maker:** Create simple text-based games.

## Setup

1.  **Install Python:** Ensure you have Python 3.13+ installed.
2.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
3.  **Run the App:**
    ```bash
    python -m uvicorn main:app --reload --port 8080
    ```
4.  **Open in Browser:** Go to `http://127.0.0.1:8080`

## Structure

- `main.py`: The FastAPI backend server.
- `static/`: Contains all frontend assets (HTML, CSS, JS, Images).
- `requirements.txt`: Python dependencies.

## License

[Your License Here]
