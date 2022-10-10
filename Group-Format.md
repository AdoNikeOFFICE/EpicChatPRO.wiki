![Wiki GroupFormat](https://user-images.githubusercontent.com/65062119/189837575-527ca10c-44be-4773-8051-fd5d516bd219.png)

*For this feature Vault and Permission plugin (for example LuckPerms) need to be installed!*

## Example Sections

```
  Group_Format:
    - Name: "owner"
      Format: "&4Owner &f{player_name} &8• {message}"
      Message_Color: "&c"
      Hover:
        - "&7Do you need help? I am here for you!"
        - "&7Don't hesitate to message me."
        - " "
        - " &e&nClick to send a message to this player&r"
        - " "
        - "&8▫ Message was sent on {timestamp_short}"
    - Name: "admin"
      Format: "{player_prefix}#F4F734{player_name} &8• {message}"
      Message_Color: "#E2E2E2"
      Hover:
        - "{player_prefix} {player_name}'s Profile"
        - ""
        - "&7If you need help, create a ticket"
        - "&7and ping me &fAdoNikeOFFICE#0001"
        - " "
        - " &a&nClick to send a message to this player&r"
        - " "
        - "&8▫ Message was sent on {timestamp_short}"
```

## Explanations

> Name

This is the _Name_ of specified group for which you want to set the format and message color.

> Format

This is the _Format_ which will be used for the specified group.

> Message Color

This is the _Message Color_ which will be used in the {message} placeholder in Format. 

> Hover

This is the _Hover_ which will be used for the group.
