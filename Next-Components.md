Let’s move to creating reusable components in the `src/components/` directory. This step is crucial for scalability, as reusable components reduce code duplication, improve maintainability, and make your app modular. I’ll suggest a few components that align with a modern, scalable Next.js project, and I’ll include detailed inline comments to explain the logic.

We’ll create:
1. **`Navbar.js`**: A navigation bar for consistent header navigation.
2. **`Footer.js`**: A reusable footer with dynamic content potential.
3. **`Button.js`**: A customizable button component for actions across the app.
4. **`Card.js`**: A card component for displaying content (e.g., blog posts, products).

These components will use Tailwind CSS for styling and be designed with scalability in mind (e.g., props for customization).

---

### Step 1: Create the `src/components/` Directory
If it doesn’t exist, create the folder:
```bash
mkdir src/components
```

---

### Step 2: Create the `Navbar` Component
File: `src/components/Navbar.js`

```javascript
// Navbar component: A reusable navigation bar for the app
export default function Navbar() {
  return (
    <nav className="bg-blue-600 text-white p-4">
      {/* Flex container for aligning items horizontally */}
      <div className="max-w-7xl mx-auto flex justify-between items-center">
        {/* Brand/logo section */}
        <h1 className="text-2xl font-bold">
          {/* This could be a prop in the future for dynamic titles */}
          Mishika Frontend
        </h1>
        {/* Navigation links */}
        <ul className="flex space-x-6">
          {/* Each list item is a navigation link */}
          <li>
            <a href="/" className="hover:underline">
              Home
            </a>
          </li>
          <li>
            <a href="/about" className="hover:underline">
              About
            </a>
          </li>
          <li>
            <a href="/contact" className="hover:underline">
              Contact
            </a>
          </li>
        </ul>
      </div>
    </nav>
  );
}
```

**Notes**:
- Uses Tailwind for responsive styling (`max-w-7xl`, `mx-auto`).
- Hardcoded links for now; later, you can make them dynamic with props or a routing library.
- Scalable for adding more links or a mobile menu.

---

### Step 3: Create the `Footer` Component
File: `src/components/Footer.js`

```javascript
// Footer component: A reusable footer with dynamic year and customizable content
export default function Footer() {
  // Get current year dynamically for copyright
  const currentYear = new Date().getFullYear();

  return (
    <footer className="bg-gray-800 text-white p-4 text-center">
      {/* Main footer content */}
      <p>
        {/* Dynamic year updates automatically */}
        © {currentYear} Mishika Frontend. All rights reserved.
      </p>
      {/* Optional: Add more content like links or social icons */}
      <div className="mt-2">
        {/* Placeholder for future scalability (e.g., social links) */}
        <a href="#" className="text-gray-400 hover:text-white mx-2">
          Twitter
        </a>
        <a href="#" className="text-gray-400 hover:text-white mx-2">
          GitHub
        </a>
      </div>
    </footer>
  );
}
```

**Notes**:
- Dynamic year ensures the footer stays up-to-date.
- Placeholder for additional links or content, making it extensible.

---

### Step 4: Create the `Button` Component
File: `src/components/Button.js`

```javascript
// Button component: A reusable, customizable button for actions
export default function Button({ text, onClick, variant = "primary" }) {
  // Define styles based on variant prop for flexibility
  const baseStyles = "px-4 py-2 rounded font-semibold transition-colors";
  const variantStyles =
    variant === "primary"
      ? "bg-blue-600 text-white hover:bg-blue-700"
      : "bg-gray-200 text-gray-900 hover:bg-gray-300";

  return (
    <button
      // Combine base and variant styles using Tailwind
      className={`${baseStyles} ${variantStyles}`}
      // Pass onClick handler from props
      onClick={onClick}
    >
      {/* Display text passed via props */}
      {text}
    </button>
  );
}
```

**Notes**:
- Accepts `text`, `onClick`, and `variant` props for customization.
- Uses Tailwind’s utility classes with conditional logic for variants.
- Scalable: Add more variants (e.g., `danger`, `success`) as needed.

