# Subscriber Options for MT4/MT5

| Properties | Description |
| --- | --- |
| `Server`                  | Subscribe the Publisher server IP address |
| `ServerDelayMilliseconds` | Subscriber from Publisher delay milliseconds |
| `ServerReal`              | Under real server |
| `SignalAccount`           | Subscribe the Publisher MT4 account |
| `MinLots`                 | Limit the minimum lots |
| `MaxLots`                 | Limit the maximum lots |
| `PercentLots`             | Lots Percent from Publisher lots |
| `Slippage`                | Order Slippage |
| `AllowOpenTrade`          | Allow open a new order |
| `AllowCloseTrade`         | Allow close a order |
| `AllowModifyTrade`        | Allow modify a order |
| `AllowSymbols`            | Allow trading Symbols |
| `InvertOrder`             | Invert original orders |
| `MinFreeMargin`           | Minimum free margin to open a new order |
| `SymbolPrefixAdjust`      | Adjust the Symbol Name between A broker and B broker |

# Subscriber Options for MT5

| Properties | Description |
| --- | --- |
| `Deviation`               | Order Deviation |
| `Magic`                   | Order Magic |
| `AllowMaxOrders`          | Allow Max Open Orders (Default is no limit) |
| `AllowMaxPendingOrders`   | Allow Max Open Pending Orders (Default is no limit) |

# Example

Subscribe the order from Computer IP address `192.168.50.61`.

<pre>
Server = tcp://192.168.50.61:5559
</pre>

Copy Symbol `EURUSD` from Publisher.

<pre>
AllowSymbols = EURUSD
</pre>

Copy Symbol `EURUSD` and `USDJPY` from Publisher.

<pre>
AllowSymbols = EURUSD,USDJPY
</pre>

Adjust Symbol Prefix from Publisher, copy the order `EURUSDq` as `EURUSDx`.

<pre>
SymbolPrefixAdjust = q=x
</pre>

Invert original orders, copy the order `Buy EURUSD` as `Sell EURUSD`.

<pre>
InvertOrder = true
</pre>

# Development

Subscriber [examples](https://github.com/jiowcl/MQL-CopyTrade/tree/master/Example)