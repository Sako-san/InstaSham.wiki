# Sample State

```javascript
{
    entities: {
        users: {
            24: {
                id: 24,
                username: "pwr.mel932",
                profile_image: "https://www.instasham.com/?hljmngfdsxzfd=en",
            },
            13: {
                id: 13,
                username: "mandysea_",
                profile_image: "https://www.instasham.com/?hlj876hdx=en",
            },
            10: {
                id: 10,
                username: "g_russello",
                profile_image: "https://www.instasham.com/?liukmczge=en",
            },
        },
        posts: {
            17: {
                id: 17,
                post: "https://www.instasham.com/?hljgfhdx=en",
                location: "St. Catharine R.C. Church",
                author_id: 13,
                body: "Age 26: become GODparents to our most handsome and delicious nephew 💖",
                timestamp: "10 hours ago",
            },
            5:{
                id: 5,
                post: "https://www.instasham.com/?ykugjvl=en",
                location: "",
                author_id: 24,
                body: "Mami in Miami",
                timestamp: "1 day ago",
            },
            26: {
                id: 26,
                post: "https://www.instasham.com/?hliugvhj=en",
                location: "Pier 13 Hoboken",
                author_id: 10,
                body: "",
                timestamp: "32 minutes ago",
            },
            1: {
                id: 1,
                post: "https://www.instasham.com/?cytcljug=en",
                location: "",
                author_id: 13,
                body: "",
                timestamp: "4 days ago",
            },
        },
        likes: {
            11: {
                id: 11,
                post_id: 17,
                user_id: 23,
                comment_id: false,
            },
            2: {
                id: 2,
                post_id: 1,
                user_id: 10,
                comment_id: true,
            },
        },
        comments: {
            15: {
                id: 15,
                comment_body: "aww",
                user_id: ,
                post_id: 17,
            },
            22: {
                id: 22,
                comment_body: "Wow..",
                user_id: 10,
                post_id: 5,
            },
        }
    },
    ui: {
        loading: true/false,
    },
    errors: {
        login: ['Incorrect username or password'],
        postForm: ["post image cannot be blank"],
    },
    session: {
        currentUserId: 10
    }
}

```