You should use ejabberd 14.12 or newer, as the PEP support in older versions is buggy.

Then, ejabberd's PubSub configuration should be tweaked a bit in order to make it work well with Movim. For example, Movim uses PEP nodes for microblogging, and by default, ejabberd stores only the most recent posting. ejabberd allows Movim to increase the number of stored items per PubSub node, but only to up to a maximum
of 10 items by default. A PubSub setup such as the following takes care of these and other issues:

    access:
      # [...]
      pubsub_createnode:
        local: allow

    modules:
      # [...]
      mod_caps: {}
      mod_pubsub:
        access_createnode: pubsub_createnode
        ignore_pep_from_offline: false
        last_item_cache: true
        max_items_node: 1000
        plugins:
          - "flat"
          - "pep" # Requires mod_caps.
          - "mb"
        pep_mapping:
          "urn:xmpp:microblog:0": "mb"

## How to configure multiple PubSub services on one domain

In eJabberD each virtual serves can only have one PubSub service, if you want to have multiple group services (news.mydomain.org and comics.mydomain.org) you should use this trick:

1. Configure your current PubSub service name:

`
    modules: 
      mod_pubsub: 
        host: "news.@HOST@"
`

1. Create a new dummy virtual domain on your server like this:

`
    hosts:
      - "dummy.domain"
      - "mydomain.org"
`

2. Change the service node to match your domain:

`
    host_config:
       "dummy.domain":
         modules:
           mod_pubsub:
             host: "comics.mydomain.org"
`

3. As a bonus you can add the new PubSub service to the Service Discovery configuration of your real host:

`
    modules: 
      mod_disco:
        extra_domains: ["comics.mydomain.org"] 
`

Remember to create your DNS entries for the PubSub services and have the SSL certificate updated and you are ready to enjoy your multi-pubsub-service.