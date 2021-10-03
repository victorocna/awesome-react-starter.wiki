This template includes [Fontawesome icons](https://fontawesome.com/icons?d=gallery) by default.

To include any icon in any of your React components:

1. browse the [Fontawesome gallery](https://fontawesome.com/v5.15/icons?d=gallery)
2. copy the code that looks like `<i class="fas fa-icon"></i>`
3. use the icon in any React component

Example of a profile component with a Fontawesome icon:

```jsx
const Profile = ({ name }) => {
  return (
    <div>
      <i className="fas fa-user"></i>
      <p>{name}</p>
    </div>
  );
}
```