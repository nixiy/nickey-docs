---
layout: default
title: Nickey44A-PAD ビルドガイド（44A基板ベース版・42キー）
description: Nickey44A基板を使う42キー版の組み立て、TPS43トラックパッドの取り付け、Firmwareの書き込みと動作確認
image: /assets/images/nickey44a-pad-hero.jpg
---

# Nickey44A-PAD ビルドガイド

<div class="callout callout-note" role="note" aria-label="対象の基板">
  <p class="callout-title">44A基板ベース版（42キー）</p>
  <p>このページは、Nickey44Aの基板にTPS43変換基板をはんだ付けするタイプが対象です。親指キーは左右に3個ずつあります。</p>
  <p>基板に「Nickey44A-PAD」と印字され、親指キーが左右に4個ずつある場合は、<a href="{{ '/nickey44a-pad-v2/' | relative_url }}">44A-PAD専用基板版（44キー）のビルドガイド</a>をご覧ください。</p>
</div>

![Nickey44A ロゴ]({{ '/assets/images/nickey44a-logo.png' | relative_url }}){: .nickey44a-logo width="480" }

このページでは、単4電池で動作する完全ワイヤレス分割キーボード「Nickey44A-PAD」の組み立てから、TPS43変換基板とトラックパッドの取り付け、Firmwareの書き込み、無線接続のペアリング、動作確認までを説明します。

![左右にトラックパッドを備えた黒いNickey44A-PAD分割キーボード]({{ '/assets/images/nickey44a-pad-hero.jpg' | relative_url }})

> Nickey44A-PADはNickey44Aと多くの工程が共通ですが、トラックパッドの取り付けとFirmwareが異なります。このページの手順に従ってください。

> ほぼ変わらない工程についてはNickey44Aの画像を利用する場合がございます。

<nav class="toc-panel" data-toc aria-label="ページ内目次">
  <p class="toc-title">目次</p>
  <ol class="toc-list" data-toc-list></ol>
</nav>

<aside class="toc-panel side-toc" data-toc aria-label="サイド目次">
  <p class="toc-title">目次</p>
  <ol class="toc-list" data-toc-list></ol>
</aside>

<script src="{{ '/assets/js/toc.js' | relative_url }}" defer></script>

<span id="️-nickey44aについて"></span>

## ⌨️ Nickey44A-PADについて

Nickey44A-PADの主な特徴は次のとおりです。

- 無線接続対応
- 42キーのオーソリニア配列（片側21キー、親指キーは各3個）
- 左右にTPS43トラックパッドを搭載
- Choc v2対応のロープロファイル設計
- 17 mmの狭ピッチ
- ZMK Firmware
- 単4電池で動作する薄型の左右分割デザイン

組み立ては、おおむね次の順番で進めます。

1. 部品を確認する
2. 組み立て済みで届いたケースを分解する
3. TPS43変換基板、XIAO、単4電池端子をはんだ付けする（Choc v2ソケットは実装済み）
4. TPS43にオーバーレイを貼り、FFCケーブルで接続する
5. ケースを閉じる前にFirmwareを書き込み、キーとトラックパッドの動作を確認する
6. マグネットを取り付け、PCBとトラックパッドをケースへ組み込む
7. 単4電池と電池カバーを装着する
8. 無線接続、キー入力とトラックパッドの動作を確認する

## 🧩 部品一覧

![部品一覧]({{ '/nickey44a-pad/images/parts-layout.jpg' | relative_url }}?v=d3e64e90)


組み立てる前に、部品の種類と数量を確認してください。

| 部品 | 数量 | キット付属 | 備考 |
| --- | ---: | :---: | --- |
| Nickey44A PCB（左・右） | 各1 | ✅ | ※1 |
| M2 ネジ 5 mm | 12 | ✅ | |
| 単4電池用マイナス端子 | 2 | ✅ | |
| 単4電池用プラス端子 | 2 | ✅ | |
| 6*3mm マグネット | 10 | ✅ | |
| ボトムケース | 各1 | ✅ | |
| トッププレート | 各1 | ✅ | |
| 電池カバー | 各1 | ✅ | |
| 電源スイッチカバー | 各1 | ✅ | |
| FFCケーブル | 2 | ✅️ | |
| TPS43  | 2 | ✅️ | |
| TPS43オーバーレイ | 2 | ✅️ | |
| TPS43変換基板 | 2 | ✅️ | |
| Seeed Studio XIAO nRF52840 Plus | 2 | ❌ | plusである点に注意 |
| 17 mmピッチ対応キーキャップ | 42 | ❌ | |
| Choc v2キースイッチ | 42 | ❌ | |
| 単4電池 | 2 | ❌ | お好きなもの |

