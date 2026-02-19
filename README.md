# DDCET - Digital Development Center for Educational Technology

This is a comprehensive application for GTU (Gujarat Technological University) designed to provide digital solutions for educational technology and management.

## Features
- User Authentication & Authorization
- Course Management System
- Student Dashboard
- Faculty Portal
- Assignment & Assessment Management
- Real-time Notifications
- Analytics & Reporting

## Tech Stack
- **Frontend**: React.js, Tailwind CSS
- **Backend**: Node.js with Express.js
- **Database**: MongoDB
- **Authentication**: JWT
- **Deployment**: Docker & Docker Compose

## Project Structure
```
ddcet/
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
├── backend/
│   ├── routes/
│   ├── models/
│   ├── controllers/
│   ├── middleware/
│   └── server.js
├── docker-compose.yml
├── .env.example
└── README.md
```

## Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB
- Docker (optional)

### Setup

1. Clone the repository
```bash
git clone https://github.com/meetpatel-9406/ddcet.git
cd ddcet
```

2. Install dependencies
```bash
# Frontend
cd frontend
npm install

# Backend
cd ../backend
npm install
```

3. Configure environment variables
```bash
cp .env.example .env
```

4. Start the application
```bash
# Using Docker
docker-compose up

# Or manually
# Terminal 1 - Backend
cd backend
npm start

# Terminal 2 - Frontend
cd frontend
npm start
```

## API Documentation
API endpoints are documented in `/backend/routes`

## Contributing
We welcome contributions! Please follow the guidelines in CONTRIBUTING.md

## License
MIT License

## Support
For issues and questions, please create an issue on GitHub or contact the development team.