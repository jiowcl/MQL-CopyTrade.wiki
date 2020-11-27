# Publisher Options for MT4/MT5

| Properties | Description |
| --- | --- |
| `Server`                  | Bind the Publisher server IP address |
| `ServerDelayMilliseconds` | Push the order to subscriber delay milliseconds |
| `ServerReal`              | Under real server |
| `AllowSymbols`            | Allow trading Symbols |

# Publisher Options for MT5

| Properties | Description |
| --- | --- |
| `AllowOrder`             | Allow Open a New Order |
| `AllowPendingOrder`      | Allow Open a New Pending Order |

# Example

Bind a IP address for MT4 login under Computer IP address `192.168.50.61`.

<pre>
Server = tcp://*:5559
</pre>

Copy Symbol `EURUSD`.

<pre>
AllowSymbols = EURUSD
</pre>

Copy Symbol `EURUSD` and `USDJPY`.

<pre>
AllowSymbols = EURUSD,USDJPY
</pre>

The Publishers do not need to log in with a trading password, just log in and using the investor password.