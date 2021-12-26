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
                summary: 'Struggling with alcoholism, Dan Torrance remains traumatized by the sinister events that occurred at the Overlook Hotel when he was a child.',
                length: 152,
                rating: 'R'
            },
            103: {
                id: 103,
                title: 'While You Were Sleeping',
                year: 1995,
                summary: 'Lonely transit worker Lucy Eleanor Moderatz pulls her longtime crush, Peter, from the path of an oncoming train.',
                length: 103,
                rating: 'PG'
            }
        },
        
    ui: {
        loading: false,
        autoplay: true 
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
