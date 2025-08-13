# Restaurant Management Application

A simple Vue 3 application for managing restaurants through CRUD operations: Create, Read, Update, and Delete. This project allows users to add new restaurants, update existing ones, delete restaurants, and view a list of all restaurants.

## Features
- Add new restaurants with details like name, cuisine, and location.
- View a list of all restaurants.
- Update existing restaurant information.
- Delete restaurants from the list.
- Responsive design for seamless use on desktop and mobile.
- Backend simulation using JSON Server for local development.

## Prerequisites
Ensure you have the following installed on your system:
- **Node.js** (v14.x or higher recommended)
- **npm** (v6.x or higher)
- **Vue CLI** (optional, for advanced configuration)
- **JSON Server** (for simulating a REST API)

## Project Setup
Clone the repository and install dependencies:

```bash
git clone https://github.com/ikrlalit/Restaurant-App.git
cd Restaurant-App
npm install
```

## Running the Application

### Development Mode
To compile and hot-reload the application for development:

```bash
npm run serve
```

This starts a local development server (typically at `http://localhost:8080`) with hot-reloading enabled.

### Production Build
To compile and minify the application for production:

```bash
npm run build
```

This generates optimized files in the `dist/` directory.

### Linting
To lint and fix code issues:

```bash
npm run lint
```

## JSON Server Setup
The application uses JSON Server to simulate a REST API. Follow these steps to set it up:

1. **Install JSON Server globally** (if not already installed):

```bash
npm install -g json-server
```

2. **Run JSON Server**:
   Ensure you have a `db.json` file in the project root with sample data (e.g., `{ "restaurants": [] }`).

```bash
json-server --watch db.json
```

This starts the JSON Server (typically at `http://localhost:3000`). The application will interact with this server for CRUD operations.

**Note**: Ensure the JSON Server is running before starting the Vue application.


