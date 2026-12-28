---
layout: default
title: Nickey44A-PAD ビルドガイド（専用基板版・44キー）
description: Nickey44A-PAD専用基板を使う44キー版の部品一覧、TPS43の接続先、専用Firmwareの書き込み、動作確認とペアリング
image: /nickey44a-pad-v2/images/thumbnail.jpg
---

# Nickey44A-PAD ビルドガイド

<div class="callout callout-note" role="note" aria-label="対象の基板">
  <p class="callout-title">44A-PAD専用基板版（44キー）</p>
  <p>基板裏面の「Nickey44A-PAD v1.0」の印字と、片側4個の親指キーが目印です。左右とも基板上のコネクターにTPS43を直接接続します。</p>
  <p>親指キーが片側3個で、TPS43変換基板をはんだ付けする場合は、<a href="{{ '/nickey44a-pad/' | relative_url }}">44A基板ベース版（42キー）のビルドガイド</a>をご覧ください。</p>
</div>

{% comment %}撮影 17：左右の親指4キーが見える専用基板版の完成写真。{% endcomment %}

FFCケーブルの接続は、このページの専用基板版の写真を参照してください。44A基板ベース版とはケーブルの取り回しが異なります。**左右それぞれのFFCケーブルの取り回しとパッドの固定方法は、追加の写真を準備中です。** 向きや固定位置が分からない場合は、その工程で作業を止めてください。

<nav class="toc-panel" data-toc aria-label="ページ内目次">
  <p class="toc-title">目次</p>
  <ol class="toc-list" data-toc-list></ol>
</nav>

<aside class="toc-panel side-toc" data-toc aria-label="サイド目次">
  <p class="toc-title">目次</p>
  <ol class="toc-list" data-toc-list></ol>
</aside>

<script src="{{ '/assets/js/toc.js' | relative_url }}" defer></script>

## 🧩 部品一覧

標準の44キー構成で使う主な部品です。各段に6キーが3段、親指に4キーで、片側22キーです。TPS43変換基板は使いません。

![上段に左手用、下段に右手用の専用基板とケース。手前にTPS43、オーバーレイ、FFCケーブル、電源スライドスイッチ、カバー、固定ネジ、単4電池用のプラス端子とマイナス端子を各2個並べた様子]({{ '/nickey44a-pad-v2/images/parts-layout.jpg' | relative_url }})

写真では、上段が左手用、下段が右手用です。右下の電池端子は別撮影の画像をもとに合成しています。基板の「TPS43」と「Other」の印字を確認してください。トラックパッドに使うのは「TPS43」側です。

{% comment %}撮影 03：専用基板の表裏。{% endcomment %}

下の表には、写真に写っていない部品も含めています。

| 部品 | 左右合計 | キット付属 |
| --- | ---: | :---: |
| Nickey44A-PAD専用基板 | 2枚 | 🟢 付属 |
| TPS43トラックパッド | 2枚 | 🟢 付属 |
| TPS43用オーバーレイ | 2枚 | 🟢 付属 |
| TPS43用FFCケーブル（0.5 mmピッチ・6ピン・全長10 cm） | 2本 | 🟢 付属 |
| ボトムケース・トッププレート | 各2枚 | 🟢 付属 |
| 電源スライドスイッチ | 2個 | 🟢 付属 |
| 電池カバー・電源スイッチカバー | 各2個 | 🟢 付属 |
| 固定ネジ（M2 × 5 mm） | 12本 | 🟢 付属 |
| マグネット（直径6 mm・厚さ3 mm） | 10個 | 🟢 付属 |
| 単4電池用のプラス端子・マイナス端子 | 各2個 | 🟢 付属 |
| Seeed Studio XIAO nRF52840 Plus | 2個 | 🟠 別途購入 |
| Choc v2キースイッチ | 44個 | 🟠 別途購入 |
| 17 mmピッチ対応キーキャップ | 44個 | 🟠 別途購入 |
| 単4電池 | 2本 | 🟠 別途購入 |

### キットの購入先

