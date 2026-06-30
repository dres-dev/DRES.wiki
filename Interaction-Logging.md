## Interaction Logging

Analogously to the VBS server, the logging of interaction sequences and complete result lists is supported. The specification of the messages can be found in the OpenAPI specifications.

Logs are submitted via POST to the following endpoints:

**Query / interaction log:**
```
POST http(s)://{server}/api/v2/log/query/{evaluationId}
```

**Result log:**
```
POST http(s)://{server}/api/v2/log/result/{evaluationId}
```

Authentication works the same way as for submissions — via session cookie or a `session` query parameter.
