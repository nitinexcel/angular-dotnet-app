# Angular and .NET Core Application

This project is a simple Angular application with a .NET Core backend. It serves as a template for building web applications using Angular for the frontend and .NET Core for the backend.

## Project Structure

```
angular-dotnet-app
├── ClientApp          # Angular frontend application
│   ├── src           # Source files for the Angular application
│   ├── angular.json   # Angular CLI configuration
│   ├── package.json    # npm dependencies and scripts
│   ├── tsconfig.json   # TypeScript configuration
│   └── README.md       # Angular application documentation
├── Server             # .NET Core backend application
│   ├── Controllers    # API controllers
│   ├── Models         # Data models
│   ├── Program.cs     # Entry point for the .NET Core application
│   ├── Startup.cs     # Configuration for services and middleware
│   └── angular-dotnet-app.csproj # .NET Core project file
├── .gitignore         # Files to ignore in version control
├── angular-dotnet-app.sln # Solution file for the project
└── README.md          # Overall project documentation
```

## Getting Started

### Prerequisites

- .NET Core SDK
- Node.js and npm
- Angular CLI

### Installation

1. Clone the repository:
   ```
   git clone <repository-url>
   cd angular-dotnet-app
   ```

2. Navigate to the `ClientApp` directory and install the Angular dependencies:
   ```
   cd ClientApp
   npm install
   ```

3. Navigate to the `Server` directory and restore the .NET Core dependencies:
   ```
   cd ../Server
   dotnet restore
   ```

### Running the Application

1. Start the .NET Core backend:
   ```
   dotnet run
   ```

2. In a new terminal, navigate to the `ClientApp` directory and start the Angular application:
   ```
   cd ClientApp
   ng serve
   ```

3. Open your browser and navigate to `http://localhost:4200` to view the Angular application.

### Contributing

Feel free to submit issues or pull requests for any improvements or bug fixes.

### License

This project is licensed under the MIT License.