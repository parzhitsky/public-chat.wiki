1. On user visit, the app is initially set to be not ready for sending chat messages;

    > See [`state.app.ready`](https://github.com/public-chat-team/public-chat/wiki/Client-state#app-related-info).

    > For [MVP](https://github.com/orgs/public-chat-team/projects/1), it is okay to simply prevent sending messages. Later on, however, we might add some visual component to this (e.g., a loader-spinner of some kind).

1. Get name from `localStorage`;

    1. If there's no saved name (if this is the user's / device's / browser's first visit, then `localStorage` will be empty), generate a new name (see https://fantasynamegenerators.com, **Fantasy names** tab on the top-left corner);

1. Save the name:

    1. Save the name in `localStorage`;

        > Do this even if the name is not empty, to simplify the logic of the algorithm.

        > The `localStorage` key should be a rarely-changing constant (primitive string), defined somewhere in the client app.

    1. Save the name in the client app's global state (i.e., Redux store state);

        > See [`state.chat.username`](https://github.com/public-chat-team/public-chat/wiki/Client-state#chat-related-info).

1. Set the app to be ready;

    > See [`state.app.ready`](https://github.com/public-chat-team/public-chat/wiki/Client-state#app-related-info).