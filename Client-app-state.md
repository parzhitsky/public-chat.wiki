```ts
interface State {
  /** Chat-related info */
  chat: ChatState;

  /** App-related info */
  app: AppState;
}
```

***


```ts
interface Message {
  /** The name of the message author */
  username: string;
  timestamp: number;
  text: string;
}
```

```ts
interface ChatState {
  /** Sent messages are signed with this name */
  username: string;

  /** List of messages to display in the chat history */
  messages: Message[];
}
```

```ts
interface AppState {
  /** Whether the app is ready to send messages to the chat */
  ready: boolean;

  /** An application-wide error (if any), – e.g., "Couldn't connect to the server" */
  error: Error | string | null;
}
```