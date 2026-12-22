# LAST NAME

ゲーム制作・プログラム　-GAME_RABO-

`site/index.html` がゲーム本体です。同じフォルダに画像、音源、クレジット、公開バージョンを置いています。

## GitHub Pages

この配布フォルダの中身をリポジトリの `main` に入れます。GitHub の **Settings → Pages → Source** を **GitHub Actions** にすると、ワークフローが公開を担当します。

## ゲーム更新と公開

- 初回は `site/version.json` の `revision` が `0` の版を公開します。
- 次のゲーム更新から、制作側の `work/release-version.json` の `version` を上げ、`revision` を1ずつ増やします。制作側で `node work/sync-quality-runtime.cjs` と `python work/build-standalone-game.py --pages` を実行して配布フォルダを生成します。
- `revision` が `3`、`6`、`9` の版で公開サイトを更新します。間の版は単体HTMLで検証できます。
- 公開されたゲームの版はタイトル右下、配信データでは `version.json` から確認できます。
- 公開するたびに、バージョンとプレイ用URLを案内します。URLが前回と同じ場合も掲載します。GitHub Actions の各公開結果にもURLが表示されます。

## 音楽・効果音

- BGMは [Tak_mfk](https://zalsoba.booth.pm/) と [PeriTune「Snowy_Village2」](https://peritune.com/blog/2021/01/08/snowy_village2/) の作品です。Snowy_Village2 は [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) で、ゲーム内でループと音量調整を行います。
- 効果音は [効果音ラボ](https://soundeffect-lab.info/agreement/) の素材をゲーム内の演出と操作音に使用しています。
