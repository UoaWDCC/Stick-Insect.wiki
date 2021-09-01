# REST API Documentation

- This documentation specifies what the REST API end points.
- Frontend will make requests to these end points to receive necessary responses.
- Server will provide middlewares to handle requests and send responses for these endpoints.

# Data Structure

The frontend will follow these data structures when communicating with the server

### Game

Data format for "game"

```text
{
    rounds, [round]
    isFirstAttempt, (Boolean)
}

```

### Round

Data format for "round"

```text
{
    roundNum, (Number)
    backgroundId, (String)
    timeTaken, (Number)
    isFound, (Boolean)
}

```

### Email

Data format for "email"

```text
{
    email, (String)
}

```

# End Points

### Game Data

Send game result to the server

| Method | Endpoint |
| ------ | -------- |
| POST | /game|

**_REQUEST BODY_**


```text
{
    game,
}
```

**_REQUEST BODY EXAMPLE_**

```text
{
    rounds: [round, round, ...],
    isFirstAttempt: true,
}

```

**_RESPONSE_** (If successful)

```text
201
```

### Email (Subscription)

Save user email so that the user can be notified the outcome of the research

| Method | Endpoint |
| ------ | -------- |
| POST | /email|

**_REQUEST BODY_**

```text
{
    email,
}

```

**_REQUEST BODY EXAMPLE_**

```text
{
    email: "user123@example.com",
}

```

**_RESPONSE_** (If successful)


```text
201
```
