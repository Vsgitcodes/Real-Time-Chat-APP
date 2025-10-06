Real-Time WebSocket Chat Application
This project is a real-time, multi-room chat application built using standard web technologies. It provides an intuitive, responsive user interface and implements real-time communication using JavaScript and WebSockets, enabling users to join rooms and exchange messages instantly.

🌟 Features
The application meets all defined project requirements, delivering the following core features:

User Experience & Interface
Intuitive Design: Visually appealing and clean chat room interface (HTML/CSS).

Responsive Layout: The design ensures usability across various screen sizes (mobile, tablet, desktop).

Message Scrolling: Smooth scrolling ensures new messages are always visible.

Real-Time Communication & Messaging
WebSockets: Core implementation uses pure JavaScript and WebSockets for true real-time message exchange.

Room-Based Chat: Users can select or create chat rooms to join and communicate with specific groups.

Instant Updates: Messages appear instantly without requiring a page refresh.

Rich Messaging: Supports basic text formatting (e.g., bold, italics, links) and displays the sender's username and a timestamp for every message.

User Management
Client-Side Authentication: Users must choose a unique username before joining a room.

Impersonation Prevention: Includes mechanisms to prevent duplicate usernames within the active user base.

Room Management: Displays a list of available rooms, allowing users to easily join or create new ones.

🛠️ Technology Stack
Component

Technology

Role

Frontend

HTML5, CSS3, JavaScript (ES6+)

User Interface, DOM Manipulation, and WebSocket Client.

Styling

Custom CSS

Intuitive and responsive visual design.

Backend

Node.js (Recommended)

Hosts the WebSocket server to manage connections and message broadcasting.

Protocol

WebSockets (via ws library)

Establishes persistent, bidirectional communication for real-time data transfer.

⚙️ Setup and Installation
This project requires both a client-side environment (your HTML files) and a server-side environment (Node.js) to run the WebSocket server.

1. File Structure
Ensure the following file structure in your local directory:

/ (Project Root)
├── chat.html             # Main chat interface (Client)
├── index.html            # Landing/Username selection page (Client)
├── style.css             # Custom CSS for UI
├── server.js             # WebSocket server implementation (Node.js)
└── package.json          # Node.js dependencies (for server)

2. Server Setup (Node.js)
Install Node.js: Ensure you have Node.js installed on your system.

Initialize Project: Run npm init -y in your project root.

Install WebSocket Library: Install the recommended WebSocket library for Node.js:

npm install ws

Implement Server Logic: Create the server.js file to handle new connections, room state, message broadcasting, and disconnection logic using the ws library.

3. Running the Application
Start the Server: Execute the Node.js server from your terminal:

node server.js

Open the Client: Open the index.html file in your web browser. This file will prompt you for a username and then redirect you to chat.html once the server connection is established.

Testing: Open multiple instances of chat.html in different browser tabs or windows to simulate multiple users communicating in real time.

📝 Usage Guide
Authentication: Upon opening the app, enter a unique username and click to join.

Room Selection: On the chat.html page, the left sidebar displays available rooms. Select an existing room or enter a new room name to create and join a new room.

Messaging: Type your message in the input field and press Enter or the Send button. Messages will be instantly broadcast to all users in the same room.
