### Login

End point: `/api/users/login`

Supports: `POST`

Requires:

    {
        "email": "",
        "password": "", // note: sha256 hashed password
    }

### Logout

End point: `/api/users/logout`

Supports: `POST`

Requires:

    {}

### Users

End point: `/api/users`

Supports: `GET`, `POST`

Requires:

    {}

### User

End Point: `/api/users/{id}`

Supports: `GET`, `PUT`, `DELETE`

### Topic

End Point: `/api/topics?s=<topic>`

Supports: `GET`

Requires:

    {}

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
        "beacon": {
            "radius": 4,
            "lat": 43.161,
            "expire_datetime": "2016-04-09 19:05:15.193270",
            "topics": "FeelThBern BernieSanders",
            "group_id": "None",
            "description": "Mah test beacon.",
            "group": null,
            "creator_id": "93851edd-723a-4a5a-9bec-684ca4218123",
            "creator": null,
            "id": "4c85bb4d-4e79-4d93-8820-b265e4b65e6d",
            "creation_datetime": "2016-04-09 22:35:15",
            "lng": -77.6109
        },
        "topics": [
            {
                "beacon_id": "None",
                "id": "995be906-1878-4d69-9598-28bd4fa484e8",
                "topic": "feelthbern",
                "creation_datetime": "2016-04-09 22:35:15"
            },
            {
                "beacon_id": "None",
                "id": "6ef0a0f5-0359-4e1e-b8ec-e8cb220a87f7",
                "topic": "berniesanders",
                "creation_datetime": "2016-04-09 22:35:15"
            }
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