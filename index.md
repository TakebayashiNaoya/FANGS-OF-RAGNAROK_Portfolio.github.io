<style>
/* ===== 霜と鉄のテーマ ===== */

html {
    background: #f7f8f9;
}

body {
    max-width: 960px;
    margin: 0 auto;
    padding: 32px 40px 80px;
    background: #ffffff;
    color: #24292f;
    font-family: "Yu Gothic UI", "Meiryo", sans-serif;
    line-height: 1.8;
    border-left: 1px solid #dde2e7;
    border-right: 1px solid #dde2e7;
}

h1 {
    margin: 24px 0 8px;
    color: #1f2a36;
    font-size: 2.6em;
    letter-spacing: 0.12em;
    text-align: center;
    border-bottom: 3px solid #c45c34;
    padding-bottom: 10px;
}

h2 {
    margin-top: 56px;
    padding: 8px 14px;
    color: #ffffff;
    background: linear-gradient(90deg, #1f2a36 0%, #3b4d60 100%);
    border-left: 6px solid #c45c34;
    border-radius: 2px;
}

h3 {
    margin-top: 40px;
    color: #1f2a36;
    border-bottom: 2px solid #8fa3b6;
    padding-bottom: 4px;
}

h4 {
    margin-top: 28px;
    color: #3b4d60;
    border-left: 4px solid #c45c34;
    padding-left: 8px;
}

a {
    color: #2f5d86;
    text-decoration: none;
}

a:hover {
    color: #c45c34;
    text-decoration: underline;
}

hr {
    border: none;
    height: 2px;
    margin: 32px 0;
    background: linear-gradient(90deg, transparent, #8fa3b6, transparent);
}

img {
    max-width: 100%;
    border: 1px solid #dde2e7;
    border-radius: 4px;
}

table {
    border-collapse: collapse;
    margin: 16px 0;
    width: 100%;
}

table > thead > tr > th {
    background: #3b4d60;
    color: #ffffff;
    padding: 8px 12px;
    text-align: left;
    border: 1px solid #3b4d60;
}

table > tbody > tr > td {
    padding: 8px 12px;
    border: 1px solid #dde2e7;
    vertical-align: top;
}

table > tbody > tr:nth-child(even) > td {
    background: #f3f5f7;
}

table > tbody > tr:hover > td {
    background: #fbefe9;
}

pre {
    background: #1f2a36;
    border-radius: 4px;
    padding: 12px 16px;
    overflow-x: auto;
}

pre code {
    color: #e6edf3;
    background: transparent;
}

:not(pre):not(.hljs) > code {
    background: #eef1f4;
    color: #8a3a1c;
    padding: 1px 6px;
    border-radius: 3px;
}

details {
    margin: 12px 0;
    border: 1px solid #dde2e7;
    border-radius: 4px;
    background: #fafbfc;
}

details > summary {
    cursor: pointer;
    padding: 8px 12px;
    font-weight: bold;
    color: #1f2a36;
    list-style: none;
}

details > summary::before {
    content: '▶ ';
    color: #c45c34;
}

details[open] > summary::before {
    content: '▼ ';
}

details > summary:hover {
    background: #f3f5f7;
}

details > ul {
    margin: 0 12px 12px;
}

blockquote {
    margin: 16px 0;
    padding: 8px 16px;
    color: #3b4d60;
    background: #f3f5f7;
    border-left: 4px solid #8fa3b6;
}

strong {
    color: #8a3a1c;
}

p > a[href*="%E7%9B%AE%E6%AC%A1"] {
    display: inline-block;
    margin-top: 8px;
    padding: 2px 12px;
    font-size: 0.9em;
    color: #ffffff;
    background: #3b4d60;
    border-radius: 12px;
    transition: transform 0.15s, box-shadow 0.15s;
}

p > a[href*="%E7%9B%AE%E6%AC%A1"]:hover {
    transform: translateY(-2px);
    box-shadow: 0 5px 14px rgba(59, 77, 96, 0.4);
    text-decoration: none !important;
}
</style>

# FANGS OF RAGNAROK

---

説明資料：https://takebayashinaoya.github.io/FANGS-OF-RAGNAROK_Portfolio.github.io/  
ソースコード：https://github.com/TakebayashiNaoya/FANGS-OF-RAGNAROK  
ROM：https://github.com/TakebayashiNaoya/FANGS-OF-RAGNAROK/releases/tag/rom-latest  

---

## 自己紹介
### 氏名：竹林尚哉（たけばやしなおや）
 <img src="Assets/Takebayashi.png" width="300">

本校に入学する前は、3年間溶接工として働いておりました。  
将来のキャリアを考えたとき、やはり好きなことを仕事にしたいと考え、ゲームプログラマーを目指すようになりました。
 

**趣味** : ドライブ、旅行  
**特技** : 溶接  
**休日の過ごし方** : 積みゲーの消化、ネッ友とゲーム  
**好きなゲームジャンル** : MMO、FPS、RPG、謎解き、サンドボックス、レース  
**最近遊んだゲーム** : サブノーティカ2、リズム天国、スターフォックス

**長所** :   
- **行動力** : 何をするにしても動き出しが速く、躊躇いがありません。試行回数が増える分、リカバリーも速いです。
- **正直者** : 言い訳や嘘をつくのが嫌い（できない）です。そのため、前職でも信用して仕事を任せていただいていました。
- **大体なんとかできる** : 時間がなくても大体なんとかできます。前職では「間に合わないはありえない」と口癖のように言われてきました。そのような環境に身を置いたことで、「間に合わない」のではなく「間に合わせようとしていない」だけだと気付きました。それ以降、緊急の仕事が舞い込んできても、きちんと期日までに終わらせてきました。

---

## 目次

- [1. プロジェクト概要](#1-プロジェクト概要)
  - [作品概要](#作品概要)
  - [ゲーム内容](#ゲーム内容)
  - [担当ソースコード](#担当ソースコード)
- [2. エンジンの基盤](#2-エンジンの基盤)
  - [タグ付き確保によるメモリの可視化](#タグ付き確保によるメモリの可視化)
  - [エラー出力を2関数に統一](#エラー出力を2関数に統一)
  - [計測用のProfile構成を追加](#計測用のprofile構成を追加)
- [3. 描画の土台](#3-描画の土台)
  - [バッファ数分のアロケーターでCPUとGPUを並列化](#バッファ数分のアロケーターでcpuとgpuを並列化)
  - [タイムスタンプによるGPU時間の計測](#タイムスタンプによるgpu時間の計測)
  - [PSOの事前生成と、ルートCBVでの行列渡し](#psoの事前生成とルートcbvでの行列渡し)
- [4. モデルの読み込み](#4-モデルの読み込み)
  - [glTF経由で独自形式に事前変換](#gltf経由で独自形式に事前変換)
  - [頂点は事前計算、骨は毎フレーム計算](#頂点は事前計算骨は毎フレーム計算)
- [5. テクスチャ](#5-テクスチャ)
  - [BC圧縮のDDSでGPUメモリを約1/50に](#bc圧縮のddsでgpuメモリを約150に)
  - [テクスチャ解像度を1024に制限](#テクスチャ解像度を1024に制限)
  - [GPUと同じ区分式でsRGB変換](#gpuと同じ区分式でsrgb変換)
  - [毛のメッシュだけ裏面を描画](#毛のメッシュだけ裏面を描画)

---

## 1. プロジェクト概要

### 作品概要

| 項目 | 内容 |
|------|------|
| タイトル | FANGS OF RAGNAROK |
| 制作人数 | 1人 |
| 製作期間 | 2026年11月～現在 |
| ゲームジャンル | 3Dアクション（ソウルライク） |
| プレイ人数 | 1 |
| 対応ハード | PC (Windows 11) / Xbox One（UWP、対応予定） |
| 使用言語 | C++20、HLSL |
| エンジン | 自作（DirectX12） |
| 使用ライブラリ | Dear ImGui、DirectXMath |
| 使用ツール | Visual Studio 2026<br>PIX<br>Blender<br>texconv<br>GitHub<br>Plastic SCM |
| 計測環境 | RTX 4060 Laptop（資料の数字はすべてこの環境で測ったもの） |
| GitHub URL | [https://github.com/TakebayashiNaoya/FANGS-OF-RAGNAROK](https://github.com/TakebayashiNaoya/FANGS-OF-RAGNAROK) |

[⇑目次に戻る](#目次)

### ゲーム内容

北欧神話を世界観とした3Dアクションゲームです。  
プレイヤーは狼1匹を操作して神々の軍勢と戦い、最終ボスのオーディンを倒すとクリアです。  
5分間の雑魚戦でレベルとアイテムを集め、5分たつとオーディン戦に入ります。

[⇑目次に戻る](#目次)

### 担当ソースコード

1人で制作しているため、`ThirdParty/` 以外はすべて自分で書いています。

<details>
<summary>エンジン（FangEngine）</summary>

- FangEngine/
  - Main.cpp
  - Application (.cpp / .h)
  - Core/
    - Log (.cpp / .h)
    - Noncopyable.h
    - Memory/
      - Memory (.cpp / .h)
    - Math/
      - Math.h
      - Vector.h
      - Matrix.h
      - Quaternion.h
  - Render/
    - RenderContext (.cpp / .h)
    - DebugOverlay (.cpp / .h)
    - CpuProfiler (.cpp / .h)
    - GpuProfiler (.cpp / .h)
    - Shader (.cpp / .h)
    - RootSignature (.cpp / .h)
    - PipelineState (.cpp / .h)
    - ConstantBuffer (.cpp / .h)
    - VertexBuffer (.cpp / .h)
    - IndexBuffer (.cpp / .h)
    - Model (.cpp / .h)
    - ModelData (.cpp / .h)
    - ModelPass (.cpp / .h)
    - Texture (.cpp / .h)
    - TextureData (.cpp / .h)
  - Shaders/
    - ModelVertexShader.hlsl
    - ModelPixelShader.hlsl

</details>

[⇑目次に戻る](#目次)

---

## 2. エンジンの基盤

### タグ付き確保によるメモリの可視化

`malloc` を包む `Memory` クラスで、確保のときに文字列のタグを付け、未解放のメモリの一覧（サイズとタグ）をImGuiの窓に出しています。  
一覧を持つのはDebugとProfileだけで、Releaseでは合計の大きさと数だけを数えます。

まとめて解放すると解放し忘れが見えなくなるため、`Memory` を破棄したときに残っているメモリは、あえて解放しません。

フレームの中だけで使う一時領域は、標準ライブラリで足りるため、`StackAllocator` を自作せず `std::pmr::monotonic_buffer_resource` を使う予定です。

[⇑目次に戻る](#目次)

### エラー出力を2関数に統一

エラーは `core::LogError` と `core::LogIfFailed` の2つにまとめ、コンソールの窓は消しました。  
`LogIfFailed` は失敗していたらメッセージを出して `true` を返すため、`HRESULT` を受け取る所はすべて次の形です。

```c++
if (core::LogIfFailed(createResult, L"デバイスを作れなかった"))
{
    return false;
}
```

マクロにしても行が短くなるだけで、関数から抜ける `return` が呼ぶ側から見えなくなるため、`if` と `return` をまとめるマクロは作っていません。

[⇑目次に戻る](#目次)

### 計測用のProfile構成を追加

| 構成 | 最適化 | 計測と窓 | 使いどころ |
|---|---|---|---|
| Debug | なし | あり | デバッグレイヤーでエラーを読む |
| Profile | あり | あり | 時間を測る |
| Release | あり | なし | 配るROM |

Debugは最適化がないため時間を測っても意味がなく、Releaseは計測の窓が出ないため、最適化したまま計測できるProfileを足しました。  
Profileでは `_DEBUG` が定義されないため、`FANG_DEBUG_OR_PROFILE` という自分の定義で切り替えています。  
Releaseでは計測の関数を空にしているため、呼ぶ側に `#ifdef` は要りません。

[⇑目次に戻る](#目次)

---

## 3. 描画の土台

### バッファ数分のアロケーターでCPUとGPUを並列化

コマンドアロケーターと定数バッファが1つだと、GPUが前のフレームを描き終わるまで、CPUは次の指示を書けません。  
スワップチェーンのバッファの数だけ持てば、CPUが次のフレームを書く間にGPUが前のフレームを描けるため、1フレームの時間が「CPU＋GPU」から「遅いほう」に縮みます。

 <img src="Assets/CpuGpu_Overlap.png" width="760">

[⇑目次に戻る](#目次)

### タイムスタンプによるGPU時間の計測

`steady_clock` ではCPUがGPUに指示を渡した時刻までしか測れないため、フレームの最初と最後にGPUのタイムスタンプを書かせる `GpuProfiler` を作りました。  
値はGPUが書き終わるまで読めないため、同じ番号のフェンスを待ってから読みます。窓に出るのは2フレーム前の値です。

PIXで同じフレームを測り、自分の計測が正しいことを確かめました。

| 計測 | 値 |
|---|---|
| 自作の窓（GPU処理） | 0.01ms |
| PIX（コマンドリストの実行時間） | 0.012ms |

 <img src="Assets/Pix_CommandList.png" width="600">

[⇑目次に戻る](#目次)

### PSOの事前生成と、ルートCBVでの行列渡し

#### パイプラインは起動時に作る

作るときにシェーダーのコンパイルが走ってフレームが止まるため、`PipelineState`（PSO）はフレームの中では作りません。

#### 行列はルートCBVで渡す

行列は、デスクリプタヒープを通さず、ルートシグネチャに直接置いた定数バッファ（ルートCBV）で渡しています。  
CPUで毎回転置すると、忘れても警告が出ないため、HLSLの側を `row_major` と宣言してCPUの並びのまま読ませています。

#### 深度バッファ

深度は `D32_FLOAT` です。遠くの精度を上げるReverse-Zは、遠くのちらつきが実際に見えたら入れます。

[⇑目次に戻る](#目次)

---

## 4. モデルの読み込み

狼のモデル（7メッシュ、20,276頂点、23,744三角形、骨57本）を読み込んで描きました。  
最初の段では、形と向きが正しいかを確かめるため、テクスチャの前に法線の色で描いています。

 <img src="Assets/Wolf_Normal.png" width="600">

### glTF経由で独自形式に事前変換

起動のたびにJSONを読んで座標系を直すのは無駄なため、事前に自作の形式 `.fmodel` に焼き、ゲームはバイト列を写すだけにしています。

| 案 | 判断 |
|---|---|
| FBXから直接焼く | 不採用。読むのにC++のライブラリが要るうえ、Blenderで付け直したテクスチャの付き方を、もう一度作ることになる |
| OBJ | 不採用。骨とアニメーションが入らない |
| ゲームがglTFを直接読む | 不採用。起動のたびにJSONの解析と座標の反転が走る |
| **FBX ➡ glTF ➡ `.fmodel`** | **採用**。モデルとアニメーションを同じglTFから読むため、骨の並びがずれない |

glTFは右手系、エンジンは左手系のため、焼くときにz座標を反転しています。

[⇑目次に戻る](#目次)

### 頂点は事前計算、骨は毎フレーム計算

素材だけで決まるもの（頂点の座標、インデックス）は焼き、遊んでいる間に変わるもの（ワールド行列、アニメーションのブレンド、IK）は毎フレーム計算します。  
ブレンドとIKは頂点（20,276個）ではなく骨（57本）にかけるため、毎フレームでも軽く済みます。

読み込みを別のスレッドに出すときに「読む」と「GPUに作る」を分けられるよう、ファイルを読む `LoadModel` とGPUのバッファを作る `Model` の間に、中身だけの型 `ModelData` を挟んでいます。

[⇑目次に戻る](#目次)

---

## 5. テクスチャ

### BC圧縮のDDSでGPUメモリを約1/50に

GPUはPNGを読めず、1ピクセル4バイトに展開して載せることになるため、GPUが圧縮したまま読めるBC形式のDDSを使っています。  
ベースカラーは `BC7_UNORM_SRGB`（1ピクセル1バイト）、毛の透明度は1チャンネルの `BC4_UNORM`（1ピクセル0.5バイト）です。DDSは、ファイルの大きさがそのままGPUのメモリの大きさになります。

| テクスチャ | PNGのファイル | PNGを展開してGPUに載せた場合 | DDS（1024に縮めたもの） |
|---|---|---|---|
| 体のベースカラー | 42.2MB | 89.5MB | 1.4MB |
| 毛の透明度 | 3.8MB | 89.5MB | 0.7MB |
| 口のベースカラー | 4.0MB | 22.4MB | 1.4MB |
| 目 | 0.04MB | 0.35MB | 0.09MB |
| **合計** | 50.0MB | 201.7MB | **3.6MB** |

「PNGを展開してGPUに載せた場合」は、元の解像度のまま1ピクセル4バイトに展開し、ミップを全段付けたときの計算値です。

DDSはもうGPUが読む並びになっているため、独自の形式は作っていません。  
DirectXTK12はまだ入れておらず、ヘッダーを読んで写すだけのためにライブラリを1つ足すのは見合わないため、`CreateDDSTextureFromFile` は使わずに自作しました。

テクスチャの有無でシェーダーとルートシグネチャを分けずに済むよう、テクスチャのないマテリアルには1×1の白いテクスチャを貼り、色の係数だけで色を付けています。

[⇑目次に戻る](#目次)

### テクスチャ解像度を1024に制限

素材のテクスチャ（4096×4096）を2048と1024に縮め、見た目と計測値を比べました。

| 項目 | 4096 | 2048 | 1024 |
|---|---|---|---|
| 見た目（1.6m） | <img src="Assets/Tex_4096_Full.png" width="220"> | <img src="Assets/Tex_2048_Full.png" width="220"> | <img src="Assets/Tex_1024_Full.png" width="220"> |
| 見た目（0.3mまで寄る） | <img src="Assets/Tex_4096_Zoom.png" width="220"> | <img src="Assets/Tex_2048_Zoom.png" width="220"> | <img src="Assets/Tex_1024_Zoom.png" width="220"> |
| DDSの合計 | 39.2MB | 14.1MB | 3.6MB |
| GPUのメモリ（プロセス全体） | 98.3MB | 74.3MB | 64.3MB |
| 読み込み | 48〜53ms | 20〜22ms | 10ms |
| モデルのドローの合計（PIX、横） | 122.9µs | 122.9µs | 117.8µs |
| 1フレームのGPU時間 | 0.18〜0.19ms | 0.18〜0.19ms | 0.18〜0.19ms |

0.3mまで寄ると、解像度を下げるほど毛の筋がぼけますが、ふだんの距離ではほとんど見分けられません。  
CEDECの過去の講演資料などを見ると、同じ世代のPS4のゲームではテクスチャを一辺1024にとどめているものが多かったため、それを目安に1024にしました。

#### 1024を超えるテクスチャは読まない

1024を超えていればファイルパスと解像度をエラーで出します。  
ピクセルを読む前に止まるため、大きい素材がメモリに載ることもありません。

[⇑目次に戻る](#目次)

### GPUと同じ区分式でsRGB変換

描き先を `_SRGB` にするとImGuiの窓が白っぽくなるため、描き先は `UNORM` のままにし、`_SRGB` で読んだテクスチャをピクセルシェーダーの最後でsRGBに戻しています。

よく見る `pow(c, 1/2.2)` で戻すと、暗い色ほど明るく浮き、黒に近い所が灰色がかって見えます。そのため、GPUと同じ区分式で戻しています。

| テクスチャの明るさ（0〜255） | 区分式で戻した値 | `pow(c, 1/2.2)` で戻した値 |
|---|---|---|
| 5 | 5 | **13**（2.6倍） |
| 10 | 10 | **18**（1.8倍） |
| 50 | 50 | 53 |
| 200 | 200 | 199 |

```hlsl
float3 LinearToSrgb(float3 linearColor)
{
    linearColor = saturate(linearColor);
    float3 low  = linearColor * 12.92f;
    float3 high = 1.055f * pow(linearColor, 1.0f / 2.4f) - 0.055f;
    return linearColor <= 0.0031308f ? low : high;
}
```

[⇑目次に戻る](#目次)

### 毛のメッシュだけ裏面を描画

狼の毛は、透明度のテクスチャで抜いた板6,332枚でできています。板は表からしか描かれないため、後ろから見ると毛が消えました。  
裏面も描く方法を3通り比べました。

| 案 | 後ろから見た毛 | モデルのドローの合計 | 体のピクセルシェーダーの回数 | 判断 |
|---|---|---|---|---|
| 裏面を描かない | <img src="Assets/Fur_None_Back.png" width="110"> | 102.4µs | 206,623 | 不採用。後ろから見ると毛が消える |
| 狼全体で裏面も描く | <img src="Assets/Fur_All_Back.png" width="110"> | 133.1µs | 415,303 | 不採用。閉じた体の裏面にもピクセルシェーダーが走り、回数が倍になる |
| **毛だけ裏面も描く** | <img src="Assets/Fur_MaskOnly_Back.png" width="110"> | 133.1µs | 206,623 | **採用** |

 <img src="Assets/Fur_Compare.gif" width="600">

今はピクセルシェーダーが軽く、「全体」と「毛だけ」で時間の差は出ていませんが、「毛だけ」ならピクセルシェーダーの回数が半分で済みます。ライティングを入れて重くなったら測り直します。

[⇑目次に戻る](#目次)
