In next.js. if you want to allow your users to toggle between light and dark mode it gets a little more complicated.
That's because everything is rendered on the server first and there's no way the server knows the individual users preferences.

For light or dark mode you have to wait until you load the site in the browser to read those from local storage. 
What can happen the problem you could have is a flash or a flicker of light because you might be loading in the light mode from the server render and yet the user's preference is dark or vice versa. A helpful package called `next-themes` can fix this issue. 

To add dark mode support in your project:

1. enable dark mode support in `tailwind.config.js` file using `darkMode: 'class'`

```jsx
module.exports = {
  darkMode: 'class',
  content: [
    './pages/**/*.{js,ts,jsx,tsx}',
    './components/**/*.{js,ts,jsx,tsx}',
  ],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

2. Install next-themes:
```jsx
npm install next-themes
```
3. Add the `ThemeProvider` to your root layout.

```jsx
import { ThemeProvider } from 'next-themes';

function MyApp({ Component, pageProps }) {
  return (
    <ThemeProvider enableSystem={true} attribute="class">
      <Component {...pageProps} />
    </ThemeProvider>
  );
}

export default MyApp;
```

4. Add a mode toggle

```jsx
import { useTheme } from 'next-themes';
import React, { useEffect, useState } from 'react';

const ThemeToggle = () => {
  const { systemTheme, theme, setTheme } = useTheme();
  const [mounted, setMounted] = useState(false);

  useEffect(() => {
    setMounted(true);
  }, []);

  if (!mounted) return null;
  const currentTheme = theme === 'system' ? systemTheme : theme;

  return (
    <>
      {currentTheme === 'light' ? (
        <button onClick={() => setTheme('dark')}>
          <i className="fa-regular fa-moon"></i>
        </button>
      ) : (
        <button onClick={() => setTheme('light')}>
          <i className="fa-regular fa-sun"></i>
        </button>
      )}
    <>
  );
};

export default ThemeToggle;
```

5. use it in the classes of your components with the `dark:` class prefix

This template includes [Tailwindcss](https://tailwindcss.com/) by default, which [supports dark mode](https://tailwindcss.com/docs/dark-mode) as a fist-class feature.

Example of a profile component with dark mode support:

```jsx
const Profile = ({ name }) => {
  return (
    <div className="rounded bg-white dark:bg-black">
      <i className="fas fa-user"></i>
      <p className="text-black dark:text-white">{name}</p>
    </div>
  );
}
```