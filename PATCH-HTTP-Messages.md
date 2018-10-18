Most REST APIs will make use of the HTTP Verbs of GET, POST, and PUT: their use cases are fairly standard, with the body of the message containing the corresponding URL's Entity.

The HTTP verb of PATCH is a different story:  it is not often used, and when it is used, it is used in inconsistent ways.

For the `PatchMap` library, it has been designed to handle messages that _somewhat_ follow the [JavaScript Object Notation (JSON) Patch](https://tools.ietf.org/html/rfc6902) specification.  It is capable of parsing messages that look like so:

```
PATCH /api/entity-type/1 HTTP/1.1
Host: my-app.com

[
     { "op": "replace", "path": "/status", "value": "Closed" },
     { "op": "replace", "path": "status", "value": "Open" },
     { "op": "remove", "path": "tags/programming" },
     { "op": "replace", "path": "author", "value": { "Name": "John Doe" } }
]
```

The deviations from the specification are:

1. The initial `/` in the path is optional (the first two operations refer to the same path)
2. For collections, opposed to using an index, it will assume the text after the path's slash is some sort of collection identifier, which you can define as you see fit.  So for the 3rd operation above, `PatchMap` would see the operation having a path of `tags`, with a `CollectionKey` of `"Programming"`