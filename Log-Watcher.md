# Log Watcher

Log Watcher is a daemon process that checks every line of your Profit Trailer logs.

When Log Watcher finds a line with 'ERROR' pattern, it will send you notification about that line.
<br>Alongside the error line, you see the following commands:
- /ignore - add the current error to ignore list, so you wont get notified. 
- /togglesom - toggle SOM mode
<br><br><br>![](https://github.com/tulihub/PT-MoonBot/blob/master/dir/logwatch.png)


To reset the ignore list, restart your bot or go to Bot Settings -> Reset Log Ignore