※1 chocv2ソケット, 昇圧IC、電源スライドスイッチ、ダイオードをはんだ済みです

### 別途必要な部品（必須）

- Seeed Studio XIAO nRF52840 Plus × 2
- [Choc v2キースイッチ](https://shop.beekeeb.jp/collections/choc-v2-%E3%82%AD%E3%83%BC%E3%82%B9%E3%82%A4%E3%83%83%E3%83%81) × 42
- [Choc v2／MXステム対応・狭ピッチキーキャップ](https://shop.beekeeb.jp/collections/%E3%82%AD%E3%83%BC%E3%82%AD%E3%83%A3%E3%83%83%E3%83%97-mx-%E3%83%AD%E3%83%BC%E3%83%97%E3%83%AD%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB-%E7%8B%AD%E3%81%84%E3%83%94%E3%83%83%E3%83%81) × 42

### キット付属品の入手先（紛失・破損・個別調達用）

- [単4電池用マイナス端子（MonotaRO）](https://www.monotaro.com/p/8835/2521/)
- [単4電池用プラス端子（MonotaRO）](https://www.monotaro.com/p/8835/2512/)
- [Choc v2 ホットスワップソケット](https://shop.beekeeb.jp/products/kailh-choc-hotswap-sockets)
- [M2平ネジ](https://shop.yushakobo.jp/products/a0800s2?variant=37665432535201)

## 🧰 必要な道具

### ✅ 必須

- **はんだごて**：XIAO、ソケット、単4電池端子をはんだ付けするために使います。[参考商品](https://amzn.to/4wbCkvz)
- **はんだ**：部品をPCBへ固定するために使います。[参考商品](https://amzn.to/4f8enzh)
- **細めのドライバー**：ケースのネジを締めるために使います。[参考商品](https://amzn.to/4vytIxO)
- **ニッパー**：端子などを整えるために使います。
- **PC**：Firmwareの書き込みに使います。
- **USB Type-Cケーブル（データ通信対応）**：XIAOをPCへ接続してFirmwareを書き込みます。充電専用ケーブルでは認識されません。
- **テスター**：はんだ付け後に短絡がないこと、電池の電圧や昇圧回路の動作を確認するために使います。ペンタイプが使いやすくおすすめです。[参考商品](https://amzn.to/4fgAJ05)
- **フラックス**：はんだ付けする箇所へ先に塗ると、はんだの乗りが良くなります。ペンタイプがおすすめです。[参考商品](https://amzn.to/3T7ey5c)
- **ペンチ**：単4電池端子を変形させるのに使います。

### 👍 強く推奨

- **ピンセット**：スイッチソケットなど細かい部品をつまむために使います。先が曲がったタイプがおすすめです。[参考商品](https://amzn.to/4prI4Pe)

### ✨ あると便利

- **はんだごてスタンド**：はんだごてを安全に置くために使います。[参考商品](https://amzn.to/4posS5k)
- **耐熱マット**：机を傷つけず、部品が滑らないようにするために便利です。[参考商品](https://amzn.to/4b0jQpd)
- **はんだ吸い取り線**：付けすぎたはんだを除去するために使います。あると安心です。[参考商品](https://amzn.to/4ysWx1c)
- **保護メガネ**：ニッパーを使う際に、飛散する部品から目を守ります。
- **ケース底面用の滑り止め**：ケース底面の滑り止めとして[GRIPLUS（グリップラス）](https://amzn.to/4ywBbAg)がおすすめです。

## キッティング済みケースの分解

ケースが組み立て済みで届いた場合は、はんだ付けを始める前に分解してください。電源スイッチをOFFにし、USBケーブルと電池は外しておきます。

1. トッププレートを固定しているネジを外します。トラックパッド取り付け部の裏側にも固定ネジがある場合は外してください。ネジが残ったまま、無理に引き離さないでください。

   ![トッププレートの固定ネジ5か所を赤丸で示した状態と取り外したネジ](images/case-disassembly/top-plate-screw-positions.jpg)

   ![ケース裏側の固定ネジ1か所を赤丸で示した状態](images/case-disassembly/bottom-case-screw-position.jpg)

2. トッププレートを取り外します。

   ![取り外したトッププレートとPCBが収まったボトムケース](images/case-disassembly/top-plate-removed.jpg)

3. PCBが落ちないように支えながら、ケースを立てます。

   ![PCBを指で支えながらボトムケースを立てた状態](images/case-disassembly/case-held-upright.jpg)

4. 電源スイッチの反対側からPCBを傾け、スイッチのピンに力が掛からないようにボトムケースから取り外します。

   ![立てたボトムケースからPCBを傾けて取り外している状態](images/case-disassembly/pcb-tilted-out-of-case.jpg)

<!-- @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ @ -->
## 🔥 はんだ付け

### TPS43拡張基板の取り付け

XIAOを取り付ける前にTPS43拡張基板をはんだ付けすると、こて先を当てる場所を確保しやすくなります。

![PCBに取り付けたTPS43拡張基板とはんだ付け箇所]({{ '/nickey44a-pad/images/tps43/adapter-board-installed.jpg' | relative_url }})

基板側の6pinに画像の向きでTPS43拡張基板をはんだ付けします。

位置を合わせにくい場合は、次のように1か所を仮止めしてから残りをはんだ付けすると、調整しやすくなります。

1. PCB側の接続パッド1か所に、少量の予備はんだをします。
2. ピンセットなどでTPS43拡張基板を画像の向きに合わせ、予備はんだを再加熱して1か所を仮止めします。
3. 6か所すべての接続位置が合っていることと、拡張基板が浮いたり傾いたりしていないことを確認します。ずれている場合は、仮止めした箇所を再加熱して位置を調整してください。
4. 位置が決まったら、残りの接続箇所をはんだ付けします。最後に、仮止めした箇所も含め、はんだ不足や隣り合う端子間のブリッジがないことを確認してください。

### Seeed Studio XIAOの取り付け

<div id="xiao-soldering" markdown="1">

<span id="xiao-ver2"></span>

XIAOは**PCBの表側**へ取り付けます。

位置決めには7ピンヘッダーを利用できます。ヘッダーは治具として使うだけなので、**ヘッダー自体ははんだ付けしません。**

7ピンヘッダーを差し込んでXIAOの位置を合わせ、反対側の端子を数か所はんだ付けします。位置が固定できたらヘッダーを外し、残りの端子をはんだ付けしてください。

![PCBにはんだ付けしたXIAOの端子の拡大写真]({{ '/nickey44a-pad/images/xiao/xiao-soldered.jpg' | relative_url }})

![反対側から見たXIAOのはんだ付け端子の拡大写真]({{ '/nickey44a-pad/images/xiao/xiao-soldered-opposite-side.jpg' | relative_url }})

端子間をはんだでつなぐ「ブリッジ」や、はんだ不足がないことを十分に確認してください。

</div>

<!-- ✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️ -->
### 単4電池端子の取り付け

単4電池用の端子をPCBへはんだ付けします。マイナス側には[単4電池用マイナス端子（MonotaRO）](https://www.monotaro.com/p/8835/2521/)、プラス側には[単4電池用プラス端子（MonotaRO）](https://www.monotaro.com/p/8835/2512/)を使用します。

<div class="callout callout-important" role="note" aria-label="重要">
  <p class="callout-title">ⓘ 重要</p>
  <p>端子は電池を保持する機械部品でもあります。<strong>端子がPCBにまっすぐ密着していること</strong>を確認してから、はんだ付けしてください。端子が浮いた状態で固定すると、電池の着脱時に端子やPCBへ過度な力が掛かります。</p>
</div>

1. プラス端子とマイナス端子を確認します。端子は出荷時に折り曲げ済みです。**曲げ直したり、向きを変えたりしないでください。**

   ![プラス端子とマイナス端子の形状](images/aaa-terminal/01-terminal-types.jpg)
   ![折り曲げ済みの単4電池端子](images/aaa-terminal/02-terminal-orientation.jpg)

2. PCBの極性表示（`+`／`-`）と端子の形状を照らし合わせます。**プラス端子とマイナス端子を取り違えないでください。**
3. PCBの裏側から所定の穴へ端子を差し込み、表側へピンを出します。端子がPCBに密着していることを確認します。

   ![電池端子を差し込んだPCB裏側](images/aaa-terminal/16-terminals-installed-back.jpg)
   ![PCBに差し込んだプラス端子](images/aaa-terminal/03-plus-terminal-inserted.jpg)
   ![PCBに差し込んだマイナス端子](images/aaa-terminal/04-minus-terminal-inserted.jpg)

4. PCB表側へ出たピンをペンチで折り曲げ、端子を仮固定します。このときも端子が浮いたり傾いたりしていないことを確認します。ピンが硬く曲げにくい場合は、PCBをたわませるほどの力を掛けず、いったん手を止めてペンチのつかむ位置を確認してください。

   ![プラス端子のピンを折り曲げて仮固定した状態](images/aaa-terminal/05-plus-terminal-pins-bent.jpg)
   ![マイナス端子のピンを折り曲げて仮固定した状態](images/aaa-terminal/06-minus-terminal-pins-bent.jpg)

5. テスターがある場合は、**はんだ付け前に**電圧を確認します。トッププレートとPCBを重ね、単4電池を仮に装着してください。端子をケースに収めることで、端子と電池の表裏も確認できます。

   ![トッププレートとPCBを重ねて単4電池を仮装着した状態](images/aaa-terminal/07-voltage-test-setup.jpg)

   以下を確認します。

   - 電池端子の`-`と`+`の間：約`1.2～1.5 V`（電池の種類や残量により異なります）
   - 電源スイッチを`下`へスライド：XIAOの`GND`と`3.3V`の間が`0 V`
   - 電源スイッチを`上`へスライド：XIAOの`GND`と`3.3V`の間が約`3.3 V`

   <div class="callout callout-important" role="note" aria-label="はんだ付け前の確認">
     <p class="callout-title">ⓘ はんだ付け前の確認</p>
     <p>電源スイッチを上へスライドしても約3.3 Vにならない場合は、<strong>はんだ付けを始めないでください。</strong> 電池端子と電池の向きを確認してから、手順3へ戻ります。</p>
   </div>

6. 確認できたら、電池端子のはんだ付け箇所へフラックスを塗ります。

   ![電池端子のはんだ付け箇所へフラックスを塗った状態](images/aaa-terminal/08-flux-applied.jpg)

7. 電池端子をはんだ付けします。端子は金属製で熱が逃げやすいため、こて先を端子とパッドの両方へ当てて十分に(10-15秒)温めてから、はんだを流し込み保持(5秒くらい)します。はんだがなじんだらこてを離し、**はんだが固まるまで端子を動かさないでください。**


   ![プラス端子をはんだ付けしたPCB表側](images/aaa-terminal/09-plus-terminal-soldered-top.jpg)
   ![マイナス端子をはんだ付けしたPCB表側](images/aaa-terminal/10-minus-terminal-soldered-top.jpg)
   ![プラス端子をはんだ付けしたPCB裏側](images/aaa-terminal/11-plus-terminal-soldered-bottom.jpg)
   ![マイナス端子をはんだ付けしたPCB裏側](images/aaa-terminal/12-minus-terminal-soldered-bottom.jpg)

8. 端子がPCBに密着していること、はんだ付け箇所にブリッジや未接合がないことを最終確認します。

<!-- TODO: 単4電池端子取り付け完了後のPCB全体写真を追加 -->

<!-- ✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️ -->
## トラックパッドの取り付け

### オーバーレイを貼る

FFCケーブルを接続する前に、TPS43のタッチ面へオーバーレイを貼ります。

オーバーレイには両面に保護フィルムがあります。白いフィルム側が表、気泡の見える透明なフィルム側が貼り付け面です。透明なフィルムをピンセットなどで端からはがし、タッチ面と位置を合わせて貼り付けてください。表側の保護フィルムも使用前にはがします。

### FFCケーブルを接続する

**TPS43本体側と変換基板側では、コネクタのロックの開け方が異なります。** TPS43本体側は、黒いロック部分を基板と平行に横へ引き出すスライド式です。黒い部分を上に起こさないでください。変換基板側は、ロックを上に起こす式です。ケーブルの着脱前に、それぞれのロックを開けてください。

![FFCケーブルでTPS43拡張基板と接続したトラックパッド]({{ '/nickey44a-pad/images/tps43/trackpad-connected.jpg' | relative_url }})

画像の位置関係でケーブルとトラックパッドを接続します。端子の裏表を間違えるとショートするので気をつけて下さい。

![PCB上に置いたトラックパッドのタッチ面]({{ '/nickey44a-pad/images/tps43/trackpad-touch-surface.jpg' | relative_url }})

ケースへ、トラックパッドの切り欠きが右側に来る向きに装着します。

## 💾 ZMK Firmware

設定ファイルとキーマップは、[nixiy/zmk-config-nickey44a-pad の `main` ブランチ](https://github.com/nixiy/zmk-config-nickey44a-pad/tree/main)にあります。

44A基板ベース版のFirmwareは、PAD用リポジトリの[`firmware/v1.0.0/`](https://github.com/nixiy/zmk-config-nickey44a-pad/tree/main/firmware/v1.0.0)からダウンロードしてください。左右のUF2は、TPS43トラックパッド対応版に更新されています。各UF2のファイルページを開き、「Download raw file」から保存します。

無印Nickey44A用や44A-PAD専用基板版（44キー）とファイル名が共通なので、**ファイル名だけで判断せず、PAD用リポジトリからダウンロードしていることを確認してください。** 更新前のUF2を保存している場合は、左右とも現在の配布ファイルをダウンロードし直してください。

キーマップを変更する場合は、同リポジトリをForkし、[GitHub Actions](https://github.com/nixiy/zmk-config-nickey44a-pad/actions)で生成したFirmwareを使用します。ビルドとArtifactsのダウンロード方法は、[キーマップの変更方法の手順4・5]({{ '/guides/keymap/' | relative_url }})を参照してください。

- 右側: `nickey44a_r.uf2` セントラル。PCやスマートフォンと直接通信します。
- 左側: `nickey44a_l.uf2` ペリフェラル。右側を経由して通信します。 
- 設定リセット: `settings_reset.uf2`（左右接続やペアリングの接続情報をリセットするときに使用）

### DYA Studioを利用する場合

Nickey44A-PAD用リポジトリの設定と対応状況を確認してから利用してください。[DYA Studioの使い方]({{ '/guides/dya-studio/' | relative_url }})も参照できます。

### ⬇️ Firmwareの書き込み

左右を1台ずつ、データ通信対応のUSB Type-CケーブルでPCへ接続して作業します。

1. 左右それぞれのSeeed Studio XIAO nRF52840 PlusをUSBでPCへ接続します。
2. XIAOのリセットボタンを素早く2回押して、ブートローダードライブを表示します。
3. 左側には `nickey44a_l.uf2`、右側には `nickey44a_r.uf2` を、それぞれ対応するドライブへドラッグ＆ドロップします。

コピー後はドライブが自動的に閉じ、キーボードが再起動します。ブートローダーモードとUF2書き込みの詳しい説明は、[Firmwareの書き込み方法]({{ '/guides/firmware/' | relative_url }})を確認してください。

## ✅ ケースを閉じる前の動作確認

ケースを完全に組み立てる前に、はんだ付けとFirmwareの動作を確認します。ケース組み立て後に問題が判明すると、再度分解する必要があるためです。

1. 電池はまだ入れません。
2. USB Type-CでXIAOをPCへ接続します。
3. リセットボタンを素早く2回押し、ブートローダーが起動できることを確認します。
4. 左右それぞれへ対応するFirmwareを書き込みます。
5. 左右のXIAOが起動することを確認します。
6. 可能であれば、全キーの入力を確認します。
7. TPS43をケースの外で支えた状態で、左右それぞれのトラックパッドが、使用するFirmwareの割り当てどおりに反応することを確認します。左右で操作の割り当てが異なる場合があるため、[PAD用リポジトリの操作説明](https://github.com/nixiy/zmk-config-nickey44a-pad/blob/main/docs/dual-tps43.md)も確認してください。

   リンク先の標準設定では、次の操作で確認できます。Firmwareやキーマップを変更している場合は、その設定に合わせて確認してください。

   - **右側**：1本指を動かし、ポインタが移動することを確認します。
   - **左側**：1本指を動かしてもポインタは移動しません。ブラウザで複数のタブを開き、ブラウザにフォーカスを合わせてから、2本指で左右にスワイプし、タブが切り替わることを確認します。繰り返すときは、一度指を離してください。

8. キーが動いてもトラックパッドだけが反応しない場合は、下記の「トラックパッドだけ反応しない」を確認します。
9. 問題がなければ、次のケース組み立てへ進みます。

<!-- TODO: ケース組み立て前にUSB接続して動作確認している写真を追加 -->

<span id="-電池カバー固定用マグネットの取り付け"></span>

## 🧲 固定用マグネットの取り付け

6 × 3 mmのマグネットは、左右のケースの専用穴へ**圧入**します。左右のボトム同士を重ねて固定するためのものです。接着剤は不要です。

<div class="callout callout-important" role="note" aria-label="重要">
  <p class="callout-title">ⓘ 重要</p>
  <p>マグネットをすべて一度に、任意の向きで圧入しないでください。左右のケースで反発しないよう、必ず取り付け済みマグネットへ吸着させて極性を確認してから取り付けます。斜めになった状態で無理に押し込まないでください。</p>
  <p>特に、穴の周囲が3か所に分かれた保持部は、押し込み時につぶれないよう注意してください。マグネットが傾いたり、保持部が変形し始めたりしたら、押し込むのをやめてください。</p>
</div>


1. 左右のケースのマグネット用穴を確認します。

   ![ケースのマグネット用穴と取り付け前のマグネット](images/magnet/01-case-and-magnets.jpg)

2. マグネットを穴へ水平に合わせ、指でまっすぐ押し込みます。

   ![ケースのマグネット用穴に合わせたマグネット](images/magnet/02-magnet-aligned-with-case-hole.jpg)
   ![ケースのマグネット用穴に合わせたマグネットの拡大](images/magnet/03-magnet-aligned-with-case-hole-closeup.jpg)

3. 片側のケースのマグネット用穴へ、5個すべてを圧入します。

   ![片側のケースに圧入したマグネット](images/magnet/04-first-case-magnet-inserted.jpg)
   ![片側のケースに収まったマグネット](images/magnet/05-case-magnet-seated.jpg)

4. 反対側のケースへ取り付けるマグネットを、手順3で圧入したマグネットへ吸着させて極性を確認します。その向きを維持したまま、対応する穴へ圧入します。5組すべてで繰り返します。

   ![極性を確認するために重ねたマグネット](images/magnet/06-magnet-stack-for-polarity-check.jpg)
   ![反対側のケースのマグネット用穴に合わせたマグネット](images/magnet/07-magnet-aligned-with-cover-hole.jpg)

5. マグネットが奥まで入り、周囲から大きく飛び出していないことを確認します。

6. ボトム同士を重ねて吸着するか確認します。

   ![ケースに圧入されたマグネット](images/magnet/08-magnet-installed-flush.jpg)

## 🛠️ ケースへの取り付け

### 電源スイッチの状態

組み立て中および単4電池の装着時は、電源スイッチを**OFF**にしておきます。左右とも下がOFF、上がONです。

ケースに組み込むと、指の大きさによっては電源スイッチを操作しづらくなる場合があります。ケースを閉じる前に、カバーがスムーズに動くことと、指で操作できる位置を確認してください。


### 組み付け手順

<div class="callout callout-important" role="note" aria-label="重要">
  <p class="callout-title">ⓘ 重要</p>
  <p>電源スイッチのピンに負荷をかけないよう、電源スイッチカバーを先にボトムケースへ取り付けてからPCBを収めます。</p>
</div>

1. 電源スイッチカバーをボトムケースへ取り付けます。

   電源スイッチカバーの突起をボトムケース側面の穴へ合わせ、内側から押し込みます。ケース側面からスムーズに動かせることを確認してください。

   ![ボトムケース内側の電源スイッチカバーと取り付け位置]({{ '/nickey44a-pad/images/assembly/power-switch-cover-positioned.jpg' | relative_url }})

   ![ボトムケース側面の穴に収めた電源スイッチカバー]({{ '/nickey44a-pad/images/assembly/power-switch-cover-seated.jpg' | relative_url }})

2. XIAO側からPCBをボトムケースに差し込み、ケースの縁に沿わせます。この時、電源カバーは下にスライドさせておき、PCB側の電源スイッチも下になっている事を確認してから差し込みます。

   ![XIAO側からケースに差し込んだPCB]({{ '/nickey44a-pad/images/assembly/pcb-positioned-xiao-side.jpg' | relative_url }})

3. PCBを少し持ち上げながら、電源スイッチのピンをケースの穴にまっすぐ合わせます。

   ![電源スイッチのピンをケースの穴に合わせる]({{ '/nickey44a-pad/images/assembly/pcb-aligning-power-switch.jpg' | relative_url }})

4. 電源スイッチのピンが穴に入った状態を保ち、PCB全体を水平に押し込んでケースに収めます。

   ![ケースに収まったPCB]({{ '/nickey44a-pad/images/assembly/pcb-seated-in-bottom-case.jpg' | relative_url }})

その後、トッププレートを重ねます。電池端子まわりは嵌め合いがきつい場合があるため、端子がプレートの開口部に収まっていること、トッププレートとPCBのスイッチ穴が揃っていることを確認してください。

電池とUSBケーブルは外した状態で作業します。電池まわりが浮く、プレートとPCBがずれるなどの場合は、いったん位置を合わせ直してください。強く押さえつけたり、ネジの締め付けで浮きを解消しようとしたりせず、端子の傾き・浮きや、部品の挟み込みがないか確認します。

位置が揃い、無理なく重なることを確認してから、表面5箇所、トラパ裏面1箇所をネジ止めします。

## トラックパッドの装着

![ケースに収めたPCBとFFCケーブルで接続されたトラックパッド]({{ '/nickey44a-pad/images/tps43/trackpad-case-assembly.jpg' | relative_url }})
![トラックパッドの片側を取り付け枠にはめ、反対側を浮かせた状態]({{ '/nickey44a-pad/images/tps43/trackpad-partially-seated.jpg' | relative_url }})

トラパの切り欠きが右側になるように装着します。この向きではFFCケーブルがひねられた形になります。向きを変えると、左側はケースに収まらず、右側はXIAOとの間隔が狭くなるため、切り欠きを右側に合わせてください。ケーブルを強く折り曲げたり引っ張ったりせず、ケースとの間に挟まっていないことを確認します。

![取り付け枠に収まったトラックパッド]({{ '/nickey44a-pad/images/tps43/trackpad-seated.jpg' | relative_url }})

## 🔋 単4電池の装着

1. 電源スイッチがOFFであることを確認します。
2. PCBまたはケースの極性表示を確認します。

   ![単4電池の極性表示](images/battery/02-aaa-battery-polarity-reference.jpg)

3. 単4電池を正しい向きで入れます。

   ![ケース裏側から見た単4電池の装着状態](images/battery/03-aaa-battery-installed-bottom.jpg)
   ![ケース表側から見た単4電池の装着状態](images/battery/07-aaa-battery-installed-front.jpg)

4. 電池が端子へ正しく接触していることを確認します。
5. 電池カバーを取り付けます。

   ![開いた状態の電池カバー](images/battery/05-battery-cover-open.jpg)
   ![電池カバーを取り付ける向き](images/battery/04-battery-cover-alignment.jpg)
   ![取り付け完了した電池カバー](images/battery/06-battery-cover-installed.jpg)
6. 電源スイッチをONにして動作を確認します。

<!-- TODO: 電池カバー装着後の完成状態の写真を追加 -->
<!-- TODO: Nickey44Aで推奨する単4電池の種類（アルカリ/Ni-MH等）を確定後に記載 -->

## 📶 無線接続のペアリング

PCやスマートフォンの設定からデバイスの追加・ペアリング画面を開き、`Nickey44A-PAD`を選択します。

初回ペアリングでは、未登録の接続先スロットを選択してから、PCやスマートフォンのデバイス一覧で`Nickey44A-PAD`を選択します。接続先スロットやペアリング情報の消去は、[無線接続の操作・ペアリング]({{ '/guides/wireless/' | relative_url }})を確認してください。

### 🔍 デバイス一覧に表示されない場合

`BT CLR ALL`を実行して、ペアリング情報を初期化します。詳しいキー操作は、[無線接続の操作・ペアリング]({{ '/guides/wireless/' | relative_url }})を確認してください。

## ✅ キー入力テスト

組み立て後は[キーボードテスト](https://www.onlinemictest.com/ja/keyboard-test)などを使い、すべてのキーが入力できることを確認します。

## 🗺️ デフォルトキーマップ

Nickey44A-PAD用のキーマップは、[`main` ブランチのキーマップ図](https://github.com/nixiy/zmk-config-nickey44a-pad/blob/main/keymap-drawer/nickey44a.svg)を参照してください。

## ✍️ キーマップを変更する（任意）

キーマップは基本的に、[キーマップの変更方法]({{ '/guides/keymap/' | relative_url }})を参照してZMK Keymap Editorで変更します。Nickey44A-PADでは、[nixiy/zmk-config-nickey44a-pad](https://github.com/nixiy/zmk-config-nickey44a-pad)を自分のアカウントへForkし、GitHub Actionsで生成したFirmwareを書き込みます。

標準Firmwareでは、[DYA Studio](https://studio.dya.cormoran.works/)に接続して、ブラウザ上からキーマップを変更することもできます。詳しい操作は、[DYA Studioでキーマップを編集する]({{ '/guides/dya-studio/' | relative_url }})を参照してください。

## 🧯 トラブルシューティング

USB接続、ブートローダー、無線接続に共通する基本的な対処は、[共通トラブルシューティング]({{ '/guides/troubleshooting/' | relative_url }})も確認してください。

### 🔌 有線接続する

右側のXIAOをUSBでPCへ接続すると、有線キーボードとして使用できます。左右間は無線で繋がります。

### 🧩 左右が接続できなくなった

Firmwareの変更後などに左右間の接続が復旧しない場合は、`settings_reset.uf2`を左右両方へ書き込んで接続情報をリセットしてから、左側へ`nickey44a_l.uf2`、右側へ`nickey44a_r.uf2`を書き直します。

### 1キーだけ反応しない

次を確認してください。

- Choc v2スイッチの金属ピンが曲がっていないか
- スイッチが最後まで差し込まれているか
- PCB裏側のChoc v2ソケットが浮いていないか
- ソケットのはんだ付けに不足やブリッジがないか

### 片側のキーがすべて反応しない

次を確認してください。

- 電源スイッチがONになっているか
- 単4電池の向きが正しいか
- XIAOが起動しているか
- 左右に対応する`nickey44a_l.uf2`／`nickey44a_r.uf2`を書き込んだか
- 左右の接続情報を`settings_reset`でリセットする必要がないか

### トラックパッドだけ反応しない

キーがすべて入力できても、XIAOとPCBのGNDが接続できておらず、トラックパッドだけが動かない場合があります。

1. PAD用リポジトリの現在の配布UF2、または同リポジトリのActionsでビルドしたTPS43対応Firmwareを書き込んでいることを確認します。以前ダウンロードした配布UF2を使用している場合は、現在の配布ファイルをダウンロードし直してください。
2. **USBケーブルと電池を外してから**、FFCケーブルの向き・差し込み状態と、TPS43変換基板のはんだ付けを確認します。
3. 反応しない側のXIAOの`GND`端子とPCBの`GND`の間をテスターで導通確認します。XIAOの端子にはんだが付いていても、PCB側と接合できていない場合があります。

### 左右が接続しない

上記「左右が接続できなくなった」の`settings_reset`手順を実施してから、左右それぞれのFirmwareを書き直してください。

## 🎉 完成

次をすべて確認できれば完成です。

- [ ] 左側の全キーが入力できる
- [ ] 右側の全キーが入力できる
- [ ] 左右が無線接続される
- [ ] USB接続で動作する
- [ ] 無線接続で`Nickey44A-PAD`へ接続できる
- [ ] 左右のトラックパッドがFirmwareの割り当てどおりに反応する
- [ ] 単4電池で動作する
- [ ] 左右の電源スイッチが正常に機能する

不具合や不明点は、[Nickey Discordサーバー](https://discord.gg/3hw3SDU7Eb)で相談できます。

### 🔗 関連リンク

- 🛍️ **BOOTH:** [Nickey44A-PAD キット版](https://potamega.booth.pm/items/8984294)
- 🛍️ **BOOTH:** [Nickey44A-PAD 完成品](https://potamega.booth.pm/items/9020366)
