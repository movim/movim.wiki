The [prosody documentation](https://prosody.im/doc) is quite complete and we recommend you read it when configuring your server.

## PubSub

Since Prosody 0.11, PubSub features required by Movim are supported.

You can declare a pubsub component the following way:

```lua
Component "pubsub.example.com" "pubsub"
    pubsub_max_items = 10000
```

You can setup multiple pubsub service by declaring multiple components with different hostnames.

Prosody limits the number of items that can be create on a pubsub node to `256` by default. Movim will attempt to set this value to `10000` and it is possible that you see errors because of this. To prevent this, you can set `pubsub_max_items` in your configuration file.

For more information, https://prosody.im/doc/modules/mod_pubsub.

## PEP

Movim uses PEP for bookmarks, microblogging, etc.

For more information, https://prosody.im/doc/modules/mod_pep.

## Contact Addresses

https://prosody.im/doc/modules/mod_server_contact_info