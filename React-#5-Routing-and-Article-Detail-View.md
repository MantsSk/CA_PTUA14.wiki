
---

# Chapter 5: Routing and Article Detail View

In this chapter, you’ll add navigation to your news website by integrating React Router. You will learn how to:

- **Set up React Router** to enable multiple pages in your application.
- **Create a dedicated Article Detail view** that displays an individual article.
- **Update your Article component** so that clicking on an article (or a “Read More” link) navigates to the detailed view.

---

## 5.1 Setting Up React Router

### 5.1.1 Installing React Router

First, install `react-router-dom` in your project:

```bash
npm install react-router-dom
```

### 5.1.2 Wrapping Your App in a Router

To enable routing throughout your application, wrap your main component (typically in `App.jsx` or your entry point) with the `<BrowserRouter>` component.

---

## 5.2 Creating the Article Detail Component

Create a new component that will be responsible for displaying a single article’s details. In this example, the component will use the article’s ID (passed via the URL) to fetch the detailed information from your Django API.

**src/components/ArticleDetail.jsx**

```jsx
import React, { useEffect, useState } from 'react';
import { useParams } from 'react-router-dom';

function ArticleDetail() {
  const { id } = useParams();
  const [article, setArticle] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch(`http://127.0.0.1:8000/api/articles/${id}/`)
      .then(response => response.json())
      .then(data => {
        setArticle(data);
        setLoading(false);
      })
      .catch(err => {
        console.error('Error fetching article:', err);
        setError('Error fetching article.');
        setLoading(false);
      });
  }, [id]);

  if (loading) return <p>Loading article...</p>;
  if (error) return <p>{error}</p>;
  if (!article) return <p>No article found.</p>;

  return (
    <div className="article-detail">
      <h2>{article.title}</h2>
      <p>{article.content}</p>
      <p><em>Published on: {new Date(article.published_at).toLocaleDateString()}</em></p>
    </div>
  );
}

export default ArticleDetail;
```

*Explanation:*  
- The `useParams` hook extracts the article `id` from the URL.
- The component fetches article data from your Django API using this `id`.
- Loading and error states are managed to enhance the user experience.

---

## 5.3 Updating the Article Component

Next, update your Article component so that users can click a link to view more details. You can do this by wrapping part of the article (e.g., a “Read More” button or the title) in the `<Link>` component from React Router.

**src/components/Article.jsx**

```jsx
import React from 'react';
import { Link } from 'react-router-dom';
import './Article.css';

function Article({ id, title, content, onEdit }) {
  return (
    <article className="article">
      <h2>{title}</h2>
      <p>{content}</p>
      {/* Link to the detailed article view */}
      <Link to={`/articles/${id}`} className="read-more-link">
        Read More
      </Link>
      {onEdit && <button onClick={onEdit}>Edit</button>}
    </article>
  );
}

export default Article;
```

*Note:*  
- The `id` prop (from your Django API) is used to create the URL for the article detail view.
- The link is styled with a CSS class (`read-more-link`), which you can define in your stylesheet.

---

## 5.4 Configuring Routes in App.jsx

Update your main application file to include routes for both the article list (home page) and the article detail view.

**src/App.jsx**

```jsx
import React from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import Header from './components/Header';
import ArticleList from './components/ArticleList';
import ArticleDetail from './components/ArticleDetail';
import Footer from './components/Footer';
import './App.css';

function App() {
  return (
    <Router>
      <Header />
      <main>
        <Routes>
          {/* Home route showing the list of articles */}
          <Route path="/" element={<ArticleList />} />
          {/* Detail route for individual articles */}
          <Route path="/articles/:id" element={<ArticleDetail />} />
        </Routes>
      </main>
      <Footer />
    </Router>
  );
}

export default App;
```

*Key Points:*  
- The home page (`"/"`) displays the `ArticleList` component.
- The detail view (`"/articles/:id"`) uses a URL parameter to pass the article ID to `ArticleDetail`.

---

## 5.5 Updating ArticleList to Support Routing

Ensure that your `ArticleList` component passes the necessary props (including the article `id`) to the `Article` component. For example, if you’re fetching articles from the API as shown in Chapter 4, your mapping should look like this:

```jsx
<div className="article-list">
  {articles.map(article => (
    <Article 
      key={article.id}
      id={article.id}
      title={article.title}
      content={article.content}
      onEdit={() => setEditArticle(article)}
    />
  ))}
</div>
```

---

## 5.6 Recap & Key Takeaways

- **React Router Setup:** You learned how to install and integrate React Router into your project, enabling multi-page navigation.
- **Article Detail View:** A new component (`ArticleDetail.jsx`) fetches and displays detailed information about an article using the URL parameter.
- **Interactive Navigation:** The `Article` component now includes a “Read More” link that directs users to the detailed view.
- **Route Configuration:** Your `App.jsx` now defines routes for both the list view and the detail view, creating a seamless user experience.

This enhancement makes your full-stack news website even more dynamic and user-friendly by allowing users to navigate between a list of articles and their detailed views.

---