
# Invoking the application

To start the server use the following command

```script
npx restaf-server  --docker=your-docker-file --env=your-env-file --appenv=your-appenv-file
```

## Case 1: Running as stand-alone application

The options are processed in this order;

 1. The Dockerfile is processed and the env values specified are set and will override the corresponding values set thru system SET/EXPORT command.

 2. The env file is processed. The values in there will override the previous values.

 3. The values from appenv.js are simply passed along to the web app thru the /appenv route (More on this in later sections)

### A special note on EXPOSE:

If APPPORT is not set, it will be set to EXPOSE.


## Case 2: Running in Docker

As usual the dockerFile will be processed by Docker. Use the env file as the override file in the Docker run command and/or in the DockerCompose file.

Please see the Configuration section for details on the various env variables that need to be set.