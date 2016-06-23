# REST-API

The REST-API offers methods for dealing with players, games and moves.

## Common

- All urls are prefixed with `/api/`
- The request- and responsebodies are formatted as JSON

## Player

| Url                | Http-Method | Request-Body    | Response |
| ------------------ | ----------- | --------------- | -------- |
| /players/          | GET         | `{}`            ||
| /players/:publicId | GET         | `{}`            ||
| /players/:publicId | PUT         | `{nick: <new nickname>}` ||