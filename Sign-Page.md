The sign page is the forefront of the application, the first screens any user must go through to before accessing any of the main features of the tutoring application. When first accessing the app, the first thing one is presented with is the Sign In panel. 

![sign in](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/115811318/4620d01f-f315-4571-9114-de1a3f67be53)

This panel includes input fields for an email and a password. The password input is hidden by default, clicking the eye symbol next to it reveals the text being written. Under these input fields is a Submit button, which, once clicked, checks the database for a matching scenario in both email and password. This includes an error message if nothing is found. 

![sign in error](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/115811318/79219df4-29c1-4a6d-9ca9-72758fdcc18d)

Below the Sign In panel is a button that leads the user to the Sing Up page. This is where new accounts for the tutoring app are created. To do so, the app requests inputs of First Name, Last Name, Email, and Password (includes two to check that they match). 

![sign up](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/115811318/f14f4d89-6253-4417-b2d5-a93d6bef0f47)

Once the Submit button is pressed, there are a couple of failsafe features in place with pertinent error messages. First off, an error message appears if one of the inputs is left empty. Second, it checks that the email that was given follows the expected format of an email address. Third, it checks that the password follows certain rules, such as including one uppercase letter, one number, and one special character. 

![sign up error](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/115811318/02bff60d-56b5-4424-ad11-4d3283725a36)

If everything is accepted, the application proceeds to the home page. Below all the Sign Up panel, there is a button that leads you directly to the Sign In panel, in case the user already has an account. 
