# Nexus Movies 🎬

A modern, full-featured movie recommendation web application built with Next.js and TypeScript. Discover, search, and manage your favorite movies with a beautiful, responsive interface.

## Features

### 🔐 Authentication System
- Secure user registration and login
- Session management with persistent authentication
- Protected routes and user-specific data

### 🎭 Movie Discovery
- Browse comprehensive movie database
- Search movies by title
- Filter by genre and release year
- Sort by popularity, rating, and release date
- View popular and trending movies
- Responsive movie grid with beautiful cards

### 📱 Movie Details
- Detailed movie information pages
- High-quality backdrop and poster images
- Movie ratings, genres, and release information
- Comprehensive movie overviews

### ⭐ Favorites Management
- Add/remove movies from favorites
- Dedicated favorites page
- Persistent favorites across sessions
- Quick favorite toggle on movie cards

### 🎨 Modern UI/UX
- Responsive design for all devices
- Dark/light theme support
- Smooth animations and transitions
- Professional loading states and error handling
- Toast notifications for user feedback

## Tech Stack

### Frontend
- **Next.js 14** - React framework with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first CSS framework
- **shadcn/ui** - Modern component library
- **Lucide React** - Beautiful icons

### Backend Integration
- **Nexus Movie API** - RESTful API for movie data
- **Basic Authentication** - Secure API authentication
- **React Context** - Global state management

### Development Tools
- **ESLint** - Code linting
- **Prettier** - Code formatting
- **TypeScript** - Static type checking

## Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn package manager

### Installation

1. Clone the repository
\`\`\`bash
git clone <repository-url>
cd nexus-movies
\`\`\`

2. Install dependencies
\`\`\`bash
npm install
# or
yarn install
\`\`\`

3. Set up environment variables
Create a `.env.local` file in the root directory:
\`\`\`env
NEXT_PUBLIC_API_BASE_URL=your_api_base_url_here
\`\`\`

4. Run the development server
\`\`\`bash
npm run dev
# or
yarn dev
\`\`\`

5. Open [http://localhost:3000](http://localhost:3000) in your browser

## Project Structure

\`\`\`
nexus-movies/
├── app/                    # Next.js App Router pages
│   ├── favorites/         # Favorites page
│   ├── login/            # Authentication pages
│   ├── movies/           # Movie browsing and details
│   └── register/         
├── components/            # Reusable React components
│   ├── auth/             # Authentication components
│   ├── layout/           # Layout components (navbar, footer)
│   ├── movies/           # Movie-related components
│   └── ui/               # shadcn/ui components
├── contexts/             # React Context providers
├── lib/                  # Utility functions and API client
└── public/              # Static assets
\`\`\`

## API Integration

The application integrates with the Nexus Movie API, providing:

- **Authentication**: User registration and login
- **Movie Data**: Comprehensive movie information
- **Search & Filtering**: Advanced movie discovery
- **Favorites**: Personal movie collections
- **Popular & Trending**: Curated movie lists

## Screenshots

<!-- Add your screenshots here -->

### Home Page
![alt text](image-1.png)
![alt text](image.png)

### Authentication
![alt text](image-2.png)
![alt text](image-3.png)

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Next.js](https://nextjs.org/) for the amazing React framework
- [shadcn/ui](https://ui.shadcn.com/) for the beautiful component library
- [Tailwind CSS](https://tailwindcss.com/) for the utility-first CSS framework
- [Lucide](https://lucide.dev/) for the icon library
