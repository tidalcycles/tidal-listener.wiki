Welcome to the tidal-listener wiki!

This is a work-in-progress and is not yet implemented.

Basic protocol ideas (`>`, incoming message `<`, outgoing message)

```
Run code, get ok or errors back
> /code <id> <source>
< /code/ok
or
< /code/error <location> <error message>

> /name <name> - Set a name (optional, doesn't have to be unique)
< /name/ok

> /port <number> - port listening to replies, if not the sending port
< /port/ok

> /highlights/on - get stream of active code spans+durations back
< /highlights/on ok
> /highlights/off
< /highlights/off ok
```

We probably need a way to add an identifier to incoming commands that gets added to outgoing commands, to help clients match up replies.