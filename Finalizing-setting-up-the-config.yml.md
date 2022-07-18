If you've followed trough the first and second part of the wiki, your bot should already be fully functional and should run and announce properly once you run the server, but there is still more stuff that we can configure. By now, your configuration file should look a little something like this:

    discord:
      bot:
        enabled: false
        token: ''
        server-id: ''
        channel-id: ''
        activity: PLAYING
        status: Minecraft
      webhook:
        enabled: false
        url: ''
        username: ''
        avatar: ''
    messages:
        announcement-on: SERVER ON!
        announcement-off: SERVER OFF!


Let's go over and explain some of the other values and the config in general.

The `discord` section is tied to the Discord bot/webhook in general, and the way it runs on the Discord server, these values are necessary for it to run and announce properly.

The `messages` section is tied to the announcement messages that the bot sends once the server turns on and/or off.

The `bot` section under the `discord` section is used for setting up a Discord bot, whilst the `webhook` section is used if you prefer using webhooks instead of bots.

If you've followed through the first two pages of the wiki, you already know what the `bot-token`, `server-id` and `channel-id` are for.

The `activity` value is the first part (activity) of the Discord bot's status, possible options are "PLAYING", "WATCHING" and "LISTENING", and it is case-sensitive! It is concatenated and connected to the `status` value, which is the second part of the status, and it will show what the bot is playing/watching/listening.

So, if the config file is set up with these values:
      
    activity: PLAYING
    status: 'Minecraft'

Than the bot's status will be: `Playing Minecraft`.

The `announcement-on` and `announcement-off` tell the plugin which messages the bot will send once the server turns off/on, these can be set to anything you want, in any language you want, feel free to put whatever you want that will tell your players when your server changes it's on/off status.

### That's it! That's everything that you need to know about setting up the plugin! After this, your bot should be fully configured and functional, and will announce changes in your server's status!