```js
{
    entities: {
        users: {
            1: {
                id: 1,
                first_name: "Robin",
                lastname: "superhero",
                email: "robin@teentitan.com",
                posts: [
                            2,
                            22,
                            31
                ],
                friends_id: [
                            2,
                            3
                ]
            }
            2: {
                id: 2,
                first_name: "beastBoy",
                lastname: "superhero",
                email: "beastBoy@teentitan.com",
                posts: [
                        1,
                        5,
                        6
                ],
                friends_id: [
                            1,
                ]
            }
        }
        posts{
            1: {
                author_id: 2,
                body: "teen titans need to pay me more before i go to the brother hood"
            }
            2: {
                author_id: 1,
                body: "tell slade im coming for him"
            }
        }
    },
    ui: {
        loading: "true/false"
    },
    errors: {
        login: [
                "Incorrect username/password combination"
        ],
        post: [
                "post body can’t be blank"
        ],
    },
    session: { 
        currentUserId: 2
    }
}