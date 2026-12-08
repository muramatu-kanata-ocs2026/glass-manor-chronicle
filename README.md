# 雨夜の硝子館

**〜 紅い鐘と四つの密室 〜**

嵐の山荘に招かれた探偵・蒼井朔と助手・白瀬栞が、四つの謎を解き明かすブラウザ向け推理アドベンチャーです。密室殺人、青い毒、地下収蔵庫、10年前の放火――選択と証拠の集め方によって、結末が変わります。

## プレイ

- GitHub Pages: https://muramatu-kanata-ocs2026.github.io/glass-manor-chronicle/
- リポジトリ: https://github.com/muramatu-kanata-ocs2026/glass-manor-chronicle

## 特徴

- 序章＋全3章＋終章の長編シナリオ
- 15種類の証拠、容疑者の証言、人物ファイル、事件年表
- 証拠を提示して進める推理対決と洞察力ゲージ
- 通常・驚き・真剣・焦り・崩壊のキャラクター表情演出
- 水彩風の背景、雨・雷・鐘・効果音、動的なBGM
- 証拠品ギャラリー、会話バックログ、チャプター選択
- 3スロット手動セーブ、オートセーブ、AUTO再生
- TRUE / NORMAL / BAD のマルチエンディング

## 公開方法

GitHub Pages を有効にすると、リポジトリ直下の `index.html` が公開URLとして利用できます。

1. GitHub リポジトリの **Settings** を開く
2. **Pages** を選択
3. **Source** で `Deploy from a branch` を選択
4. Branch を `main`、Folder を `/ (root)` に設定
5. **Save** を押す

保存後、数分で上記のURLからプレイできます。

## ローカルでの起動

この作品はビルド不要の静的HTMLです。

```bash
git clone https://github.com/muramatu-kanata-ocs2026/glass-manor-chronicle.git
cd glass-manor-chronicle
```

VS Code の Live Server 拡張機能で `index.html` を開くか、次のコマンドで簡易サーバーを起動できます。

```bash
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000/` を開いてください。

## ファイル構成

```text
index.html            ゲーム画面と各種モーダル
css/style.css         水彩ミステリーUIと演出
js/assets.js          画像の読み込み、表情差分、フォールバック
js/audio.js           Web Audio APIによるBGM・雨・鐘・効果音
js/data.js            シナリオ、証拠、証言、人物、推理対決、年表
js/engine.js          ノベル進行、探索、セーブ、ギャラリー制御
assets/images/        背景とキャラクター画像
```
