# Angular .NET Core Application

This is a simple Angular application with a .NET Core backend. Below are the instructions for setting up and running the application.

## Prerequisites

- .NET Core SDK
- Node.js and npm
- Angular CLI

## Setup Instructions

1. **Clone the Repository**
   ```bash
   git clone <repository-url>
   cd angular-dotnet-app
   ```

2. **Install Backend Dependencies**
   Navigate to the `Server` directory and run:
   ```bash
   dotnet restore
   ```

3. **Install Frontend Dependencies**
   Navigate to the `ClientApp` directory and run:
   ```bash
   npm install
   ```

4. **Run the Backend**
   From the `Server` directory, run:
   ```bash
   dotnet run
   ```

5. **Run the Frontend**
   In a new terminal, navigate to the `ClientApp` directory and run:
   ```bash
   ng serve
   ```

6. **Access the Application**
   Open your browser and go to `http://localhost:4200` to view the application.

## Project Structure

- **ClientApp**: Contains the Angular frontend application.
- **Server**: Contains the .NET Core backend application.

## Usage

This application serves as a basic template for building Angular applications with a .NET Core backend. You can modify the components and services as needed to fit your requirements.