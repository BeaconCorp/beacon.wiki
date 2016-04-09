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

Requires:

    {
        "topic": "topic", // single hash tag, limited to 32 chars
        "description": "description" // limit to 256 chars
    }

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