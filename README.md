FastAPI WebSocket Chat App

A simple real-time chat application built with FastAPI, WebSockets, and Jinja2 templates.
This app allows multiple clients to connect and exchange messages in real time.

🚀 Features

* Real-time messaging using WebSockets

* Multiple client support

* Broadcast messages to all connected users (except sender)

* Personal message echo ("You: message")

* Clean connection management using a ConnectionManager class

* HTML template rendering with Jinja2

🛠 Tech Stack

* Python 3.8+

* FastAPI

* Uvicorn

* WebSockets

* Jinja2 Templates

▶️ Running the Application
* Start the server using:
  *   uvicorn main:app --reload
* Then open your browser and visit:
  *   http://127.0.0.1:8000

