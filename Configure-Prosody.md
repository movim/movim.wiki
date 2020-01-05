The [prosody documentation](https://prosody.im/doc) is quite complete and we recommend you read it when configuring your server.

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

The default value for `max_items` in a node in Prosody is `1`. Prosody limits the *maximum* number of items that can be *configured* on a pubsub/pep node to `256` by default. Movim will attempt to set this value to `10000` and it is possible that you see errors because of this. To prevent this, you can set `pubsub_max_items` and `pep_max_items` (these should really be `_max_max_items`) in your configuration file.

For more information, https://prosody.im/doc/modules/mod_pubsub.

## PEP

Movim uses PEP for bookmarks, microblogging, etc.

For more information, https://prosody.im/doc/modules/mod_pep.

## Contact Addresses

https://prosody.im/doc/modules/mod_server_contact_info