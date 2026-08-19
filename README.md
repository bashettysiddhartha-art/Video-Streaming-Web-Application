 Video Streaming Web Application
A full-stack video streaming platform where users can sign up, upload videos, and stream content through a responsive web interface.
Overview
This project implements the core features of a video streaming platform: user authentication, video upload, and playback, backed by a relational MySQL database for storing user and video data.
Tech Stack
Frontend: HTML, CSS, JavaScript
Backend / Server Logic: JavaScript (server-side)
Database: MySQL
Features
User Authentication — Sign up and log in functionality with session handling.
Video Upload — Users can upload video files to the platform.
Video Playback — Stream uploaded videos directly in the browser.
Responsive UI — Interface adapts across desktop and mobile screen sizes.
Database Design
The MySQL schema manages:
Users — stores user account and authentication details
Videos — stores video metadata (title, uploader, upload date, file path)
(Add your actual table names/columns here once you export the schema.)
Project Structure
video-streaming-app/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── app.js
├── server/
│   └── server.js          # or your backend entry file
├── database/
│   └── schema.sql          # MySQL schema
└── README.md
(Update this structure to match your actual file names.)
How to Run
bash
# Clone the repository
git clone https://github.com/bashettysiddhartha-art/video-streaming-app.git
cd video-streaming-app

# Set up the MySQL database
mysql -u root -p < database/schema.sql

# Install backend dependencies (if using Node.js)
npm install

# Start the server
npm start
(Adjust these commands to match how your project actually runs.)
Future Improvements
Add video transcoding for adaptive streaming quality
Add comments and likes functionality
Move video storage to cloud storage (e.g., AWS S3) instead of local storage
Author
Siddhartha Bashetty LinkedIn · GitHub
