![Wiki Announcements](https://user-images.githubusercontent.com/65062119/189840767-a9874b90-7007-46a7-97db-2949b6fac9a3.png)

## Example Sections

```
    Announcements:
      - Sound: CAT_HISS
        Permission: "none"
        Chat_Message:
          - " "
          - "<center>&a▫ &2&lANNOUNCEMENT"
          - " "
          - "<center>&7This is the example announcement"
          - "<center>&7that you can send to your players."
          - " "
          - "<center>&cYou can toggle Random Order for announcements."
          - " "
          - "<center>&f* You can set Sound for it."
          - "<center>&f* You can set Permission for it."
          - " "
      - Permission: "chat.announcement"
        Chat_Message:
          - " "
          - "&e▫ &6&lANNOUNCEMENT"
          - " "
          - "&7This is the example announcement"
          - "&7that you can send to your players."
          - " "
          - "&cPlayer is required to have the permission to see it."
          - " "
```

## Explanations

> Sound

This is the sound played when announcement is sent to the chat. All sounds can be found [https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html](HERE).

> Permission

What's the permission to see this announcement? Set this to `none` to allow everyone to see this announcement. 

> Chat Message

This is the message sent to the chat.