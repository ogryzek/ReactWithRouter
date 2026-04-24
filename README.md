# React with Router

Start by creating a new Vite project:
```
npm create vite@latest
```

Give your project a name. I called this `reactwithrouter`. Select React as the framework to use, and Vanilla or JavaScript is fine. Clean up your project. You can remove all of the .css from `App.css` and `index.css`, as well as most of the code inside the `App.jsx`, such that it looks like:

```jsx
// src/App.jsx
import { useState } from 'react'

function App() {
  const [count, setCount] = useState(0)

  return (
    <>
      <h1>Hello World!</h1>
    </>
  )
}

export default App
```
  
From within the new project directory install [react-router](https://reactrouter.com/):
```sh
# if you need to move into the directory:
cd reactwithrouter

npm install react-router
```

Now, you're good to go! You can now import and use `ReactRouter` in your project.  
  
In `main.jsx` add `<BrowserRouter>`,`<Routes>` and `<Route>` components to use routing to render your `<App />` component.  
  
You will also want to create an `<About />` and `<Contact />` component.

```jsx
// src/main.jsx
import { createRoot } from 'react-dom/client'
import { BrowserRouter, Routes, Route } from 'react-router'
import App from './App.jsx'
import About from './About.jsx'

createRoot(document.getElementById('root')).render(
  <BrowserRouter>
    <Routes>
      <Route path="/" element={<App />} />
    </Routes>
  </BrowserRouter>,
)
```