# Lecture 1: React Introduction, Project Setup, and Basic Components

Welcome to your first lecture in our full-stack news website course! Today, we'll introduce React, set up your project, and create three essential components: a **Header**, an **Article**, and a **Footer**. We'll explain each step clearly so you feel comfortable building web applications with React.

---

## 1. What is React?

React is a popular JavaScript library developed by Facebook for building interactive user interfaces. It allows you to divide a webpage into smaller, reusable pieces called **components**, simplifying development and maintenance.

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

Open your terminal and type:

```bash
node -v
npm -v
```

These commands verify your installations.

### Understanding `npx`

`npx` lets you run packages without installing them globally on your computer. It temporarily downloads the package and runs it directly, which helps you avoid version conflicts. For example:

```bash
npx create-react-app news-website
```

This temporarily downloads `create-react-app`, runs it to set up your React project, then removes it afterward.

---

## 3. Creating Your React Project

### Setup Your Project:

Open terminal, navigate to your desired directory, and run:

```bash
npx create-react-app news-website
```

This command:

- Downloads and runs `create-react-app` temporarily.
- Creates a project named `news-website`.
- Provides a structured starting point for your React app.

### Project Structure Overview:

Inside the `news-website` directory:

- **node_modules/**: Libraries your project uses.
- **public/**: Static assets like HTML and images.
- **src/**: Where you write your React components.
- **package.json:** Defines dependencies and scripts for your project.

### Start the Development Server:

Navigate into your project directory and start the server:

```bash
cd news-website
npm start
```

Your browser opens automatically at `http://localhost:3000`.

---

## 3. Building Your Components

Components help you break your UI into smaller parts. Today, we'll create:

### 3.1. Header Component

Displays the main page title.

Create `src/components/Header.js`:

```jsx
import React from 'react';

// Header displays the title passed as a prop
function Header({ title }) {
  return (
    <header>
      <h1>{title}</h1>
    </header>
  );
}

export default Header;
```

- **Props:** The component receives data through `props`, allowing customization.

---

### 3.2. Article Component

Displays a news article headline, summary, and optionally an image.

Create `src/components/Article.js`:

```jsx
import React from 'react';

// Article component displays an image, title, and summary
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

- **Conditional Rendering:** The image displays only if the `imageUrl` prop is provided.

---

## 4. Footer Component

A simple footer for your webpage.

```jsx
import React from 'react';

// Footer displays copyright information
function Footer() {
  return (
    <footer>
      <p>&copy; 2025 News Website. All rights reserved.</p>
    </footer>
  );
}

export default Footer;
```

- **No Props Needed:** Always displays the same static content.

---

## 4. Integrating Components into App

Update your main application file (`src/App.js`) to use these components:

```jsx
import React from 'react';
import Header from './components/Header';
import Article from './components/Article';
import Footer from './components/Footer';

function App() {
  // Example data passed to the Article component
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

- Components are imported and used like custom HTML tags.
- Data (`props`) passed into components make them dynamic and reusable.

---

## Quick Demo Recap

- **Project Setup:** Created a new React project.
- **Components:** Built Header, Article, and Footer components.
- **Integration:** Combined components in App.js.

---

## Practical Exercise:

- Create your components.
- Integrate them into `App.js`.
- Modify content or styling to explore component reusability.
- Start your application:

```bash
cd news-website
npm start
```

---

**Next Lecture:** JSX, component composition, and passing data with props.

Enjoy your learning, and happy coding!