## URI
```
wss://lightning.bitflyer.jp/signalr/connect
```
## Query String Parameters
```
transport:webSockets
groupsToken:**********************************
messageId:s-0,16A60100D
clientProtocol:1.5
account_id:BF10-8592-9354-63
token:****************************
products:FX_BTC_JPY,heartbeat
connectionToken:************************
connectionData:[{"name":"bfexhub"}]
tid:8
```
## Request Headers
```
Accept-Encoding:gzip, deflate, br
Accept-Language:ja,en-US;q=0.9,en;q=0.8
Cache-Control:no-cache
Connection:Upgrade
Host:lightning.bitflyer.jp
Origin:https://lightning.bitflyer.jp
Pragma:no-cache
Sec-WebSocket-Extensions:permessage-deflate; client_max_window_bits
Sec-WebSocket-Key:***************==
Sec-WebSocket-Version:13
Upgrade:websocket
User-Agent:Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/63.0.3239.132 Safari/537.36
Cookie:
visid_incap_502904=****************************************************************;
ai_user=Z4XGe|2017-09-16T09:45:53.047Z;
visid_incap_471748=****************************************************************;
__cfduid=********************************;
visid_incap_259540=****************************************************************;
region=JP;
_ga=GA1.2.96876300.1505555153;
_ga=GA1.3.96876300.1505555153;
_tdim=******-****-****-****-**********;
important_notice_1=true;
visid_incap_466010=****************************************************************;
important_notice_2=true;
important_notice_3=true;
important_notice_4=true;
_gid=GA1.3.1863002037.1518422514;
_gid=GA1.2.1863002037.1518422514;
language=ja-JP;
__RequestVerificationToken=****************************************************************;
ASP.NET_SessionId=****************;
history_id=******-****-****-****-***********;
api_session=****************************;
ai_session=*****|**************|************.***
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