Welcome to the PubSubHubbub wiki!

PubSubHubbub is a simple, open, server-to-server webhook-based pubsub (publish/subscribe) protocol for any web accessible resources.

Parties (servers) speaking the [PubSubHubbub protocol](http://pubsubhubbub.github.io/PubSubHubbub/pubsubhubbub-core-0.4.html) can get near-instant notifications (via webhook callbacks) when a topic (resource URL) they're interested in is updated.

The protocol in a nutshell is as follows:

  * An resource URL (a "topic") declares its Hub server(s) in its HTTP Headers, via `Link: <hub url>; rel="hub"`.  The hub(s) can be run by the publisher of the resource, or can be a community hub that anybody can use:  [Google's](https://pubsubhubbub.appspot.com/), or [Superfeedr](http://pubsubhubbub.superfeedr.com/ Superfeedr).

  * A subscriber (a server that's interested in a topic), initially fetches the resource URL as normal.  If the response declares its hubs, the subscriber can then avoid [lame, repeated polling](WhyPollingSucks ) of the URL and can instead register with the designated hub(s) and subscribe to updates.

  * The subscriber subscribes to the Topic URL from the Topic URL's declared Hub(s).

  * When the Publisher next updates the Topic URL, the publisher software [pings the Hub(s)](PublisherClients) saying that there's an update. 

  * The hub [efficiently fetches the published resource](PublisherEfficiency) and multicasts the new/changed content out to all registered subscribers.

The protocol is decentralized and free.  No company is at the center of this controlling it.  Anybody can [run a hub](Hubs), or anybody can ping (publish) or subscribe using [open hubs](Hubs).

[Google](https://pubsubhubbub.appspot.com/) and  [Superfeedr](http://pubsubhubbub.superfeedr.com/) offer a public and scalable open hub for anybody to use.

See the links in the sidebar at right and see this [HOWTO](http://blog.superfeedr.com/howto-pubsubhubbub/ ) to get started.

[A video introduction to PubSubHubbub](http://www.youtube.com/watch?v=B5kHx0rGkec)

[Overview presentation](https://docs.google.com/EmbedSlideshow?docid=ajd8t6gk4mh2_34dvbpchfs)