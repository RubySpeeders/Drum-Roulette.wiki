# Version 2.0
There is currently one endpoint that returns all musicians

### {baseURL/musicians}
```
{
"message": "Query executed successfully",
"data": [
          {
            "user_id": Integer, // unique identifier
            "first_name": String,
            "last_name": String,
            "branch": {
                 "branch_id": Integer, // unique identifier
                 "branch_name": String,
                 "nickname_id": Integer // unique identifier, foreign key relationship to the Nickname table
             },
            "band": {
                 "band_id": Integer, // unique identifier
                 "band_name": String,
            "branch": {
                 "branch_id": // unique identifier
                "branch_name": String,
                "nickname_id": Integer // unique identifier, foreign key relationship to the Nickname table
             }
            "image": String
          }
        ]
```

# Version 1.0
There are two endpoints, that return: 
1. User Data (all users)
2. Band Data (all bands)

### The endpoint that returns users data:
{baseURL}/users
```
[
   {
     "user_id": Integer, // unique identifier
     "first_name": String,
     "last_name": String,
     "branch": {
          "branch_id": Integer, // unique identifier
          "branch_name": String,
          "nickname_id": Integer // unique identifier, foreign key relationship to the Nickname table
          },
     "band": {
          "band_id": Integer, // unique identifier
          "band_name": String,
          "branch": {
               "branch_id": // unique identifier
               "branch_name": String,
               "nickname_id": Integer // unique identifier, foreign key relationship to the Nickname table
          }
      },
     "image": String
   }
]
```

The endpoint that returns ensembles (bands) data:
{baseURL}/bands
```
[
   {
     "band_id": Integer, // unique identifier
     "band_name": String,
     "branch": {
          "branch_id": Integer, // unique identifier
          "branch_name": String,
          "nickname_id": Integer // unique identifier, foreign key relationship to the Nickname table
     }
   }
]
```