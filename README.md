# Getting Started Blazor

A Blazor web application project demonstrating modern web development with .NET.

## Prerequisites

### Installing .NET SDK

Follow these steps to install the .NET SDK:

#### Windows
1. Download the .NET SDK installer from [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download)
2. Run the installer and follow the installation wizard
3. Verify installation by opening Command Prompt and running:
   ```bash
   dotnet --version
   ```

#### macOS
1. Install using Homebrew (recommended):
   ```bash
   brew install --cask dotnet-sdk
   ```
2. Or download the installer from [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download)
3. Verify installation by running:
   ```bash
   dotnet --version
   ```

#### Linux (Ubuntu/Debian)
1. Add the Microsoft package repository:
   ```bash
   wget https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
   sudo dpkg -i packages-microsoft-prod.deb
   ```
2. Install the .NET SDK:
   ```bash
   sudo apt-get update
   sudo apt-get install -y dotnet-sdk-8.0
   ```
3. Verify installation:
   ```bash
   dotnet --version
   ```

## Running the Application

### Development Mode
To run the application in development mode with hot reload:

```bash
dotnet watch
```

This command:
- Starts the application with hot reload enabled
- Automatically restarts the server when files are saved
- Monitors for file changes and updates the browser in real-time

### Production Mode
To run the application in production mode:

```bash
dotnet run --configuration Release
```

This command:
- Builds the application in Release mode with optimizations
- Runs the optimized production build
- Disables debugging features for better performance

## Additional Commands

### Build the project
```bash
dotnet build
```

### Build for production
```bash
dotnet build --configuration Release
```

### Restore packages
```bash
dotnet restore
```

### Clean build artifacts
```bash
dotnet clean
```

## Project Structure

- `Components/` - Reusable Blazor components
- `Pages/` - Application pages
- `wwwroot/` - Static files (CSS, JavaScript, images)
- `Program.cs` - Application entry point

## Learn More

- [Blazor Documentation](https://docs.microsoft.com/en-us/aspnet/core/blazor/)
- [.NET Documentation](https://docs.microsoft.com/en-us/dotnet/)
