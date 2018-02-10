# エリートフライヤーの使い方

## 寄付
寄付してくださると嬉しいです。
* BTC:1Fp6U1ffUcwpahArB6XnQFhbwMR8qF5Gwr
* ETH:0xC809C22628C6d1d43A145737d1481E6476BC83C1
* BCH:qz38nhav3y820ekrtjzhr8mgauura9h46sr5rln5zn

## ダウンロード
[ここ](https://note.mu/unique_ptr/n/n891e5e2677b2)で利用規約に同意した上でダウンロードしてください。

## 準備
1. "Microsoft .NET Framework 4.6.2.exe"をインストールしてください。 
2. "BitFlyerApi.txt"ファイルの1行目にbitFlyerのAPI-Key、2行目にAPI-Secretを入力してください。

## ロジック作成
クラスはそれぞれ以下のように定義されています。
```C#
enum OrderType
{
    MARKET,
    LIMIT
}

// 取り引き情報
// LimitとありますがMarketもできます。
class LimitOrder
{
    // trueで買い、falseで売り
    public bool Side;
    // 指値の場合は指定してください。
    public double Price;
    // 取り引き数量(BTC)
    public double Size;
    // 指値が無効になるまでの時間(分)
    public int MinuteToExpire;
    // 注文時刻、Info.Dateを代入してください。
    public DateTime OrderDate;
    // 注文の種類
    public OrderType OrderType;
    // trueを指定すると取り引きする代わりに全ての注文をキャンセルします。
    // trueを指定する場合は他のパラメータは指定しないでください。
    public bool CancelAllOrders;
}

class TradeInfo
{
    // 現在時刻
    public DateTime Date;
    // 資産情報
    public AssetRecord Asset;
    // 約定データ
    public List<Ticker> Tickers;
    // 板の状態
    public BoardState BoardState;
}

struct AssetRecord
{
    // 更新された日時
    public DateTime Timestamp;
    // ポジション(空売りだとマイナス, BTC)
    public double Position;
    // 現在の利益額(JPY)
    public double Profit;
    // 累計取り引き数量(BTC)
    public double TotalBuySize;
    public double TotalSellSize;
    // 累計取り引き金額(JPY)
    public double TotalBuyPrice;
    public double TotalSellPrice;
}

class BoardState
{
    public string Health;
    public string State;
}

class Ticker
{
    // 取り引き日時
    public DateTime Timestamp;
    // 価格(JPY)
    public double Price;
    // 数量(BTC)
    public double Size;
    // trueでTakerが買い, falseでTakerが売り
    public bool SideBool;
}

enum MarkerType
{
    BuyOrder, SellOrder, BuyExecuted, SellExecuted, Expired
}

enum LineType
{
   Ask, Bid, Profit, Position
}

class ChartData
{
    // チャート領域を作成する
    public void AddArea(double Height);

    // ポイントシリーズを作成する
    // @YAxisIndex 何番目のチャート領域に追加するか
    // @Type 指定すると所定の情報が自動でプロットされます。
    // AddPointValueでプロットする情報を自ら指定したいときは、nullを指定してください。
    public void AddPointSeries(string Title, Color Color, Shape Shape, int YAxisIndex, MarkerType? Type);

    // ラインシリーズを作成する
    // @YAxisIndex 何番目のチャート領域に追加するか
    // @Type 指定すると所定の情報が自動でプロットされます。
    // AddLineValueでプロットする情報を自ら指定したいときは、nullを指定してください。
    public void AddLineSeries(string Title, Color Color, int YAxisIndex, LineType? Type);

    // ポイントシリーズに値を追加する
    public void AddPointValue(string SeriesTitle, DateTime Date, double Value);

    // ラインシリーズに値を追加する
    public void AddLineValue(string SeriesTitle, DateTime Date, double Value);
}
```
### Initialize
Initializeタブでは、初期化処理を記入します。
ChartDataのAddAreaやAddPointSeries、AddLineSeriesはここで行ってください。
以下の変数が使用できます
```C#
ChartData Chart;
```
### Trade
Tradeタブでは取り引きをする処理を記入します。
戻り値としてLimitOrder[]を返してください。
戻り値にnullを指定すると何も取り引きしません。
以下の変数が使用できます。
```C#
TradeInfo Info;
ChartData Chart;
```

## C#プログラミング講座
### 配列基礎
C#には配列らしきものが3つあります。
#### List<T>
* Add関数で後から要素を追加できます。
* []演算子でインデックスで参照できます。
* Countプロパティで要素数が分かります。
#### T[]
* []演算子でインデックスで参照できます。
* Lenghtプロパティで要素数が分かります。
#### IEnumerable<T>
* List<T>やT[]の基底クラスです。
* IEnumerable<T>でできることは、List<T>でもT[]でもできます。
* Count関数(注:プロパティではありません)で要素数が参照できます。

### 配列操作
#### 配列から特定のパラメータを抽出
```C#
IEnumerable<Ticker> Tickers;
Tickers.Select(x => x.Price)
// =IEnumerable<double>
```
#### 配列で条件を満たした要素を抽出
```C#
IEnumerable<Ticker> Tickers;
Tickers.Where(x => x.SideBool)
// =IEnumerable<Ticker>
```
#### 配列の数学関数
```C#
IEnumerable<double> Prices;
Prices.Sum(); // 合計
Prices.Averahe(); // 平均
Prices.Min(); // 最小
Prices.Max(); // 最大
Prices.StandardDeviation(); // 標準偏差
```
### 配列応用
```C#
// 買いの価格の平均
Info.Tickers.Where(x => x.SideBool).Select(x => x.Price).Average();
// 価格の中央の40%の平均値		
var Prices = Info.Tickers.Select(x => x.Price);
var Max = Prices.Max(); 
var Min = Prices.Min(); 
var Range = Max - Min;
Prices.Where(x => x < Max - Range * 0.3 &&  x > Min + Range * 0.3).Average();
```