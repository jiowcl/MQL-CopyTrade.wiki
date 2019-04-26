# Publisher Optins for MT4

| Properties | Description |
| --- | --- |
| `Server`                  | Bind the Publisher server IP address |
| `ServerDelayMilliseconds` | Push the order to subscriber delay milliseconds |
| `ServerReal`              | Under real server |
| `AllowSymbols`            | Allow trading Symbols |

# Example

Only copy Symbol `EURUSD`.

<pre>
AllowSymbols = EURUSD
</pre>

Copy Symbol `EURUSD` and `USDJPY`.

<pre>
AllowSymbols = EURUSD,USDJPY
</pre>