**日本語** | [English](README.en.md) | [简体中文](README.zh-CN.md)

# 大肥鱼 - Dafeiyu Passenger

大肥鱼（Dafeiyu）が助手席に乗る **Euro Truck Simulator 2** 用の非公式ファンMODです。足をばたつかせたり、茶碗を差し出したり、白米を食べてにっこり笑ったりします。

![Dafeiyu Passenger](images/header.webp)

> [!NOTE]
> このMODの制作にはAIを使用しています。

## ダウンロード

**[Dafeiyu_Passenger.scs](https://github.com/kaz-mac/ETS2Mods/releases/tag/Passenger_Dafeiyu_v1.0.0)**  
通常はこのファイルだけで遊べます。解凍は不要です。

## 導入方法

1. ETS2を終了し、ダウンロードした `Dafeiyu_Passenger.scs` を `ドキュメント\Euro Truck Simulator 2\mod\` に入れます。
2. ETS2を起動し、MODマネージャーで **Dafeiyu Passenger** を有効にします。
3. 車両のアクセサリーショップで助手席の取付ポイントを選び、**Dafeiyu A～D** のいずれかを購入します。

## ショップで選べるアニメーション

4種類とも無音でループ再生します。価格は各€1です。

| アイコン | 商品名 | 時間 | 動き |
|---|---|---|---|
| <img src="images/A.webp" width="164" alt="A"> | **A – Rice Time** | 40秒 | 足をばたつかせ、白米を食べて大喜び。 |
| <img src="images/B.webp" width="164" alt="B"> | **B – Window Watch** | 40秒 | 窓の外に何かを見つけ、背伸びして目で追います。 |
| <img src="images/C.webp" width="164" alt="C"> | **C – Sleepy** | 40秒 | 運転手にひと口勧め、食後はうとうと。はっと目を覚まします。 |
| <img src="images/D.webp" width="164" alt="D"> | **D – All in One** | 120秒 | A、B、Cを順番につないだ連続ループです。 |

## 対応車種

**左ハンドル専用**。助手席にシートアイテムを取り付けられる内装が対象です。動作確認環境は ETS2 1.62.4.1002s と Cabin Accessories DLC です。

<details>
<summary>対応トラック一覧（24車種）</summary>

| メーカー | 車種 |
|---|---|
| DAF | 2021 (XF / XG / XG+), XD, XF 105, XF Euro 6 |
| IVECO | Hi-Way, Stralis, S-Way |
| MAN | TGX, TGX 2020, TGX Euro 6 |
| Mercedes-Benz | Actros, New Actros |
| Renault Trucks | Magnum, Premium, T |
| Scania | R, R 2016, S 2016, S BEV, Streamline |
| Volvo | FH16, FH 2012, FH 2021, FH 2024 |

</details>

別途、車両MOD **Mercedes-Benz E 220 d Berlin Taxi**（`mercedes.w213taxi`）にも対応しています。タクシーに乗せる場合のみ、その車両MODも有効にしてください。

## 位置調整ツール（任意）

**[Dafeiyu_Configurator.zip](https://github.com/kaz-mac/ETS2Mods/releases/tag/Passenger_Dafeiyu_v1.0.0)** · Windows x64 · .NET Framework 4.8

車種ごとに前後・上下・左右（各±99 cm）、回転（±180°）、サイズ（元の50～300%）を調整できます。設定は同じ車種のA～Dに共通です。

ETS2を終了し、ZIPをゲームのmodフォルダ以外の書き込み可能な場所に展開します。未署名の `Dafeiyu_Configurator.exe` を起動し、右上の **Language** から日本語を選べます。「MODに適用」で選択した `.scs` を直接書き換えます。バックアップと設定はEXEの隣の `Dafeiyu_Settings` に保存されます。詳細はZIP内の `README_JA.txt` をご覧ください。

## 利用条件・クレジット

MODとキャラクター画像は [CC BY-NC-SA 4.0（表示・非営利・継承）](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) で公開しています。非営利での再配布・改変が可能です。作者名、出典、ライセンスへのリンク、これまでの変更履歴を保持し、改変した場合は変更点を明記して同じライセンスで公開してください。

設定ツールのコードと説明書にはMITライセンスが適用されます。ツール内蔵のMODとキャラクター画像には上記のCCライセンスが適用されます。

### クレジットと変更内容

- [上善无形](https://www.bilibili.com/opus/1231977657712771073) — 原案「溟月」（鲸鱼娘）
- [ZipZipPipe](https://www.bilibili.com/video/BV1Hxah6BEw4/) — メイド姿の「大肥鱼」へのアレンジ
- [这个刀子真甜](https://www.bilibili.com/video/BV1b6Jq6uEx3/) — SD版の参考作品
- **Kaz (© 2026)** — 上記のデザインをもとに、助手席に座るSDキャラクターの3Dモデルとテクスチャを新規制作。4種類のアニメーション、ショップアイコン、サムネイルを作成し、ETS2用MODに組み込みました。

[LICENSE.md](LICENSE.md) · [CREDITS.txt](CREDITS.txt)
