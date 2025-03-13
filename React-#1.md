# Lecture 1: React Introduction, JSX, Project Setup, and Basic Components

Welcome to your first lecture in our full-stack news website course! Today, we'll introduce React, explore JSX, set up your project, and create three essential components: a **Header**, an **Article**, and a **Footer**. We'll clearly explain each step so you feel comfortable building web applications with React.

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

1. **Download and Install Node.js:** Visit [[nodejs.org](https://nodejs.org/)](https://nodejs.org) and select the latest LTS version.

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

## 3. Creating Your React Project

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

## 4. Building Basic Components

React components help you organize your user interface into smaller, reusable pieces. You'll build:

### 4.1. Header Component

Create `src/components/Header.js`:

```jsx
import React from 'react';

// Header component displays a dynamic title passed via props
function Header({ title }) {
  return (
    <header>
      <h1>{title}</h1>
    </header>
  );
}

export default Header;
```

**Key Points:**
- Components must have one root element in their return statement.
- `export default` makes the component available to other files.

### 4.2. Article Component

Shows an article with conditional image rendering:

```jsx
import React from 'react';

// Article displays headline, summary, and optional image
function Article({ title, summary, imageUrl }) {
  return (
    <article>
      {imageUrl && (
        <img src={imageUrl} alt={title} style={{ maxWidth: "100%" }} />
      )}
      <h2>{title}</h2>
      <p>{summary}</p>
    </article>
  );
}

export default Article;
```

**Conditional Rendering:**
- `{imageUrl && ...}` conditionally shows content based on prop availability.

---

## 5. Footer Component

Simple footer information for your site:

```jsx
import React from 'react';

// Footer with static content
function Footer() {
  return (
    <footer>
      <p>&copy; 2025 News Website. All rights reserved.</p>
    </footer>
  );
}

export default Footer;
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

function App() {
  const sampleArticle = {
    title: "Breaking News: React is Awesome!",
    summary: "React simplifies UI development through reusable components and intuitive structure.",
    imageUrl: "https://via.placeholder.com/600x400",
  };

  return (
    <div className="App">
      <Header title="Welcome to the News Website!" />
      <main>
        <Article 
          title={sampleArticle.title}
          summary={sampleArticle.summary}
          imageUrl={sampleArticle.imageUrl}
        />
      </main>
      <Footer />
    </div>
  );
}

export default App;
```

**Important Concepts Explained:**
- **Root Element:** Every JSX return must have a single root element (`<div>` here).
- **Export/Import:** `export default` makes a component reusable across your project. `import` statements with `'./'` mean you're importing from a local file in your project directory.

---

## Quick Demo Recap

- Set up a React project with Create React App.
- Learned JSX basics and React component concepts.
- Created and integrated simple reusable components.

---

## Practical Exercise

- Create your React project.
- Build components (`Header`, `Article`, `Footer`).
- Experiment with changing props and observing updates.

Start your project:

```bash
cd news-website
npm start
```

---

**Next Lecture:** Advanced JSX, CSS styling, component composition, and passing data through props.

Happy coding, and see you in the next lecture!