# Channels.network Server Project

This project contains the code for a nodejs server that forms the backbone of the Channels service.

The server is designed to scale using a set of servers running the same code behind a load balancer.  A MongoDb server farm for storage.

Clients communicate with the server using REST services.  [see details](./Client-Server-Protocol.md)
