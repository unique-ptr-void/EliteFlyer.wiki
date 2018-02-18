# BitMEX WebSocket API
本家のドキュメントは[ここ](https://www.bitmex.com/app/wsAPI)にあります。
以下のようなURIに接続すると、メッセージが得られます。subscribeの部分を変更して各種情報を取得できます。orderBookで板を選択できますが、有効なのはorderBookL2やorderBook10のみで、その他は全ての板の情報が返ってきます。以下のメッセージの例では、冗長になるのでXBTUSDの部分以外は切り取っていますが、実際は全ての板の情報の配列が入っています。
```
wss://www.bitmex.com/realtime?subscribe=orderBookL2,orderBook:XBTUSD
```
## orderBookL2
完全なレベル 2 のオーダーブック
```JSON
{
    "action": "update", 
    "data": [
        {
            "id": 8798921750, 
            "side": "Sell", 
            "size": 51, 
            "symbol": "XBTUSD"
        }, 
        {
            "id": 8798921800, 
            "side": "Sell", 
            "size": 193420, 
            "symbol": "XBTUSD"
        }
    ], 
    "table": "orderBookL2"
}
```

## orderBook10
旧式な完全ブックプッシュを使用する上位 10 レベル。
orderBookL2より送信データは多くなります。 将来、orderBook10 はスロットル(抑制) される可能性があるため、レイテンシに敏感なアプリケーションでは orderBookL2 を使用してください。 
```JSON
{
    "action": "partial", 
    "attributes": 
    {
        "symbol": "sorted"
    }, 
    "data": [
    	{
            "asks": [
                [
                    10758, 
                    5000
                ], 
                [
                    10759, 
                    23758
                ]
            ], 
            "bids": [
                [
                    10753, 
                    471
                ], 
                [
                    10750, 
                    110483
                ]
            ], 
            "symbol": "XBTUSD", 
            "timestamp": "2018-02-18T14:24:16.033Z"
        }
    ], 
    "filter": {}, 
    "foreignKeys":
    {
        "symbol": "instrument"
    }, 
    "keys": [
        "symbol"
    ], 
    "table": "orderBook10", 
    "types": 
    {
        "asks": "", 
        "bids": "", 
        "symbol": "symbol", 
        "timestamp": "timestamp"
    }
}
```

## instrument
取引高やビッド/アスクなどの商品最新情報
```JSON
{
    "action": "partial", 
    "attributes": {}, 
    "data": [
        {      
            "askPrice": 10802.5, 
            "bankruptLimitDownPrice": null, 
            "bankruptLimitUpPrice": null, 
            "bidPrice": 10802, 
            "buyLeg": "", 
            "calcInterval": null, 
            "capped": false, 
            "closingTimestamp": "2018-02-18T16:00:00.000Z", 
            "deleverage": true, 
            "expiry": null, 
            "fairBasis": 0.78, 
            "fairBasisRate": 0.1095, 
            "fairMethod": "FundingRate", 
            "fairPrice": 10805.19, 
            "front": "2016-05-13T12:00:00.000Z", 
            "fundingBaseSymbol": ".XBTBON8H", 
            "fundingInterval": "2000-01-01T08:00:00.000Z", 
            "fundingPremiumSymbol": ".XBTUSDPI8H", 
            "fundingQuoteSymbol": ".USDBON8H", 
            "fundingRate": 0.0001, 
            "fundingTimestamp": "2018-02-18T20:00:00.000Z", 
            "hasLiquidity": true, 
            "highPrice": 11292, 
            "impactAskPrice": 10804.9703, 
            "impactBidPrice": 10801.469, 
            "impactMidPrice": 10803.25, 
            "indicativeFundingRate": 0.0001, 
            "indicativeSettlePrice": 10804.41, 
            "indicativeTaxRate": 0, 
            "initMargin": 0.01, 
            "insuranceFee": 0, 
            "inverseLeg": "", 
            "isInverse": true, 
            "isQuanto": false, 
            "lastChangePcnt": 0.0102, 
            "lastPrice": 10802, 
            "lastPriceProtected": 10802, 
            "lastTickDirection": "ZeroMinusTick", 
            "limit": null, 
            "limitDownPrice": null, 
            "limitUpPrice": null, 
            "listing": "2016-05-13T12:00:00.000Z", 
            "lotSize": 1, 
            "lowPrice": 10174, 
            "maintMargin": 0.005, 
            "makerFee": -0.00025, 
            "markMethod": "FairPrice", 
            "markPrice": 10805.19, 
            "maxOrderQty": 10000000, 
            "maxPrice": 1000000, 
            "midPrice": 10802.25, 
            "multiplier": -100000000, 
            "openInterest": 310421529, 
            "openValue": 2872951250895, 
            "openingTimestamp": "2018-02-18T14:00:00.000Z", 
            "positionCurrency": "USD", 
            "prevClosePrice": 10638.56, 
            "prevPrice24h": 10692.5, 
            "prevTotalTurnover": 3083089479914096, 
            "prevTotalVolume": 209366102733, 
            "publishInterval": null, 
            "publishTime": null, 
            "quoteCurrency": "USD", 
            "quoteToSettleMultiplier": null, 
            "rebalanceInterval": null, 
            "rebalanceTimestamp": null, 
            "reference": "BMEX", 
            "referenceSymbol": ".BXBT", 
            "relistInterval": null, 
            "riskLimit": 20000000000, 
            "riskStep": 10000000000, 
            "rootSymbol": "XBT", 
            "sellLeg": "", 
            "sessionInterval": "2000-01-01T02:00:00.000Z", 
            "settlCurrency": "XBt", 
            "settle": null, 
            "settledPrice": null, 
            "settlementFee": 0, 
            "state": "Open", 
            "symbol": "XBTUSD", 
            "takerFee": 0.00075, 
            "taxed": true, 
            "tickSize": 0.5, 
            "timestamp": "2018-02-18T14:12:23.622Z", 
            "totalTurnover": 3083326356554387, 
            "totalVolume": 209391695710, 
            "turnover": 236876640291, 
            "turnover24h": 26258844516290, 
            "typ": "FFWCSX", 
            "underlying": "XBT", 
            "underlyingSymbol": "XBT=", 
            "underlyingToPositionMultiplier": null, 
            "underlyingToSettleMultiplier": -100000000, 
            "volume": 25592977, 
            "volume24h": 2821244359, 
            "vwap": 10744.6008
        }
    ]
}
```

## quote
ブックの上位レベル
```JSON
{
    "action": "partial", 
    "attributes": {
        "symbol": "grouped", 
        "timestamp": "sorted"
    }, 
    "data": [
        {
            "askPrice": 10823, 
            "askSize": 179248, 
            "bidPrice": 10821, 
            "bidSize": 2139, 
            "symbol": "XBTUSD", 
            "timestamp": "2018-02-18T14:33:45.898Z"
        }
    ], 
    "filter": {}, 
    "foreignKeys": {
        "symbol": "instrument"
    }, 
    "keys": [], 
    "table": "quote", 
    "types": {
        "askPrice": "float", 
        "askSize": "long", 
        "bidPrice": "float", 
        "bidSize": "long", 
        "symbol": "symbol", 
        "timestamp": "timestamp"
    }
}
```

## trade
```JSON
{
    "action": "partial", 
    "attributes": {
        "symbol": "grouped", 
        "timestamp": "sorted"
    }, 
    "data": [
        {
            "foreignNotional": 5000, 
            "grossValue": 46400000, 
            "homeNotional": 0.464, 
            "price": 10775.5, 
            "side": "Buy", 
            "size": 5000, 
            "symbol": "XBTUSD", 
            "tickDirection": "ZeroPlusTick", 
            "timestamp": "2018-02-18T14:43:35.252Z", 
            "trdMatchID": "b9692bba-13a9-9d18-f924-6ad140d25c92"
        }
    ], 
    "filter": {}, 
    "foreignKeys": {
        "side": "side", 
        "symbol": "instrument"
    }, 
    "keys": [], 
    "table": "trade", 
    "types": {
        "foreignNotional": "float", 
        "grossValue": "long", 
        "homeNotional": "float", 
        "price": "float", 
        "side": "symbol", 
        "size": "long", 
        "symbol": "symbol", 
        "tickDirection": "symbol", 
        "timestamp": "timestamp", 
        "trdMatchID": "guid"
    }
}
```