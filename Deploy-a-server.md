There are many possibilites to deploy a server.

Some possible ways are:

* Deploy it on **web application hosting service**.

* Launch on localhost and serve it with a **reverse proxy**.

Some links are provided to get you started in the deployment process.

### Server files

The server files to deploy are provided in [server/](https://github.com/jbyuki/instant.nvim/tree/master/server).

Please make sure to change to host address so that the webapp is visible to the external connections. The host should be `0.0.0.0` in [ws_server.js](https://github.com/jbyuki/instant.nvim/blob/master/server/ws_server.js).

```
const host = "0.0.0.0";
```

### Links

* [Getting Started on Heroku with Node.js](https://devcenter.heroku.com/articles/getting-started-with-nodejs)

* [Expose a local web server to the internet](https://ngrok.com/docs#getting-started-expose)

### Persistent Data

By design, the server doesn't store any data. It only acts as a broadcaster.
To still have persistent data, it's possible to use a dummy client which will only keep the data.

The files for the dummy client are provided in [server/](https://github.com/jbyuki/instant.nvim/tree/master/server).

It should be deployed in a different web application and connect to the server.

Its arguments are:

```
node dummy_client.js [SHARE_TYPE] [HOST] (PORT)
```

* **SHARE_TYPE** : `single` or `session`
* **HOST** : Websocket URL address (for ex: `ws://127.0.0.1`)
* **PORT** : Defaults to 80
