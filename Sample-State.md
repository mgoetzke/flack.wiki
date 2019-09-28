# Sample State
**flack** is a slack-like web app intended to improve communication between coworkers and teams.

```
{
    entities: {
        users: {
            11: {
                    id: 11,
                    username: "thisisjld",
                    email: "jldavid@live.fr",
                    channel_ids: [4,2,1],
                    dm_ids: [24,5,8],
            },
            5: {
                    id: 5,
                    username: "jaco-badboy",
                    email: "marat@hotmail.com",
                    channel_ids: [2,7],
                    dm_ids: [4,51,7],
            },
        }
        messages: {
            72: {
                id: 72,
                body: "This is the future liberals want",
                author_id: 16,
                channel_id: 10
            },
            15: {
                id: 15,
                body: "More like, roco-NO, amirite?",
                author_id: 8,
                channel_id: 3
            },

        },
        channels: {
            3: {
                id: 3
                name: "Art of Revolution",
                admin_id: 11,
                workspace_id: 2,
                users: [11, 3],
                direct_message?: false
            },
            10: {
                id: 10
                name: "Decimalisation Planning",
                admin_id: 82,
                workspace_id: 2,
                users: [16, 5, 2, 8],
                direct_message?: false
            },

        },
        workspaces: {
            2: {
                id: 2
                name: "Jacobin Club",
                admin_id: 1789,
                channels: [4, 6, 34]
                users: [11, 5, 3, 7]
            },
            5: {
                id: 5
                name: "Estates General",
                admin_id: 5,
                channels: [1, 2]
                users: [8, 2, 67]
            },
        },
        ui: {},
        errors: {
            login: ["Incorrect username/password combination"],
            message: ["Message body cannot be blank"],
            channel: ["Channel name cannot be blank"],
            workspace: ["Workspace name cannot be blank"],
        },
        session: {}
    }
}
```