The [prosody documentation](https://prosody.im/doc) is quite complete and we recommend you read it when configuring your server.

## HTTP Upload

For files/images upload Movim requires HTTP upload service, for Prosody available as community modules:

* [mod_http_upload](https://modules.prosody.im/mod_http_upload.html) 
* [mod_http_upload_external](https://modules.prosody.im/mod_http_upload_external.html)

## PEP and PubSub

Since Prosody 0.11, PubSub features required by Movim are supported, (included PEP, which is using the a subset of PubSub).

Movim requires that your PEP and PubSub modules accept a high number of items. You can do this the following way:

```lua
-- In the global section, or in your VirtualHost
pep_max_items = 10000

-- For your PubSub component
Component "pubsub.example.com" "pubsub"
    pubsub_max_items = 10000
    expose_publisher = true
```

You can setup multiple Pubsub service by declaring multiple components with different hostnames.

The default value for `max_items` in a node in Prosody is `1`. Prosody limits the *maximum* number of items that can be *configured* on a Pubsub/PEP node to `256` by default. To change this, you can set `pubsub_max_items` and `pep_max_items` in your configuration file.

`expose_publisher = true` is also required to allow Movim to know the original JID of the posts and comments/likes and trust them. 

### Configuration of the comments service

Follow the [`comments.domain.name` advice](https://github.com/movim/movim/wiki#comments-service) and configure it with `expose_publisher = true` as well to ensure that Movim knows the JID of the comments and likes authors.

You must configure this the `comments.domain.name` service to allow anyone to create a comments node on it.

```lua
Component "comments.domain.name" "pubsub"
  expose_publisher = true
  add_permissions = {
      ["prosody:guest"] = { "pubsub:create-node" }
  }
```

More information there: https://prosody.im/doc/modules/mod_pubsub#common-permission-configurations



Prosody's limitations:
 
* Prosody doesn't support [XEP-0059](https://xmpp.org/extensions/xep-0059.html) for PubSub, thus pagination in nodes will not work ([see issue](https://issues.prosody.im/1168)).

For more information, https://prosody.im/doc/modules/mod_pubsub and https://prosody.im/doc/modules/mod_pep.



## Contact Addresses

https://prosody.im/doc/modules/mod_server_contact_info