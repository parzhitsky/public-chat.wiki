Normally, client-server communication would be with a RESTful server over HTTP protocol. However, in the case of a chat application, WebSockets are used, which means that all communication happens with a single (`ws://example.com/`) endpoint. This, in turn, means that both the request and response body has to include information about how to process the rest of the request / response.

> TBD