# Overview

Normally, client-server communication would be with a RESTful server over HTTP protocol. However, in the case of a chat application, WebSockets are used, which means that all communication happens with a single (`ws://example.com/`) endpoint. This, in turn, means that both the request and response body has to include information about how to process the rest of the request / response.

The above achieved by encoding a message in a plain JSON object, which has `from`, `type`, and `data` properties, – similar to a typical Redux action object, but with the addition of `from`, that shows whether the communication was initiated by client or server. If necessary, it is very easy to define helpers to create corresponding types or values:

```ts
namespace Communication {
  export type From =
    | "client"
    | "server"
    ;

  export type Type =
    | "messageComposed"
    | "messageReceived"
    // other types
    ;
}

interface Communication<
  From extends Communication.From,
  Type extends Communication.Type,
  Data extends object = {},
> {
  from: From;
  type: Type;
  data: Data;
}
```

```ts
function createCommunication<
  From extends Communication.From,
  Type extends Communication.Type,
  Data extends object = {},
>(
  from: From,
  type: Type,
  data: Data = {},
): Communication<Kind, Type, Data> {
  return {
    from,
    type,
    data: Object(data),
  };
}
```

# Types of communication

## Message composed (client, one-way)

A communication from client, which says that it has composed a new message, and wants to distribute it to the other clients.

```ts
type MessageComposed = Communication<"client", "messageComposed", {
  /** Message author's name */
  username: string;

  /** Message creation time */
  timestamp: number;

  /** Message main text */
  body: string;
}>;
```

## Message received (server, one-way)

A communication from the server, which says that a new message was created by a client (including self).

```ts
type MessageReceived = Communication<"server", "messageReceived", {
  /** Message author's name */
  username: string;

  /** Message creation time */
  timestamp: number;

  /** Message main text */
  body: string;
}>;
```

***

_The following communications may be implemented after MVP_

***

## Get messages (client, two-way)

A communication from the client, which says that it wants to get a paginated list of messages.

> TBD
