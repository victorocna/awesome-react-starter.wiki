reCAPTCHA must be used by any public forms to prevent spam and abuse by distinguishing human users from automated software.
This starter pack includes a [React reCAPTCHA package](https://www.npmjs.com/package/react-google-recaptcha) to help you protect all public forms.

## Requirements

1. [Register a new site on Google reCAPTCHA](https://www.google.com/recaptcha/admin/create)
2. Copy the reCAPTCHA site key to the `RECAPTCHA_SITE_KEY` front-end environment variable
3. Copy the reCAPTCHA secret to the `RECAPTCHA_SECRET` back-end environment variable
4. Add the `<Recaptcha ref={ref} />` component to the public form
5. Pass the `ref` to the API query [as seen in this example](https://github.com/victorocna/awesome-react-starter/blob/master/api/login.js)

**That's all folks!**

