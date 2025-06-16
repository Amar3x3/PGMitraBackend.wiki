# **Frontend Deep Dive**
This section provides a detailed look into the structure and key concepts of the React frontend application.

Project Structure

`PGMitraFrontend/`

`├── public/`

`│   ├── assets/            # Static images, logos`

`│   └── avatars/           # Placeholder user avatars`

`├── src/`

`│   ├── components/        # Reusable UI components`

`│   │   ├── Login.js`

`│   │   ├── Register.js`

`│   │   ├── MyPG.js        # The main dashboard view`

`│   │   ├── Members.js     # Component for listing tenants`

`│   │   ├── MemberProfile.js`

`│   │   ├── Payments.js`

`│   │   ├── RoomDetails.js`

`│   │   └── SplashScreen.js`

`│   ├── App.js             # Main application component and router setup`

`│   ├── App.css            # Global styles`

`│   ├── index.js           # Application entry point`

`│   └── ...`

`└── package.json           # Project dependencies and scripts`

Key Components

**App.js**: This is the root component. It sets up the application's routing using React Router DOM, defining which component to render for each URL path (e.g., /login, /mypg, /members).
**SplashScreen.js:** The initial landing page for unauthenticated users.
**Login.js / Register.js:** Handle user authentication. These components contain forms, perform client-side validation, and will eventually make API calls to the backend's auth endpoints.
**MyPG.js:** The main dashboard. It's the first screen users see after logging in and is responsible for displaying summary data.
Members.js, Payments.js, RoomDetails.js: These are "page" components, each dedicated to a core feature of the application. They fetch and display data related to their specific domain.

## Routing
Navigation is handled by React Router DOM. The routes are defined in App.js, linking URLs to specific components. A bottom navigation bar component likely uses <Link> or <NavLink> from the library to allow users to switch between the main sections of the app easily.
## Styling
The UI is styled using Tailwind CSS, a utility-first framework. This means styling is applied directly in the JSX using class names (e.g., className="bg-blue-500 text-white p-4"). This approach promotes rapid development and maintains consistency. Icons are provided by Lucide React.