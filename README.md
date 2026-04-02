# Social Platform

A feature-rich, scalable Single Page Application (SPA) built with modern Angular. This project serves as a dynamic social networking platform designed with modular architecture and best practices in mind.

## 🌟 Key Features

- **Authentication & Authorization**: Secure login, registration, and password management systems.
- **Dynamic User Feed**: An interactive main feed displaying the latest posts and activity.
- **User Profiles**: Dedicated pages for user information and personal activity history.
- **Real-Time Notifications**: Stay updated with a dedicated notification system.
- **Robust Error Handling & Loading States**: Clean HTTP interceptors to manage application state and notify users of errors.
- **Custom Formatting**: Utilizes custom Angular pipes (e.g., `TimeAgo`) for intuitive data presentation.

## 🛠️ Tech Stack

- **Framework**: Angular
- **Language**: TypeScript
- **Styling**: CSS3 / HTML5
- **Architecture**: Modular (Core, Features, Layouts, Shared)

## 🏗️ Project Architecture

The codebase is organized into a highly maintainable structure:

- `src/app/core/`: Singleton services, guards, interceptors, and application-wide models.
- `src/app/features/`: Standalone feature modules (Feed, Profile, Authentication, Details, Notifications).
- `src/app/layouts/`: Structural components for different application states (Main Layout, Auth Layout).
- `src/app/shared/`: Reusable UI components, directives, and pipes.

## 🚀 Getting Started

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) and the [Angular CLI](https://angular.io/cli) installed on your machine.

### Installation

1. Clone the repository and navigate to the project directory:
   ```bash
   cd Social
   ```
2. Install the necessary dependencies:
   ```bash
   npm install
   ```

### Development Server

Run the following command to start the development server:
```bash
ng serve
```
Navigate to `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

## 🧪 Testing

- **Unit tests:** Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).
- **End-to-end tests:** Run `ng e2e` to execute the end-to-end tests via a platform of your choice.

## 📦 Build

Run `ng build` to build the projects. The build artifacts will be stored in the `dist/` directory.
