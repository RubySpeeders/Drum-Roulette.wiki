# Version 2.0
Leverages API Gateway and AWS Lambda

#### All musicians
#### Request Type: GET
#### Endpoint: {baseURL}/musicians
#### JSON structure and datatypes:
```
{
  "message": "Query executed successfully",
  "musicians": 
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
            "image": String  // Important! This can be null. 
          }
       ]
 }

```
### All musicians in the Navy
#### Request Type: GET
#### Endpoint: {baseURL}/musicians/navy
#### JSON structure and datatypes:

```
{
  "message": "Query executed successfully",
  "musicians": 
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
            "image": String // Important! This can be null.  
          }
       ]
 }

```
### All musicians in the Army
#### Request Type: GET
#### Endpoint: {baseURL}/musicians/army
#### JSON structure and datatypes:
```
{
  "message": "Query executed successfully",
  "musicians": 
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
            "image": String // Important! This can be null.  
          }
       ]
 }

```

### All musicians in the air-force
#### Request Type: GET
#### Endpoint: {baseURL}/musicians/air-force
#### JSON structure and datatypes:
```
{
  "message": "Query executed successfully",
  "musicians": 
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
            "image": String // Important! This can be null.  
          }
       ]
 }

```


### All musicians in the marines
#### Request Type: GET
#### Endpoint: {baseURL}/musicians/marines
#### JSON structure and datatypes:
```
{
  "message": "Query executed successfully",
  "musicians": 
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
            "image": String // Important! This can be null.  
          }
       ]
 }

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