To deploy this project with Digital Ocean Apps and to take advantage of CI/CD workflow you must follow these steps:

## Before you start

Make sure all of these requirements are met before you create a new Digital Ocean App:

1. You have the correct access rights to the Digital Ocean Team.
If you do not have access or do not know what Digital Ocean Teams are contact one of the authors.

2. Your app can successfully build on your local machine.
Run the `npm run build` command and check for any errors that must be fixed before deploying your app.

3. Your database (MongoDB, Postgres or anything else) is configured and accessible from a connection string.
You will need this when you configure the Environment variables later on.

## Deploy your app

Navigate to the [Create new app page](https://cloud.digitalocean.com/apps/new) to start the process.

### Step 1: Resources

[Create a new Digital Ocean App](https://cloud.digitalocean.com/apps/new?i=fd4781) and select the correct repository.
Tick the `Autodeploy` checkbox to take advantage of CI/CD features.

Click on the `Edit plan` button and select the "Basic plan".
From the "Web services" page section select the lowest plan (5$ at the time of writing this article).

Click on the `Back` button to navigate to the previous screen

### Step 2: Additional resources

It's time to add any additional resources like an external Express API.

Click on the `Add Resource` button and follow the same process from Step 1.

### Step 3: Environment variables

It's time to add **encrypted** environment variables to every resource:

- add `NODE_ENV=production` to every resource created
- add the database environment variable for MongoDB using `MONGODB_URL` or for anything else using `DATABASE_URL`
- skip any `API_BASE_URL` or `APP_BASE_URL` for after the first deploy went live. A new Digital Ocean URL will be created
- use [random.org password generator](https://www.random.org/passwords/?num=5&len=24&format=html&rnd=new) for any secrets like `COOKIE_SECRET` or `JWT_SECRET`
- configure a [new Google Recaptcha](https://www.google.com/recaptcha/admin) key & secret and add them for any secrets like `RECAPTCHA_KEY` or `RECAPTCHA_SECRET`

Click on the `Next` button when you have finished adding the environment variables.

### Step 4: Info

An easier step. Edit or confirm the app name as it will appear in the Digital Ocean Apps dashboard and the app region.

### Step 5: Review

Review and confirm everything. Click on `Create resources` when ready and watch your deployment go live.

After the app went live make sure to add the skipped environment variables and to test your app.

**That's all folks!**