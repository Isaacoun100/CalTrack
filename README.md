# 🍎 CalTrack

[![Angular](https://img.shields.io/badge/Angular-21-DD0031?logo=angular)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-42.9%25-3178C6?logo=typescript)]()
[![Supabase](https://img.shields.io/badge/Supabase-Backend-3ECF8E?logo=supabase)](https://supabase.com/)
[![Azure](https://img.shields.io/badge/Azure-Static%20Web%20Apps-0078D4?logo=microsoftazure)]()
[![Status](https://img.shields.io/badge/Status-Academic_Project-yellow)]()

**CalTrack** is a web application for tracking calorie consumption, body weight progress, nutrition goals, and user-nutritionist relationships.

The platform provides dashboards for both users and nutritionists, allowing people to log calories, review their goals, manage food records, visualize progress, and receive nutrition-related support.

---

## ✨ Main Features

- 👤 User registration and login
- 🧑‍⚕️ Nutritionist registration
- 🔑 Password recovery
- 📊 Personal user dashboard
- 🧑‍⚕️ Nutritionist dashboard
- 🔥 Calorie consumption tracking
- ⚖️ Weight and body progress tracking
- 🎯 Goal monitoring
- 🍽️ Food management
- 👥 User list management
- 🤝 Nutritionist-to-user assignments
- 📈 Progress charts
- ☁️ Supabase data persistence
- 🚀 Azure Static Web Apps deployment
- 📱 Responsive Bootstrap interface
- 🧪 Angular unit tests

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Angular 21 | Main frontend framework |
| TypeScript | Application logic |
| HTML | Page structure |
| CSS | Styling |
| Bootstrap 5 | Responsive layout and components |
| RxJS | Reactive programming |
| Chart.js | Charts and progress visualization |
| Supabase | Authentication and backend services |
| Supabase JS | Database and authentication communication |
| Vitest | Unit test runner |
| Angular CLI | Development and builds |
| npm | Dependency management |
| Azure Static Web Apps | Production deployment |
| GitHub Actions | Automated deployment |

---

## 🌍 Language Composition

| Language | Percentage |
|---|---:|
| HTML | 56.2% |
| TypeScript | 42.9% |
| CSS | 0.9% |

---

## 📁 Project Structure

```text
CalTrack/
├── .github/
│   └── workflows/
│       └── Azure Static Web Apps deployment
├── CalTrack/
│   ├── public/
│   │   └── clients.json
│   ├── src/
│   │   ├── app/
│   │   │   ├── home/
│   │   │   ├── sign-up/
│   │   │   ├── forgot-password/
│   │   │   ├── user-dashboard/
│   │   │   ├── nutri-dashboard/
│   │   │   ├── check-goals/
│   │   │   ├── check-users/
│   │   │   ├── log-cal/
│   │   │   ├── gestion-alimentos/
│   │   │   ├── ver-usuarios/
│   │   │   ├── app-sign-up-nutri/
│   │   │   ├── supabase.ts
│   │   │   ├── app.routes.ts
│   │   │   └── app.ts
│   │   ├── index.html
│   │   ├── main.ts
│   │   └── styles.css
│   ├── angular.json
│   ├── package.json
│   └── tsconfig.json
└── README.md
```

---

## 📦 Main Application Areas

### 🏠 Home

The landing page introduces CalTrack and provides access to registration and authentication options.

### 👤 User Registration

Users can create accounts and provide the information required to begin tracking their goals.

### 🧑‍⚕️ Nutritionist Registration

Nutritionists can create dedicated accounts and access a specialized dashboard.

### 🔑 Login and Password Recovery

The application includes sign-in and password recovery functionality.

### 📊 User Dashboard

The user dashboard allows clients to:

- View their nutritional information
- Review goals
- Track calorie intake
- Monitor weight progress
- Access their daily progress
- Review assignments with nutritionists

### 🧑‍⚕️ Nutritionist Dashboard

The nutritionist dashboard allows professionals to:

- Review registered users
- Check user goals
- Manage assigned clients
- Monitor food-related records
- Support users with their nutritional progress

---

## 🍽️ Calorie and Food Tracking

The `log-cal` and `gestion-alimentos` components support food and calorie information management.

Possible operations include:

- Logging calorie consumption
- Reviewing recorded foods
- Maintaining food records
- Associating nutrition data with users
- Comparing progress against goals

---

## 🎯 Goal Monitoring

The `check-goals` section provides an interface for monitoring objectives such as:

- Daily calorie targets
- Weight goals
- Weight-loss progress
- Nutritional progress
- User compliance with assigned targets

---

## 👥 User and Nutritionist Management

### Check Users

The `check-users` component allows nutritionists or administrators to review available users.

### View Users

The `ver-usuarios` component provides user information and helps assign nutritionists to their respective clients.

A nutritionist can assign a user for ongoing progress tracking.

---

## 🌐 Application Routes

| Route | Page | Purpose |
|---|---|---|
| `/` | Home | Landing page |
| `/sign-up` | Sign Up | Register a regular user |
| `/app-sing-up-nutri` | Nutritionist Sign Up | Register a nutritionist |
| `/forgot-password` | Forgot Password | Recover account access |
| `/user-dashboard` | User Dashboard | View personal progress |
| `/nutri-dashboard` | Nutritionist Dashboard | Manage clients |
| `/check-goals` | Check Goals | Review goals |
| `/check-users` | Check Users | Review available users |
| `/log-cal` | Log Calories | Log calorie intake |
| `/gestion-alimentos` | Food Management | Manage food records |
| `/ver-usuarios` | View Users | View and assign users |

> Note: The route `/app-sing-up-nutri` is the route currently defined in `app.routes.ts`; the component folder is named `app-sign-up-nutri`.

---

## ☁️ Supabase Configuration

CalTrack uses Supabase for backend functionality.

The Supabase client is initialized in:

```text
CalTrack/src/app/supabase.ts
```

It is used to communicate with:

- Authentication
- User information
- Goals
- Food records
- Progress data
- Nutritionist assignments
- User management

For production use, keep credentials secure and prefer environment configuration instead of hardcoded keys.

---

## 📊 Chart.js

Chart.js is included to support visual representations of:

- Weight changes
- Calorie intake
- Goal progress
- Daily activity
- Historical trends
- User progress over time

---

## ✅ Requirements

Before running the project, install:

- Node.js
- npm
- Angular CLI 21
- A supported modern browser
- A Supabase project
- Access to a Supabase database and authentication configuration

Check the installed Angular CLI version:

```bash
ng version
```

---

## ⬇️ Installation

Clone the repository:

```bash
git clone https://github.com/Isaacoun100/CalTrack.git
cd CalTrack/CalTrack
```

Install dependencies:

```bash
npm install
```

---

## ▶️ Running the Development Server

Start the Angular development server:

```bash
npm start
```

or:

```bash
ng serve
```

Open:

```text
http://localhost:4200
```

Angular will automatically reload the page when source files change.

---

## 🔨 Building the Application

Create a production build:

```bash
npm run build
```

or:

```bash
ng build
```

The output is stored in:

```text
dist/CalTrack/browser
```

The repository already includes a generated `dist/` directory and Azure deployment configuration.

---

## 🧪 Running Tests

Execute unit tests with Vitest:

```bash
npm test
```

or:

```bash
ng test
```

Tests are available for most application components.

---

## 🚀 Deployment

CalTrack includes a GitHub Actions workflow for deployment to **Azure Static Web Apps**.

The workflow file is located at:

```text
.github/workflows/azure-static-web-apps-blue-ground-0442b0c1e.yml
```

Azure deployment generally requires:

- An Azure Static Web Apps resource
- A deployment token stored in GitHub secrets
- The correct build directory
- A valid Angular build

For this project, the build output is based on:

```text
CalTrack/dist/CalTrack/browser
```

---

## 🗺️ Application Flow

```text
┌────────────────────────┐
│ User or Nutritionist   │
└───────────┬────────────┘
            │
            ▼
┌────────────────────────┐
│  Angular Web Interface │
│  Registration · Goals  │
│  Calories · Dashboard  │
└───────────┬────────────┘
            │ Supabase JS
            ▼
┌────────────────────────┐
│  Supabase Backend      │
│  Auth · Database       │
│  User Relationships    │
└───────────┬────────────┘
            │
            ▼
┌────────────────────────┐
│  Azure Static Hosting  │
└────────────────────────┘
```

---

## 🔮 Future Improvements

- 🔐 Move Supabase configuration to environment variables
- 🧾 Improve authentication and authorization rules
- 📊 Expand weight and calorie visualizations
- 🎯 Add advanced goal recommendations
- 📱 Improve mobile responsiveness
- 🔔 Add notifications and reminders
- ♿ Improve accessibility
- 🧪 Add integration tests
- 🧾 Improve input validation
- 📤 Add CSV or PDF reports
- 🗓️ Add calendar-based meal logging
- 📸 Add profile image support
- 🗄️ Improve database schema documentation
- 🧹 Remove committed build artifacts
- 🔄 Add loading and error states
- 🧑‍⚕️ Expand nutritionist-client communication
- 📜 Add a project license
- 🖼️ Add application screenshots

---

## ⚠️ Repository Notes

- The project uses Angular 21 and Angular CLI 21.
- Supabase credentials are currently configured directly in source code.
- The repository contains generated `dist/` build files.
- Azure deployment is configured through GitHub Actions.
- A license has not been specified.
- The project appears to be an academic nutrition and progress tracking application.

---

## 📌 Repository Information

- **Repository:** [Isaacoun100/CalTrack](https://github.com/Isaacoun100/CalTrack)
- **Main language:** HTML
- **Framework:** Angular 21
- **Backend:** Supabase
- **Deployment:** Azure Static Web Apps
- **Default branch:** `main`
- **License:** No license specified
- **Project type:** Calorie and weight progress tracking web application

---

## 👥 Authors

CalTrack was developed collaboratively by:

- [**Isaac Herrera Monge**](https://github.com/Isaacoun100)
- [**Andres-2908**](https://github.com/Andres-2908)

Both contributors are listed in the repository's GitHub contributor history.

---

## 🤝 Contributing

1. Fork the repository.
2. Create a feature branch.
3. Implement your change.
4. Add or update tests.
5. Run the application and test suite.
6. Commit your changes.
7. Push the branch.
8. Open a pull request.
