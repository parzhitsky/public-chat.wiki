# Overview

Normally, client-server communication would be with a RESTful server over HTTP protocol. However, in the case of a chat application, WebSockets are used, which means that all communication happens with a single (`ws://example.com/`) endpoint. This, in turn, means that both the request and response body has to include information about how to process the rest of the request / response.

The above achieved by encoding a message in a plain JSON object, which has `type`, `from`, and `data` properties, – similar to a typical Redux action object, but with the addition of `from`. If necessary, it is very easy to create a generic type helper to create corresponding types / interfaces:

```ts
namespace Communication {
  export type From =
    | "client"
    | "server"
    ;
  export type Type =
    | "createMessage"
    ;
}

interface Communication<
  Type extends Communication.Type,
  From extends Communication.From,
  Data extends object = {},
> {
  type: Type;
  from: From;
  data: Data;
}
```

# Types of messages

## Create a new message

### Client request

```ts
type CreateMessageRequest = Communication<"createMessage", "client", {
  /** Message author's name */
  username: string;

  /** Message main text */
  body: string;
}>;
```

### Server response

```ts
```
