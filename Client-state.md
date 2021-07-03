# Client state

```ts
interface State {
  /** Chat-related info */
  chat: {
    /** Sent messages are signed with this name */
    username: string;

    /** List of messages to display in the chat history */
    messages: Array<{
      /** Message body (main message text) */
      body: string;

      /** The name of the message author */
      username: string;

      /** The time when the message was sent */
      timestamp: number;
    }>;
  };

  /** App-related info */
  app: {
    /** Whether the app is ready to send messages to the chat */
    ready: boolean;

    /** An application-wide error (if any), – e.g., "Couldn't connect to the server" */
    error: Error | string | null;
  };
}
```

## Chat-related info

> See `state.chat.*`

## App-related info

> See `state.app.*`