# Car Rental Web Application

Welcome to the Car Rental Web Application! This project allows users to rent cars for travel purposes. Below you will find information on how to set up and run the application, as well as an overview of its features.

## Project Structure

The project is organized into three main directories:

- **backend**: Contains the server-side code, including API endpoints, business logic, and database interactions.
- **frontend**: Contains the client-side code, including the user interface and user experience components.
- **db**: Contains database migration and seeding scripts.
- **shared**: Contains shared types used across both frontend and backend.

## Features

- User authentication (login and registration)
- Car listing and details
- Booking management (create and retrieve bookings)
- Responsive design for various devices

## Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- TypeScript
- A database (e.g., PostgreSQL, MongoDB)

### Installation

1. Clone the repository:
   ```
   git clone <repository-url>
   cd car-rental-web
   ```

2. Install backend dependencies:
   ```
   cd backend
   npm install
   ```

3. Install frontend dependencies:
   ```
   cd ../frontend
   npm install
   ```

### Running the Application

1. Start the backend server:
   ```
   cd backend
   npm run start
   ```

2. Start the frontend application:
   ```
   cd frontend
   npm run start
   ```

3. Open your browser and navigate to `http://localhost:3000` to access the application.

## Database Setup

- Configure your database connection in the `.env` file based on the `.env.example` provided.
- Run the migration script to set up the database schema:
  ```
  cd db/migrations
  psql -U <username> -d <database> -f 001_init.sql
  ```

## Contributing

Contributions are welcome! Please open an issue or submit a pull request for any enhancements or bug fixes.

## License

This project is licensed under the MIT License. See the LICENSE file for details.