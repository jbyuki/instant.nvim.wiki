instant.nvim is still in a early stage. However it can installed
and should work for simple usage scenarios.

This quickstart will guide you through the steps to test instant.nvim on your machine.

## Requirements

Neovim 0.4.x at least ( 0.5 is preferred )

## Installation

The easiest is to use a plugin manager. There are plenty such as [vim-plug](https://github.com/junegunn/vim-plug) or [dein.nvim](https://github.com/Shougo/dein.vim) to cite a few.

Manual installation is also possible but updates are not done automatically and is not recommanded.

### vim-plug

To install [vim-plug](https://github.com/junegunn/vim-plug) please refer to the README on the project page.

Once installed, add the following to your plugin list:

```
Plug 'jbyuki/instant.nvim'
```

### Configuration

Before using the plugin make sure to define a username for instant.nvim. This can be done by appending the following to your init.vim:

```
let g:instant_username = "USERNAME"
```

Choose a unique username.

## Usage

In order to start collaborating with your peers, you will need a server. All the clients talk to server, and the server broadcast any messages to the clients.

[![g987.png](https://i.postimg.cc/5yn8BsYW/g987.png)](https://postimg.cc/0KK6xd0V)

As instant.nvim is just a plugin, it doesn't provide the facilities to host a server. 

In order to start collaborating you will need to use a third-party service to host the server. Ideally you own already a server.

However if it's just to test the plugin, you can start the server **locally**. Alternatively, if you really want to test the plugin with a peer quickly, there is a publicly accessible **test server** on heroku. See below for more details.

### Start the server locally

This can be used to connect peer on the same machine or in a LAN.

In order to the server, you will need [node.js](https://nodejs.org/en/). Install it as explained on the website.

To run the server, clone this repository.

```
git clone https://github.com/jbyuki/instant.nvim
cd instant.nvim
cd server
```

Install the required dependencies.

```
npm install
```

And finally, run the server. It should start on port 8080 if another port was not specified.

```
npm start
```

You can now start a new share through a neovim client. Open an instant and run:

```
:InstantStartSingle 127.0.0.1 8080
```

Note: the address might be different for LAN connections.

After a few moments, the following message should appear in the status text.

```
Connected!
```

Open another instance of Neovim and run the follow ex-command:

```
:InstantJoinSingle 127.0.0.1 8080
```

If it succeed, a `connected!` message should appear. You can now start typing some text and see the text edits reflected on the other client :)

### Connect to the test server

To test remote access, there is a publicly available test server hosted on heroku. This means **anyone** can access it. Please be cautious when connecting. There is no risk but please be aware of that.

To connect to the remote server, type this command:

```
:InstantStartSingle livevim.herokuapp.com
```

or

```
:InstantJoinSingle livevim.herokuapp.com
```

if a user is already connected.

It's possible to check the current state of the server at [https://livevim.herokuapp.com/](https://livevim.herokuapp.com/)

## Go further

To explore the commands: [Commands](https://github.com/jbyuki/instant.nvim/wiki/Commands)
