Forms are the main way any user inputs data in any front-end app. This makes forms one of the most important components of any front-end app.

We at Chess Coders use Formik and Yup NPM packages to handle forms.

A simple Formik form should have these elements:

- validation schema and initial values
- submit handler, usually an API action
- form fields and the actual form

## Examples

A full example is available in the awesome-react-starter package. To see it in action, clone and start the project, login as admin and navigate to the Add Todo form page.

`components/Forms/AddTodoForm.jsx`

```jsx
import { createTodo } from '@api/todo';
import { Input } from '@components/Fields';
import { Submit } from '@components/Formik';
import { useMutation } from '@hooks';
import { initialValues, validationSchema } from '@models/todo';
import { Field, Form, Formik } from 'formik';

const AddTodoForm = () => {
  const mutation = useMutation(createTodo, {
    invalidateQueries: 'todos',
  });

  const handleSubmit = (data, formik) => {
    mutation.mutate(data);
    formik.resetForm();
  };

  return (
    <Formik
      validationSchema={validationSchema}
      initialValues={initialValues}
      onSubmit={handleSubmit}
    >
      <Form className="flex gap-4">
        <Field name="name" as={Input} autoFocus={true} autoComplete="off" />
        <Submit className="button full accent" isLoading={mutation.isLoading}>
          Add
        </Submit>
      </Form>
    </Formik>
  );
};

export default AddTodoForm;
```

`models/todo.js`

```js
import * as Yup from 'yup';

export const validationSchema = Yup.object().shape({
  name: Yup.string().required(),
});

export const initialValues = {
  name: '',
};
```

`api/todo.js`

```js
import { axiosAuth } from '@lib';

export const createTodo = (data) => {
  return axiosAuth.post('todos', data);
};

export const updateTodo = (data, id) => {
  return axiosAuth.put(`todos/${id}`, data);
}

export const deleteTodo = (id) => {
  return axiosAuth.delete(`todos/${id}`);
};
```
