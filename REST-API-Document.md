# REST API Documentation

- This documentation specifies what the REST API end points.
- Frontend will make requests to these end points to receive necessary responses.
- Server will provide middlewares to handle requests and send responses for these endpoints.

# Data Format

## Round

Data format for "round"

```text
{
    roundNum, (Number)
    backgroundId, (String)
    timeTaken, (Number)
    isFound, (Boolean)
}

```

# End Points

## Game Data

Send game result to the server

### [POST] **_/game_**

**_REQUEST BODY_**


```text
{
    rounds: [round],
    isFirstAttempt: true,
}

```

**_RESPONSE_**

If successful

```text
201
```

## Email (Subscription)

Save user email so that the user can be notified the outcome of the research

### [POST] **_/email_**

**_REQUEST BODY_**

```text
{
    email: "user123@example.com",
}

```

**_RESPONSE_**

If successful

```text
201
```
