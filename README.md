# LitterBot Controller

A comprehensive web application for controlling and monitoring Litter Robot devices, featuring real-time updates and intuitive controls.

## Features

- 🤖 Real-time monitoring of Litter Robot status
- 📱 Web-based control interface
- 🔄 Live updates via WebSocket connections
- 📊 Device statistics and history
- 🔔 Push notifications for device events
- 🎨 Modern responsive UI

## Tech Stack

- **Python + FastAPI** - Backend API with WebSocket support
- **SvelteKit** - Frontend framework
- **TailwindCSS** - Utility-first styling
- **DaisyUI** - Component library
- **pylitterbot** - Litter Robot API integration

## Getting Started

### Prerequisites

- Python 3.8+
- Node.js (v16 or higher)
- Litter Robot device and credentials

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd litterbot
```

2. Set up environment variables:

**Backend:**
```bash
cd server
cp .env.example .env
# Edit .env with your Litter Robot credentials
```

**Frontend:**
```bash
cd ../client
cp .env.example .env
# Edit .env with your configuration
```

### Running the Application

**Backend:**
```bash
cd server
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

**Frontend:**
```bash
cd client
pnpm install
pnpm run dev --host
```

The application will be available at `http://localhost:5173` for the frontend and `http://localhost:8000` for the backend API.
