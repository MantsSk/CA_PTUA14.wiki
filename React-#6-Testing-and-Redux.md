# Chapter 6: Testing, Redux, and Re-Structuring Your Application

As your full-stack news website grows, ensuring that your code is robust, maintainable, and scalable is paramount. In this chapter, we focus on three core areas:

1. **Testing:** Learn why automated testing is essential, install the required libraries for a Vite environment, and see a unit test example that wraps components with MemoryRouter for proper routing context.
2. **Redux:** Understand why centralized state management is beneficial, install Redux with Redux Toolkit, and review example code that integrates Redux into your application.
3. **Re-Structuring:** Organize your project into a clear folder structure to enhance maintainability and scalability.

---

## 6.1 Testing

### Why Testing is Needed

Automated testing helps you:
- **Catch Bugs Early:** Detect issues before they reach production.
- **Facilitate Refactoring:** Make code changes with confidence knowing that tests will catch regressions.
- **Ensure Reliability:** Verify that each component works as expected, mimicking user interactions.

### Installing Testing Libraries in a Vite Project

For Vite-based projects, we recommend using **Vitest** along with **React Testing Library** and **@testing-library/jest-dom** for more expressive assertions.

Run the following command in your project directory:

```bash
npm install --save-dev vitest @testing-library/react @testing-library/jest-dom
```

### Configuring Vite for Testing

Create or update your `vite.config.js` file to include testing configuration:

```js
// vite.config.js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/setupTests.js',
  },
});
```

Then create a setup file (e.g., `src/setupTests.js`):

```js
// src/setupTests.js
import '@testing-library/jest-dom';
```

### Running Tests

Add the following script to your `package.json`:

```json
"scripts": {
  "test": "vitest"
}
```

Now, run your tests with:

```bash
npm run test
```

### Example: Unit Test for the Article Component

