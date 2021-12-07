### Firebase setup
1. Follow [Firebase Setup Guide](https://firebase.google.com/docs/web/setup) to create and register the app in firebase console. Select Email/Password method
2. Install firebase using `npm install firebase` 
3. Create a firebase.js file to store all firebase config information (provided after registration) to initialize the app and import `getAuth` to use all authentication-related methods. Export auth handle. 

### Sign Up 
1. Create a form that allows users to use email and password to signup for an account.
2. Create a signup function using `createUserWithEmailAndPassword` method. Passing in auth first with email and password.
3. Define async handleSignup function 
### Login 