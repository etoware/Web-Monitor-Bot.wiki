### Creating a Discord Bot for [WebMonitor](https://www.etoware.com/web-monitor)
Before writing your bot, it is necessary to create a bot account via the Discord Applications Portal first.

1. Visit the [Discord Applications Portal](https://discord.com/developers/applications/).
2. Create a new application.
3. Give the application a name (this will be the bot's initial username).
4. On the left-hand side, under Settings, click Bot

![](https://github.com/etomoisoft/Docs/blob/main/imgs/intro-bot-settings.png)

5. Click on Add Bot.

![](https://github.com/etomoisoft/Docs/blob/main/imgs/intro-add-bot.png)

6. Confirm the popup.

7. (Optional) If this bot will be public, tick Public Bot.

![](https://github.com/etomoisoft/Docs/blob/main/imgs/intro-public-bot.png)

### Adding your bot to a server

Bots cannot use invite links; they must be explicitly invited through the OAuth2 flow.

1. Open your bot's application on the Discord Applications Portal.

2. On the left-hand side, under Settings, click OAuth2.

![](https://github.com/etomoisoft/Docs/blob/main/imgs/intro-oauth-settings.png)

3. Scroll down to OAuth2 URL Generator and under Scopes tick bot.

![](https://github.com/etomoisoft/Docs/blob/main/imgs/intro-scopes-bot.png)

4. Scroll down further to Bot Permissions and select the permissions that you wish to assign your bot with.

![](https://github.com/etomoisoft/Docs/blob/main/imgs/intro-bot-permissions.png)

5. Open the generated authorization URL in your browser.

![](https://github.com/etomoisoft/Docs/blob/main/imgs/intro-bot-url.png)

6. Select a server.

![](https://github.com/etomoisoft/Docs/blob/main/imgs/intro-bot-server.png)

7. Click Continue and then on Authorize.
8. Now you can copy bot token and paste it to Web Monitor Bot.

![](https://github.com/etomoisoft/Docs/blob/main/imgs/intro-token.png)


