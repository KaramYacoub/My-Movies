# 🎬 My Movies - Full Stack Movie Application

A modern, full-stack movie application built with React and Node.js that provides users with a comprehensive movie discovery and management experience. The application integrates with The Movie Database (TMDB) API to offer trending movies, search functionality, and personalized watchlists.

## ✨ Features

### 🎭 Movie Discovery
- **Trending Movies**: Daily trending movies carousel
- **Now Playing**: Currently in theaters
- **Upcoming Releases**: Future movie releases
- **Top Rated**: Highest-rated movies
- **Featured Movies**: Popular movies showcase
- **Genre-based Browsing**: Filter movies by genre
- **Advanced Search**: Find movies by title, actor, or keyword

### 👤 User Management
- **Secure Authentication**: JWT-based login/signup system
- **User Profiles**: Manage personal information
- **Password Recovery**: Secure forgot/reset password flow
- **Session Management**: Persistent login sessions

### ❤️ Watchlist System
- **Personal Watchlists**: Save movies for later viewing
- **Add/Remove Movies**: Easy watchlist management
- **Watchlist Viewing**: Dedicated page for saved movies

### 🎨 User Interface
- **Modern Design**: Clean, responsive interface with Tailwind CSS
- **Carousel Components**: Smooth movie browsing experience
- **Responsive Layout**: Works on desktop and mobile devices
- **Loading States**: Smooth user experience with loading indicators

## 🛠️ Tech Stack

### Frontend
- **Framework**: React 19 with Vite
- **Styling**: Tailwind CSS + DaisyUI
- **State Management**: Zustand
- **Routing**: React Router DOM v7
- **HTTP Client**: Axios
- **Forms**: React Hook Form + Yup validation
- **Icons**: Lucide React
- **Carousel**: Embla Carousel

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: PostgreSQL with `pg` client
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcryptjs
- **Email Service**: Nodemailer with Mailtrap
- **CORS**: Cross-origin resource sharing
- **Environment**: dotenv configuration

### External APIs
- **TMDB API**: Movie data, cast, trailers, and search
- **Mailtrap**: Email delivery for password reset

## 📁 Project Structure

