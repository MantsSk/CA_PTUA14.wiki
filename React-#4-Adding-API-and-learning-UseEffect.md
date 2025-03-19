# Extending Your Full-Stack News Website

In this lecture, you'll extend your full-stack news website by:

- Building a Django API to manage articles.
- Implementing functions in React to add and update articles (with onEdit support).
- Using the `useEffect` hook to fetch articles from the API when the component mounts—with loading indicators and error handling.

## 1. Django API

### 1.1 Creating the Django Project and App

Create a new Django project (`news_api`) and app (`articles`):

```bash
django-admin startproject news_api
cd news_api
python manage.py startapp articles
```

Install Django REST Framework:

```bash
pip install djangorestframework
```

Install CORS:
```
pip install django-cors-headers
```

Update `news_api/settings.py` to include REST framework and your new app:

```python
INSTALLED_APPS = [
    # Other installed apps...
    'rest_framework',
    'articles',
]
```

Also edit news_api/settings.py to add these lines:

```
INSTALLED_APPS = [
    # existing apps...
    'corsheaders',  
]

MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',  # Add this at the top
    # existing middleware...
]

# Allow frontend origin
CORS_ALLOWED_ORIGINS = [
    "http://localhost:5173",
]
```

### 1.2 Defining the Article Model

Define a simple article model in `articles/models.py`:

```python
from django.db import models

class Article(models.Model):
    title = models.CharField(max_length=255)
    content = models.TextField()
    published_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.title
```

### 1.3 Creating Serializers

Create a serializer in `articles/serializers.py`:

```python
from rest_framework import serializers
from .models import Article

class ArticleSerializer(serializers.ModelSerializer):
    class Meta:
        model = Article
        fields = '__all__'
```

### 1.4 Setting Up API Views and URLs

Create views in `articles/views.py`:

```python
from rest_framework import generics
from .models import Article
from .serializers import ArticleSerializer

class ArticleListCreateView(generics.ListCreateAPIView):
    queryset = Article.objects.all().order_by('-published_at')
    serializer_class = ArticleSerializer

class ArticleDetailView(generics.RetrieveUpdateDestroyAPIView):
    queryset = Article.objects.all()
    serializer_class = ArticleSerializer
```

Create `articles/urls.py`:

```python
from django.urls import path
from .views import ArticleListCreateView, ArticleDetailView

urlpatterns = [
    path('articles/', ArticleListCreateView.as_view(), name='article-list-create'),
    path('articles/<int:pk>/', ArticleDetailView.as_view(), name='article-detail'),
]
```

Include these URLs in your main URL configuration (`news_api/urls.py`):

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/', include('articles.urls')),
]
```

### 1.5 Running the Django Server

Apply migrations and run the server:

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
```

Your API endpoints:
- List/Create: `http://127.0.0.1:8000/api/articles/`
- Detail/Update/Delete: `http://127.0.0.1:8000/api/articles/<article_id>/`

To test them out you can use CURL:

`curl -X GET http://127.0.0.1:8000/api/articles/`

`curl -X POST http://127.0.0.1:8000/api/articles/ -H "Content-Type: application/json" -d "{\"title\":\"Title\",\"content\":\"Content\"}"`

## 2. Handling Article Add and Update (`handleAddArticle` & `handleUpdateArticle`)

In your React app, you’ll create functions to send data to your Django API for creating and updating articles. We also prepare the Article component to support an onEdit callback.

### 2.1 The Article Component

Create or update src/components/Article.jsx to display the article and include an Edit button that triggers an edit action:

```jsx
import React from 'react';
import './Article.css';

function Article({ title, content, onEdit }) {
  return (
    <article className="article">
      <h2>{title}</h2>
      <p>{content}</p>
      {onEdit && <button onClick={onEdit}>Edit</button>}
    </article>
  );
}

export default Article;
```

### 2.2 Adding an Article (`handleAddArticle`)

Define the function to send a POST request with the new article data. When the API responds, update the local state:

```jsx
const handleAddArticle = (newArticle) => {
  fetch('http://127.0.0.1:8000/api/articles/', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(newArticle)
  })
  .then(response => response.json())
  .then(createdArticle => {
    setArticles(prevArticles => [createdArticle, ...prevArticles]);
    setShowModal(false);
  })
  .catch(error => console.error('Error adding article:', error));
};
```

### 2.3 Updating an Article (`handleUpdateArticle`)

Define the function to send a PUT request with updated article data. Once updated, replace the article in your state:

```jsx
const handleUpdateArticle = (updatedArticle) => {
  fetch(`http://127.0.0.1:8000/api/articles/${updatedArticle.id}/`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(updatedArticle)
  })
  .then(response => response.json())
  .then(data => {
    setArticles(prevArticles => prevArticles.map(article => article.id === data.id ? data : article));
    setEditArticle(null);
  })
  .catch(error => console.error('Error updating article:', error));
};
```

Note: You may reuse the same form component (with pre-populated data when editing) to handle both adding and updating articles.

## 3. `useEffect` for Fetching Articles

### 3.1 Understanding `useEffect`

The useEffect hook is essential for handling side effects—operations that interact with external systems. In our case, data fetching is a side effect because it involves making API calls to a backend service. Using useEffect ensures that:

Data Fetching on Mount: The API call runs only once when the component is first rendered.

Avoidance of Redundant Calls: By specifying an empty dependency array ([]), the effect isn’t triggered on every render.

Synchronization: The component state remains in sync with the backend data.

### 3.2 Implementing Data Fetching

Within your component, useEffect is used to initiate the fetch call when the component mounts. This ensures that your articles are loaded as soon as the component is ready. The basic structure looks like this

```jsx
useEffect(() => {
  // Fetch articles logic
}, []);
```

### 3.3 Loading and Error Handling

To provide a better user experience, it’s important to show a loading indicator while data is being fetched and display an error message if something goes wrong. You can manage this by introducing two state variables: one for loading and one for errors.

Here’s how you can integrate these concepts:


```jsx
const [loading, setLoading] = useState(true);
const [error, setError] = useState(null);

