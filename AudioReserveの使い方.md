# 使い方
```C#
public static void AudioReserve(string speakerName, string contentText, Transform speakerObjTrans, float audioTime = 0.5f)
```

|引数|内容|
|-|-|
|speakerName|誰が音を出すのか、Playerだったりスライムなど|
|contentText|音の内容、攻撃やジャンプしてる音など|
|speakerObjTrans|音を出すオブジェクトのTransform|
|audioTime|音を出す時間|

## 説明
音が出そうな場面でDebug.Logの気分で書く。
どんな音を出すのかログが残ります。

## 書き方
```C#
void Start()
{
    AudioReserveManager.AudioReserve("Player", "攻撃", transform);
}

void Update()
{
    AudioReserveManager.AudioReserve("スライム", "ジャンプしてる音", transform);
}
```

# エラーが起きた場合
## SceneContextを使っていない
SceneContext(Zenjectのやつ)がシーン上に1つ以上存在しないとZenjectのエラーが出ます。

# AudioReserveとは
今までの音声周りの開発フローは
```
プランナーが必要なすべての音声を考える
↓
サウンド製作者がサウンドを作る
↓
各プログラマーが必要なデータを使用して実装
```
としており
* プランナーが必要な音を見落としてるかもしれない
* 必要なデータが来るまでプログラマーは音のプログラムを書けない
などの問題があったがこれらの問題を解決するのが`AudioReserve`

```
各プログラマーが音が出そうな部分にAudioReserveをDebug.Logを書く気分で書く
↓
想定される音声データ一覧のログデータが残る
↓
プランナーとサウンド製作者はそのログデータを見ながらサウンドを考える
↓
サウンドデータができ次第、各プログラマーは該当箇所を書き換える
```
このような開発フローになる