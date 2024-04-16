This template includes [Tailwindcss](https://tailwindcss.com/) by default, which [supports dark mode](https://tailwindcss.com/docs/dark-mode) as a fist-class feature.

To add dark mode support in your project:

1. enable dark mode support in `tailwind.config.js` file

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

`npm install next-themes`

3. 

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