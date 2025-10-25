# 🚇 Pune Metro Route & Fare Finder

A modern, full-stack web application built with the MERN stack to help users find the best routes and calculate fares for the Pune Metro system.

## ✨ Features

### Core Features (MVP)
- **Station Selection**: Easy-to-use dropdowns for selecting start and end stations
- **Route Calculation**: Intelligent algorithm to find the shortest path between stations
- **Fare Calculator**: Automatic fare calculation based on distance traveled
- **Real-time Results**: Instant route and fare information display

### Bonus Features
- **Visual Route Map**: Interactive SVG map showing your journey path
- **Alternate Routes**: Display multiple route options with interchange information
- **Station Interchange Detection**: Automatically identifies and handles line changes
- **Responsive Design**: Fully responsive UI that works on all devices
- **Swap Functionality**: Quick swap between start and end stations
- **Clean UI**: Modern, intuitive design with smooth animations

## 🛠️ Tech Stack

### Frontend
- **React 18** - Modern UI library
- **Axios** - HTTP client for API calls
- **Lucide React** - Beautiful icon library
- **CSS3** - Custom styling with animations

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web application framework
- **MongoDB** - Database (optional - currently using in-memory data)
- **Mongoose** - MongoDB object modeling

## 📁 Project Structure

```
pune-metro-app/
├── client/                    # Frontend React application
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/       # React components
│   │   │   ├── RouteMap.jsx
│   │   │   ├── StationSelector.jsx
│   │   │   ├── RouteDisplay.jsx
│   │   │   └── FareCard.jsx
│   │   ├── services/         # API service layer
│   │   │   └── api.js
│   │   ├── styles/           # CSS stylesheets
│   │   │   └── App.css
│   │   ├── utils/            # Utility functions
│   │   │   └── constants.js
│   │   ├── App.jsx           # Main App component
│   │   ├── index.js          # Entry point
│   │   └── index.css         # Global styles
│   ├── package.json
│   └── .env
│
└── server/                    # Backend Node/Express application
    ├── config/
    │   └── db.js             # Database configuration
    ├── controllers/
    │   └── routeController.js # Route logic
    ├── models/
    │   ├── Station.js        # Station model
    │   └── Route.js          # Route model
    ├── routes/
    │   └── routeRoutes.js    # API routes
    ├── utils/
    │   ├── metroData.js      # Metro network data
    │   └── routeFinder.js    # Route finding algorithm
    ├── middleware/
    │   └── errorHandler.js   # Error handling
    ├── server.js             # Server entry point
    ├── package.json
    └── .env
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- MongoDB (optional - app works with in-memory data)

### Installation

#### 1. Clone the repository
```bash
git clone <repository-url>
cd pune-metro-app
```

#### 2. Setup Backend

```bash
cd server
npm install
```

Create a `.env` file in the server directory:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/pune-metro
NODE_ENV=development
CLIENT_URL=http://localhost:3000
```

Start the backend server:
```bash
npm run dev
```

The server will run on `http://localhost:5000`

#### 3. Setup Frontend

Open a new terminal:
```bash
cd client
npm install
```

Create a `.env` file in the client directory:
```env
REACT_APP_API_URL=http://localhost:5000/api
```

Start the React development server:
```bash
npm start
```

The app will open in your browser at `http://localhost:3000`

## 📡 API Endpoints

### Get All Stations
```
GET /api/stations
```
Returns a list of all metro stations with their details.

### Calculate Route
```
POST /api/calculate-route
Content-Type: application/json

{
  "startStation": "Kothrud",
  "endStation": "Ruby Hall Clinic"
}
```
Returns the optimal route, fare, and alternate routes.

### Get Station Details
```
GET /api/stations/:stationName
```
Returns detailed information about a specific station.

## 🎨 Design Highlights

- **Modern Gradient Background**: Eye-catching purple gradient
- **Card-based Layout**: Clean, organized information display
- **Smooth Animations**: Fade-in effects and hover states
- **Color-coded Lines**: Purple and Aqua lines with distinct colors
- **Interactive Map**: Visual representation of your journey
- **Responsive Grid**: Adapts to any screen size

## 🧮 Fare Calculation

The fare is calculated based on the number of stations traveled:

| Stations | Fare |
|----------|------|
| Up to 2  | ₹10  |
| 3-5      | ₹20  |
| 6-8      | ₹30  |
| 9-12     | ₹40  |
| 12+      | ₹50  |

## 🗺️ Metro Network

### Purple Line (PCMC to Swargate)
14 stations including:
- PCMC
- Sant Tukaram Nagar
- Bhosari
- Kasarwadi
- Shivaji Nagar (Interchange)
- Civil Court (Interchange)
- Swargate

### Aqua Line (Vanaz to Ramwadi)
16 stations including:
- Vanaz
- Deccan Gymkhana
- Civil Court (Interchange)
- Ruby Hall Clinic
- Kalyani Nagar
- Ramwadi

## 🔄 Route Finding Algorithm

The app uses a sophisticated algorithm that:
1. Identifies if stations are on the same line
2. Calculates direct routes when possible
3. Finds optimal interchange points for cross-line journeys
4. Provides multiple route options
5. Calculates total journey time (2 min/station + 5 min for interchange)

## 📱 Responsive Features

- **Desktop**: Full-width layout with side-by-side cards
- **Tablet**: Optimized grid layout
- **Mobile**: Single-column layout with stacked elements

## 🧪 Testing

Test the app with these sample journeys:
- **Same Line**: PCMC → Swargate (Purple Line)
- **Same Line**: Vanaz → Ramwadi (Aqua Line)
- **Interchange**: Kothrud → Ruby Hall Clinic (requires line change)

## 🔧 Customization

### Adding New Stations
Edit `server/utils/metroData.js` and add stations to the appropriate line array.

### Modifying Fare Rules
Update the `fareRules` array in `server/utils/metroData.js`.

### Changing Colors
Modify `client/src/utils/constants.js` to change line colors and themes.

## 📦 Deployment

### Backend (Heroku/Railway)
```bash
cd server
# Add your deployment commands
```

### Frontend (Vercel/Netlify)
```bash
cd client
npm run build
# Deploy the build folder
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 👨‍💻 Author

Built for Verto

## 🙏 Acknowledgments

- Pune Metro Rail Corporation for network information
- React community for excellent documentation
- All contributors and testers

---

**Happy Journey! 🚇**