Assume your `Article` component displays a title, content, and a "Read More" link (using React Router's Link). To ensure the Link has the proper context, wrap your component in a MemoryRouter during testing.

Create `src/tests/Article.test.jsx` with the following content:

```jsx
import React from 'react';
import { render, screen } from '@testing-library/react';
import { MemoryRouter } from 'react-router-dom';
import Article from '../components/Article';

describe('Article Component', () => {
  test('renders title and content', () => {
    render(
      <MemoryRouter>
        <Article id={1} title="Test Title" content="Test Content" />
      </MemoryRouter>
    );
    expect(screen.getByText('Test Title')).toBeInTheDocument();
    expect(screen.getByText('Test Content')).toBeInTheDocument();
  });

  test('contains a "Read More" link with the correct URL', () => {
    render(
      <MemoryRouter>
        <Article id={1} title="Test Title" content="Test Content" />
      </MemoryRouter>
    );
    const readMoreLink = screen.getByText(/read more/i);
    expect(readMoreLink.getAttribute('href')).toBe('/articles/1');
  });
});
```

*Explanation:*  
- **MemoryRouter:** Wrapping the component with MemoryRouter supplies the necessary router context.  
- **User Perspective:** The tests verify that the component displays the expected title, content, and that the "Read More" link is correctly configured.

---

## 6.2 Redux

### Why Redux is Needed

Previously, we managed state locally with React’s `useState` hook. However, as the application grows, issues like prop drilling and inconsistent shared state may occur. Redux offers:
- **Centralized State:** A single store holds the entire application's state.
- **Predictable Updates:** Changes occur via dispatched actions and reducers, making the state flow easier to debug.
- **Enhanced Scalability:** Redux simplifies handling complex data flows and asynchronous logic.

### Installing Redux and Redux Toolkit

Install the necessary packages with:

```bash
npm install redux react-redux @reduxjs/toolkit
```

### Example: Setting Up Redux with Redux Toolkit

#### 1. Create an Articles Slice

Create `src/store/articlesSlice.js`:

```js
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';

// createAsyncThunk is used to create an async action for fetching articles.
// This handles the lifecycle of the async call (pending, fulfilled, rejected).
export const fetchArticles = createAsyncThunk(
  'articles/fetchArticles', // Action type string. Redux Toolkit uses this to generate action types.
  async () => {
    // Make an asynchronous API call to fetch articles from the Django backend.
    const response = await fetch('http://127.0.0.1:8000/api/articles/');
    // Parse the response as JSON and return it.
    return await response.json();
  }
);

// createSlice generates action creators and action types, and handles immutability internally.
const articlesSlice = createSlice({
  name: 'articles', // Name of the slice, used as a prefix for generated action types.
  initialState: {
    items: [],       // Holds the list of articles.
    status: 'idle',  // Represents the current status: 'idle', 'loading', 'succeeded', or 'failed'.
    error: null,     // Holds any error message from a failed fetch.
  },
  reducers: {
    // Synchronous reducer to add a new article to the beginning of the items array.
    addArticle(state, action) {
      state.items.unshift(action.payload);
    },
    // Synchronous reducer to update an existing article.
    updateArticle(state, action) {
      // Find the index of the article to update using its id.
      const index = state.items.findIndex(article => article.id === action.payload.id);
      if (index !== -1) {
        // Replace the article at the found index with the updated article.
        state.items[index] = action.payload;
      }
    },
  },
  // extraReducers allows handling actions not defined in this slice,
  // particularly actions generated by createAsyncThunk.
  extraReducers: (builder) => {
    builder
      // Handle the pending state of fetchArticles (when the API call is in progress).
      .addCase(fetchArticles.pending, (state) => {
        state.status = 'loading';
      })
      // Handle the fulfilled state of fetchArticles (when the API call is successful).
      .addCase(fetchArticles.fulfilled, (state, action) => {
        state.status = 'succeeded';
        // Update the state with the articles fetched from the API.
        state.items = action.payload;
      })
      // Handle the rejected state of fetchArticles (when the API call fails).
      .addCase(fetchArticles.rejected, (state, action) => {
        state.status = 'failed';
        // Store the error message from the action.
        state.error = action.error.message;
      });
  },
});

// Export the action creators for addArticle and updateArticle.
export const { addArticle, updateArticle } = articlesSlice.actions;
// Export the reducer to be included in the Redux store.
export default articlesSlice.reducer;
```

#### 2. Configure the Redux Store

Create `src/store/index.js`:

```jsx
import { configureStore } from '@reduxjs/toolkit';
import articlesReducer from './articlesSlice';

export const store = configureStore({
  reducer: {
    articles: articlesReducer,
  },
});
```

#### 3. Integrate Redux into Your Application

Wrap your root component with the Redux Provider. Update `src/index.js`:

```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import { Provider } from 'react-redux';
import { store } from './store';
import './index.css';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

#### 4. Using Redux in a Component (Example: ArticleList)

Update your `ArticleList` component (`src/components/ArticleList.jsx`):

```jsx
import React, { useEffect } from 'react';
import { useSelector, useDispatch } from 'react-redux';
import { fetchArticles } from '../store/articlesSlice';
import Article from './Article';
import './ArticleList.css';

function ArticleList() {
  const dispatch = useDispatch();
  const { items: articles, status, error } = useSelector(state => state.articles);

  useEffect(() => {
    if (status === 'idle') {
      dispatch(fetchArticles());
    }
  }, [status, dispatch]);

  if (status === 'loading') return <p>Loading articles...</p>;
  if (status === 'failed') return <p>{error}</p>;

  return (
    <div className="article-list">
      {articles.map(article => (
        <Article 
          key={article.id} 
          id={article.id}
          title={article.title} 
          content={article.content} 
        />
      ))}
    </div>
  );
}

export default ArticleList;
```

*Key Points:*
- **Centralized State:** Global data like articles is stored in the Redux store, reducing prop drilling.
- **Local vs. Global State:** Use Redux for shared data and reserve local state (e.g., form inputs or modal visibility) for UI-specific interactions.

---

## 6.3 Re-Structuring Your Application

### Why Re-Structure?

A well-organized project structure:
- **Improves Maintainability:** Developers can quickly locate and update code.
- **Enhances Collaboration:** New team members can easily understand the project layout.
- **Facilitates Testing:** Keeping tests alongside their corresponding components ensures better coverage and clarity.

### Suggested Folder Structure

Below is a recommended structure for your Vite-based full-stack news website:

```
/news-website
├── public/
│   └── index.html
├── src/
│   ├── components/           // Reusable UI components
│   │   ├── Article.jsx
│   │   ├── Article.css
│   │   ├── ArticleList.jsx
│   │   ├── Modal.jsx
│   │   ├── NewArticleForm.jsx
│   │   └── ... (other components)
│   ├── pages/                // Page-level components
│   │   ├── Home.jsx        // Combines ArticleList and modals
│   │   └── ArticleDetail.jsx
│   ├── store/                // Redux configuration and slices
│   │   ├── index.js         // Store setup
│   │   ├── articlesSlice.js // Redux slice for articles
│   │   └── ... (other slices)
│   ├── tests/                // Unit tests (integration tests if needed)
│   │   ├── Article.test.jsx  
│   │   └── ... (other tests)
│   ├── App.jsx
│   ├── App.css
│   └── index.js
├── .env                    // Environment variables (e.g., API URLs)
├── package.json
└── README.md
```

*Key Considerations:*
- **Components vs. Pages:** Separate reusable UI components from full-page views.
- **Store Directory:** Consolidate all Redux logic in one location.
- **Tests Directory:** Organize tests so that each component has a corresponding test file.
- **Environment Configuration:** Use a `.env` file to securely manage environment-specific settings.

---

## Recap & Key Takeaways

- **Testing:**  
  - Automated testing (using Vitest, React Testing Library, and @testing-library/jest-dom) is crucial for catching bugs early and ensuring component reliability.
  - Remember to wrap components that rely on routing (e.g., those using React Router’s Link) with MemoryRouter during tests.
  - Run tests using `npm run test` after installing and configuring the necessary packages.

- **Redux Integration:**  
  - Redux centralizes state management, making data flow predictable and easier to debug.
  - Redux Toolkit simplifies creating slices, actions, and handling asynchronous logic.
  - Use Redux for shared or complex state, while keeping transient UI state local.

- **Re-Structuring:**  
  - A clear folder structure enhances maintainability, scalability, and team collaboration.
  - Separate components, pages, Redux logic, and tests to keep the project organized and efficient.

By following these best practices—writing thorough tests, integrating Redux thoughtfully, and organizing your project structure—you’ll build a robust, maintainable, and scalable full-stack news website.

Happy coding!