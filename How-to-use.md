# Setup
## Admin seed

Upon the system starting, the database will attempt to seed an admin account. In order to do so, its needs to find the admin seed file located in `data/admin.json`. The file should contain the following:

```
{
    "email" : "",
    "password" : ""
}
```

You fill out the email and password that will be used to seed the admin account

## Environment variables

In the root folder, you will need a `.env` file that will contain environment variables, such as API keys. The file should contain the following:

```
STRIPE_SECRET_KEY=""
GEMINI_API_KEY=""
EMAIL_USER=
EMAIL_APP_PASSWORD=
```