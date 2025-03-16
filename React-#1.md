# Lecture 1: React Introduction, JSX, Project Setup, and Basic Components

Welcome to your first lecture in our full-stack news website course! Today, we'll introduce React, explore JSX, set up your project using **Vite**, and create three essential components: a **Header**, an **Article**, and a **Footer**. We'll also introduce CSS to style these components.

---

## 1. What is React?

React is a popular JavaScript library developed by Facebook for building interactive user interfaces. It allows you to divide a webpage into smaller, reusable pieces called **components**, simplifying development and maintenance. JSX allows us to write HTML elements in JavaScript and place them in the DOM without any createElement()  and/or appendChild() methods.

JSX converts HTML tags into react elements.



### Why Use React?

- **Reusability:** Components can be reused across your website.
- **Easy to Understand:** Create small UI pieces and assemble them.
- **Efficient Updates:** React updates only parts of the page that need changing, making your application fast.

---

## 2. Introducing JSX

JSX (**JavaScript XML**) is a syntax extension that combines JavaScript and HTML-like code. It helps you build UI components easily within JavaScript.

### Why JSX?

- **Readability:** Makes React code intuitive and clear.
- **Easy to integrate:** Seamlessly combines HTML and JavaScript.

### JSX Basics:

```jsx
// Simple JSX example
const element = <h1>Hello, React!</h1>;
```

**JSX rules to remember:**

- Every JSX must return a single parent element (use `<div>` or `<React.Fragment>`).
- JSX expressions are embedded within curly braces `{}`:

```jsx
const name = "React Learner";
const greeting = <h1>Hello, {name}!</h1>;
```

---

## 3. Environment Setup

Before coding, install these tools:

- **Node.js:** Enables JavaScript execution outside the browser.
- **npm or yarn:** Manages JavaScript libraries and dependencies.

### Steps to Set Up:

1. **Download and Install Node.js:** Visit [[nodejs.org](https://nodejs.org/)](https://nodejs.org/) and select the latest LTS version.
2. **Verify Installation:**

Run in your terminal:

```bash
node -v
npm -v
```

These commands verify your installations.

### Using Vite to Set Up React

Vite is a faster, lightweight alternative to Create React App (CRA). We will use it to set up our React project.

#### Create a New React Project with Vite:

```bash
npm create vite@latest news-website --template react
```

Pick a JavaScript template. 

Navigate to your project directory:

```bash
cd news-website
```

Install dependencies:

```bash
npm install
```

### Start the Development Server:

```bash
npm run dev
```

Your React application will open in your browser, usually at `http://localhost:5173`.

---

## 4. Project Structure in Vite

A Vite project structure is slightly different from CRA:

- **node\_modules/**: Contains libraries and dependencies.
- **public/**: Static files (HTML, images).
- **src/**: Your React component source code.
- **index.html**: The root HTML file.
- **vite.config.js**: Configuration for Vite.

---

## 5. Building Basic Components

React components help you organize your user interface into smaller, reusable pieces. You'll build:

### 5.1. Header Component

The **Header** component displays the title of the website. It is placed at the top of the page and provides a welcoming message.

#### Create `src/components/Header.jsx`:

```jsx
import React from 'react';
import './Header.css';

function Header() {
  return (
    <header className="header">
      <h1>Welcome to the News Website!</h1>
    </header>
  );
}

export default Header;
```

#### Create `src/components/Header.css`:

```css
.header {
  background-color: #282c34;
  color: white;
  padding: 20px;
  text-align: center;
}
```

---

### 5.2. Article Component

The **Article** component represents a news article on the page. It includes a headline and content.

#### Create `src/components/Article.jsx`:

```jsx
import React from 'react';
import './Article.css';

function Article() {
  return (
    <article className="article">
      <h2>Breaking News: React is Awesome!</h2>
      <p>React simplifies UI development through reusable components and intuitive structure.</p>
    </article>
  );
}

export default Article;
```

#### Create `src/components/Article.css`:

```css
.article {
  padding: 20px;
  border-bottom: 1px solid #ddd;
}
```

---

### 5.3. Footer Component

The **Footer** component provides a copyright notice at the bottom of the page.

#### Create `src/components/Footer.jsx`:

```jsx
import React from 'react';
import './Footer.css';

function Footer() {
  return (
    <footer className="footer">
      <p>&copy; 2025 News Website. All rights reserved.</p>
    </footer>
  );
}

export default Footer;
```

#### Create `src/components/Footer.css`:

```css
.footer {
  background-color: #f1f1f1;
  padding: 10px;
  text-align: center;
}
```

---

## 6. Integrating Components in App.jsx

Combine the components you've created into your main application file:

**`src/App.jsx`****:**

```jsx
import React from 'react';
import Header from './components/Header';
import Article from './components/Article';
import Footer from './components/Footer';
import './App.css';

function App() {
  return (
    <div className="App">
      <Header />
      <main>
        <Article />
      </main>
      <Footer />
    </div>
  );
}

export default App;
```


## 7. Update index.css and App.css

#### index.css

```
:root {
  font-family: system-ui, Avenir, Helvetica, Arial, sans-serif;
  line-height: 1.5;
  font-weight: 400;
  color-scheme: light dark;
  color: rgba(0, 0, 0, 0.87);
  background-color: #ffffff;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

a {
  font-weight: 500;
  color: #646cff;
  text-decoration: inherit;
}
a:hover {
  color: #535bf2;
}

/* Remove the flex centering to let your container span full width */
body {
  margin: 0;
  min-width: 320px;
  min-height: 100vh;
  /* Removed: display: flex; place-items: center; */
}

/* Optionally, if you have a #root container, ensure it takes full width */
#root {
  width: 100%;
}
```

#### App.css

```
#root {
  max-width: 1280px;
  margin: 0 auto;
  padding: 2rem;
  display: flex;
  flex-direction: column;
  align-items: stretch; /* Ensures child elements use the full container width */
  gap: 2rem;
  /* Optionally remove text-align: center if individual components handle their own text alignment */
}
  
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}

.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}

.logo.react:hover {
  filter: drop-shadow(0 0 2em #61dafbaa);
}

@keyframes logo-spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

@media (prefers-reduced-motion: no-preference) {
  a:nth-of-type(2) .logo {
    animation: logo-spin infinite 20s linear;
  }
}

.card {
  padding: 2em;
}

.read-the-docs {
  color: #888;
}
```

---

## Quick Demo Recap

- Set up a React project with **Vite** (faster than CRA).
- Learned JSX basics and React component concepts.
- Created and integrated simple reusable components.
- Introduced CSS to style components (each component has its own CSS file).

*Note:* You can also centralize styles in a `styles.css` file if preferred.

---

## Practical Exercise

#### Exercise #1

- Create your React project using Vite.
- Build components (`Header`, `Footer` as an example).
- Add CSS styles specific to each component.

#### Exercise #2 

- Think what course project would you like to do. News website, shop website, maybe blog? 
- Create another component that would fit to this website. (Example - `Product`) 
---