# MY_FARM

A comprehensive agricultural management platform designed to empower farmers with modern technology solutions.

## Overview

MY_FARM is a full-stack web application built with React, TypeScript, and Tailwind CSS on the frontend, and Node.js/Express on the backend. It provides farmers with tools for managing crops, accessing weather information, market data, pest detection, and government schemes.

## Features

- **Crop Management**: Monitor and manage your crops effectively
- **Weather Information**: Real-time weather data and forecasts
- **Market Rates**: Access current market prices and trends
- **Pest Detection**: AI-powered pest identification and management
- **Bank Loans**: Information about agricultural loans
- **Government Schemes**: Details about available government programs
- **User Authentication**: Secure login and registration
- **Notifications**: Real-time alerts and updates
- **Multi-language Support**: Support for multiple languages
- **AI Assistant**: Agricultural advisory powered by AI

## Tech Stack

### Frontend
- React 18+
- TypeScript
- Vite
- Tailwind CSS
- Supabase (Backend-as-a-Service)

### Backend
- Node.js
- Express.js
- Database integration ready

### Tools & Development
- ESLint
- PostCSS
- Tailwind CSS

## Project Structure

```
project/
├── src/                 # Frontend source code
│   ├── components/     # Reusable React components
│   ├── screens/        # Page components
│   ├── services/       # API and business logic
│   ├── contexts/       # React context for state management
│   ├── hooks/          # Custom React hooks
│   └── utils/          # Utility functions
├── server/             # Backend server
│   ├── config/         # Configuration files
│   ├── controllers/    # Route controllers
│   ├── middleware/     # Express middleware
│   └── routes/         # API routes
├── supabase/           # Database migrations
└── public/             # Static assets
```

## Installation

### Prerequisites
- Node.js 16+ and npm/yarn
- Git

### Frontend Setup

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### Backend Setup

```bash
cd server

# Install dependencies
npm install

# Start the server
npm start
```

## Environment Configuration

Create a `.env` file in the root directory with necessary environment variables. Check `.env.example` files in respective directories for reference.

## Database

Supabase migrations are located in `supabase/migrations/`. Apply migrations according to your Supabase setup.

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support, email support@myfarm.local or open an issue in the GitHub repository.

## Author

Created by Satwik Reddy

---

**Last Updated**: March 2026
