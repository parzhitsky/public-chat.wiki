
## Workflow:

The default branch is `develop`; it corresponds to the staging (pre-production) environment. The production environment is linked to the `main` branch.

1. Create a branch from `develop`;

    ```
    git checkout develop
    git checkout -b <new_branch_name>
    git push -u origin <new_branch_name>
    ```

    - Make sure to name the branch in such a way that would help another person to understand the functionality that's being developed, or a bug that's being fixed:
      - `my-new-branch` is a terrible name;
      - `add-app-improvements` is slightly better, but still quite bad; and
      - `feature/14-create-layout` would be the best option (`14` here is an ID of [the corresponding issue](https://github.com/public-chat-team/public-chat/issues/14))

1. Make changes to the code, create commits, push them to the new branch;
1. [Create pull request][create pull request] from the new branch to `develop`;
    - Observe the changes in a temporary environment;
    - Observe the logs and fix the errors, if needed;
        - see the **Accessing logs** section below to get access to the logs;
1. Get approvals, and wait for the pull request to be merged;
    - The changes are now at staging environment (but not on prod yet);

Independently, after a while, the code from `develop` will be merged to `main`. This will promote the changes from staging to the production environment.

## Accessing logs

The application is deployed using Heroku. This means, that to access the deployment details (including build/test errors), you have to have a Heroku account.

### Getting access to the application pipeline

1. If you don't have a Heroku account, [create it now](https://signup.heroku.com/login);
1. Share your Heroku account email with @parzhitsky;
1. Wait while @parzhitsky manually adds your account to the Heroku application pipeline;

### Finding the deployment details

Note, that in order to see your changes in action, you have to [create pull request], and wait for it to be deployed as a temporary application. Temporary applications live only 1 day, after which they get shut down. To turn a temporary application back on you have to update the pull request with some changes.

- In your pull request, go to the Conversation page; at the bottom of the page, there will be info about the deployment/environment.
- Alternatively, you can find all deployed environments on [this page](https://github.com/public-chat-team/public-chat/deployments).
    - Make sure to find your temporary app by its ID (must be something like <b><code>pubch-pr-&lt;<i>number</i>&gt;</code></b>, similar to [**`pubch-pr-6`**](https://github.com/public-chat-team/public-chat/deployments?environment=pubch-pr-6#activity-log)).

  [create pull request]: https://github.com/public-chat-team/public-chat/compare
