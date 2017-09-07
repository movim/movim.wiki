You should use ejabberd 14.12 or newer, as the PEP support in older versions is buggy.

Then, ejabberd's PubSub configuration should be tweaked a bit in order to make it work well with Movim. For example, Movim uses PEP nodes for microblogging, and by default, ejabberd stores only the most recent posting. ejabberd allows Movim to increase the number of stored items per PubSub node, but only to up to a maximum
of 10 items by default. A PubSub setup such as the following takes care of these and other issues:
```yaml
modules:
  # [...]
  mod_caps: {}
  mod_pubsub:
    access_createnode: local
    ignore_pep_from_offline: false
    last_item_cache: false
    max_items_node: 1000
    default_node_config:
      max_items: 1000
    plugins:
      - "flat"
      - "pep" # Requires mod_caps.
```
## How to configure multiple PubSub services on one domain

### ejabberd 17.08 and newer

Use `hosts` option of pubsub module, e.g.:
```yaml
modules:
  mod_pubsub:
    hosts:
      - "news.@HOST@"
      - "comics.@HOST@"
      - "nsfw.@HOST@"
```

### Older ejabberd versions

In older ejabberd versions, each virtual domain can only have a single PubSub service. If you want to have multiple group services (such as `news.mydomain.org` and `comics.mydomain.org`), you should use the following trick.

Configure your current PubSub service name:
```yaml
    modules:
      mod_pubsub:
        host: "news.@HOST@"
```
Create a new dummy virtual domain on your server like this:
```yaml
    hosts:
      - "dummy.domain"
      - "mydomain.org"
```
Change the service node to match your domain:
```yaml
    host_config:
      "dummy.domain":
        modules:
          mod_pubsub:
            host: "comics.mydomain.org"
```
As a bonus, you can add the new PubSub service to the Service Discovery configuration of your real host:
```yaml
    modules:
      mod_disco:
        extra_domains:
          - "comics.mydomain.org"
```
Remember to create your DNS entries for the PubSub services and have the TLS certificate updated, and you are ready to enjoy your multi-group PubSub service.