[Nickey44A-PAD キット版（BOOTH）](https://potamega.booth.pm/items/8984294)の説明で、専用基板版（44キー）かどうかを確認してください。

### 別途購入する部品

キーキャップは **17 mmピッチ** に対応し、親指用を含めて左右各22個を配置できるセットを選びます。

- **Seeed Studio XIAO nRF52840 Plus** × 2（左右各1個。購入時に型番末尾の **Plus** を確認してください）
- [Choc v2キースイッチ](https://shop.beekeeb.jp/collections/choc-v2-%E3%82%AD%E3%83%BC%E3%82%B9%E3%82%A4%E3%83%83%E3%83%81) × 44
- [Choc v2／MXステム対応・狭ピッチキーキャップ](https://shop.beekeeb.jp/collections/%E3%82%AD%E3%83%BC%E3%82%AD%E3%83%A3%E3%83%83%E3%83%97-mx-%E3%83%AD%E3%83%BC%E3%83%97%E3%83%AD%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB-%E7%8B%AD%E3%81%84%E3%83%94%E3%83%83%E3%83%81) × 44
- 単4電池 × 2（左右各1本）

### キット付属品の入手先（紛失・破損・個別調達用）

- [電源スライドスイッチ ISH-1260-HA-G（秋月電子通商）](https://akizukidenshi.com/catalog/g/g115370/)
- [単4電池用マイナス端子（MonotaRO）](https://www.monotaro.com/p/8835/2521/)
- [単4電池用プラス端子（MonotaRO）](https://www.monotaro.com/p/8835/2512/)
- [Choc v2 ホットスワップソケット](https://shop.beekeeb.jp/products/kailh-choc-hotswap-sockets)

## 🧰 必要な道具

### ✅ 必須

- **はんだごて**：XIAOと単4電池端子をはんだ付けするために使います。[参考商品](https://amzn.to/4wbCkvz)
- **はんだ**：部品をPCBへ固定するために使います。[参考商品](https://amzn.to/4f8enzh)
- **細めのドライバー**：ケースのネジを締めるために使います。[参考商品](https://amzn.to/4vytIxO)
- **ニッパー**：端子の余分なピンを切るときに使います。
- **PC**：Firmwareの書き込みに使います。
- **USB Type-Cケーブル（データ通信対応）**：XIAOをPCへ接続してFirmwareを書き込みます。充電専用ケーブルでは認識されません。
- **テスター**：はんだ付け後に短絡がないことを確認するために使います。ペンタイプが使いやすくおすすめです。[参考商品](https://amzn.to/4fgAJ05)
- **フラックス**：はんだ付けする箇所へ先に塗ると、はんだの乗りが良くなります。ペンタイプがおすすめです。[参考商品](https://amzn.to/3T7ey5c)
- **ペンチ**：単4電池端子のピンを仮固定するときに使います。

### 👍 強く推奨

- **7ピンヘッダー**：XIAOの位置合わせに使います。はんだ付けせずに外し、左右で使い回せます。

- **ピンセット**：電源スライドスイッチやFFCケーブルの補強板など、小さな部品をつまむために使います。先が曲がったタイプがおすすめです。[参考商品](https://amzn.to/4prI4Pe)

### ✨ あると便利

- **はんだごてスタンド**：はんだごてを安全に置くために使います。[参考商品](https://amzn.to/4posS5k)
- **耐熱マット**：机を傷つけず、部品が滑らないようにするために便利です。[参考商品](https://amzn.to/4b0jQpd)
- **はんだ吸い取り線**：付けすぎたはんだを除去するために使います。あると安心です。[参考商品](https://amzn.to/4ysWx1c)
- **保護メガネ**：ニッパーを使う際に、飛散する部品から目を守ります。
- **ケース底面用の滑り止め**：ケース底面の滑り止めとして[GRIPLUS（グリップラス）](https://amzn.to/4ywBbAg)がおすすめです。

## ケースの分解

電源をOFFにし、USBケーブルと電池を外します。左右それぞれ、**表側5本と裏側1本の合計6本**のネジを外します。外したネジは左右に分けて保管してください。

1. **表側のネジを外します。** 写真の赤い点が目印です。左右それぞれ5本ずつ外します。

   ![トッププレートの固定ネジの位置を左右5か所ずつ赤い点で示した写真]({{ '/nickey44a-pad-v2/images/disassembly/01-front-screws.jpg' | relative_url }})

2. **裏側のネジを外します。** トッププレートと基板を手で支えながらケースを裏返し、赤い点の位置にあるネジを左右1本ずつ外します。

   ![左右のケース裏側で内側の縁にあるネジを赤い点で示した写真]({{ '/nickey44a-pad-v2/images/disassembly/02-back-screw.jpg' | relative_url }})

3. **トッププレートを取り外します。** 基板を支えながら表に戻し、トッププレートを持ち上げます。

   ![トッププレートを取り外し、左右の基板がボトムケースに収まっている状態]({{ '/nickey44a-pad-v2/images/disassembly/03-top-plate-removed.jpg' | relative_url }})

4. **基板をボトムケースから取り出します。** 基板の端を持ってゆっくり持ち上げます。引っ掛かる場合は、ネジが残っていないか確認してください。

   ![分解後の左右の部品。上から専用基板、ボトムケース、トッププレートの順に並べた状態]({{ '/nickey44a-pad-v2/images/disassembly/04-pcb-removed.jpg' | relative_url }})

## 🔥 基板への取り付け

写真の下が取り付け前、上が電源スライドスイッチ、XIAO、電池端子を取り付けた基板です。各部品の位置を確認してから作業を始めます。

![専用基板の取り付け前（下）と取り付け後（上）。上の基板の右端に電源スイッチ、上端にXIAO、左下に電池端子がある]({{ '/nickey44a-pad-v2/images/soldering/board-before-after.jpg' | relative_url }})

### 電源スライドスイッチ

**動画　電源スイッチの取り付け、ピンの切断、カバーの装着**（右手側の例・約18秒・無音）

<video class="video-embed" controls playsinline preload="metadata" aria-label="電源スイッチの取り付け、ピンの切断、カバーの装着（右手側）" src="{{ '/nickey44a-pad-v2/videos/power-switch-install.mp4' | relative_url }}">
  <a href="{{ '/nickey44a-pad-v2/videos/power-switch-install.mp4' | relative_url }}">動画を開く（MP4）</a>
</video>

動画の後半では、ケースに収める直前に行うカバーの取り付けを紹介します。

1. 基板表側の「＋」「−」の間にある3つの穴にスイッチのピンを差し込みます。**つまみが基板の外側に出る向き**に合わせます。

   ![基板の縁から外側につまみが出るように置いた電源スライドスイッチ]({{ '/nickey44a-pad-v2/images/soldering/switch-front.jpg' | relative_url }})

2. スイッチ本体が基板の枠に沿っていることを確認します。ケースに仮置きし、つまみが側面の開口部に合うことを確認してから基板を取り出します。

   ![スイッチ本体と基板の印字枠を斜めから見たところ]({{ '/nickey44a-pad-v2/images/soldering/switch-closeup.jpg' | relative_url }})

3. スイッチを支えながら基板を裏返し、3本のピンがすべて出ていることを確認します。

   ![基板裏側の「＋」「−」の間に突き出た電源スイッチの3本のピン]({{ '/nickey44a-pad-v2/images/soldering/switch-pins.jpg' | relative_url }})

4. 端のピンを1本だけはんだ付けし、スイッチが浮いたり傾いたりしていないか確認します。残りの2本をはんだ付けし、隣り合うピンがはんだでつながっていないことを確認します。

   ![基板裏側で電源スイッチの3本のピンをはんだ付けした状態]({{ '/nickey44a-pad-v2/images/soldering/switch-back.jpg' | relative_url }})

5. はんだが固まったら、保護メガネを着用し、基板裏面に出た3本のピンの余分な部分をニッパーで切ります。はんだに刃を当てないでください。切れ端が飛び散らないようにし、基板上に残っていないか確認してください。

[ピンの切断を動画で見る（8.5秒から）]({{ '/nickey44a-pad-v2/videos/power-switch-install.mp4' | relative_url }}#t=8.5)

### Seeed Studio XIAOの取り付け

<div id="xiao-soldering" markdown="1">

<span id="xiao-ver2"></span>

XIAOは**PCBの表側**へ取り付けます。

位置決めには7ピンヘッダーを利用できます。ヘッダーは治具として使うだけなので、**ヘッダー自体ははんだ付けしません。**

XIAOの片側の列に7ピンヘッダーを差し込み、XIAOの穴とPCBの穴を合わせます。写真の奥側に並ぶ7本のピンが位置決め用です。

![専用基板の上にXIAOを置き、奥側の1列に7ピンヘッダーを差し込んで位置を合わせた状態]({{ '/nickey44a-pad-v2/images/soldering/xiao-alignment.jpg' | relative_url }})

ヘッダーを差した列の反対側を数か所はんだ付けします。XIAOの位置が固定できたらヘッダーを抜き、残りの端子をはんだ付けしてください。

USB Type-C端子が基板の外側を向いていることを確認し、両側の端子を写真と見比べてください。

![USB端子が写真左側にある専用基板。XIAOのRSTボタン側のはんだ付けを拡大した様子]({{ '/nickey44a-pad-v2/images/soldering/xiao-reset-side.jpg' | relative_url }})

![USB端子が写真右側にある専用基板。反対側から見たXIAOのはんだ付け]({{ '/nickey44a-pad-v2/images/soldering/xiao-usb-side.jpg' | relative_url }})

端子間をはんだでつなぐ「ブリッジ」や、はんだ不足がないことを十分に確認してください。

</div>

<!-- ✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️✅️ -->
### 単4電池端子の取り付け

写真は専用基板に電池端子を取り付けた状態です。左右とも、基板の **「＋」に突起のある端子、「−」にばねのある端子** を合わせます。

![専用基板の電池取り付け部。写真左の＋側に突起のある端子、右の−側にばねのある端子をはんだ付けした状態]({{ '/nickey44a-pad-v2/images/soldering/battery-terminals.jpg' | relative_url }})

以下の拡大写真には、取り付け手順が共通の44A基板ベース版を使用しています。

単4電池用の端子をPCBへはんだ付けします。マイナス側には[単4電池用マイナス端子（MonotaRO）](https://www.monotaro.com/p/8835/2521/)、プラス側には[単4電池用プラス端子（MonotaRO）](https://www.monotaro.com/p/8835/2512/)を使用します。

<div class="callout callout-important" role="note" aria-label="重要">
  <p class="callout-title">ⓘ 重要</p>
  <p>端子は電池を保持する機械部品でもあります。<strong>端子がPCBにまっすぐ密着していること</strong>を確認してから、はんだ付けしてください。端子が浮いた状態で固定すると、電池の着脱時に端子やPCBへ過度な力が掛かります。</p>
</div>

**動画　単4電池端子の極性と差し込み、ピンの仮固定**（右手側の例・約14秒・無音）

<video class="video-embed" controls playsinline preload="metadata" aria-label="単4電池端子の極性と差し込み、ピンの仮固定（右手側）" src="{{ '/nickey44a-pad-v2/videos/aaa-terminals.mp4' | relative_url }}">
  <a href="{{ '/nickey44a-pad-v2/videos/aaa-terminals.mp4' | relative_url }}">動画を開く（MP4）</a>
</video>

1. プラス端子とマイナス端子を確認します。端子は出荷時に折り曲げ済みです。**あらかじめ曲がっている部分は曲げ直さず、そのままの向きで取り付けてください。**

   ![プラス端子とマイナス端子の形状]({{ '/nickey44a-pad/images/aaa-terminal/01-terminal-types.jpg' | relative_url }})
   ![折り曲げ済みの単4電池端子]({{ '/nickey44a-pad/images/aaa-terminal/02-terminal-orientation.jpg' | relative_url }})

2. PCBの極性表示（`+`／`-`）と端子の形状を照らし合わせます。**プラス端子とマイナス端子を取り違えないでください。**
3. PCBの裏側から所定の穴へ端子を差し込み、表側へピンを出します。端子がPCBに密着していることを確認します。

   ![PCBに差し込んだプラス端子]({{ '/nickey44a-pad/images/aaa-terminal/03-plus-terminal-inserted.jpg' | relative_url }})
   ![PCBに差し込んだマイナス端子]({{ '/nickey44a-pad/images/aaa-terminal/04-minus-terminal-inserted.jpg' | relative_url }})

4. PCB表側へ出たピンをペンチでL字に曲げ、端子を仮固定します。プラス側もマイナス側も、根元を端子本体のほうへ倒し、穴のある先端は上向きに残して端子の背面に沿わせます。このときも端子が浮いたり傾いたりしていないことを確認します。ピンが硬く曲げにくい場合は、PCBをたわませるほどの力を掛けず、いったん手を止めてペンチのつかむ位置を確認してください。

   ![プラス端子のピンを折り曲げて仮固定した状態]({{ '/nickey44a-pad/images/aaa-terminal/05-plus-terminal-pins-bent.jpg' | relative_url }})
   ![マイナス端子のピンを折り曲げて仮固定した状態]({{ '/nickey44a-pad/images/aaa-terminal/06-minus-terminal-pins-bent.jpg' | relative_url }})

5. 電源スイッチがOFFで、電池とUSBケーブルが外れていることを確認し、電池端子のはんだ付け箇所へフラックスを塗ります。

   ![電池端子のはんだ付け箇所へフラックスを塗った状態]({{ '/nickey44a-pad/images/aaa-terminal/08-flux-applied.jpg' | relative_url }})

6. 電池端子をはんだ付けします。端子は金属製で熱が逃げやすいため、こて先を端子とパッドの両方へ当てて十分に(10-15秒)温めてから、はんだを流し込み保持(5秒くらい)します。はんだがなじんだらこてを離し、**はんだが固まるまで端子を動かさないでください。**


   ![プラス端子をはんだ付けしたPCB表側]({{ '/nickey44a-pad/images/aaa-terminal/09-plus-terminal-soldered-top.jpg' | relative_url }})
   ![マイナス端子をはんだ付けしたPCB表側]({{ '/nickey44a-pad/images/aaa-terminal/10-minus-terminal-soldered-top.jpg' | relative_url }})
   ![プラス端子をはんだ付けしたPCB裏側]({{ '/nickey44a-pad/images/aaa-terminal/11-plus-terminal-soldered-bottom.jpg' | relative_url }})
   ![マイナス端子をはんだ付けしたPCB裏側]({{ '/nickey44a-pad/images/aaa-terminal/12-minus-terminal-soldered-bottom.jpg' | relative_url }})

7. 端子がPCBに密着していること、はんだ付け箇所にブリッジや未接合がないことを最終確認します。

電源をつなぐ前にテスターで短絡がないことを確認してください。

### TPS43の接続先

TPS43には、**0.5 mmピッチ・6ピン・全長10 cm**のFFCケーブルを左右各1本使います。タッチ面にオーバーレイを貼ってから、基板の印字を確認します。左右とも、トラックパッドのケーブルは **「TPS43」と印字された側** のコネクターに差し込みます。「Other」側は拡張モジュール用です。

![専用基板の裏面。写真左上がトラックパッド用の「TPS43」、右上が拡張用の「Other」]({{ '/nickey44a-pad-v2/images/soldering/connectors.jpg' | relative_url }})

<div class="callout callout-caution" role="note" aria-label="FFCの向きに注意">
  <p class="callout-title">FFCケーブルを接続する前に</p>
  <p>電源をOFFにし、USBケーブルと電池を外します。専用基板側とTPS43側ではコネクターのロックの開け方が異なります。44A基板ベース版の写真を見て同じ向きに差したり、同じ形にねじったりしないでください。</p>
</div>

#### 専用基板側のFFCケーブルの接続

**動画　FFCの接続と取り回し、TPS43の収納**（右手側の例・20秒・無音）

動画は右手側の例です。TPS43をケースに収めるときは、タッチ面を上にして、**左手側は切り欠きを左に、右手側は右に**向けてください。

<video class="video-embed" controls playsinline preload="metadata" aria-label="FFCの接続と取り回し、TPS43の収納（右手側）" src="{{ '/nickey44a-pad-v2/videos/ffc-tps43.mp4' | relative_url }}">
  <a href="{{ '/nickey44a-pad-v2/videos/ffc-tps43.mp4' | relative_url }}">動画を開く（MP4）</a>
</video>

1. 基板の裏面を上にして置き、**「TPS43」と印字されたコネクター**を確認します。FFCケーブルの先端は、青い補強板が上（基板から離れる側）、金属の接点面が下（基板側）になる向きにします。

   ![基板裏面のTPS43コネクターと、青い補強板を上に向けたFFCケーブル]({{ '/nickey44a-pad-v2/images/ffc/A7V00406.JPG' | relative_url }})

2. コネクターの黒いロックをそっと起こします。白いコネクター本体は動かさず、黒い可動部だけを開いてください。

   ![専用基板のコネクターの黒いロックを起こした状態]({{ '/nickey44a-pad-v2/images/ffc/A7V00407.JPG' | relative_url }})

3. ロックを開いたまま、FFCケーブルをコネクターの奥までまっすぐ差し込みます。青い補強板が上のままになっていることと、左右に傾いていないことを確認してください。

   ![青い補強板を上に向け、FFCケーブルを専用基板のコネクターに差し込んだ状態]({{ '/nickey44a-pad-v2/images/ffc/A7V00408.JPG' | relative_url }})

4. ケーブルが抜けないように支えながら、黒いロックを倒して閉じます。ロックが浮いておらず、ケーブルが斜めに差さっていないことを確認します。

   ![専用基板のコネクターのロックを閉じた状態]({{ '/nickey44a-pad-v2/images/ffc/A7V00409.JPG' | relative_url }})

5. 接続したケーブルのもう一方の端を、TPS43コネクターのすぐ隣にある四角い穴へ通し、基板の表側へ出します。ケーブルを引っ張ったり、穴の縁で強く折り曲げたりしないでください。

   ![TPS43コネクターの隣の四角い穴にFFCケーブルを通し、基板の表側へ出した状態]({{ '/nickey44a-pad-v2/images/ffc/A7V00410.JPG' | relative_url }})

#### TPS43側のFFCケーブルの接続

[TPS43側のスライド式ロックの操作を動画で見る（9.35秒から）]({{ '/nickey44a-pad-v2/videos/ffc-tps43.mp4' | relative_url }}#t=9.35)

1. TPS43の裏面（緑色の基板に部品が載っている面）を上にして置き、コネクターを確認します。

   ![TPS43裏面のFFCコネクター。黒いロックが閉じた状態]({{ '/nickey44a-pad-v2/images/ffc/A7V00411.JPG' | relative_url }})

2. TPS43側はスライド式のロックです。黒い部分の両端を均等に、ケーブルを差し込む側へ少し引き出します。**専用基板側のようにロックを起こさないでください。** ロックはコネクター本体から取り外しません。

   ![TPS43の黒いロックを差し込み口側へ引き出した状態]({{ '/nickey44a-pad-v2/images/ffc/A7V00412.JPG' | relative_url }})

3. ケーブルの反対側の先端も、写真のように青い補強板が上（TPS43の基板から離れる側）、金属の接点面が下になる向きで、奥までまっすぐ差し込みます。

   ![TPS43のコネクターにFFCケーブルを差し込んだ状態]({{ '/nickey44a-pad-v2/images/ffc/A7V00413.JPG' | relative_url }})

4. ケーブルを支えながら、黒いロックの両端をコネクター本体側へ均等に押し戻して固定します。青い補強板が上を向き、ロックが左右均等に閉じていることを確認してください。

   ![TPS43側のロックを閉じ、青い補強板が上を向いたFFCケーブルを固定した状態]({{ '/nickey44a-pad-v2/images/ffc/A7V00414.JPG' | relative_url }})

左右とも接続先が「TPS43」であり、両端の向きとロックに問題がないことを確認してから、Firmwareの書き込みと動作確認へ進んでください。コネクターがロックされている状態でケーブルを抜かないでください。

## 💾 専用Firmwareの書き込み

[専用基板版のFirmware（v1.0）](https://github.com/nixiy/zmk-config-nickey44a-pad-v2/tree/main/firmware/v1.0) を開き、左右のUF2をダウンロードします。

**保存する前に、リポジトリ名の末尾が `-pad-v2` であることを確認してください。** 42キー版とファイル名が同じです。基板の印字が `v1.0` でも、専用基板版のリポジトリ名には `v2` が付きます。

| 書き込む側 | ファイル | 役割 |
| --- | --- | --- |
| 左 | `nickey44a_l.uf2` | 右側に入力を送信 |
| 右 | `nickey44a_r.uf2` | PCやスマートフォンに接続 |

1. 電池を外した状態で、片側ずつXIAOをPCにUSB接続します。
2. XIAOのリセットボタンを素早く2回押します。
3. 表示されたドライブに、その側のUF2をコピーします。再起動したら反対側も同じ手順で書き込みます。

通常の書き込みに `settings_reset.uf2` は不要です。ドライブが表示されない場合は[共通の書き込み手順]({{ '/guides/firmware/' | relative_url }})をご覧ください。

## ✅ ケースを閉じる前の動作確認

左右にFirmwareを書き込み、TPS43の接続を確認してから、両側に給電して右側をPCにUSB接続します。トラックパッドはケースの外で支えてください。

- 左右のキーが入力できることを確認します。初期配列ではトラックパッド直下の親指キーは左がWin、右がDeleteです。
- 右パッドを1本指でなぞると、カーソルが動きます。
- 横に長い表を開き、左パッドを2本指ですぐに上下になぞると、横方向にスクロールします。左パッドは1本指でなぞってもカーソルが動きません。

操作の一覧は[専用基板版のジェスチャガイド](https://github.com/nixiy/zmk-config-nickey44a-pad-v2/blob/main/docs/gestures.md)にあります。

## 🛠️ ケースとトラックパッドの取り付け

動作確認を終えたら、電源をOFFにしてUSBケーブルと電池を外します。

### マグネットとケース

**直径6 mm・厚さ3 mm**のマグネットを左右のボトムケースに各5個取り付けます。ケースを重ねたときに、向かい合うマグネットが引き合うようにします。反対側のマグネットは対応する位置ごとに極性を確認してから取り付けてください。斜めに入った場合は無理に押し込まないでください。

写真では、ボトムケースの内側の5か所にマグネットを取り付けた状態です。組み付け前に、マグネットが浮いていないことを確認してください。

### FFCケーブルの取り回しとパッドの固定

[FFCを穴に通す場面から見る]({{ '/nickey44a-pad-v2/videos/ffc-tps43.mp4' | relative_url }}#t=4.85) ／ [TPS43を枠に収める場面から見る]({{ '/nickey44a-pad-v2/videos/ffc-tps43.mp4' | relative_url }}#t=14.2)

TPS43のタッチ面を上にしたとき、切り欠きは**左手側では左、右手側では右**を向きます。FFCはねじらず、中央付近でゆるく折り返します。

基板表側へ出したFFCケーブルは、写真のようにパッド収納部へ収めます。TPS43を裏返してケースに収める際は、ケーブルにゆるいカーブを残し、コネクターに力が掛からないようにしてください。

![ケースのTPS43用の穴から出したFFCケーブルをゆるく曲げ、裏返したTPS43に接続した状態]({{ '/nickey44a-pad-v2/images/ffc/A7V00415.JPG' | relative_url }})

TPS43のタッチ面が上を向き、ケースの枠に収まるようにします。

![TPS43のタッチ面を上にしてケースの枠に収めた状態]({{ '/nickey44a-pad-v2/images/ffc/A7V00416.JPG' | relative_url }})

専用基板版の左右別の詳しい取り回しと固定手順は準備中です。ケーブルを強く折り曲げたり、引っ張ったりしないでください。パッドやプレートが浮く場合は、ネジで押さえ込まず、ケーブルがケースの縁やネジ穴に掛かっていないかを確認してください。

{% comment %}撮影 10・14〜16：左右ごとの折りたたみ途中、収納位置、固定途中、固定後。実物の工程順に掲載する。{% endcomment %}

### ケースの固定

[電源スイッチカバーの取り付けを動画で見る（13.5秒から）]({{ '/nickey44a-pad-v2/videos/power-switch-install.mp4' | relative_url }}#t=13.5)

1. **電源スイッチカバーを取り付けます。** 基板をケースに収める前に、カバーのくぼみをスライドスイッチのつまみに合わせます。カバーの出っ張りが基板の外側を向くようにします。無理な力を掛けず、カバーを動かすとスイッチのつまみも動くことを確認してください。

   ![基板側面の電源スライドスイッチにつまみを操作するための白いカバーを取り付けた状態]({{ '/nickey44a-pad-v2/images/assembly/power-switch-cover.jpg' | relative_url }})

2. 基板とトッププレートを合わせ、TPS43を収納部に収めます。ボトムケースは内側を上にして置きます。写真のように、スイッチ穴・電池部分の開口部が揃っていることを確認してから、基板とトッププレートを一緒にボトムケースへ収めます。

   ![マグネット5個を取り付けたボトムケースと、基板・トッププレート・TPS43を組み合わせた状態]({{ '/nickey44a-pad-v2/images/assembly/case-before-assembly.jpg' | relative_url }})

3. ケースの縁、USB端子、電池端子、電源スイッチカバーが正しい位置に収まっていることを確認します。FFCケーブルを挟んでいないか確認し、各部品に浮きや隙間がある場合は無理に押し込まないでください。ネジを締める前に電源スイッチカバーがスムーズに動くことも確認します。

   ![基板とトッププレートをボトムケースへ収め、トラックパッドとスイッチ穴が揃った状態]({{ '/nickey44a-pad-v2/images/assembly/case-seated.jpg' | relative_url }})

4. ケース分解時の写真を参照し、**M2 × 5 mm**の固定ネジを表側に5本、裏側に1本締めます。もう片側も同じ手順で組み付けてください。

### キースイッチとキーキャップ

ケースとパッドの固定を終えたら、キースイッチの金属ピンに曲がりがないことを確認し、ソケットに合わせてまっすぐ差し込みます。途中で引っ掛かる場合は押し込まず、ピンの位置を確認してください。左右に22個ずつ取り付けたら、キーキャップを装着します。

## 🔋 電池と無線接続

1. 組み立て後、電源をOFFにした状態で、極性表示に合わせて単4電池を左右に1本ずつ入れ、電池カバーを取り付けます。
2. 両側の電源を入れ、未登録の接続先スロットを選びます。
3. PCやスマートフォンのBluetooth設定で **Nickey44A-PAD-V2** を選びます。
4. 左右の全44キーと両方のトラックパッドが動作することを確認します。

[初期キーマップ](https://github.com/nixiy/zmk-config-nickey44a-pad-v2/blob/main/keymap-drawer/nickey44a.svg)と[無線接続の手順]({{ '/guides/wireless/' | relative_url }})も参照してください。キーの割り当ては[DYA Studio]({{ '/guides/dya-studio/' | relative_url }})で変更できます。

## 🧯 トラブルシューティング

**キーは入力できてもトラックパッドが動かないとき**は、まず左右のFirmwareの入手先を確認します。配線を確認する際はUSBケーブルと電池を外し、接続先が「TPS43」側であること、FFCの向きと差し込み、XIAOのGNDの接合を確認してください。

**1キーだけ反応しないとき**は、キースイッチのピンの曲がりやソケットの浮きを確認します。USBや無線接続の問題は[共通トラブルシューティング]({{ '/guides/troubleshooting/' | relative_url }})をご覧ください。
