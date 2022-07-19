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
      color-on: GREEN
      color-off: RED
      announcement-on: SERVER ON!
      announcement-off: SERVER OFF!
      mention-role:
        serverup:
          enabled: false
          role-id: ''
        serverdown:
          enabled: false
          role-id: ''
    autoupdate:
      enabled: false



Let's go over and explain some of the other values and the config in general.

The `discord` section is tied to the Discord bot/webhook in general, and the way it runs on the Discord server, these values are necessary for it to run and announce properly.

The `messages` section is tied to the announcement messages that the bot sends once the server turns on and/or off.

The `autoupdate` section has only the `enabled` value, if that value is set to "true" (without quotation marks) the plugin will automatically download any new version of the plugin upon release, if it's set to "false", it will simply inform you that there's an update available.

The `bot` section under the `discord` section is used for setting up a Discord bot, whilst the `webhook` section is used if you prefer using webhooks instead of bots. Both the `bot` and `webhook` have an `enabled` value, ONLY ONE SHOULD BE SET TO TRUE AT A TIME!

### If you are using a Discord bot, follow trough this:

If you've followed through the first two pages of the wiki, you already know what the `bot-token`, `server-id` and `channel-id` are for.

The `activity` value is the first part (activity) of the Discord bot's status, possible options are "PLAYING", "WATCHING" and "LISTENING", and it is case-sensitive! It is concatenated and connected to the `status` value, which is the second part of the status, and it will show what the bot is playing/watching/listening.

So, if the config file is set up with these values:
      
    activity: PLAYING
    status: 'Minecraft'

Than the bot's status will be: `Playing Minecraft`.

### If you are using webhooks instead of bots, follow trough this:

The `url` value contains the link of your webhook, you should have this set up by now if you've read trough the webhook part of the wiki.

The `username` value contains the name of your webhook, you can set this to anything you want, that will be the name of the "account" sending the announcement server up/down message.

The `avatar` value contains the URL/link of the image that your webhook will have upon sending the message.

### Messages

The `announcement-on` and `announcement-off` tell the plugin which messages the bot will send once the server turns off/on, these can be set to anything you want, in any language you want, feel free to put whatever you want that will tell your players when your server changes it's on/off status.

The `color-on` and `color-off` values tell the plugin which color the announcement embed should be, the possible values are: GREEN, BLUE, RED, YELLOW, PINK and MAGENTA.

The `mention-role` section is used for setting up whether you want a certain role on the server to be pinged once the server turns off or on, for this, you need to [get the role's ID.](https://www.paycord.biz/post/how-to-get-a-role-id-in-discord)

### That's it! That's everything that you need to know about setting up the plugin! After this, your bot should be fully configured and functional, and will announce changes in your server's status!