# NextJS Frontend Project Mishika_Frontend
- Let’s set up your Next.js project step-by-step with the goal of learning best practices, scalability, and maintaining detailed documentation. We'll use 
  Yarn, Tailwind CSS, and the App Router, as per your preferences, and ensure the setup is beginner-friendly yet professional.
---
### Step 1: Prerequisites
           Before we begin, ensure you have the following installed on your system:
1. **Node.js**: Version 18.x or later (LTS recommended). Check with `node -v`.
2. **Yarn**: Install globally with `npm install -g yarn` if not already installed. Verify with `yarn --version`.
3. **Git**: For version control (optional but recommended). Check with `git --version`.
4. A code editor like **VS Code** for a smooth development experience.

Run these commands to confirm:
```bash
node -v
yarn --version
git --version
```

If any are missing, install them:
- Node.js: Download from [nodejs.org](https://nodejs.org/).
- Yarn: `npm install -g yarn`.
- Git: Follow [git-scm.com](https://git-scm.com/).

---

### Step 2: Initialize the Next.js Project
We’ll use `create-next-app` to scaffold the project with your specified options.

1. **Create the Project**:
   Open your terminal and run:
   ```bash
   yarn create next-app frontend
   ```
   This uses Yarn to bootstrap the app with the latest version of `create-next-app`.

2. **Configure Options**:
   During setup, you’ll be prompted with questions. Answer as follows:
   ```
   √ What is your project named? ... mishika_frontend
   √ Would you like to use TypeScript? ... No / Yes [Select No]
   √ Would you like to use ESLint? ... No / Yes [Select Yes]
   √ Would you like to use Tailwind CSS? ... No / Yes [Select Yes]
   √ Would you like to use `src/` directory? ... No / Yes [Select Yes]
   √ Would you like to use App Router? ... No / Yes [Select Yes]
   √ Would you like to use Turbopack? ... No / Yes [Select No]
   √ Would you like to customize the default import alias? ... No / Yes [Select No]
   ```
   These match your preferences: JavaScript, ESLint, Tailwind CSS, `src/` directory, App Router, no Turbopack, no import alias.

3. **Navigate to Project Directory**:
   ```bash
   cd frontend
   ```

4. **Run the Development Server**:
   ```bash
   yarn dev
   ```
   Open `http://localhost:3000` in your browser. You’ll see the default Next.js welcome page. This confirms the setup works!

---

### Step 3: Understand the Project Structure
Let’s explore the generated structure to understand what’s included:
```
mishika_frontend/
├── node_modules/        # Dependencies
├── public/             # Static assets (e.g., images, favicon)
│   ├── favicon.ico
│   ├── next.svg
│   └── vercel.svg
├── src/                # Source code
│   ├── app/           # App Router directory
│   │   ├── favicon.ico
│   │   ├── globals.css # Global styles (Tailwind included)
│   │   ├── layout.js  # Root layout
│   │   └── page.js    # Home page
│   ├── pages/         # (Empty, since we’re using App Router)
├── .eslintrc.json      # ESLint configuration
├── .gitignore         # Git ignore file
├── next.config.mjs    # Next.js configuration
├── package.json       # Project metadata and scripts
├── README.md          # Default documentation
├── tailwind.config.js # Tailwind configuration
└── yarn.lock          # Yarn dependency lock file
```

- **`src/app/`**: Where your app’s routes and layouts live (App Router).
- **`public/`**: Static files served at the root URL (e.g., `/favicon.ico`).
- **`globals.css`**: Preconfigured with Tailwind directives.
- **`package.json`**: Lists dependencies like `next`, `react`, `eslint`, and `tailwindcss`.

---

### Step 4: Install Additional Dependencies
The default setup includes everything we need for now (`next`, `react`, `react-dom`, `eslint`, `tailwindcss`, etc.). However, let’s ensure we’re intentional about what’s installed:
- **Check `package.json`**:
  ```json
  "dependencies": {
    "next": "14.x.x", // Latest as of March 30, 2025
    "react": "^18",
    "react-dom": "^18",
    "tailwindcss": "^3"
  },
  "devDependencies": {
    "eslint": "^8",
    "eslint-config-next": "14.x.x",
    "postcss": "^8"
  }
  ```
- No additional installs are needed yet, but we’ll add more (e.g., for state management or APIs) as the project grows.

---

### Step 5: Customize the Initial Layout
Let’s replace the default page with a modern, attractive layout using Tailwind CSS.

1. **Edit `src/app/layout.js`**:
   This is the root layout applied to all pages.
```javascript
import "./globals.css";

export const metadata = {
  title: "Mishika Frontend",
  description: "A scalable Next.js learning project",
};

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body className="bg-gray-100 text-gray-900">

    {/* Header Nevbar Section*/}
        <header className="bg-blue-600 text-white p-4">
          <h1 className="text-2xl font-bold">Mishika Frontend</h1>
        </header>

    {/* Main Page Section*/}
        <main className="min-h-screen mx-auto p-4">{children}</main>

    {/* Footer Section*/}
        <footer className="bg-gray-800 text-white p-4 text-center">
          <p>&copy; 2025 Mishika Frontend</p>
        </footer>

    {/* End of Page */}
      </body>
    </html>
  );
}  
```

2. **Edit `src/app/page.js`**:
   Replace the default content with a simple home page.
   ```javascript
   export default function Home() {
     return (
       <div className="max-w-md mx-auto mt-5 p-4 bg-green-100 shadow-lg rounded-lg">
         <h2 className="text-3xl font-semibold mt-8">Welcome to Mishika Frontend</h2>
         <p className="mt-4 text-lg">A modern, scalable Next.js app built for learning and growth.</p>
       </div>
     );
   }
   ```

3. **Run and Verify**:
   ```bash
   yarn dev
   ```
   Visit `http://localhost:3000`. You’ll see a header, main content, and footer styled with Tailwind.

---

### Step 6: Set Up Documentation
For scalability and learning, maintain detailed documentation. Let’s use a `docs/` folder.

1. **Create a Documentation Folder**:
   ```bash
   mkdir docs
   ```

2. **Add an Initial README**:
   Create `docs/README.md`:
   ```markdown
   # Mishika Frontend Documentation

   ## Project Overview
   A scalable Next.js app built to explore best practices and modern web development.

   ```

3. **Commit Changes (Optional)**:
- To remove old/default git
```bash
   Remove-Item -Recurse -Force .git
```
   If using Git:
   ```bash
   git init
   git add .
   git commit -m "Initial project setup with layout and documentation"
   ```
---

### Step 7: Next Steps for Learning
You now have a solid foundation! Here’s what to explore next:
1. **Routing**: Add more pages in `src/app/` (e.g., `src/app/about/page.js`).
2. **Components**: Create reusable components in `src/components/`.
3. **Dynamic Data**: Fetch data using Next.js API routes or external APIs.
4. **State Management**: Introduce a library like Redux or Context API later.
5. **Deployment**: Try Vercel for easy hosting.

