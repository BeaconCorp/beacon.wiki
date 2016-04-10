### Login

End point: `/api/users/login`

Supports: `POST`

Requires:

    {
        "email": "",
        "password": "", // note: sha256 hashed password
    }

Response:

    {
        "birthday_datetime": "1995-04-10",
        "id": "507aa84d-7ae9-4584-937f-488e3c402117",
        "first": "Nota",
        "bio": "I may or may not be human ...",
        "last": "Roboterton",
        "gender": "5",
        "creation_datetime": "2016-04-10 04:30:28",
        "token": "90c5158d-415f-4822-93e0-31d9b20e4852"
    }

### Logout

End point: `/api/users/logout`

Supports: `POST`

Requires:

    {}

### Registration

End point: `/api/users/register`

Supports: `POST`

Requires:

    {
        "password": "5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8",
        "zipcode": "90210",
        "gender": 5,
        "bio": "I may or may not be human ...",
        "email": "a@a.com",
        "birthday_datetime": "1995-04-10",
        "first": "Nota",
        "last": "Roboterton"
    }

Response:

    {
        "last": "Roboterton",
        "birthday_datetime": "1995-04-10",
        "first": "Nota",
        "id": "c4c40002-e60b-438c-825a-5ea90fa73cc1",
        "gender": 5,
        "creation_datetime": "2016-04-10 04:35:03",
        "bio": "I may or may not be human ..."
    }


### Users

End point: `/api/users`

Supports: `GET`, `POST`

Requires:

    {}

### User

End Point: `/api/users/{id}`

Supports: `GET`, `PUT`, `DELETE`

### Groups

End Point: `/api/groups`

Supports: `GET`, `POST`

Requires:

    {
        "topic": "", // single hash tag, limited to 32 chars
        "description": "", // limited to 256 chars
    }

### Group

End Point: `/api/groups/{id}`

Supports: `GET`, `PUT`, `POST`

Requires:

    {
        "topic": "topic", // single hash tag, limited to 32 chars
        "description": "description" // limit to 256 chars
    }

### Beacons

End Point: `/api/beacons`

Supports: `GET`, `POST`

Example `GET`:

    http://localhost:6543/api/beacons/_search?topic=%23FeelTheBern&lat=43.161&lng=-77.6109&radius=4

    topic=<topic>
    lat=<lat>
    lng=<lng>
    radius=<radius> // hard code for 4

Response:

    [
         {
            "creation_datetime": "2016-04-10 00:49:11",
            "lng": -77.6109,
            "group_id": "None",
            "creator": {
                "token_expire_datetime": "2026-04-07 20:49:30.064797",
                "user_type": 1,
                "last": "USER",
                "id": "efb539b5-d470-44ce-974f-4413c807ed44",
                "first": "SYSTEM",
                "creation_datetime": "2016-04-10 00:49:09",
                "token": "5f8cf94d-944c-44fb-a61b-6565ae855b27",
                "email": "system"
            },
            "id": "f77afe17-9ed9-4391-a965-8fd9623a029b",
            "topics": [
                "#FeelTheBern",
                "#BernieSanders"
            ],
            "expire_datetime": "2016-04-09 21:19:11.551928",
            "lat": 43.161,
            "description": "Mah test beacon.",
            "radius": 4,
            "creator_id": "efb539b5-d470-44ce-974f-4413c807ed44"
        }
    ]


Example `POST`:

Payload:

    {
        "lat": 43.161,
        "radius": 4,
        "topics": "FeelThBern BernieSanders",
        "expires": 30,
        "lng": -77.6109,
        "description": "Mah test beacon."
    }

Response:    

    {
        "lng": -77.6109,
        "radius": 4,
        "id": "f5944b18-19d1-42b9-83e6-611af4aabac5",
        "lat": 43.161,
        "expire_datetime": "2016-04-09 21:25:41.490913",
        "creator": null,
        "description": "Mah test beacon.",
        "group_id": "None",
        "creation_datetime": "2016-04-10 00:55:41",
        "creator_id": "efb539b5-d470-44ce-974f-4413c807ed44",
        "topics": [
            "#FeelTheBern",
            "#BernieSanders"
        ]
    }

### Beacon

End Point: `/api/beacons/{id}`

Supports: `GET`, `PUT`, `DELETE`

Requires:

    {
        "topic": "topic", // single hash tag, limited to 32 chars
        "description": "description" // limit to 256 chars
    }