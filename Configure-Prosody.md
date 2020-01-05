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

(_Note: Before Prosody 0.11.3, `pep_max_items` was set to `1`, which will prevent your users from having more than 1 blog article, or 1 [XEP-402 (bookmarks2)](https://xmpp.org/extensions/xep-0402.html). 0.11.3 sets this value to `256`, which may be reasonable but different from what Movim attempts to configure.)_

You can setup multiple pubsub service by declaring multiple components with different hostnames.

Prosody limits the number of items that can be create on a pubsub node to `256` by default. Movim will attempt to set this value to `10000` and it is possible that you see errors because of this. To prevent this, you can set `pubsub_max_items` in your configuration file.

For more information, https://prosody.im/doc/modules/mod_pubsub.

## PEP

Movim uses PEP for bookmarks, microblogging, etc.

For more information, https://prosody.im/doc/modules/mod_pep.

## Contact Addresses

https://prosody.im/doc/modules/mod_server_contact_info