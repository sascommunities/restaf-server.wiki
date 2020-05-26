# Installation


The app server is designed as a cli giving the user the following options. In all these cases the invocation of the server is as follows:

```sh
npx @sassoftware/restaf-server  --env=./override.env --docker=./Dockerfile --appenv=./appenv.js
```

## Option 1 - recommended

Install the server as part of your application repository

```shell
npm install @sassoftware/restaf-server
```

## Option 2

Install it globally on the server as a cli.

```shell
npm install @sassoftware/restaf-server -g
```

## Option 3

Use the npx command without pre-installing the software. This is not a recommend approach except for quick testing.

