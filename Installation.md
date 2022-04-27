# Installation

## Installing the server

Install the server as part of your application repository

```shell
npm install @sassoftware/viya-appserverjs
```

## Starting the app server

The app server is designed as a cli. Use npx as follows:  

```sh
npx @sassoftware/viya-appserverjs  --env=./override.env --docker=./Dockerfile --appenv=./appenv.js
```
