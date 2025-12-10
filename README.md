# React Router Contacts

A contact management application built with React Router v6, designed as a tutorial project for the ADS (Analysis and Systems Development) graduation course.

## 📋 Overview

This project demonstrates modern React Router concepts including:
- Client-side routing with React Router DOM
- Data loading with loaders
- Form submissions with actions
- Error handling and error boundaries
- Navigation states and pending UI
- Search functionality with URL synchronization

## 🚀 Features

- **Contact Management**: Create, view, edit, and delete contacts
- **Search**: Real-time search functionality with URL query parameters
- **Navigation**: Smooth client-side routing with active link states
- **Error Handling**: Comprehensive error pages and error boundaries
- **Local Storage**: Contacts are persisted using LocalForage
- **Loading States**: Visual feedback during navigation and data loading

## 🛠️ Technologies

- **React** 19.0.0
- **React Router DOM** 6.30.2
- **LocalForage** 1.10.0 - For local storage persistence
- **Match Sorter** 8.2.0 - For contact search and filtering
- **Create React App** - Build tooling and development server
- **TypeScript** 5.7.2 - Type definitions support

## 📦 Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd e19e345e-d350-4112-8593-c48464aa6262
```

2. Install dependencies:
```bash
npm install
# or
yarn install
```

## 🏃 Running the Application

### Development Mode

Start the development server:
```bash
npm start
# or
yarn start
```

The application will open at [http://localhost:3000](http://localhost:3000)

### Build for Production

Create an optimized production build:
```bash
npm run build
# or
yarn build
```

### Run Tests

Execute the test suite:
```bash
npm test
# or
yarn test
```

## 📁 Project Structure

```
src/
├── App.js              # Main app component
├── index.js            # Application entry point with router configuration
├── contacts.jsx        # Contact data utilities
├── styles.css          # Global styles
├── pages/
│   └── Error.jsx       # Error page component
└── routes/
    ├── Root.jsx        # Root layout with sidebar and navigation
    ├── Contact.jsx     # Individual contact view
    ├── Edit.jsx        # Contact edit form
    └── Destroy.jsx     # Contact deletion action
```

## 🎯 Key Concepts Demonstrated

### React Router Features

- **Route Configuration**: Using `createBrowserRouter` and `createRoutesFromElements`
- **Loaders**: Data fetching before component rendering
- **Actions**: Form submissions and mutations
- **Error Elements**: Error boundaries for route-level error handling
- **Navigation States**: Loading and pending states during navigation
- **URL Search Params**: Synchronized search with URL query parameters

### Routing Structure

```
/                           # Home/Index route
├── /contacts/:contactId    # View individual contact
├── /contacts/:contactId/edit    # Edit contact
└── /contacts/:contactId/destroy  # Delete contact (action only)
```

## 🔧 Available Scripts

- `npm start` - Runs the app in development mode
- `npm run build` - Builds the app for production
- `npm test` - Launches the test runner
- `npm run eject` - Ejects from Create React App (irreversible)

## 📚 Learning Resources

- [React Router Documentation](https://reactrouter.com)
- [React Documentation](https://react.dev)

## 🤝 Contributing

This is a tutorial project for educational purposes. Feel free to experiment and modify the code to learn more about React Router!

## 📄 License

This project is created for educational purposes as part of the ADS graduation course.

