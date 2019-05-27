# Sample State

```javascript
{
    entities: {
        users: {
            24: {
                id: 24,
                username: "pwr.mel932",
                postIds: [1,2,3,4],
                likedPostsIds: [5,3,2],
                profileImage: "https://www.instasham.com/?hljmngfdsxzfd=en",
            },
            13: {
                id: 13,
                username: "mandysea_",
                postIds: [1,6],
                likedPostsIds: [12,2,4,5],
                profileImage: "https://www.instasham.com/?hlj876hdx=en",
            },
            10: {
                id: 10,
                username: "g_russello",
                postIds: [],
                likedPostsIds: [11],
                profileImage: "https://www.instasham.com/?liukmczge=en",
            },
        },
        posts: {
            17: {
                id: 17,
                post: "https://www.instasham.com/?hljgfhdx=en",
                location: "St. Catharine R.C. Church",
                authorId: 13,
                likerIds: [1,5,7,8],
                body: "Age 26: become GODparents to our most handsome and delicious nephew 💖",
                createdAt: "5-02-2019 4:24:52am",
            },
            5:{
                id: 5,
                post: "https://www.instasham.com/?ykugjvl=en",
                location: "",
                authorId: 24,
                likerIds: [2,7,9,22],
                body: "Mami in Miami",
                createdAt: "5-08-19 9:50:36pm",
            },
            26: {
                id: 26,
                post: "https://www.instasham.com/?hliugvhj=en",
                location: "Pier 13 Hoboken",
                authorId: 10,
                likerIds: [2,1,3],
                body: "",
                createdAt: "5-12-2019 10:53:32am",
            },
            1: {
                id: 1,
                post: "https://www.instasham.com/?cytcljug=en",
                location: "",
                authorId: 13,
                likerIds: [12, 13, 5],
                body: "",
                createdAt: "5-14-2019 1:43:12pm",
            },
        },
        comments: {
            15: {
                id: 15,
                commentBody: "aww",
                userId: 8,
                postId: 17,
            },
            22: {
                id: 22,
                commentBody: "Wow..",
                userId: 10,
                postId: 5,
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