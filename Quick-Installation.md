Setup:

1. Download latest version from [here](https://github.com/tulihub/moonbot/releases) and unzip the files
2. Move moonbot folder near your Profit Trailer folder<br> ![folder structure example](https://github.com/tulihub/moonbot/blob/master/dir/f_e.png )
3. Set the following fields in application.properties file:
     * bot.user_id - your Telegram chat id. Can be found at [@MyTelegramID_bot](https://telegram.me/MyTelegramID_bot)
     * bot.token - create **new** telegram bot using [@BotFather](https://telegram.me/BotFather) and place your bot token here. [(GUIDE)](https://github.com/tulihub/PT-MoonBot/wiki/Create-Telegram-bot)
     * pt.server.api_token - set your PT api token, same value as you have in PT's application.properties
     * profit.trailer.directory.path - set your PT folder path, i.e "../ProfitTrailer"

4. Enter your telegram bot, press "Start"
5. Run: 
    * Windows: double click run-moonbot.bat and wait for > I'm UP! message
    * MacOs\Linux: run ./moonbot from terminal and wait for > I'm UP! message

Advanced configuration description can be found [here](https://github.com/tulihub/moonbot/wiki/application.properties).

Join our community for more support: <br>
Discord: https://discord.gg/aJ3Ryu7 <br> 