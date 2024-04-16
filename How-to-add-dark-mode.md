This template includes [Tailwindcss](https://tailwindcss.com/) by default, which [supports dark mode](https://tailwindcss.com/docs/dark-mode) as a fist-class feature.

To add dark mode support in your project:

1. enable dark mode support in `tailwind.config.js` file


`module.exports = {`
  `darkMode: 'class',`
  `content: [`
    `'./pages/**/*.{js,ts,jsx,tsx}',`
    `'./components/**/*.{js,ts,jsx,tsx}',`
  `],`
  `theme: {`
    `extend: {},`
  `},`
  `plugins: [],`
`};`


2. Start by installing next-themes:





2. use it in the classes of your components with the `dark:` class prefix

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