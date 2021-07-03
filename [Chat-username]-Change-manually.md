The user name is shown below the message text area (see [**[Sketch] Main page**](https://github.com/public-chat-team/public-chat/wiki/%5BSketch%5D-Main-page) for the location). The text is clickable.

1. On click, open a dialog box;

    > See [**[Sketch] Name change dialog box**](https://github.com/public-chat-team/public-chat/wiki/%5BSketch%5D-Name-change-dialog-box).

    > The dialog box contains: _a)_ some header (descript, but short), _b)_ current user name (editable input element), _c)_ a button to submit changes.

1. On input value change, enable the submit button again, in case it was disabled previously (see below);

1. On submit button click, validate the new name;

    > The regexp to validate new name: `/(?:[a-z]\w*[ -]?)+/i`.

    > Valid names cannot be longer than 50 characters (not representable with regexp, should be checked through `string.length`).

    1. If the name is invalid:

        - set input element's style to "erroneous" (e.g., red borders);

        - print validation error right below the input; if there are multiple errors, print the first one that was encountered;

        - disable the submit button, awaiting new changes to the input;

    1. If the name is valid:

        - set the app to be not ready to send new messages;

            > [`state.app.ready`](https://github.com/public-chat-team/public-chat/wiki/Client-state#app-related-info)
 &rarr; `false`

        - save the new name in the app's state;

            > Reuse the **Save the name** step from [**[Chat username] Get automatically**](https://github.com/public-chat-team/public-chat/wiki/%5BChat-username%5D-Get-automatically).

        - set the app to be ready to send new messages;

            > [`state.app.ready`](https://github.com/public-chat-team/public-chat/wiki/Client-state#app-related-info)
 &rarr; `true`
