## URI
```
wss://lightning.bitflyer.jp/signalr/connect?transport=webSockets
&clientProtocol=1.5
&account_id=BF**-****-****-**
&token=*********************
&products=FX_BTC_JPY%2Cheartbeat
&connectionToken=************************************************
&connectionData=%5B%7B%22name%22%3A%22bfexhub%22%7D%5D
&tid=1
```
## デコードしたURI
```
wss://lightning.bitflyer.jp/signalr/connect?transport=webSockets
&clientProtocol=1.5
&account_id=BF**-****-****-**
&token=*********************
&products=FX_BTC_JPY,heartbeat
&connectionToken=************************************************
&connectionData=[{"name":"bfexhub"}]
&tid=1
```
## チャットメッセージ
```JSON
{
    "C": "s-0,16A5CAC95", 
    "M": [
        {
            "A": [
                "ち〇こいじり虫", 
                "SFD痛いｗｗｗ", 
                "", 
                13120433, 
                "MAIN_JP"
            ], 
            "H": "BFEXHub", 
            "M": "addNewMessageToPage"
        }
    ]
}
```
## ティッカーメッセージ
```JSON
{
    "C": "s-0,16A5CAB3D", 
    "M": [
        {
            "A": [
                [
                    {
                        "bd": {
                            "a": [
                                {
                                    "p": 1300872.0, 
                                    "s": 1.003
                                }, 
                                {
                                    "p": 1300000.0, 
                                    "s": 17.1845157
                                }
                            ], 
                            "b": [
                                {
                                    "p": 1196342.0, 
                                    "s": 0.02
                                }
                            ], 
                            "mp": 1299973.0
                        }, 
                        "pc": "FX_BTC_JPY", 
                        "ti": 9068969, 
                        "tk": {
                            "LTP": 1300000.0, 
                            "ba": 1300000.0, 
                            "bas": 17.1845157, 
                            "bb": 1299946.0, 
                            "bbs": 0.5, 
                            "he": "BUSY", 
                            "mav": 0.0, 
                            "mbv": 0.0, 
                            "tad": 6345.30355804, 
                            "tbd": 7469.13063669, 
                            "tis": "BUY", 
                            "ts": "OPEN", 
                            "tv": 0.1, 
                            "v": 226976.68268869
                        }, 
                        "ts": "2018-02-19T12:22:43.9467275Z", 
                        "tt": "UPDATE"
                    }, 
                    {
                        "bd": {
                            "a": [], 
                            "b": [
                                {
                                    "p": 1299113.0, 
                                    "s": 0.0
                                }
                            ], 
                            "mp": 1299973.0
                        }, 
                        "pc": "FX_BTC_JPY", 
                        "ti": 9068970, 
                        "tk": {
                            "LTP": 1300000.0, 
                            "ba": 1300000.0, 
                            "bas": 17.1845157, 
                            "bb": 1299946.0, 
                            "bbs": 0.5, 
                            "he": "BUSY", 
                            "mav": 0.0, 
                            "mbv": 0.0, 
                            "tad": 6345.30355804, 
                            "tbd": 7469.12063669, 
                            "tis": null, 
                            "ts": "OPEN", 
                            "tv": 0.0, 
                            "v": 226976.48268869
                        }, 
                        "ts": "2018-02-19T12:22:44.0872153Z", 
                        "tt": "UPDATE"
                    }
                ]
            ], 
            "H": "BFEXHub", 
            "M": "ReceiveTickers"
        }
    ]
}
```