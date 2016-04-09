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

### Beacon

End Point: `/api/beacons/{id}`

Supports: `GET`, `PUT`, `DELETE`

Requires:

    {
        "topic": "topic", // single hash tag, limited to 32 chars
        "description": "description" // limit to 256 chars
    }