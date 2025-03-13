# Lecture 1: React Introduction, JSX, Project Setup, and Basic Components

Welcome to your first lecture in our full-stack news website course! Today, we'll introduce React, explore JSX, set up your project, and create three essential components: a **Header**, an **Article**, and a **Footer**. We'll also introduce CSS to style these components.

---

## 1. What is React?

React is a popular JavaScript library developed by Facebook for building interactive user interfaces. It allows you to divide a webpage into smaller, reusable pieces called **components**, simplifying development and maintenance.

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
- **npm:** Manages JavaScript libraries and dependencies.

### Steps to Set Up:

1. **Download and Install Node.js:** Visit [[[nodejs.org](https://nodejs.org/)](https://nodejs.org//)](https://nodejs.org) and select the latest LTS version.
2. **Verify Installation:**

Run in your terminal:

```bash
node -v
npm -v
```

These commands verify your installations.

### Using `npx`

`npx` lets you run JavaScript packages without globally installing them, preventing global dependency issues:

```bash
npx create-react-app news-website
```

This command temporarily downloads and runs `create-react-app`.

---

## 4. Creating Your React Project

Setup your React project quickly:

```bash
npx create-react-app news-website
```

### Project Structure:

- **node_modules/**: Contains libraries and dependencies.
- **public/**: Static files (HTML, images).
- **src/**: Your React component source code.
- **package.json:** Lists dependencies and project scripts.

### Start the Development Server:

Navigate to your project folder and start your server:

```bash
cd news-website
npm start
```

Your React application will open in your browser at `http://localhost:3000`.

---

## 5. Building Basic Components

React components help you organize your user interface into smaller, reusable pieces. You'll build:

### 5.1. Header Component

The **Header** component displays the title of the website. It is placed at the top of the page and provides a welcoming message.

#### Create `src/components/Header.js`:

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

#### Create `src/components/Article.js`:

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

#### Create `src/components/Footer.js`:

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

## 6. Integrating Components in App.js

Combine the components you've created into your main application file:

**`src/App.js`:**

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

---

## Quick Demo Recap

- Set up a React project with Create React App.
- Learned JSX basics and React component concepts.
- Created and integrated simple reusable components.
- Introduced CSS to style components (each component has its own CSS file).

*Note:* You can also centralize styles in a `styles.css` file if preferred.

---

## Practical Exercise

- Create your React project.
- Build components (`Header`, `Article`, `Footer`).
- Add CSS styles specific to each component.

Start your project:

```bash
cd news-website
npm start
```

---