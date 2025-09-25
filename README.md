# Globomantics

This is a simple web application built with Node.js and Express.

## Installation

To get started with this project, clone the repository and install the dependencies:

```bash
git clone https://github.com/your-username/full-stack-web-developer-school-fy24---node.git
cd full-stack-web-developer-school-fy24---node
npm install
```

## Usage

You can run the application using the following command:

```bash
npm start
```

This will start the server on port 4000. You can view the application by navigating to `http://localhost:4000` in your web browser.

## Project Structure

The project is structured as follows:

-   `public/`: Contains static assets such as CSS and images.
-   `src/`: Contains the main source code for the application.
    -   `data/`: Handles data-related tasks, including database configuration.
    -   `routers/`: Defines the application's routes.
    -   `services/`: Contains business logic and services.
    -   `views/`: Contains the EJS templates for the application.
-   `index.js`: The main entry point for the application.
-   `package.json`: Lists the project dependencies and scripts.

## Configuration

The application uses the following environment variables:

-   `PORT`: The port on which the server will run (default: 4000).
-   `DEBUG`: Enables debug logging (e.g., `app,app:*`).
