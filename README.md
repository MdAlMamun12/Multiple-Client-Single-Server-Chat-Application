# Multiple-Client-Single-Server-Chat-Application
A real-time multi-client chat application built with Python Flask, Socket.IO, and a modern web interface. This application allows multiple users to chat simultaneously in a single chat room with a responsive and attractive UI.


Features
🚀 Real-time Messaging: Instant message delivery using WebSockets

👥 Multi-Client Support: Multiple users can chat simultaneously

🎨 Modern UI: Responsive design with gradient backgrounds and message bubbles

💬 User Identification: Custom usernames for each participant


📱 Mobile Responsive: Works seamlessly on desktop and mobile devices

⏰ Timestamps: Each message shows when it was sent

🔄 Connection Status: Visual indicator showing connection state

🎯 User Join/Leave Notifications: Automatic notifications when users join or leave



Technology Stack
Backend: Python, Flask, Flask-SocketIO


Frontend: HTML5, CSS3, JavaScript, Socket.IO Client

Real-time Communication: WebSockets

Styling: Custom CSS with gradients and animations

Prerequisites
Python 3.7 or higher

pip (Python package manager)

Installation
Clone or download the project files to your local machine.

Navigate to the project directory:

bash
cd multiple-client-single-server-chat
Create a virtual environment (recommended):

bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
Install required packages:

bash
pip install flask flask-socketio
Project Structure
text
multiple-client-single-server-chat/
│
├── server.py              # Main server application
├── templates/
│   └── index.html         # Client-side web interface
└── README.md              # Project documentation
Running the Application
Start the server:

bash
python server.py
Access the application:



Open your web browser

Navigate to http://localhost:5000

Enter a username when prompted

Start chatting!



Test multi-client functionality:

Open multiple browser tabs/windows

Navigate to http://localhost:5000 in each tab

Set different usernames

Send messages and see them appear in all connected clients

How to Use
First Time Setup:

Run the server using python server.py

The server will start on port 5000


Joining the Chat:

Open your browser to http://localhost:5000

Enter your desired username in the popup modal

Click "Join Chat" or press Enter


Sending Messages:

Type your message in the input field at the bottom

Press Enter or click the "Send" button

Your message will appear in your chat and all other connected clients


Multiple Clients:

Open additional browser tabs/windows

Repeat the joining process with different usernames

All messages will be broadcast to all connected clients



API Endpoints
GET / - Serves the main chat interface

WebSocket / - Handles real-time communication


Socket Events
Client to Server:
set_username - Sets the user's display name

send_message - Sends a chat message to all users


Server to Client:
connection_established - Confirms successful connection

message_received - Delivers new messages to clients


Configuration
The server can be configured by modifying these parameters in server.py:


python
app.config['SECRET_KEY'] = 'your_secret_key'  # Change for production
socketio.run(app, host='0.0.0.0', port=5000)  # Modify host/port as needed
Troubleshooting
Common Issues:
Port already in use:

Change the port in server.py from 5000 to another available port

Update the URL in your browser accordingly


Module not found errors:

Ensure virtual environment is activated

Run pip install -r requirements.txt again


Connection issues:

Check if the server is running

Verify no firewall is blocking port 5000

Check browser console for WebSocket errors


Windows-specific issues:

Use venv\Scripts\activate instead of source venv/bin/activate

Ensure Python is added to your PATH



Debug Mode:
The server runs in debug mode by default. For production, set debug=False in the socketio.run() call.



Development
Adding New Features:
Modify server.py for backend logic

Update templates/index.html for frontend changes

Add new Socket.IO events as needed



Customization:
Modify CSS in templates/index.html to change the appearance

Add new message types by extending the message handling in both server and client

Implement rooms/private messaging by modifying the broadcasting logic

Security Considerations
For production deployment:

Change the SECRET_KEY to a secure random value

Implement user authentication

Add input validation and sanitization

Use HTTPS/WSS for secure connections

Implement rate limiting

Add proper CORS configuration

Browser Compatibility
Chrome 16+

Firefox 11+

Safari 7+

Edge 12+

Internet Explorer 10+


License
This project is for educational purposes. Feel free to modify and use as needed.



Contributing
Fork the project

Create a feature branch

Commit your changes

Push to the branch

Create a Pull Request



Acknowledgments
Built with Flask and Flask-SocketIO

Uses Socket.IO for real-time communication

Responsive design with modern CSS features


Happy Chatting! 🎉
