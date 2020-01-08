# Configuration

Invoke the server with the following command. 
```script
npx restaf-server  <--env=envfile> <--docker=dockerfile> <--appenv=appenv.js>
```

   1. envfile - the standard restaf env file

   2. dockerfile - the standard Dockerfile

   3. appenv - a js file to return custom value to the web client using the /appenv route.

The env and docker options are processed in the following order:

   1. Dockerfile - The ENV value are set as enviroment variables.

   2. env file - The values in this file are used to override the defaults set through dockerfile

   3. If you want to set the values of some or all environment variables using some system script(ex: your Viya Server url) then do one of the following:
      - do not set that value in either of the files
      - set the value to empty as shown below:
         - In Dockerfile: MYENV= 
         - In env file: MYENV
     
The recommended approach is:

1. Use dockerfile  to specify values that are usually not overridden by users and is not a violation of **security policies**.
2. Use the env file for runtime environment variables
3. Use system SET command to ensure that these values are not accidentally pushed with the env or dockerfile

## appenv.js

This option is useful to "pass" values to the web application from the server. A typical use case would be send applicatio specific information to the web application. To get to these values the application must have the following script tag.

```html
<script src="/appenv"></script>
```
A javascript variable APPENV will be populated with the values returned from the appenv.js. A sample appenv.js is shown below

```javascript
let x = {
	scoreModel: {
		caslib: 'Public',
		name  : 'loanEvaluation',
		z     : 10
	}
};
console.log(x);
return x;
```

