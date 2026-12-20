# AI-Driven Project Manager

A web-based project management application that integrates artificial intelligence to assist teams with project planning, milestone tracking, communication, and workflow management.

The application combines a Flask backend, Gemini-powered AI assistance, MongoDB storage, and automated email notifications.

## Features

### Project Management

- Project creation and management
- Goal and deadline tracking
- Milestone management
- Team member and client management
- CSV uploads for team and client information

### AI-Powered Assistance

- Context-aware project management assistance
- AI-generated project recommendations
- Interactive chat interface
- Project-related question answering

### Communication

- Automated email notifications
- Team and client updates
- Project-related communication through Mailjet

## System Architecture

- Frontend: HTML, CSS, Bootstrap, JavaScript
- Backend: Python and Flask
- Database: MongoDB
- AI Integration: Gemini API
- Email Notifications: Mailjet API

## My Contributions

As an AI engineer working with a team of 12, I contributed to backend development and AI integration.

- Developed backend functionality using Python and Flask.
- Integrated the Gemini API for context-aware project management assistance.
- Supported AI-powered project workflows.
- Collaborated with team members to integrate backend services and application features.

## Project Structure

```text
AI-Project-Manager/
├── app/
│   ├── __init__.py
│   ├── routes.py
│   ├── gemini_integration.py
│   └── templates/
├── static/
├── tests/
├── config.py
├── requirements.txt
├── run.py
└── README.md
```

## Getting Started

### Prerequisites

- Python
- MongoDB
- Gemini API key
- Mailjet API credentials

### Installation

Clone the repository:

```bash
git clone https://github.com/hemen-babis/AI-Project-Manager.git
cd AI-Project-Manager
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment on macOS or Linux:

```bash
source venv/bin/activate
```

On Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a local `.env` file:

```env
GEMINI_API_KEY=your_gemini_api_key
MAILJET_API_KEY=your_mailjet_api_key
MAILJET_SECRET_KEY=your_mailjet_secret_key
FLASK_APP=run.py
```

Configure MongoDB according to the application settings.

Run the application:

```bash
flask run
```

Open the application at:

http://127.0.0.1:5000

## Future Improvements

- AI-powered task prioritization
- Automated task assignment
- Project analytics dashboard
- Role-based access control
- Calendar integration
- Expanded automated testing

## Project Information

- Team Size: 12
- Role: AI Engineer

## Contributor

Hemen Babis

- [GitHub](https://github.com/hemen-babis)
- [LinkedIn](https://linkedin.com/in/hemen-babis)
- [Portfolio](https://hemenbabis.com)