```
My Movies/
├── frontend/                 # React frontend application
│   ├── src/
│   │   ├── components/      # Reusable UI components
│   │   │   ├── MovieCarousel.jsx
│   │   │   ├── Navbar.jsx
│   │   │   ├── SearchBar.jsx
│   │   │   └── ...
│   │   ├── pages/          # Application pages
│   │   │   ├── Home.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── MovieDetails.jsx
│   │   │   └── ...
│   │   ├── store/          # State management
│   │   │   ├── useUserStore.js
│   │   │   └── useMovieStore.js
│   │   ├── lib/            # Utility libraries
│   │   │   └── axios.js
│   │   └── App.jsx         # Main application component
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.js
│
├── backend/                  # Node.js backend API
│   ├── src/
│   │   ├── config/         # Configuration files
│   │   │   └── db.js
│   │   ├── middlewares/    # Express middlewares
│   │   │   └── authMiddleware.js
│   │   ├── routes/         # API route handlers
│   │   │   ├── userRouter.js
│   │   │   └── moviesRouter.js
│   │   └── index.js        # Main server file
│   ├── package.json
│   └── README.md           # Backend-specific documentation
│
└── README.md               # This file
```

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v18 or higher)
- **PostgreSQL** database
- **TMDB API key** ([Get one here](https://www.themoviedb.org/settings/api))
- **Mailtrap account** (for email functionality)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd "My Movies"
   ```

2. **Backend Setup**
   ```bash
   cd backend
   npm install
   
   # Create .env file with your configuration
   cp .env.example .env
   # Edit .env with your actual values
   
   # Start the backend server
   npm run dev
   ```

3. **Frontend Setup**
   ```bash
   cd ../frontend
   npm install
   
   # Create .env file
   echo "VITE_API_URL=http://localhost:5000/api" > .env
   
   # Start the frontend development server
   npm run dev
   ```

4. **Access the application**
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:5000

## 🔧 Environment Configuration

### Backend (.env)
```env
# Server Configuration
PORT=5000

# Database Configuration
DB_USER=your_db_username
DB_HOST=localhost
DB_NAME=your_database_name
DB_PASSWORD=your_db_password
DB_PORT=5432

# JWT Configuration
JWT_SECRET=your_jwt_secret_key

# TMDB API
TMDB_API_KEY=your_tmdb_api_key

# Email Configuration (Mailtrap)
MAILTRAP_USER=your_mailtrap_username
MAILTRAP_PASS=your_mailtrap_password
```

### Frontend (.env)
```env
VITE_API_URL=http://localhost:5000/api
```

## 🗄️ Database Setup

Create the necessary PostgreSQL tables:

```sql
-- Users table
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  password TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Watchlist table
CREATE TABLE watchlist (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  movie_id INTEGER NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 📱 Application Features

### Home Page
- **Movie Carousels**: Browse trending, now playing, upcoming, top-rated, and featured movies
- **Genre Navigation**: Quick access to movies by genre
- **Search Bar**: Find specific movies or actors
- **Responsive Layout**: Optimized for all device sizes

### Movie Details
- **Comprehensive Information**: Plot, cast, ratings, release dates
- **Cast & Crew**: Detailed actor and crew information
- **Trailers**: YouTube video integration
- **Similar Movies**: Discover related content
- **Watchlist Integration**: Add/remove from personal watchlist

### User Profile
- **Account Management**: Update personal information
- **Password Changes**: Secure password updates
- **Profile Customization**: Personalize your experience

### Watchlist
- **Personal Collection**: Curated list of movies to watch
- **Easy Management**: Simple add/remove functionality
- **Organized Viewing**: Track your movie interests

## 🔐 Authentication & Security

- **JWT Tokens**: Secure, stateless authentication
- **HTTP-Only Cookies**: Protection against XSS attacks
- **Password Hashing**: bcrypt with salt rounds
- **Input Validation**: Server-side data validation
- **CORS Protection**: Controlled cross-origin access
- **Secure Password Reset**: Time-limited, secure tokens

## 🎬 TMDB Integration

The application leverages The Movie Database API for:
- **Real-time Data**: Up-to-date movie information
- **Rich Metadata**: Cast, crew, trailers, and more
- **Search Capabilities**: Advanced movie discovery
- **Genre Classification**: Organized movie browsing
- **Image Assets**: High-quality movie posters and backdrops

## 🚀 Development Scripts

### Backend
```bash
npm run dev    # Start development server with nodemon
npm start      # Start production server
npm test       # Run tests (to be implemented)
```

### Frontend
```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build
npm run lint     # Run ESLint
```

## 🎨 UI/UX Features

- **Modern Design**: Clean, intuitive interface
- **Responsive Design**: Mobile-first approach
- **Loading States**: Smooth user experience
- **Error Handling**: User-friendly error messages
- **Accessibility**: Keyboard navigation support
- **Dark/Light Themes**: DaisyUI theme support

## 🔄 State Management

### User Store (Zustand)
- Authentication state
- User profile management
- Password reset functionality
- Session persistence

### Movie Store (Zustand)
- Movie data caching
- Search functionality
- Watchlist management
- Loading states

## 📡 API Endpoints

### Authentication (`/api/auth/`)
- `POST /signup` - User registration
- `POST /login` - User authentication
- `POST /logout` - User logout
- `GET /check` - Verify authentication
- `POST /edit` - Update profile
- `POST /forgot-password` - Password reset request
- `POST /reset-password` - Password reset

### Movies (`/api/movies/`)
- `GET /trending` - Trending movies
- `GET /now-playing` - Current releases
- `GET /upcoming` - Future releases
- `GET /top-rated` - Highest rated
- `GET /featured` - Popular movies
- `GET /genres` - Movie genres
- `GET /genre/:id` - Movies by genre
- `GET /:id` - Movie details
- `GET /:id/credits` - Cast information
- `GET /:id/videos` - Trailers
- `GET /:id/similar` - Similar movies
- `GET /search/:query` - Search movies

### Watchlist (`/api/movies/`)
- `GET /watchlist/:userID` - Get user watchlist
- `POST /watchlist` - Add to watchlist
- `DELETE /watchlist/:userID/:movieID` - Remove from watchlist

## 🧪 Testing

Currently, the project doesn't have automated tests implemented. Future development should include:
- Unit tests for components and utilities
- Integration tests for API endpoints
- End-to-end testing for user workflows
- Performance testing for movie data loading

## 🚀 Deployment

### Backend Deployment
1. Set production environment variables
2. Configure production database
3. Use PM2 or similar process manager
4. Set up reverse proxy (Nginx/Apache)

### Frontend Deployment
1. Build the application: `npm run build`
2. Deploy to static hosting (Vercel, Netlify, etc.)
3. Configure environment variables
4. Set up custom domain if needed

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Follow existing code style and conventions
- Add appropriate error handling
- Include loading states for better UX
- Test thoroughly before submitting
- Update documentation as needed

## 📄 License

This project is licensed under the ISC License.

## 🆘 Support & Issues

- **GitHub Issues**: Report bugs and request features
- **Documentation**: Check both frontend and backend READMEs
- **Community**: Join discussions in the repository

## 🙏 Acknowledgments

- **TMDB**: For providing comprehensive movie data
- **React Team**: For the amazing frontend framework
- **Express.js**: For the robust backend framework
- **Tailwind CSS**: For the utility-first CSS framework
- **Zustand**: For lightweight state management

---

**Note**: This is a full-stack application requiring both frontend and backend to be running simultaneously. Make sure to follow the setup instructions for both parts to ensure full functionality.

**Happy Movie Watching! 🎬✨**
