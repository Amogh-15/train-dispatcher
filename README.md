# 🚉 Station Master: Interlocking Simulator

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**[🕹️ Play the Live Demo Here](https://Amogh-15.github.io/train-dispatcher)**

## 📖 Overview
Station Master is a browser-based, 2D railway dispatching simulator modeled after real-world Electronic Interlocking (EI) Video Display Units (VDU). Players step into the role of a station master to manage dynamic train traffic, set track routes, and operate absolute block signals to prevent track circuit violations and delays.

<img width="1919" height="1029" alt="Screenshot 2026-08-25 221034" src="https://github.com/user-attachments/assets/6704b895-4b3c-4b59-8f37-ae321109d01a" />

## ✨ Features
* **Infinite Timetable Generation:** A dynamic scheduling algorithm that creates continuous, realistic traffic patterns, including express overtakes and freight yielding.
* **Authentic Interlocking Logic:** Signals cannot be cleared unless point switches are correctly aligned, mimicking real-world fail-safe mechanisms.
* **Track Circuit Simulation:** Visual occupancy tracking that actively calculates distances, detects collisions, and triggers system halts.
* **Data Persistence:** Utilizes the browser's `localStorage` API to save player profiles and high scores across sessions.
* **Independent Time/Speed Controls:** Custom loop architecture allowing independent scaling of the game clock versus physical train movement speeds.

## 🎮 How to Play
1. Monitor the **Train Describer** (timetable) on the left to anticipate arrivals.
2. Set the **Point Switches** (P-101 to P-104) on the command terminal to safely route trains to vacant platforms. Express trains must be routed through the main lines.
3. Click **CLEAR** on the entry signals (S1 or S3) to authorize a train to enter the station limits.
4. Ensure exit switches match the occupied platform to allow halted trains to depart on time.
5. **Never** route a train into an occupied track circuit!

## 🚀 Local Setup
This project is built with vanilla web technologies and requires no build tools or dependencies.
1. Clone the repository: `git clone https://github.com/Amogh-15/train-dispatcher.git`
2. Open `index.html` in any modern web browser to start playing.

## 👨‍💻 Author
**Amogh G H**  
Computer Science Engineering Undergraduate

## 📜 License
This project is licensed under the MIT License.
