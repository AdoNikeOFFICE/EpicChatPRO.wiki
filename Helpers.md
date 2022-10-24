![Wiki Helpers](https://user-images.githubusercontent.com/65062119/191670873-d1d7e70f-671e-4cd5-bf07-ef1fb31df3bf.png)

## Example Sections

```
    Helpers:
      - Message_Contains:
          - "discord"
          - "dc"
          - "community"
        Send: "{prefix} Join our community &cdiscord-link&7."
      - Message_Contains: "help"
        Send:
          - "Do you need a help?"
          - "Join our discord and create a ticket."
```

# Explanations

> Message_Contains

If _Message Contains_ the chat message, Send will be sent.

> Send

This is the _Send_ which will be sent to the chat if message contains specific message.