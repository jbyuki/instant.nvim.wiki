There are many possibilites to deploy a server.

Some possible ways are:

* Deploy it on **web application hosting service**.

* Launch on localhost and serve it with a **reverse proxy**.

Some links are provided to get you started in the deployment process. This is meant for those with little or no experience in web application deployement.

### Server files

The server files to deploy are provided in [server/](https://github.com/jbyuki/instant.nvim/tree/master/server)

Please make sure to change to host address so that the webapp is visible to the external connections. The host should be `0.0.0.0` in [ws_server.js](https://github.com/jbyuki/instant.nvim/blob/master/server/ws_server.js).

```
const host = "0.0.0.0";
```

### Links

* [Getting Started on Heroku with Node.js](https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up)

* [Expose a local web server to the internet](https://ngrok.com/docs#getting-started-expose)
