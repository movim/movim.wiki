### Does deploying a pod also deploys an xmpp server ?

No it doesn't, they are two separated things. The administrator of a pod an separately decide to also provide the possibility to create an account but then a xmpp server needs to be deployed next to the movim pod.

### What is the role of a pod exactly ?

The pod is a shiny interface to show all the xmpp social features. It also acts as a cache for media content.

### How much information is saved on a pod ?

Not much, everything that really matters is saved on the xmpp server of the user.

### Are the images uploaded in the chat or in blog posts hosted by the pod ?

No they aren't. If the administrator of a pod enabled the feature it has connected it to a cloud like server to host the images. The images can be hosted on the same host but it will depend on the configuration of each pod.