This template includes common utilities / libraries / goodies each project needs:

- **axios instances** to communicate with the API
- **toaster** to notify the user of various changes
- **router** to redirect the user
- **logger** to debug failed attempts

Example of using these goodies in an imaginary create todo action:

```js
import { axios, router, toaster, logger } from '../lib';

const createTodo = async (data) => {
  try {
    const response = await axios.post(`todos`);
    toaster.success(response.message);
    router.push('/admin/todos');
  } catch (err) {
    logger.error(err);
    toaster.error(err.message);
  }
}
```

Implications of the code:

- `axios.post()` will make a POST request with a [custom instance of Axios](https://axios-http.com/docs/instance)
- `toaster.success()` will [notify the user of the action status](https://react-hot-toast.com)
- `router.push()` will redirect the user to another page on success [using the Next.js router](https://nextjs.org/docs/routing/introduction)
- `logger.error()` will log the error [based on Pino's configuration](https://getpino.io/#/docs/api?id=options)