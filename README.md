# counter_state

A lightweight, high-performance counter application built using React, Vite, and Bun. This project leverages Bun's ultra-fast JavaScript runtime and package manager to deliver a blazing-fast development experience alongside Vite's Hot Module Replacement (HMR) and optimized build setup.

## 🧱 Tech Stack Overview

| Category                  | Technology       | Purpose                                         |
| ------------------------- | ---------------- | ----------------------------------------------- |
| Runtime & Package Manager | Bun              | Fast package installation and running scripts   |
| Frontend Framework        | React            | Component-based user interface library          |
| Build Tool                | Vite             | Modern, ultra-fast frontend build tool with HMR |
| Language                  | JavaScript / JSX | Application logic and component structure       |
| Linting                   | ESLint           | Code quality and formatting enforcement         |

---

## 🚀 Getting Started

### Prerequisites

Make sure you have **Bun** installed on your local machine:

- [Bun Installation Guide](https://bun.sh) (v1.0 or higher recommended)

### Installation & Setup

1. **Clone the repository:**

   ```bash
   git clone https://github.com
   cd counter_state
   ```

2. **Install dependencies:**
   Bun installs packages significantly faster than traditional managers:

   ```bash
   bun install
   ```

3. **Start the Development Server:**
   Launch the Vite development environment powered by Bun:

   ```bash
   bun run dev
   ```

   Open your browser and navigate to the local URL provided in your terminal (usually `http://localhost:5173`).

4. **Build for Production:**
   To generate optimized, production-ready static assets:

   ```bash
   bun run build
   ```

5. **Preview the Production Build Locally:**
   ```bash
   bun run preview
   ```

---

## 🛠️ Project Structure

```text
├── src
│   ├── assets/       # Images, SVGs, and static assets
│   ├── App.jsx       # Main application component with counter state logic
│   ├── main.jsx      # Vite entry point and DOM rendering
│   └── index.css     # Global styles and layout rules
├── public/           # Static public files
├── bun.lock          # Bun dependency lockfile (or bun.lockb depending on your Bun version)
├── index.html        # Single Page Application entry HTML template
├── vite.config.js    # Vite configuration settings (using @vitejs/plugin-react)
├── eslint.config.js  # ESLint configuration rules
└── README.md         # Project documentation
```

---

## 📝 Configuration Highlights

- **Vite + React:** Setup includes Hot Module Replacement (HMR) using the fast `@vitejs/plugin-react` compiler.
- **ESLint:** Standard linting practices are included out of the box to enforce safe coding guidelines.
