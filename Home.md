On this Wiki you can find all the documentation relative to the Movim project. 

## Install 
  * [General installation tutorial](https://github.com/edhelas/movim/wiki/Install-Movim)

### XMPP Servers

Movim requires quite specific [XEP-0060: Publish-Subscribe]() support. Make sure you server supports all of the features [listed on this page](https://github.com/movim/movim/tree/master/lib/moxl#user-content-pubsub-support).

  * [Configure your ejabberd server](https://github.com/movim/movim/wiki/Configure%20ejabberd)
  * Prosody (0.10.x) currently doesn't implement the [XEP-0060: Publish-Subscribe](https://xmpp.org/extensions/xep-0060.html) required to run Movim correctly. Movim will then run in "degraded mode". Prosody trunk does support most of the listed PubSub feature. We recommend you to use another server like ejabberd or OpenFire for now.

## Develop 
The whole Movim source code and the bug tracker are available on this GitHub.

If you want to know more about the Movim framework have a look at the [Movim Core Architecture](https://github.com/edhelas/movim/wiki/Movim-Core-Architecture) and [Anatomy of a Widget](https://github.com/edhelas/movim/wiki/Anatomy-of-a-Widget) pages.

## Libraries
### Moxl
[Movim XMPP Library](https://github.com/edhelas/moxl) - The official XMPP library of the Movim project.