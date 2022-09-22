![Wiki Discord](https://user-images.githubusercontent.com/65062119/188273071-85474a06-85b6-489c-9f37-ec99eccbef00.png)

## Our Plugin

1. Go to https://discord.com/developers/applications.

2. Click on "New Application"

![image](https://user-images.githubusercontent.com/65062119/178161824-00d3b0b6-51b1-4f64-8a2f-15a055ac32f9.png)

3. Type your bot name here and click on "Create".

![image](https://user-images.githubusercontent.com/65062119/178161840-e86b292f-4b2b-4f5d-8d50-db9eeaafdd40.png)

4. Click on "Bot".

![image](https://user-images.githubusercontent.com/65062119/178161856-016f88cf-f1b4-4054-a7db-68dc17d73bcf.png)

5. Click on "Add Bot".

![image](https://user-images.githubusercontent.com/65062119/178161861-cf48d2de-c7e7-4426-b7cd-1a200478654e.png)

6. Click on "Yes, do it!"

![image](https://user-images.githubusercontent.com/65062119/178161865-4f6f991b-e528-4563-8a21-42f5bfec4966.png)
_Your bot is now created_

7. Click on "OAuth2", then in the first section pick "bot" and in the second "Administrator".

![image](https://user-images.githubusercontent.com/65062119/178161886-ed1c22b4-7620-4180-9ed1-54b32848ccaf.png)

8. Copy the url specified below the 7. step.
9. Put the url into your browser and pick the server, where you want to invite him and click on "Next".

![image](https://user-images.githubusercontent.com/65062119/178161912-e3fc0bba-c067-4962-b13f-0826df9af99b.png)

10. Now, go back to the Developer portal and click on "Bot" and "Reset Token".

![image](https://user-images.githubusercontent.com/65062119/178161978-ab354af0-1e70-4235-979f-9e500df545e8.png)

11. Click on "Copy Token".
12. Go to the EpicChatPRO settings.yml.
13. Set the Discord.Enabled to "true" and replace the "BOT_TOKEN" in Token with your token, that you've copied, step 8..

![image](https://user-images.githubusercontent.com/65062119/178162044-8953193d-cca9-44c1-af9c-8e59a5303998.png)

14. Go to your Discord server, pick the channel where you want to send Minecraft/Discord chat, click right on it and click on "Copy ID".

![image](https://user-images.githubusercontent.com/65062119/178162091-c251b6be-367f-4ba6-aedb-11f4661c02b4.png)

(If you can't see Copy ID field, please, enable the Developer mode in the Settings)
![image](https://user-images.githubusercontent.com/65062119/179077131-3eba9925-bc31-438e-b8c0-62a3024cf0c3.png)

15. Replace the zeros in "Chat_Channel_ID" with your copied ID.

![image](https://user-images.githubusercontent.com/65062119/178162070-cd3113ce-f4b8-43eb-b46a-4897e3a0fd85.png)

16. Restart the server.

## DiscordSRV

If you want to use DiscordSRV instead of our system, keep Discord section -> Enabled: false. Fill out the DiscordSRV_Channel_ID with your Channel_ID (so basically where you want to send the message from Minecraft) and you can also configure the Discord_Format in this section, so what message will be sent to the Discord, if you want to.