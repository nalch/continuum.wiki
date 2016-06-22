h1. REST-API

The REST-API offers methods for dealing with players, games and moves.

h2. Common

- All urls are prefixed with `/api/`
- The request- and responsebodies are formatted as JSON

h2. Player

| Url                | Http-Method | Request-Body    | Response |
| ------------------ | ----------- | --------------- |
| /players/          | GET         | `{}`            |
| /players/:publicId | GET         | `{}`            |
| /players/:publicId | PUT         | `{nick: <new nickname>} |