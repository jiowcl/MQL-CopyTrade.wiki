# Subscriber Options for MT4/MT5

| Properties | Default Value | Description |
| --- | --- | --- |
| `Server`                  | tcp://localhost:5559 | Subscribe the Publisher server IP address |
| `ServerDelayMilliseconds` | 300 | Subscriber from Publisher delay milliseconds |
| `ServerReal`              | false | Under real server |
| `SignalAccount`           | | Subscribe the Publisher MT4/5 account |
| `MinLots`                 | 0.00 | Limit the minimum lots |
| `MaxLots`                 | 0.00 | Limit the maximum lots |
| `PercentLots`             | 100 | Lots Percent from Publisher lots |
| `Slippage`                | 3 | Order Slippage |
| `AllowOpenTrade`          | true | Allow open a new order |
| `AllowCloseTrade`         | true | Allow close a order |
| `AllowModifyTrade`        | true | Allow modify a order |
| `AllowSymbols`            | | Allow trading Symbols |
| `InvertOrder`             | false | Invert original orders |
| `MinFreeMargin`           | 0.00 | Minimum free margin to open a new order |
| `SymbolPrefixAdjust`      | | Adjust the Symbol Name between A broker and B broker |
| `DebugOutput`             | true | Debug Output Message |

# Subscriber Options for MT5

| Properties | Default Value | Description |
| --- | --- | --- |
| `Deviation`               | 10 | Order Deviation |
| `Magic`                   | 168168168 | Order Magic |
| `AllowMaxOrders`          | | Allow Max Open Orders (Default is no limit) |
| `AllowMaxPendingOrders`   | | Allow Max Open Pending Orders (Default is no limit) |

# Example

Subscribe the order from Computer IP address `192.168.50.61`.

<pre>
Server = tcp://192.168.50.61:5559
</pre>

Execute on real account.

<pre>
ServerReal = true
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