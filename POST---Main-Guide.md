# Welcome to POST!
POST (named after the HTTP Method, and also short for _Pretty Outstanding Server Telecommunications_) is an API for large-scale communication between Minecraft Servers. Rather than using socket connections which requires an active connection between the servers, or the Bungeecord Plugin Message API which assumes that the servers are _in_ a Bungeecord network, and also requires at least one Player online on both servers, POST uses web servers for its communication. This has multiple benefits, such as:
* Any servers can communicate at any time! No opening a socket connection, or manually writing to byte streams, all POST needs is a free port other than the Minecraft server's one and an Internet connection (you don't even need that for local connections!)
* Reliable and Secure. POST encrypts all requests with both 128 bit AES and 2048 bit RSA for the handshake and actual data respectively. This means that all of the sent data is secure and in the case of something like a man in the middle attack, the data is unreadable. 

## How does it work?

When you first start POST on your server, it generates a public and private RSA key exclusive for your server. Once it's finished, it will start up the web server, running on port 4567 (make sure to allow it through your firewall). Other servers can then send data to yours! On its own, POST isn't particularly useful, however with its Modular approach, developers can create custom URL mappings to serve either static content or dynamic, and handle its own requests. 

### Get Started

A full Wiki is coming soon, as the API is currently only in beta. For now, take a look at the [Javadocs](https://knightzmc.github.io/knightzapi/apidocs/overview-summary.html).