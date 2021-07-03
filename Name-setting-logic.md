# Name setting logic

1. On user visit, the app is initially set to be not ready for sending chat messages;

    > this is done via Redux state (key `state.app.ready`); the value is a boolean, – `true` if the app is ready, `false` otherwise;

    > for MVP, it is okay to simply prevent sending messages; later on, we might add some corresponding visual component (e.g., a loader-spinner of some kind);

1. Get name from `localStorage`;

    1. If there's no saved name (if this is the user's / device's / browser's first visit, then `localStorage` will be empty), generate a new name (see https://fantasynamegenerators.com, **Fantasy names** tab on the top-left corner);

1. Save the name in `localStorage`;

    > do this even if the name is not empty, to simplify the logic of the algorithm;

    > the `localStorage` key should be a rarely-changing constant (primitive string), defined somewhere in the client app;

1. Save the name in the client app's global state (i.e., Redux store state);

    > to prevent possible conflicts and clashes, this value should be stored in a user-related Redux substore (i.e., `state.chat.username`); this ensures an ability in the future of using global state for different unrelated information (e.g., `state.chat.username`, `state.chat.messages`, `state.app.ready`, `state.app.error`);

1. Set the app to be ready;

    > `state.app.ready === true`;

1. Show user's name below the message text area;

    > see [**Rough sketch of the app outline**](https://github.com/public-chat-team/public-chat/wiki/Rough-sketch-of-the-app-outline) for the location of the name;
    - the name is clickable; clicking on it opens a dialog box with 

