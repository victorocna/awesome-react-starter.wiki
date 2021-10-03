An app's config is everything that is likely to vary between deploys (staging, production, developer environments, etc).

Storing configuration in the environment separate from code is based on [The Twelve-Factor App](https://12factor.net/config) methodology.

**Environment variables** provide just that: a dedicated place to keep values that may change based on the environment of your app.

To add new environment variables to your project you need to:

1. set your new environment variable in the `.env` file
2. add the environment variable also in the `next.config.js` file