There are many possibilites to deploy a server.

Some possible ways are:

* Deploy it on **web application hosting service**.

* Launch on localhost and serve it with a **reverse proxy**.

Some links are provided to get you started in the deployment process.

## Proxy

You can launch the server on your machine but chances no other machine will be able to connect to it because all ports are blocked. It's possible to launch a **reverse proxy** which will **simulate** an open port on your machine which then other clients can connect to it. The tool we will use here is called **ngrok**. It's a popular choice among the available tools and it's freely available. Its usage is very simple and if everything is configured correctly, you should be able to launch a server in a small amount of time.

[![path817.png](https://i.postimg.cc/9MyfL9fk/path817.png)](https://postimg.cc/VrL16dn9)

### Installation

Start by downloading [ngrok](https://ngrok.com/download). Choose the operating system of your choice and make sure the executable is available in your environnement path.

To make sure it's working type `ngrok -v`.
It should display something which looks like:

```
ngrok version 2.3.35
```

### Launch Server

Open an instance of Neovim and start the builtin server with:

```
InstantStartServer
```

It should start it on host localhost and port **8080** by default.

You can also immediatly join with a client in the running instance with:

```
InstantStartSingle 127.0.0.1 8080
```

### Expose Server

Now you can expose your localhost server with ngrok. To do so, in your command prompt type:

```
ngrok http 8080
```

Where the correct port is specified (8080 if it was launched on default settings).

ngrok will respond with the url of the proxy. It has the form:

```
http://3ecd8c1b5a81.ngrok.io
```

### Connect Remote Client

The last step is to connect with the other client. 
Just send the URL and the other client and it should be able to connect with:

```
InstantJoinSingle 3ecd8c1b5a81.ngrok.io
```

The host name should **not contain** the protocol prefix (without http://).

## Web Hosting

### Server files

The server files to deploy are provided in [server/](https://github.com/jbyuki/instant.nvim/tree/master/server).

Please make sure to change to host address so that the webapp is visible to the external connections. The host should be `0.0.0.0` in [ws_server.js](https://github.com/jbyuki/instant.nvim/blob/master/server/ws_server.js).

```
const host = "0.0.0.0";
```

### Links

* [Getting Started on Heroku with Node.js](https://devcenter.heroku.com/articles/getting-started-with-nodejs)

* [Expose a local web server to the internet](https://ngrok.com/docs#getting-started-expose)
