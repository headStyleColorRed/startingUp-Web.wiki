## Login Services



## Login Process

Let's explain it going through a login example:

1. The user types his email, password and hits the _Sign In_ button
2. The user input get's parsed and if there's nothing wrong, the data will be sent to a _login_services_ file.
3. The login_services file will send an http request to the docker server and will wait for confirmation
4. The server first parses de data.
5. Then it will compare the encrypted password and the one sent
6. Finally, if the user exists and the password is correct it will store the session on the MongoDb container.
7. Once all this is done, a response is sent back to the website, that will either display the error or push the new route.

This process is done in the files:
### Website
login.vue
loginForm.vue
login_services.js
validation.js