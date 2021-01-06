There are many possibilites to deploy a server.

Some possible ways are:

* Deploy it on **web application hosting service**.

* Launch on localhost and serve it with a **reverse proxy**.

Some links are provided to get you started in the deployment process.



## Web Hosting

### Server files

The server files to deploy are provided in [server/](https://github.com/jbyuki/instant.nvim/tree/master/server).

Please make sure to change to host address so that the webapp is visible to the external connections. The host should be `0.0.0.0` in [ws_server.js](https://github.com/jbyuki/instant.nvim/blob/master/server/ws_server.js).

```
const host = "0.0.0.0";
```

### Links

* [Getting Started on Heroku with Node.js](https://devcenter.heroku.com/articles/getting-started-with-nodejs)

## Proxy

You can launch the server on your machine but chances no other machine will be able to connect to it because all ports are blocked. It's possible to launch a **reverse proxy** which will **simulate** an open port on your machine which then other clients can connect to it. The tool we will use here is called **ngrok**. It's a popular choice among the available tools and it's freely available. Its usage is very simple and if everything is configured correctly, you should be able to launch a server in a small amount of time.

[![path817.png](https://i.postimg.cc/9MyfL9fk/path817.png)](https://postimg.cc/VrL16dn9)

### Installation

Start by downloading [ngrok](https://ngrok.com/download).

Make sure it's working type `ngrok -v`.

```
ngrok version 2.3.35
```

### Launch Server

Start the builtin server in an instance of Neovim with:

```
:InstantStartServer
```

It should start on port **8080** by default.

Join with a client in the running instance with:

```
:InstantStartSingle 127.0.0.1 8080
```

### Expose Server

Now you can expose your server with ngrok. To do so type:

```
ngrok http 8080
```

Where the correct port is specified (8080 if it was launched on default settings).

ngrok will respond with the url of the proxy and other informations. The URL has the form:

```
http://2ecd8a3e5a81.ngrok.io
```

### Connect Remote Client

The last step is to connect with the other client. 
Send the URL to your remote peer and he should be able to connect with:

```
:InstantJoinSingle 2ecd8a3e5a81.ngrok.io
```

The host name should **not contain** the protocol prefix (without http://).

### Links

* [Expose a local web server to the internet](https://ngrok.com/docs#getting-started-expose)
