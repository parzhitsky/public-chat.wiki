# Client state

```ts
interface State {
  /** Chat-related info */
  chat: ChatState;

  /** App-related info */
  app: AppState;
}
```

## Chat-related info

```ts
interface ChatState {
  /** Sent messages are signed with this name */
  username: string;

  /** List of messages to display in the chat history */
  messages: Message[];
}
```

```ts
interface Message {
  /** Message body (main message text) */
  body: string;

  /** The name of the message author */
  username: string;

  /** The time when the message was sent */
  timestamp: number;
}
```

## App-related info

```ts
interface AppState {
  /** Whether the app is ready to send messages to the chat */
  ready: boolean;

  /** An application-wide error (if any), – e.g., "Couldn't connect to the server" */
  error: Error | string | null;
}
```