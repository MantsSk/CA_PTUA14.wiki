# Lecture 1: React Introduction, Project Setup, and Basic Components

Welcome to your first lecture in our full-stack news website course! Today, we'll introduce React, set up your project, and create three essential components: a **Header**, an **Article**, and a **Footer**. We'll explain each step clearly so you feel comfortable starting your journey into React web development.

---

## 1. What is React?

React is a popular JavaScript library developed by Facebook for building interactive user interfaces. React allows you to break a webpage into smaller, reusable pieces called **components**.

### Why Use React?

- **Reusability:** Components can be reused across your website.
- **Easy to Understand:** Create small UI pieces and assemble them.
- **Efficient Updates:** React updates only parts of the page that need changing, making your application fast.

---

## 2. Environment Setup

Before coding, install these tools:

- **Node.js:** Runs JavaScript on your computer.
- **npm:** Manages JavaScript libraries.

### Steps to Set Up:

1. **Download and Install Node.js:** Visit [[nodejs.org](https://nodejs.org/)](https://nodejs.org) and get the latest LTS version.

2. **Verify the Installation:**

Open terminal or Command Prompt and type:

```bash
node -v
npm -v
```

These commands verify your installations.

### Understanding `npx`

`npx` lets you run packages without global installation. Example:

```bash
npx create-react-app news-website
```

---

## 3. Creating Your React Project

### Setup Your Project:

Open terminal, navigate to your desired directory, and run:

```bash
npx create-react-app news-website
```

This creates your React project with the following structure:

- **node_modules/**: Project dependencies.
- **public/**: Static assets (HTML, images).
- **src/**: Your React component source code.
- **package.json**: Lists dependencies and scripts.

### Start the Development Server:

Navigate into your project directory and start the server:

```bash
cd news-website
npm start
```

Your browser opens automatically at `http://localhost:3000`.

---

## 4. Building Your Components

Components break the UI into manageable pieces. You'll create:

- **Header**
- **Article**
- **Footer**

### 4.1. Header Component

Displays the page title.

**File:** `src/components/Header.js`

```jsx
import React from 'react';

function Header({ title }) {
  return (
    <header>
      <h1>{title}</h1>
    </header>
  );
}

export default Header;
```

- **Props:** Receives a `title` property for flexible usage.

### 4.2. Article Component

Represents a news article with title, summary, and optional image.

**File:** `src/components/Article.js`

```jsx
import React from 'react';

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

- **Conditional Rendering:** Displays image only if provided.

### 4.3. Footer Component

Displays footer information.

**File:** `src/components/Footer.js`

```jsx
import React from 'react';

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

## 5. Integrating Components into App

Update your main application file:

**File:** `src/App.js`

```jsx
import React from 'react';
import Header from './components/Header';
import Article from './components/Article';
import Footer from './components/Footer';

function App() {
  const sampleArticle = {
    title: "Breaking News: React is Awesome!",
    summary: "Today we explore how React simplifies UI development through reusable components and an intuitive structure.",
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

---

## 4. Lecture Recap

Today, you:

- Learned React basics.
- Created essential components:
  - **Header:** Displays page title.
  - **Article:** Shows a news article.
  - **Footer:** Shows footer information.
- Integrated components into `App.js`.

---

## Practical Exercise:

- Create and integrate components as shown.
- Start your app with:

```bash
cd news-website
npm start
```

Experiment and reflect on your work.

---

**Next Lecture:** Dive deeper into JSX, component composition, and props. Enjoy your learning, and happy coding!