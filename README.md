# KIT map — 紹介ページ

<img src="readme/top.jpg" alt="紹介ページの最初の画面。KIT map の大きな文字と、道案内を映したスマホ" width="100%">

金沢工業大学 扇が丘キャンパスの案内アプリ **KIT map** の紹介ページです。

| 紹介ページ | アプリ本体 |
|---|---|
| <https://kit-map-promotion.pages.dev/> | <https://kit-map.vercel.app/> |

---

## ページの流れ

| ① 表紙（上の画像） → ② CM（60秒） | ③ できること |
|---|---|
| <img src="readme/cm.jpg" alt="CMの枠と再生ボタン" width="100%"> | <img src="readme/cards.jpg" alt="できること6つのカード" width="100%"> |
| 表紙は K・I・T が落ちてきて、ピンが降りる。CM は押すと流れる（音あり） | 道案内・中を通る／通らない・お気に入り・呼び方の付け替え・施設をさがす・日本語／English |

| ④ 使い方 | ⑤ しめくくり |
|---|---|
| <img src="readme/steps.jpg" alt="使い方3つの手順と？の説明" width="100%"> | <img src="readme/close.jpg" alt="紺の帯と金のピン" width="100%"> |
| ひらく → 押す → 歩く | 「地図をひらく」へ |

<table><tr>
<td width="200"><img src="readme/mobile.jpg" alt="スマホで開いたときの最初の画面" width="200"></td>
<td><b>スマホで見たとき</b><br>縦に並び、横にはみ出しません。</td>
</tr></table>

---

## CM は押した人だけ読み込む

<img src="readme/load.svg" alt="ページを開くと表紙の絵（39KB）だけを読み、押したときだけCM（3.4MB）を読み込む" width="100%">

- 開いただけの人に、重い動画を送らないため
- 動画の住所は、押されたときに入れる（先に書いておくと、押す前に読みに行くブラウザがある）

---

## 見た目

<img src="readme/colors.svg" alt="使っている色：紺・金・うすい青・もっとうすい青・温かい白" width="100%">

- アプリのボタンと同じ、金沢工業大学の公式サイトの色
- 文字は丸い **Zen Maru Gothic**
- マスコットは地図の「ピン」（まばたき・ジャンプ）と金のきらきら
- 動きを減らす設定の端末では、動きを止める

---

## イメージキャラクター（ピン）

<img src="img/mascot/pin-512.png" alt="KIT map のピン。紺の地図のピンに、白い丸い顔。黒い目、ピンクのほっぺ、にっこりした口" width="160"> <img src="img/mascot/face-512.png" alt="ピンの顔だけの丸いアイコン" width="160">

KIT map のイメージキャラクター。地図のピンの形で、KIT の紺に白い顔。ページの中では、まばたきとジャンプをする。

| ファイル | 使いどころ |
|---|---|
| `img/mascot/pin.svg` | 全身（足もとの影つき）。大きさを変えてもぼやけない元の絵 |
| `img/mascot/pin-1024.png`・`pin-512.png` | 全身の画像（背景は透明）。スライドや資料に貼るとき |
| `img/mascot/face.svg`・`face-512.png` | 顔だけの丸いアイコン（背景は透明）。SNS のアイコンなど |

色：からだ `#00447E`（ふち `#002B52`）・顔 `#FFFFFF`・目と口 `#1B2A3A`・ほっぺ `#F4A6B5`。
公開すると `https://kit-map-promotion.pages.dev/img/mascot/pin-512.png` のように開ける。

---

## ファイル

| ファイル | 中身 |
|---|---|
| `index.html` | ページ本体（1枚） |
| `cm.mp4` | CM（60秒・3.4MB） |
| `poster.jpg` | CM の表紙（39KB） |
| `img/route.jpg` | 表紙のスマホの中の画面 |
| `img/mascot/` | イメージキャラクター（ピン）の画像。上の「イメージキャラクター」 |
| `cm15/` | 15秒の CM 5本（`guide`・`facility`・`favorite`・`custom`・`more` の .mp4）。アプリの README から開く |
| `readme/` | この説明の画像（ページでは使わない） |

---

## 公開のしかた

置き場は **Cloudflare Pages**（プロジェクト `kit-map-promotion`）。上の表の `readme/` 以外を `dist/` に写して送ります（PowerShell）。

```powershell
Remove-Item dist -Recurse -Force -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Force dist
Copy-Item index.html, cm.mp4, poster.jpg dist
Copy-Item img, cm15 dist -Recurse
npx wrangler pages deploy dist --project-name kit-map-promotion --branch main
```

前の住所 `kit-map-senden.pages.dev` は、開くと新しい住所へ送り返すだけのページにしてあります（`redirect-old/`。中身は `_redirects` の1行）。

---

## 出典・おことわり

- 地図の下地は**国土地理院のタイル**（航空写真・地形図）。CM の中の地図も同じ
- CM の画面は今の公開版（ログインなし）。名前やメールアドレスは映っていません
- 個人で作ったもので、大学の公式アプリではありません
