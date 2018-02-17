
# Features

## Monitoring
**BTC Price** <br> Moonbot checks BTC (coinbase rate) price and monitors on a change according to the [monitor.btc.watch_rate](https://github.com/tulihub/moonbot/wiki/application.properties#others)

**PT health-check** <br> Monitors PT api and alert you if no response from PT, you can snooze the alerts once they are up.

**PT log watcher** <br> Watching PT log files for ERROR pattern and send you message with its details.

## Exchanges tracking
Set your [exchanges api keys](https://github.com/tulihub/moonbot/wiki/application.properties#exchanges-keys) to get extended report on your coins status and balances.

## Investment tracking
Track your profits from your initial investment, percentage and value. Use [this properties](https://github.com/tulihub/moonbot/wiki/application.properties#general) to set your initial values.

## Profit Trailer
* Summary views of your BAL, TCV, TPV, Profits, SOM\O modes.<br>
* Instant view of Sales, Pairs(including Pending and Watching) and DCAs.<br>
* Update Profit Trailer settings from everywhere.<br>
* Quick SOM button and command (/togglesom). <br>
* Restart Profit Trailer remotely! (BETA, /restartpt).<br>

## PT Feeder
* Update PT Feeder settings from everywhere.<br>

## Telegram Groups
* To share your sales\pairs\dcas in groups, just invite your bot to the group and use commands /pairs /dca /sales<br>
* To allow all group members full control of your bot - invite your bot to the group and use /allowban to allow and /bangroup to ban<br>