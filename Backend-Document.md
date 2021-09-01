# Server
The Express server will have middlewares to handle end points specified in [REST API Document](https://github.com/UoaWDCC/Stick-Insect/wiki/Frontend-Document).

## End point handling

### [POST] **_/game_**
* Save the game data in MongoDB Database (Game Data Cluster)

### [POST] **_/email_**
* Save the user email in MongoDB Database (User Email Cluster)


# Database

* Our database is a MongoDB database which is NoSQL. 
* Our database is hosted in a cloud called MongoDB Atlas.

## Clusters
Our database has TWO clusters
* A cluster to store game data
* A cluster to store user emails

## Data Format

### Game Data
A single game data
```text
{
    rounds: [round],
    isFirstAttempt: true,
}
```

### Email
A single user email
```text
{
    email: "user123@example.com",
}
```