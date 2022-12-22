This wiki page will describe how to create and setup webhook notifications on both Discord and Slack.

* **[Discord](#discord)**
* **[Slack](#slack)**

## Discord

1. Edit the text channel you want notifications in
2. Click "Integrations"
3. Click "Webhooks"
4. Click "New Webhook"
5. You can give the webhook any profile picture and any name
6. Click "Copy Webhook URL" (don't share this URL!)
7. Paste the URL into the "URL" field when editing or creating a webhook in Tsundoku

<details>
<summary>Picture Guide</summary>

![Edit Channel](https://user-images.githubusercontent.com/1884865/209052853-78c699b3-2f4e-4b23-befc-e64b3d714f23.png)

![Edit Integrations](https://user-images.githubusercontent.com/1884865/209052919-2701f830-37e0-4044-9a1a-dbcdc7e53da3.png)

![New Webhook](https://user-images.githubusercontent.com/1884865/209053007-b05c97b1-1bd7-43ad-a37c-475e02dc2308.png)

![Pasting URL](https://user-images.githubusercontent.com/1884865/209053404-3ffa052c-54e7-4343-a130-1d8811a9b9f0.png)

![Example Message](https://user-images.githubusercontent.com/1884865/209052798-3818ad0c-af3e-441a-b5c1-e189161807d2.png)

</details>

## Slack

**YAML Manifest for a new Slack app**

```yaml
display_information:
  name: Tsundoku
  description: Notifications for the Tsundoku app.
  background_color: "#F4DC26"
settings:
  socket_mode_enabled: false
features:
  bot_user:
    display_name: Tsundoku
oauth_config:
  scopes:
    bot:
      - chat:write
      - chat:write.public
```

1. Navigate to [your Slack apps](https://api.slack.com/apps)
2. Click "Create New App"
3. Click "From an app manifest"
4. Select your Workspace
5. Copy and paste the configuration from above into the text box
6. Click "Next"
7. Click "Create"
8. Click "Incoming Webhooks"
9. Enable Incoming Webhooks with the switch in the top right
10. Click "Add New Webhook to Workspace" at the bottom
11. Select the channel for your notifications, then click "Allow"
12. Click "Copy" to copy the new webhook's URL
13. Paste the URL into the "URL" field when editing or creating a webhook in Tsundoku

<details>
<summary>Picture Guide</summary>

![Create new app](https://user-images.githubusercontent.com/1884865/209054815-2217e1a1-3de8-43ee-9551-196d8ab75c80.png)

![Pasting manifest](https://user-images.githubusercontent.com/1884865/209055017-597f92a9-92f9-430d-8ffc-c01accc5ccd3.png)

![Incoming Webhooks](https://user-images.githubusercontent.com/1884865/209055130-76b4a549-e811-44ca-8392-c644e7f71009.png)

![Add new webhook](https://user-images.githubusercontent.com/1884865/209055250-2f00696d-b23e-42b6-bf4f-1aa05c1605b1.png)

![Channel selection](https://user-images.githubusercontent.com/1884865/209055310-eeb41a43-5d9e-45e0-99bd-2a310954f21d.png)

![Copy webhook URL](https://user-images.githubusercontent.com/1884865/209055444-a4460b21-b8b0-41b9-b920-d6c2caf21354.png)

![URL in Tsundoku](https://user-images.githubusercontent.com/1884865/209055574-962cd72a-4a5c-49e7-a7ab-50c7dc5c2e67.png)

![Example Message](https://user-images.githubusercontent.com/1884865/209055635-b1a95214-d804-44eb-93d2-ce444cdc17c6.png)

</details>