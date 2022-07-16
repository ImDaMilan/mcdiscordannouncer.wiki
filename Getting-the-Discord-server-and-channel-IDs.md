To get your server's server and channel ID, you'll need to have developer mode enabled on your Discord account.
To enable it, follow [this quick tutorial.](https://www.howtogeek.com/714348/how-to-enable-or-disable-developer-mode-on-discord/)

After you've done that, right-click your server's icon in the server list, and select the "Copy ID" option, and put it under the server-id value in the config.yml file.

And finally, do the same for the channel by right-clicking the channel name in the channel list and putting it as a value to the channel-id in the configuration file.

After following through the first page and this page of the wiki, your config.yml should now have these values:

`bot-token: 'your-bot-token'`

`server-id: 'your-server-id'`

`channel-id: 'your-channel-id'`

Which should all be under the `discord:` section.