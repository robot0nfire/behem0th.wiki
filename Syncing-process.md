When a client connects to a server, it first sends it local filelist  
to the server.

The server merges that with its own list and sends back the new list  
to the client.

After that, the client begins to request the files it needs and sends  
the files it has which are different to the server.