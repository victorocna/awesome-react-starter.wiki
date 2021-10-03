Filtering, searching and sorting data in React is an omnipresent pattern.

Let's assume you have the following components:

- `TodoList.jsx` which displays a list of todos
- `SearchTodos.jsx` which searches todos by name
- `SortTodos.jsx` which sorts todos by different criteria

Passing and setting options through these components can be done by adding a new component that will contain these components.

```jsx
const TodoWrapper = () => {
  const [options, setOptions] = useState({});

  return (
    <div>
      <SearchTodos setOptions={setOptions} />
      <SortTodos setOptions={setOptions} />
      <TodoList options={options} />
    </div>
  );
}
```

Now `SearchTodos.jsx` and `SortTodos.jsx` will have the responsibility of setting various options.

`TodoList.jsx` will only have the responsibility of displaying the todos based on these options.