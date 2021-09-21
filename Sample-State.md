```js 
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'audioFiend',
                age: 29
            },
            2: {
                id: 2,
                username: 'soundHound',
                age: 32
            }
        },
        tracks: {
            1: {
                id: 1,
                artistId: 1,
                title: 'Smooth Groove',
                description: 'Exploring lofi and backyard sounds.',
                caption: 'A groovy smooth tune.'
            },
            2: {
                id: 2,
                artistId: 2,
                title: 'Rocky Crag',
                description: 'A rock climbing soundscape',
                caption: ''
            }
        },
        comments: {
            1: {
                id: 1,
                authorId: 2,
                trackId: 1,
                body: 'Love that lofi sound, rock on!'
            }
        },
        likes: {
            1: {
                id: 1, 
                likerId: 2,
                trackId: 1
            },
            2: {
                id: 2,
                likerId: 1,
                trackId: 2
            }
        }
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    session: {
        currentUserId: 3
    },
    errors: {
        login: ["Incorrect username/password combination"],
        trackForm: ["Track title cannot be blank"]
    }
}