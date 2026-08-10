# 翻訳用語集 — lisp-1-5

IBM 7090 版 LISP 1.5 のカードデッキを復元したこのリポジトリの、日本語訳の
訳語表と方針。訳語のゆれは記憶ではなくこのファイルで担保する。

## 翻訳対象

| ファイル | 状態 |
|---|---|
| `README` | 完了 |
| `LISP-1.5-Programmers-Manual.pdf` | 未着手 |

処理系のソース（`lisp15.asm`、`lisp15.lisp`、`lisp15-driver.lisp`）、
アセンブラのリスト（`lisp15.lst`）、パッチ、Makefile、emacs用の道具
（`pjb-asm7090.el`、`pjb-page.el`）、ジョブ制御（`wang.job`）は対象外。
`ANNOUNCE`、`VERSION`、`notes.txt`、`character-set.txt`、`head.card` も
現時点では対象外。

`LISP1.5-Bonnie-sBirthdayAssembly.pdf` は原リスティングのスキャンであり、
底本そのものなので翻訳しない。

## 確定訳語

### IBM 7090 とカードまわり

| 原語 | 訳語 | 備考 |
|---|---|---|
| card deck | カードデッキ | パンチカードの束 |
| Listing | リスティング | アセンブラが印字した一覧。固有の資料を指すので訳語を固定 |
| perforation | 穿孔 | カードの穴 |
| ID columns | ID欄 | カードの識別欄 |
| blank card | 空白カード | |
| directive | 疑似命令 | `DUP`、`TITLE`、`DETAIL`、`HED`／`HEAD` など |
| assembler macro | アセンブラマクロ | |
| index register | 指標レジスタ | 7090の15ビットレジスタ |
| accumulator | アキュムレータ | 36ビットのAC |
| decrement | デクリメント部 | 語の15ビット領域。CDRの由来 |
| address | アドレス部 | 語の15ビット領域。CARの由来 |
| prefix | 接頭部 | 命令コードの位置 |
| tag bits | タグビット | |
| word | 語 | 36ビット語。「ワード」ではなく「語」 |
| name space | 名前空間 | アセンブラが持つもの |
| record gap | レコード間の空白 | 磁気テープ |

### プログラミング一般

| 原語 | 訳語 | 備考 |
|---|---|---|
| property list | 属性リスト | |
| first class function | 第一級の関数 | |
| higher order function | 高階関数 | |
| meta programming | メタプログラミング | |
| processor-level | プロセッサ水準の | 「EVAL」との対比で使われる |

## 訳さないもの

| 対象 | 例 |
|---|---|
| 命令ニーモニック、疑似命令名 | `STO`、`CLA`、`SXD`、`PZE`、`SYN`、`EJECT` |
| ラベル、シンボル、カードのID接頭辞 | `ZZALST`、`GENER`、`GPLI`、`GPLA` |
| ファイル名、ツール名、版番号 | `asm7090-2.1.4`、`lisp15.lisp`、`asm7090.patch` |
| 原文がコードとして示す断片 | `SIR 20 SET DOT INDICATOR`、`-)ALST,,-*-1` |
| カード中の英語コメント | `** ASSUMING THIS IS THIS`、`** TO AVOID DUP EXPANSION BY ASM7090...` |
| URL、メールアドレス、参考文献 | `[1]`〜`[6]` の行 |
| 36ビット語のビット配置図 | 桁が揃っているため原文のまま |
| 人名、書名 | McCarthy、Sherman『Programming the 7090』 |

カード中のコメントを訳さないのは、それが復元対象のカード面そのものだから。
訳せば「穿孔を1つ1つ再現する」という原文の目的に反する。

## 文体

- 本文は敬体（です・ます調）
- 箇条書きの項目も敬体。原文が読者への呼びかけ（"please, add them and send
  back a patch"）を含むため、体言止めにすると調子が消える
- 顔文字 `:-)` はそのまま残す

## 原文の扱いで判断したこと

**文字コードを ISO-8859-1 から UTF-8 に変えた。** 1行目の
`Content-Type: text/plain; charset=iso-8859-1` も `charset=utf-8` に直した。
原文にあった Latin-1 の文字（`é`、`½`、`¾`）はそのまま UTF-8 で表記している。

**原文の誤字は訳文に持ち込まない。** 原文には `typoes`（typos）、
`surprizing`（surprising）、`expendiency`（expediency）、`infered`（inferred）、
`intruduced`（introduced）、`synonims`（synonyms）、`refered`（referred）、
`bank cards`（blank cards）といった綴りの誤りがある。いずれも意味は明らかなので
正しい語として訳した。ただし原文が「コメントの誤字が直されていない」ことを
話題にしている箇所（`typoes in comments aren't corrected`）は、その誤字が
論点そのものなので「誤字」と訳出している。

**行数を原文と一致させている。** 平文のファイルなので、和文が短くなった段落は
元の行数に収まるよう改行位置を調整した。空行の数（67）も原文と一致する。

**`Millésime 1961` は「1961年もの」と訳した。** ワインの当たり年を指す
フランス語で、原著者の洒落。カタカナ音写では通じないため意訳した。

## 新しい訳語を決めるときの運用

1. まず本ファイルの「確定訳語」を引く
2. 無ければ、その語が **何を指しているか** で決める。7090 の語（word）の
   `decrement` や `address` は算術用語ではなく語のフィールド名なので、
   「減量」「住所」ではなく「デクリメント部」「アドレス部」とする
3. 訳し分けが必要になったら、備考に理由を書く
4. 決めた訳語は、そのコミットで本ファイルに追記する
