## Server setup

To use SimplePersist, simply add the following to your servers startup command.

`-servermod=@simplepersist`

When the server starts, you should see some INIT logging occur, as below.

```
"[SPP] | INFO | INIT Started"
"[SPP] | INFO | Setting up ProfileNamespace"
"[SPP] | INFO | Adding Event handlers"
"[SPP] | INFO | INIT Completed"
```

## Logging
SimplePersist uses built in logging to track information. There are three levels

- 1 = Error
- 2 = Information
- 3 = Debug

To enable Debug logging, use the following command in your Debug menu.
- `missionNamespace setvariable ["SPLogLevel", 3]`

Or you can add your preferred LogLevel to the missions initServer.sqf using the same command.
