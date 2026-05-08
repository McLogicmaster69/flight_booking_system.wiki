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

# Using the system
## Admin log in

If the admin account was seeded, you will be able to log into it at `/login`. Input the email and password from the admin seed file and then input the 2FA code that is sent to your email. Once logged in, you will be taken to `/admin`. Along the top you will have options to manage staff, manage flights, manage plane data, manage planes and manage routes.