useEffect(() => {
  setLoading(true);
  fetch('http://127.0.0.1:8000/api/articles/')
    .then(response => response.json())
    .then(data => {
      setArticles(data);
      setLoading(false);
    })
    .catch(err => {
      console.error('Error:', err);
      setError('Failed to fetch articles.');
      setLoading(false);
    });
}, []);
```

### 3.4 Conditional Rendering

In your component’s render method, you can conditionally display content based on the loading and error states. For example:

```jsx
if (loading) return <p>Loading articles...</p>;
if (error) return <p>{error}</p>;
```

### 3.5. Complete Code Example for useEffect Integration

Below is the complete ArticleList.jsx component with all the functionalities—data fetching with useEffect, loading and error handling, and functions for adding and updating articles:

```
import React, { useState, useEffect } from 'react';
import Article from './Article';
import Modal from './Modal';
import NewArticleForm from './NewArticleForm';
import './ArticleList.css';

function ArticleList() {
  const [articles, setArticles] = useState([]);
  const [showModal, setShowModal] = useState(false);
  const [editArticle, setEditArticle] = useState(null); // For updating an article
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  // Fetch articles from the Django API when the component mounts
  useEffect(() => {
    setLoading(true);
    fetch('http://127.0.0.1:8000/api/articles/')
      .then(response => response.json())
      .then(data => {
        setArticles(data);
        setLoading(false);
      })
      .catch(err => {
        console.error('Error fetching articles:', err);
        setError('Failed to fetch articles.');
        setLoading(false);
      });
  }, []); // Runs only once on mount

  // Function to add a new article via POST request
  const handleAddArticle = (newArticle) => {
    fetch('http://127.0.0.1:8000/api/articles/', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(newArticle)
    })
      .then(response => response.json())
      .then(createdArticle => {
        setArticles(prevArticles => [createdArticle, ...prevArticles]);
        setShowModal(false);
      })
      .catch(error => console.error('Error adding article:', error));
  };

  // Function to update an existing article via PUT request
  const handleUpdateArticle = (updatedArticle) => {
    fetch(`http://127.0.0.1:8000/api/articles/${updatedArticle.id}/`, {
      method: 'PUT',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(updatedArticle)
    })
      .then(response => response.json())
      .then(data => {
        setArticles(prevArticles =>
          prevArticles.map(article => article.id === data.id ? data : article)
        );
        setEditArticle(null);
      })
      .catch(error => console.error('Error updating article:', error));
  };

  // Conditionally render a loading indicator or an error message
  if (loading) return <p>Loading articles...</p>;
  if (error) return <p>{error}</p>;

  return (
    <div className="article-list-container">
      <button onClick={() => setShowModal(true)}>Add New Article</button>
      
      <Modal show={showModal} onClose={() => setShowModal(false)}>
        <NewArticleForm onSubmit={handleAddArticle} />
      </Modal>

      {editArticle && (
        <Modal show={!!editArticle} onClose={() => setEditArticle(null)}>
          {/* Pass initialData to pre-populate the form for editing */}
          <NewArticleForm onSubmit={handleUpdateArticle} initialData={editArticle} />
        </Modal>
      )}
      
      <div className="article-list">
        {articles.map((article) => (
          <Article 
            key={article.id} 
            title={article.title} 
            content={article.content} 
            onEdit={() => setEditArticle(article)}
          />
        ))}
      </div>
    </div>
  );
}

export default ArticleList;

```

### 3.6 Update NewArticleForm

Make sure to update your NewArticleForm update for updating to work. As before it didn't have the modified article data. To do that, you can use this code:

```
import React, { useState } from 'react';

function NewArticleForm({ onSubmit, initialData }) {
  const [title, setTitle] = useState(initialData ? initialData.title : "");
  const [content, setContent] = useState(initialData ? initialData.content : "");

  const handleSubmit = (e) => {
    e.preventDefault();
    // Prepare the article data, including the id if editing
    const articleData = {
      title,
      content,
    };

    // If initialData is provided and contains an id, add it
    if (initialData && initialData.id) {
      articleData.id = initialData.id;
    }
    
    onSubmit(articleData);
    // Optionally, reset the form fields if not editing
    if (!initialData) {
      setTitle("");
      setContent("");
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <h2>{initialData ? "Edit Article" : "Create New Article"}</h2>
      <div className="form-group">
        <label htmlFor="title">Title:</label>
        <input 
          id="title"
          type="text" 
          value={title} 
          onChange={(e) => setTitle(e.target.value)}
          required 
        />
      </div>
      <div className="form-group">
        <label htmlFor="content">Content:</label>
        <textarea 
          id="content"
          value={content} 
          onChange={(e) => setContent(e.target.value)}
          required 
        />
      </div>
      <button type="submit">{initialData ? "Update Article" : "Add Article"}</button>
    </form>
  );
}

export default NewArticleForm;
```

Now it accepts an initialData Prop:
In your NewArticleForm.jsx, we use the initial data to initialize state if it exists.

Include the id in the Form Data:
When the form is submitted, include the id from initialData (if available) in the object you pass to the onSubmit callback.

## Recap & Key Takeaways

- **Django API**: REST Framework for managing articles.
- **Add & Update Handling**: Functions to POST/PUT articles.
- **`useEffect`**: Fetching articles with loading and error states.
- **Enhanced UX**: Clear feedback during asynchronous operations.

You now have a dynamic React frontend connected to your Django backend, allowing robust article management in real-time. **Happy coding!**

