# Smart Tourism Safety System

A comprehensive Flask-based web application for managing tourist safety and real-time location tracking.

## Features

- **Admin Portal**: Tourist registration and system management
- **Tourist App**: Real-time location tracking and safety monitoring
- **Officer Portal**: Tourist monitoring and emergency response
- **Real-time Location Updates**: Live tracking every 10 seconds
- **Managed Location Alerts**: Automatic notifications for restricted areas
- **Multi-user Authentication**: Secure login system for all user types

## Technology Stack

- **Backend**: Python Flask, SQLAlchemy
- **Database**: PostgreSQL
- **Frontend**: HTML5, CSS3, JavaScript
- **Real-time**: WebSocket connections
- **Deployment**: Render (PostgreSQL + Web Service)

## Local Development

1. Clone the repository:
```bash
git clone https://github.com/yourusername/smart-tourism-system.git
cd smart-tourism-system
```

2. Create virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Set environment variables:
```bash
export DATABASE_URL="your_database_url"
export SECRET_KEY="your_secret_key"
```

5. Run the application:
```bash
python backend-api-sql.py
```

## Deployment on Render

This application is configured for easy deployment on Render:

1. **Database**: Create PostgreSQL instance on Render
2. **Web Service**: Deploy from GitHub repository
3. **Environment Variables**: Set DATABASE_URL and SECRET_KEY
4. **Automatic**: Deploy updates on git push

## Live Access

- **Admin Portal**: `https://your-app.onrender.com/admin`
- **Tourist App**: `https://your-app.onrender.com/tourist`
- **Officer Portal**: `https://your-app.onrender.com/officer`

## API Endpoints

- `POST /admin/register` - Register new tourist
- `POST /tourist/login` - Tourist authentication
- `POST /officer/login` - Officer authentication
- `POST /api/location/update` - Update tourist location
- `GET /api/tourists/active` - Get active tourists
- `POST /api/location/managed` - Add managed location

## Security Features

- JWT token-based authentication
- Password hashing with secure algorithms
- CORS protection
- SQL injection prevention
- XSS protection

## Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support, email your-email@example.com or create an issue in the GitHub repository.
