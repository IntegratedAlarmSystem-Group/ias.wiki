The Web Server Sender is a sink tool that forwards the monitor points to the Web Server (WS) using jetty websockets.

The WSS collects monitor points in a cache than sends the values when one of the following conditions becomes true:
- a time interval elapses
- the size of the cache is bigger than a certain size

The time interval is 250ms by default and customizable by setting the `org.eso.ias.websenderserver.time.interval`java property.
The size of the of the cache to trigger a sending is 10.000 and customizable setting the `org.eso.ias.websenderserver.maxvaluestosend` java property.

The IASValues are sent as JSON lists of `IASValue`. The size of each list is limited to 2.000.000 chars: if the IASIOs to send does not fit in such a string, they will be split in several JSON lists (@see #162 for further details).

The WS must be able to digest messages of such dimension and it could require a special configuration like it is the case for jetty.

Form our investigation, the average length of a `IASValue` is about 2000 bytes that means that each string contains aprox 1K monitor points and to send 50k monitor points the WSS sends 50 messages.
It could be needed to tune it in operation to find the best balance between the size of the interval, the max size of the cache and the max size of each JSON list sent to the WS.