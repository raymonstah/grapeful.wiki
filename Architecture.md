![high level architecture diagram](https://raw.githubusercontent.com/raymonstah/grapeful/master/docs/grapeful-high-level.png)

Use cases:
1. The user may want to track their happiness at a given time by answering the following questions:
How happy are you from 1-10?
They have the ability to add extra notes.

2. The user may want to know their happiness over time.
Retrieve all events related to user's happiness.

Access patterns in Dynamo DB:
* Record a happiness event for a given user
* Get all happiness events for a given user

Happiness Events Table:

`UserID` / `time` forms a composite key

`time` acts as a natural sort key

`notes` is any additional notes the user inputted
