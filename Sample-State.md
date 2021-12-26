```js
{
    entities: {
        users: {
            36: {
                id: 36,
                email: 'jenniferlawrence@gmail.com',
                profileIds: [1, 2]
            }
        },
        profiles: {
            1: {
                id: 1,
                name: 'jen',
                userId: 36
            },
            2: {
                id: 2,
                name: 'mom',
                userId: 36
            }
        },
        lists: {
            10: {
                id: 10,
                profileId: 1,
                movieId: 49
            },
            22: {
                id: 22,
                profileId: 1,
                movieId: 103
            }
        },
        movies: {
            49: {
                id: 49,
                title: 'Doctor Sleep',
                year: 2019,
                summary: ,
                length: ,
                rating: 'R'
            },
            22: {
                id: 22,
                profileId: 1,
                movieId: 103
            }
        },
        
        
    ui: {
        loading: false,
        modal: "signup" 
    },
    session: {
        currentUserId: 36,
        currentProfileId: 1
    },
    errors: {
        login: ['Incorrect username or password'],
        lists: ['This movie is already on your list.']
    }
}
```
