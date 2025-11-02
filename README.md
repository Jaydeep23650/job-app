# Artha Job Board - Full Stack MERN Application

A modern, responsive job board application that aggregates job listings from multiple sources including Jobicy and HigherEdJobs RSS feeds.

## Features

- 🎯 **Multi-Source Job Aggregation**: Fetches jobs from Jobicy API and HigherEdJobs RSS feed
- 🔍 **Advanced Search**: Search jobs by title and description
- 📂 **Category Filtering**: Browse jobs by category (SMM, Design, Data Science, etc.)
- 🎨 **Modern UI**: Beautiful, responsive design with Tailwind CSS
- ⚡ **Real-time Updates**: Live job listings from multiple sources
- 📱 **Mobile Responsive**: Optimized for all devices

## Tech Stack

### Frontend
- **Next.js 16**: React framework with App Router
- **TypeScript**: Type-safe development
- **Tailwind CSS 4**: Modern utility-first CSS
- **Axios**: HTTP client for API requests

### Backend
- **Express.js**: Node.js web framework
- **RSS Parser**: Parse RSS feeds
- **Axios**: HTTP client for external APIs
- **CORS**: Enable cross-origin requests

## Job Categories

- 📊 All Jobs
- 📱 Social Media Marketing (SMM)
- 💰 Sales & Seller
- 🎨 Design & Multimedia
- 📈 Data Science
- ✍️ Copywriting
- 💼 Business
- 👔 Management

## API Endpoints

### Main Endpoints

- `GET /api/jobs` - Get all jobs with optional filters
  - Query params: `category`, `jobType`, `searchRegion`

- `GET /api/jobs/category/:category` - Get jobs by category

- `GET /api/jobs/category/smm/full-time` - Get SMM full-time jobs

- `GET /api/jobs/category/seller/full-time/france` - Get seller jobs in France

- `GET /api/jobs/category/design-multimedia` - Get design jobs

- `GET /api/jobs/category/data-science` - Get data science jobs

- `GET /api/jobs/category/copywriting` - Get copywriting jobs

- `GET /api/jobs/category/business` - Get business jobs

- `GET /api/jobs/category/management` - Get management jobs

- `GET /health` - Server health check

## Installation & Setup

### Prerequisites

- Node.js 18+ and npm
- Git

### Backend Setup

```bash
# Navigate to backend directory
cd backend

# Install dependencies
npm install

# Start the server
npm start

# Server will run on http://localhost:5000
```

### Frontend Setup

```bash
# Navigate to client directory
cd client

# Install dependencies
npm install

# Start development server
npm run dev

# Open http://localhost:3000 in browser
```

## Project Structure

```
artha-job-board/
├── backend/
│   ├── server.js          # Express server with API routes
│   ├── package.json       # Backend dependencies
│   └── node_modules/      # Backend node modules
├── client/
│   ├── app/
│   │   ├── page.tsx       # Main home page
│   │   ├── layout.tsx     # Root layout
│   │   └── globals.css    # Global styles
│   ├── package.json       # Frontend dependencies
│   ├── tailwind.config.ts # Tailwind configuration
│   └── next.config.ts     # Next.js configuration
└── README.md              # Project documentation
```

## Usage

1. Start the backend server:
   ```bash
   cd backend && npm start
   ```

2. Start the frontend development server:
   ```bash
   cd client && npm run dev
   ```

3. Open your browser and navigate to `http://localhost:3000`

4. Browse jobs by:
   - Using the search bar to filter by keywords
   - Clicking category buttons to filter by job type
   - Clicking "View Details" to see full job posting

## Job Data Sources

### Jobicy
- URL: `https://jobicy.com/?feed=job_feed`
- Supports filtering by category, job type, and region

### HigherEdJobs
- URL: `https://www.higheredjobs.com/rss/articleFeed.cfm`
- RSS feed for academic and higher education positions

## Environment Variables

Create a `.env` file in the backend directory:

```env
PORT=5000
```

## Development

### Backend Development

```bash
cd backend
npm start
```

### Frontend Development

```bash
cd client
npm run dev
```

### Building for Production

```bash
# Build frontend
cd client
npm run build

# Start production server
npm start
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the ISC License.

## Author

Developed for Artha Job Board

## Acknowledgments

- Jobicy for providing job feed APIs
- HigherEdJobs for RSS feed access
- Next.js and Tailwind CSS communities