---

### Step 5: Create the `Card` Component
File: `src/components/Card.js`

```javascript
// Card component: A reusable container for content like posts or products
export default function Card({ title, description, imageUrl }) {
  return (
    <div className="bg-white shadow-md rounded-lg p-4 max-w-sm mx-auto">
      {/* Optional image section */}
      {imageUrl && (
        <img
          src={imageUrl}
          alt={title}
          className="w-full h-48 object-cover rounded-t-lg"
        />
      )}
      {/* Content section */}
      <div className="mt-4">
        {/* Title with bold styling */}
        <h3 className="text-xl font-bold">{title}</h3>
        {/* Description with muted text */}
        <p className="text-gray-600 mt-2">{description}</p>
      </div>
    </div>
  );
}
```

**Notes**:
- Props (`title`, `description`, `imageUrl`) make it reusable for various content types.
- Conditional rendering for the image ensures flexibility.
- Scalable for adding buttons, tags, or other elements inside the card.

---

### Step 6: Update the Layout and Page to Use Components
Now, integrate these components into your app.

1. **Edit `src/app/layout.js`**:
```javascript
import "../globals.css";
import Navbar from "../components/Navbar"; // Import Navbar
import Footer from "../components/Footer"; // Import Footer

export const metadata = {
  title: "Mishika Frontend",
  description: "A scalable Next.js learning project",
};

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body className="bg-gray-100 text-gray-900 flex flex-col min-h-screen">
        {/* Use Navbar component instead of inline header */}
        <Navbar />
        {/* Main content with flex-grow to push footer down */}
        <main className="max-w-7xl mx-auto p-4 flex-grow">{children}</main>
        {/* Use Footer component */}
        <Footer />
      </body>
    </html>
  );
}
```

2. **Edit `src/app/page.js`**:
```javascript
import Button from "../components/Button"; // Import Button
import Card from "../components/Card"; // Import Card

export default function Home() {
  // Example handler for button click
  const handleClick = () => alert("Button clicked!");

  return (
    <div className="text-center">
      <h2 className="text-3xl font-semibold mt-8">Welcome to Mishika Frontend</h2>
      <p className="mt-4 text-lg">
        A modern, scalable Next.js app built for learning and growth.
      </p>
      {/* Use Button component */}
      <div className="mt-6">
        <Button text="Click Me" onClick={handleClick} variant="primary" />
        <Button text="Secondary" onClick={handleClick} variant="secondary" />
      </div>
      {/* Use Card component */}
      <div className="mt-8 grid grid-cols-1 md:grid-cols-2 gap-4">
        <Card
          title="Sample Card"
          description="This is a reusable card component."
          imageUrl="https://via.placeholder.com/300x200"
        />
        <Card
          title="Another Card"
          description="No image here, just text."
        />
      </div>
    </div>
  );
}
```

---

### Step 7: Test the Components
Run the app:
```bash
yarn dev
```
Visit `http://localhost:3000`. You’ll see:
- A navigation bar at the top.
- A home page with buttons and cards.
- A footer at the bottom.

---

### Step 8: Update Documentation
Add to `docs/README.md`:
```markdown
## Components
- **Date**: March 30, 2025
- **Location**: `src/components/`
- **Components Created**:
  - `Navbar.js`: Navigation bar with links.
  - `Footer.js`: Footer with dynamic year and links.
  - `Button.js`: Customizable button with variants.
  - `Card.js`: Content card with title, description, and optional image.
- **Usage**:
  - Integrated into `layout.js` (Navbar, Footer) and `page.js` (Button, Card).
- **Scalability Notes**:
  - Components use props for flexibility.
  - Tailwind CSS ensures consistent styling.
```

---

### Why These Components?
- **Navbar**: Centralizes navigation logic, reusable across pages.
- **Footer**: Keeps footer content consistent and extensible.
- **Button**: Standardizes buttons with variants for different contexts.
- **Card**: Perfect for scalable content display (e.g., blogs, products).

Let me know if you want to refine these components further or move to the next step (e.g., routing or dynamic data)!