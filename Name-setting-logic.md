# Getting new/existing user's name automatically:

1. On user visit, the app is initially set to be not ready for sending chat messages;

    > This is done via Redux state (e.g., the `state.app.ready` boolean).

    > For [MVP](https://github.com/orgs/public-chat-team/projects/1), it is okay to simply prevent sending messages. Later on, however, we might add some visual component to this (e.g., a loader-spinner of some kind).

1. Get name from `localStorage`;

    1. If there's no saved name (if this is the user's / device's / browser's first visit, then `localStorage` will be empty), generate a new name (see https://fantasynamegenerators.com, **Fantasy names** tab on the top-left corner);

1. Save the name:

    1. Save the name in `localStorage`;

        > do this even if the name is not empty, to simplify the logic of the algorithm;

        > the `localStorage` key should be a rarely-changing constant (primitive string), defined somewhere in the client app;

    1. Save the name in the client app's global state (i.e., Redux store state);

        > to prevent possible conflicts and clashes, this value should be stored in a user-related Redux substore (i.e., `state.chat.username`); this ensures an ability in the future of using global state for different unrelated information (e.g., `state.chat.username`, `state.chat.messages`, `state.app.ready`, `state.app.error`);

1. Set the app to be ready;

    > `state.app.ready` &rarr; `true`;

# Change name manually:

The user name is shown below the message text area (see [**[Sketch] Main page**](https://github.com/public-chat-team/public-chat/wiki/%5BSketch%5D-Main-page) for the location). The text is clickable.

1. On click, open a dialog box;

    > See [**[Sketch] Name change dialog box**](https://github.com/public-chat-team/public-chat/wiki/%5BSketch%5D-Name-change-dialog-box).

    > The dialog box contains: _a)_ some header (descript, but short), _b)_ current user name (editable input element), _c)_ a button to submit changes.

1. On input value change, enable the submit button again, in case it was disabled previously (see below);

1. On submit button click, validate the new name;

    1. If the name is invalid:

        - set input element's style to "erroneous" (e.g., red borders);

        - print validation error right below the input; if there are multiple errors, print the first one that was encountered;

        - disable the submit button, awaiting new changes to the input;

    1. If the name is valid:

        - set the app to be not ready to send new messages;

            > `state.app.ready` &rarr; `false`

        - save the new name in the app's state;

            > Reuse the **Save the name** step from the previous section.

        - set the app to be ready to send new messages;

            > `state.app.ready` &rarr; `true`
