# Clean-room statement

[日本語は下にあります](#クリーンルーム方針)

## What was used

OpenNCD BIOS was written from four kinds of source, and nothing else:

1. The public documentation on the [NeoGeo Development Wiki](https://wiki.neogeodev.org/): BIOS calls, BIOS RAM locations, the program header, the memory card format, memory mapped registers, the CD file types.
2. The hardware behaviour written down in open-source emulators: MAME, FinalBurn Neo, the NeoCD libretro core and Raine. These say what a register does when it is written. They do not contain the BIOS.
   - Since version 2.1 this includes the comments in the NeoCD core's own high-level BIOS replacement (`hlebios.cpp`). Its authors record what they saw a console do from the outside: which RAM bytes hold which values, and what a call leaves behind. Only such game-visible facts were taken from it (for example the heartbeat at `$10FE84`, the counter at `$10F749`, and that a posted CD audio request is cleared). No code was taken.
3. The behaviour of NeoRaine 1.4.3 itself, which expects certain routines at fixed ROM addresses. NeoRaine is distributed as a program without matching source, so where the source of later Raine versions did not settle a question, the emulator's own program was examined (for 2.7: what its upload handler expects in the destination pointer). That is the emulator, not a BIOS.
4. Observation of how the test games call the BIOS and which ROM addresses they read.
   - Since version 2.5 this includes reading the code of a game's own file loader (`EXT_SYS.PRG` of Samurai Shodown RPG). That loader is part of the game, not of the BIOS. It shows which RAM locations it fills in, which it waits on and where it expects a sector to appear; the BIOS side of that exchange was then written to fit. The sector buffer address `$111204` and the countdown at `$10F688` are also noted in a comment in MAME's `neogeocd.cpp`. For 2.7 the layout of the loading screen data at `$120000` was taken the same way: from the part of that loader which reads such data, and from the data and the progress routine Art of Fighting 3 loads for its own screen.

## What was not done

The original BIOS images were **never disassembled, traced or copied from**. They were used in two ways only:

- As a black box: run the same game with the same input and compare what comes out. Up to 2.3 that meant the picture and the audio track that gets opened. Since 2.4 it also means the commands that reach the sound CPU, the sample addresses the sound chip is given, and the contents of the sound program memory and the sample memory after the run. For 2.5, main memory was dumped at intervals as well, to see how far a game gets. All of these are results of running the game; none is BIOS code. Tools that record the program counter were only ever run with this BIOS, never with an original one.
- After the fact: a byte-by-byte comparison of the finished image against them, to measure similarity.

## Where the image matches an original ROM, and why

Run `tools/similarity_check.py` against your own reference ROM to reproduce this. For version 2.7, against the two reference images available to the author:

| Measure | Result |
|---|---|
| Code bytes in use (tables excluded) | 9,077 |
| Bytes equal at the same offset | 89 at most |
| Runs of 12 or more bytes that also occur anywhere in the reference | 28 at most |

The shared runs fall into these groups:

- **Hardware register sequences.** Writing a value to the decoder's register select port and then to its data port produces the same bytes no matter who writes the code, for example `13FC 000A 00FF 0101 13FC 0000 00FF 0103`. The same goes for the video registers.
- **Accesses dictated by the documented program header**, such as reading the region byte and indexing the per-region pointers at `$116`.
- **The string `0123456789ABCDEF`** used to print hexadecimal numbers.
- **One deliberate landmark** (see below).

Other places that necessarily agree with the original:

- **The exception vector and jump table addresses.** Games call `$C00444`, `$C0056A` and so on directly. The addresses are the interface.
- **The data tables at `$C02000`, `$C03000` and `$C04000`** (direction, distance and sine). Games read them straight from ROM, so they must hold the same mathematical functions. They are produced by the formulas in `tables.py`. The sine table differs from the original in four words where the original is mathematically inexact.
- **The memory card layout**, matched to save files so that existing saves stay readable, including two fixed header bytes.

Everything else is original, including the random table at `$C04200`, the font, the palette and the loading screen.

## The landmark block at `$C0B000`

Versions of Raine newer than NeoRaine 1.4.3 do not use fixed addresses (confirmed with Raine 0.98, which finds the routines through this block). They scan the BIOS for short instruction sequences to find the loading screen routines, the palette and the tiles. To give that scan something to find, `bios.s` contains a block of 8 to 16 byte sequences built from the search conditions in Raine's source code. They were not copied from an original BIOS, but because Raine's conditions were derived from one, the same sequences also exist there.

Only the jump instructions in that block are ever executed. If you prefer an image without it, delete the block marked "Landmarks" in `src/bios.s` and the matching assertions in `build.py`. MAME, the NeoCD libretro core and NeoRaine 1.4.3 do not use it; Raine 0.98 will not start without it.

## Not legal advice

This document describes how the software was made. It is not a legal opinion. If you intend to redistribute the ROM commercially, consult a lawyer.

---

# クリーンルーム方針

## 根拠にしたもの

OpenNCD BIOS は、次の 4 種類の情報だけをもとに書いています。

1. [NeoGeo Development Wiki](https://wiki.neogeodev.org/) の公開仕様。BIOS コール、BIOS が使う RAM、プログラムヘッダ、メモリーカード形式、メモリマップトレジスタ、CD のファイル種別など。
2. オープンソースのエミュレータ（MAME、FinalBurn Neo、NeoCD libretro コア、Raine）のソースに書かれたハードウェアの挙動。「このレジスタに書くと何が起きるか」が書かれているもので、BIOS そのものは含まれていません。
   - バージョン 2.1 からは、NeoCD コアが内蔵する独自の BIOS 代替実装（`hlebios.cpp`）のコメントも参照しています。そこには、本体を外から観察して分かったこと（RAM のどのバイトにどんな値が入るか、あるコールの後に何が残るか）が書かれています。そこから採ったのは、ゲームから見える事実だけです（`$10FE84` のハートビート、`$10F749` のカウンタ、Z80 RAM に置かれた CD-DA 要求が消去されること、など）。コードは採っていません。
3. NeoRaine 1.4.3 本体の挙動。このエミュレータは ROM の決まった番地に特定のルーチンがあることを前提にしています。NeoRaine は対応するソースなしで配布されているため、後の Raine のソースで分からない点は、エミュレータ本体のプログラムを調べました（2.7 では、アップロード処理が転送先ポインタに何を期待しているか）。調べたのはエミュレータであって、BIOS ではありません。
4. テストしたゲームが BIOS をどう呼び、ROM のどの番地を読むかの観察。
   - バージョン 2.5 からは、ゲームが自前で持つファイルローダー（武士道烈伝の `EXT_SYS.PRG`）のコードを読むことも含みます。このローダーはゲームの一部であり、BIOS ではありません。そこから分かるのは、ローダーが RAM のどこに値を入れ、どこを待ち、セクタがどこに現れると期待しているかです。BIOS 側の動作は、それに合うように新しく書きました。セクタバッファの番地 `$111204` と `$10F688` のカウントダウンは、MAME の `neogeocd.cpp` のコメントにも書かれています。2.7 で実装した `$120000` のロード画面用データの形式も同じ方法で調べました。このローダーの中でそのデータを読んでいる部分と、龍虎の拳 外伝が自前の画面用に読み込むデータおよび進捗ルーチンが根拠です。

## やっていないこと

純正 BIOS のイメージは、**逆アセンブルも、トレースも、流用もしていません**。使い道は次の 2 つだけです。

- ブラックボックスとしての比較。同じゲームに同じ入力を与え、出てくるものを見比べる。2.3 までは画面と、開かれる音声トラック。2.4 からは、サウンド CPU に届くコマンド、サウンドチップに渡されるサンプルの番地、実行後のサウンドプログラム用メモリとサンプル用メモリの内容も比べています。2.5 では、ゲームがどこまで進むかを見るために、メインメモリも一定間隔で書き出しました。どれもゲームを動かした結果であり、BIOS のコードではありません。プログラムカウンタを記録する道具は、この BIOS で動かすときにだけ使い、純正 BIOS では一度も使っていません。
- 完成後の検査。出来上がったイメージとバイト単位で比較し、どれだけ似ているかを測る。

## 純正 ROM と一致する箇所とその理由

`tools/similarity_check.py` に手元の参照 ROM を与えれば、同じ検査を再現できます。バージョン 2.7 を、作者の手元にある 2 つの参照イメージと比べた結果は次のとおりです。

| 項目 | 結果 |
|---|---|
| 使用中のコードのバイト数（数表を除く） | 9,077 |
| 同じ番地で一致するバイト数 | 最大 89 |
| 参照側のどこかにも現れる 12 バイト以上の並び | 最大 28 か所 |

共通の並びの内訳は次のとおりです。

- **ハードウェアレジスタへの書き込み列。** デコーダのレジスタ選択ポートに値を書き、続けてデータポートに書く、という操作は、誰が書いても同じバイト列になります（例: `13FC 000A 00FF 0101 13FC 0000 00FF 0103`）。ビデオ系のレジスタも同様です。
- **公開されているプログラムヘッダの仕様から決まるアクセス。** リージョンの値を読んで `$116` のリージョン別ポインタを引く処理など。
- **16 進表示用の文字列 `0123456789ABCDEF`。**
- **意図的に置いた目印 1 か所**（後述）。

このほか、必然的に純正と一致する箇所があります。

- **例外ベクタとジャンプテーブルの番地。** ゲームは `$C00444` や `$C0056A` を直接呼びます。番地そのものがインターフェースです。
- **`$C02000`、`$C03000`、`$C04000` の数表**（方向・距離・正弦）。ゲームが ROM から直接読むので、同じ数学関数の値が入っている必要があります。中身は `tables.py` の数式から生成しています。正弦表は、純正側が数学的に不正確な 4 語だけ値が異なります。
- **メモリーカードの記録形式。** 既存のセーブデータを読めるよう、セーブファイルの並びに合わせています（ヘッダの固定値 2 バイトを含む）。

それ以外はすべて独自です。`$C04200` の乱数表、フォント、パレット、ロード画面も含みます。

## `$C0B000` の目印ブロック

NeoRaine 1.4.3 より後の Raine は固定番地を使わず（Raine 0.98 がこのブロック経由でルーチンを見つけることを確認済み）、BIOS の中から短い命令の並びを検索して、ロード画面のルーチン、パレット、タイルの場所を割り出します。その検索に引っかかるよう、`bios.s` には 8〜16 バイトの並びを集めたブロックを置いています。これは Raine のソースに書かれた検索条件から作ったもので、純正 BIOS から写したものではありません。ただし Raine の検索条件が純正 BIOS をもとに決められているため、結果として純正側にも同じ並びがあります。

このブロックで実際に実行されるのはジャンプ命令だけです。目印のないイメージがよければ、`src/bios.s` の "Landmarks" と書かれたブロックと、`build.py` の対応する検査を削除してください。MAME、NeoCD libretro コア、NeoRaine 1.4.3 はこの目印を使いません。Raine 0.98 はこれがないと起動しません。

## 法的助言ではありません

この文書はソフトウェアの作り方を説明するもので、法的な見解ではありません。ROM を商用で再配布する場合は専門家に確認してください。
