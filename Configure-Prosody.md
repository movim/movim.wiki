The [prosody documentation](https://prosody.im/doc) is quite complete and we recommend you read it when configuring your server.

## HTTP Upload

For files/images upload Movim requires HTTP upload service, for Prosody available as community modules:

* [mod_http_upload](https://modules.prosody.im/mod_http_upload.html)
* [mod_http_upload_external](https://modules.prosody.im/mod_http_upload_external.html)

HTTP Upliad service have to provide a few CORS headers to work with Movim:
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: OPTIONS, HEAD, GET, PUT
Access-Control-Allow-Headers: Authorization
Access-Control-Allow-Credentials: true
```

## PEP and PubSub

Since Prosody 0.11, PubSub features required by Movim are supported, (included PEP, which is using the a subset of PubSub).

Movim requires that your PEP and PubSub modules accept a high number of items. You can do this the following way:

```lua
-- In the global section, or in your VirtualHost
pep_max_items = 10000

-- For your PubSub component
Component "pubsub.example.com" "pubsub"
    pubsub_max_items = 10000
```

You can setup multiple pubsub service by declaring multiple components with different hostnames.

The default value for `max_items` in a node in Prosody is `1`. Prosody limits the *maximum* number of items that can be *configured* on a pubsub/pep node to `256` by default. Movim will attempt to set this value to `10000` and it is possible that you see errors because of this. To prevent this, you can set `pubsub_max_items` and `pep_max_items` in your configuration file.

For more information, https://prosody.im/doc/modules/mod_pubsub and https://prosody.im/doc/modules/mod_pep.

### Comments service

Movim will automatically detect the `comments.example.org` PubSub service, if reported by the server and place community post's comment nodes there. If separate comments PubSub service is not available, the comment nodes are placet in the same PubSub servicev as post.

User (post author) must have rights to create nodes in appropriate service, for now (prosody 0.11.x), only PubSub (and server) admins can this. After comment node is created, any user can publish comments in it.

## Contact Addresses

https://prosody.im/doc/modules/mod_server_contact_info