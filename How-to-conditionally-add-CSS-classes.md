This template includes the [merge-class-names package](https://www.npmjs.com/package/merge-class-names) by default.

To conditionally add CSS classes in any of your React components:

1. import the optimized package from the `lib` folder
2. use the `classnames` function with truthy conditions

Example of a React component with conditional classes:

```jsx
const Profile = ({ name, isActive }) => {
  return (
    <div className={classnames('bg-gray-200', isActive && 'bg-primary')}>
      <h2 className={classnames('text-lg', isActive && 'font-bold')}>{name}</h2>
    </div>
  );
}
```