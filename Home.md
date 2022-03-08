Welcome to the Group-A1 wiki!

# Using the App
For getting started and installation instructions, check the [deployment page](https://github.com/cs130-w22/Group-A1/wiki/Deployment).

## Authentication

### Signing In
After the app is up and running, users will be automatically be redirected to the login page:

![image](https://user-images.githubusercontent.com/7966988/157152447-b8abb024-767c-4d00-aae2-fe7e71bc341e.png)

If this is not your first time using the app, you can login with your credentials! The server will compare your password to the salted and hashed version stored in the database. 

### New Account
Otherwise, if you need an account, click the link "Sign up instead" on the login page to create an account. 

![image](https://user-images.githubusercontent.com/7966988/157152429-2a0004ee-9ac7-4165-baa2-936c513b9245.png)

The username must be unique and alphanumeric, the email must be in a valid email format, and the password should be greater than 5 characters. After filling out the form, hit the "Sign up" button! 

If there are any problems with your signin, you'll be shown errors telling you what to fix:
![image](https://user-images.githubusercontent.com/7966988/157152221-fb1d7d3d-6030-4e53-ac1a-3f81c44f50b5.png)

Otherwise, your account will be created as a new user!

### After Logging In/Signing Up
- If you access the site from the root page, you'll be redirected to the home page
- Otherwise, if you got redirected to the login page after accessing a page that requires authentication, you'll be redirected back to that page