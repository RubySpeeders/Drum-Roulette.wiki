# Version 2.1
Leverages API Gateway and AWS Lambda

### All branches
- Request Type: GET
- Endpoint: {baseURL}/branches
- JSON structure and datatypes:
```
{
  "message": "Query executed successfully",
  "branches": 
       [
          {
            "branch_id": Integer, // unique identifier
            "branch_name": String,
            "image": String  // Important!
          }
       ]
 }

```

### All musicians
- Request Type: GET
- Endpoint: {baseURL}/musicians
- JSON structure and datatypes:
```
{
  "message": "Query executed successfully",
  "musicians": 
       [
          {
            "user_id": Integer, // unique identifier
            "first_name": String,
            "last_name": String,
            "ensemble": {
                 "ensemble_id": Integer, // unique identifier
                 "ensemble_name": String,
             },
            "branch": {
                "branch_id": Integer // unique identifier
                "branch_name": String,
                "branch_nickname": String // Nullable
            }, 
            "image": String  // Important! This can be null. 
          }
       ]
 }

```
### All musicians in the Navy
- Request Type: GET
- Endpoint: {baseURL}/musicians/navy
- JSON structure and datatypes:

```
{
  "message": "Query executed successfully",
  "musicians": 
       [
          {
            "user_id": Integer, // unique identifier
            "first_name": String,
            "last_name": String,
            "ensemble": {
                 "ensemble_id": Integer, // unique identifier
                 "ensemble_name": String,
             },
            "branch": {
                "branch_id": Integer // unique identifier
                "branch_name": String,
                "branch_nickname": String // Nullable
             },
            "image": String // nullable
          }
       ]
 }

```

# Version 2.0
Leverages API Gateway and AWS Lambda

### All musicians
- Request Type: GET
- Endpoint: {baseURL}/musicians
- JSON structure and datatypes:
```
{
  "message": "Query executed successfully",
  "musicians": 
       [
          {
            "user_id": Integer, // unique identifier
            "first_name": String,
            "last_name": String,
            "ensemble": {
                 "ensemble_id": Integer, // unique identifier
                 "ensemble_name": String,
             },
            "branch": {
                "branch_id": Integer // unique identifier
                "branch_name": String,
                "branch_nickname": String // Nullable
            }, 
            "image": String  // Important! This can be null. 
          }
       ]
 }

```
### All musicians in the Navy
- Request Type: GET
- Endpoint: {baseURL}/musicians/navy
- JSON structure and datatypes:

```
{
  "message": "Query executed successfully",
  "musicians": 
       [
          {
            "user_id": Integer, // unique identifier
            "first_name": String,
            "last_name": String,
            "ensemble": {
                 "ensemble_id": Integer, // unique identifier
                 "ensemble_name": String,
             },
            "branch": {
                "branch_id": Integer // unique identifier
                "branch_name": String,
                "branch_nickname": String // Nullable
             },
            "image": String // nullable
          }
       ]
 }

```
# Version 1.0
Leverages Java Spring Boot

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