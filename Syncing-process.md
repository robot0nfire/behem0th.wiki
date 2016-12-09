## Initial sync-up
When a client connects to a server, it first sends it local filelist  
to the server.

The server merges that with its own list and sends back the new list  
to the client.

After that, the server begins to request the files it and sends the client
the files it needs.

## Runtime syncing
If something has changed on either end, it sends an event message with
an (JSON-) description of what has happened (created, deleted, modified, moved).