# RobotTanuki の開発手順

- 1 PR は 1 目的に絞る。探索・評価の変更とリファクタリングは分け、検証した SHA、コマンド、結果、未検証項目と理由を PR に記す。
- 依存の向きは `Program → Usi → Engine → Search → Evaluation → Domain`。循環を作らず、Domain は他レイヤーに依存させない。USI 文字列の解析・整形は Usi に閉じ、Engine は C# の API で盤面・対局状態を管理する。

## 検証

.NET 11 SDK を使用し、以下はすべて [RobotTanuki/](RobotTanuki/README.md) で実行する。CI と同じ確認手順は次のとおり。

```bash
dotnet restore
dotnet build --no-restore
dotnet format ../RobotTanuki.sln --verify-no-changes
dotnet test ../RobotTanuki.sln
```

- 内部処理のテストは `../RobotTanuki.Tests/`（xUnit）に置く。置換表を共有する探索テストは `SearcherTests` にまとめる。
- USI・指し手生成・探索・評価に影響する変更では `./scripts/verify.sh` を実行する。ビルド・整形確認・xUnit に加え、USI 応答、合法手数、千日手などの既知局面の挙動を確認する。
- テストが失敗したら原因を調べ、通すためだけにテストや期待値を変えず、仕様変更で期待値を変える場合は理由を PR に記す。

## 探索・評価の比較

変更版と基準版の SHA を固定し、同一環境・同一局面・同一の時間設定と USI オプションで `bestmove` と `info` の深さ・ノード数・経過時間を比較する。ノード数は同じ深さで比較する。

自己対局はコミット済みのローカルブランチを変更版、基準版の順に指定する。次は現在の変更ブランチとローカルの main を比べる例。

```bash
docker build -t robottanuki-selfplay scripts/selfplay
docker run --rm -it -v "$(git rev-parse --show-toplevel)":/repo:ro robottanuki-selfplay "$(git branch --show-current)" main --games 2 --byoyomi 1000 --seed 1
```

シード・秒読み・並列数を揃え、同一開始局面で先後を入れ替えるため偶数局にする。勝敗・棋譜・各エンジンの秒読み超過回数を記録する。 例の2局は動作確認に限り、棋力向上の統計的根拠にはならないため、棋力・探索速度・合法手生成や時間制御の正しさは別々に検証する。
