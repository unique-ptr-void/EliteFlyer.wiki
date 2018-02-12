# エリートフライヤー
## 概要
エリートフライヤーは、BOT制作を効率化するために開発されたソフトウェアです。バックテストと運用を全く同じソースコードで行うことができ、ボタン1つでバックテストと運用を行き来できます。これにより、時間を短縮した円滑なBOT制作が可能です。無料で使用できます。

## 寄付
bitWireでdragon88spirit@gmail.comに恵んでください。
金がありません。
恵んでくれないと鬱病になってしまします。
そうしたらエリートフライヤーの管理もできなくなってしまいます(脅迫w)
(bitWireはbitFlyerで他口座に手数料無料&即時送金するサービスです)

## ダウンロード
[ここ](https://note.mu/unique_ptr/n/n891e5e2677b2)で利用規約に同意した上でダウンロードしてください。

## サポート
不具合などありましたらTwitterにて、エリートフライヤーに関するツイートにリプライしてください。

## 準備
1. "Microsoft .NET Framework 4.6.2.exe"をインストールしてください。 
2. "BitFlyerApi.txt"ファイルの1行目にbitFlyerのAPI-Key、2行目にAPI-Secretを入力してください。
(バックテストのみならAPIの登録は不要です。)

## 使用方法
![](https://pbs.twimg.com/media/DVsA1YLUMAAuGI-.jpg)
* 画面右半分のテキストボックスに、ロジックを定義した関数をC#で入力しCompileボタンを押すと、メモリ上にコンパイルされます。さらに、Applyボタンを押すと、ソースコードで定義した関数に1秒ごとの約定等のデータを引数として与えて実行し、画面左半分のチャート上に、関数内で指定した情報をプロットします。定義する関数では、指値の情報の配列を戻り値としていて、引数として与えられた情報を元に、指値の情報を作成する処理を記述するようになっています。

* 画面のAnalysisタブでは、bitFlyerがサービスを開始してからの全期間の約定データを使用してバックテストができます。Investmentタブでは、bitFlyer APIを用いて、BOTを稼働させることができます。両者の違いは、約定等のデータの供給のさせ方だけであり、一度ロジックの関数を定義するだけで、両者を実行することができます。

* 定義する関数内に引数として与えられる情報は次です。約定履歴(Price, Side, Date)、建玉のポジション、板の状態(NORMAL, BUSY等)、現在の利益。これらの情報を、予め用意してあるライブラリを活用して加工し、発注する指値を決定できます。用意したライブラリは次です。約定履歴からの任意の区切りでの足(OHLC, 売りボリューム, 買いボリューム、平均足)の作成、OHLCからのテクニカル指標の作成(TA-Libにあるものが使用可能)、最大・最小・平均・標準偏差といった数学関数。

* 定義する関数内ではチャートにプロットする情報を指定できます。線とマーク(円, バツ, 正方形)がプロットできます。また、チャートの領域を複数に分割したり、関数内部の変数が表示できます。これにより、テクニカル指標や自作のインジゲータが表示できます。また、標準では、利益・ポジション・ASK・BID・指値の発注地点・指値の約定地点を表示するようになっています。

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

enum Shape
{
    Rectangle, Triangle, Circle, Cross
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
### ClassScope
ここでは変数の定義や関数の定義が行えます。変数の値はStopするまで維持されます。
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