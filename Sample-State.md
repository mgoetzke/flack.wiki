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
            23: {
                id: 23,
                body: "Let's keep this between the four of us for now",
                author_id: 5,
                dm_id: 7
            },

        },
        channels: {
            3: {
                id: 3
                name: "Art of Revolution",
                admin_id: 11,
                member_ids: [11, 3],
                message_ids: [3, 4, 45, 13, 92]
            },
            10: {
                id: 10
                name: "Decimalisation Planning",
                admin_id: 82,
                member_ids: [16, 5, 2, 8],
                message_ids: [12, 14, 35]
            },

        },
       direct_messages: {
            3: {
                id: 3,
                member_ids: [4, 1],
                message_ids: [41, 52, 56,92]
            },
            10: {
                id: 10,
                member_ids: [7, 2, 8],
                message_ids: [78, 79, 103]
            },

        },

        ui: {},
        errors: {
            login: ["Incorrect username/password combination"],
            message: ["Message body cannot be blank"],
            channel: ["Channel name cannot be blank"],
        },
        session: {
            current_user: 324142
        }
    }
}
```