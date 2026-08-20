# 放送ラック用音声信号制御ユニット

## 概要

最大 4 系統の音声信号・制御信号入力に対応した制御ユニットです。  
選択されている入力信号のインジケータと、スイッチ操作によりスピーカの出力先を切り替えることができる回路を備えています。

## 部品 - 基板上の部品

使用する部品の型番とリンクの一覧です。  
調達先が LCSC のものは PCBA 実装に対応しています。

| 部品番号 | 部品名 | 個数 | 定数・特性・型番 | 調達先 | 調達コード・リンク |
|:----|:----|----:|----:|----:|----:|
| C1 ~ C6 | 積層セラミックコンデンサ | 6 | 0.1uF | LCSC | [C85864](<https://www.lcsc.com/product-detail/C85864.html>) |
| C7 ~ C9 | 積層セラミックコンデンサ | 3 | 0.27uF | LCSC | [C113845](<https://www.lcsc.com/product-detail/C113845.html>) |
| C10 ~ C20 | 積層セラミックコンデンサ | 11 | 10uF | LCSC | [C576517](<https://www.lcsc.com/product-detail/C576517.html>) |
| C21 ~ C29 | 積層セラミックコンデンサ | 9 | 22uF | LCSC | [C65428](<https://www.lcsc.com/product-detail/C65428.html>) |
| D1 ~ D6 | ショットキーダイオード | 6 | 20V 0.5A | LCSC | [C23848](<https://www.lcsc.com/product-detail/C23848.html>) |
| F1 | ポリヒューズ | 1 | 1.6A | 秋月電子通商 | [113586](<https://akizukidenshi.com/catalog/g/g113586/>) |
| J1 | バレルジャック | 1 | 5.5mm / 2.1mm | 秋月電子通商 | [101604](<https://akizukidenshi.com/catalog/g/g101604>) |
| J2 ~ J22 | ピンヘッダ | 21 | VH-2P | 秋月電子通商 | [112815](<https://akizukidenshi.com/catalog/g/g112815/>) |
| J23 ~ J25 | ピンヘッダ | 3 | VH-4P | 秋月電子通商 | [11281](<https://akizukidenshi.com/catalog/g/g112817/>) |
| J26 | ピンヘッダ | 1 | 2.54mm 6P | 秋月電子通商 | [101669](<https://akizukidenshi.com/catalog/g/g101669/>) |
| K1, K2 | リレー | 2 | 2 回路入 C 接点 | 秋月電子通商 | [101228](<https://akizukidenshi.com/catalog/g/g101228/>) |
| K3 ~ K4 | リレー | 2 | 1 回路入 A 接点 | 秋月電子通商 | [116611](<https://akizukidenshi.com/catalog/g/g116611/>) |
| Q1 | トランジスタ | 1 | 2SC1815 | LCSC | [C727146](<https://www.lcsc.com/product-detail/C727146.html>) |
| Q2 | トランジスタ | 1 | 2SA1015 | LCSC | [C727147](<https://www.lcsc.com/product-detail/C727147.html>) |
| Q3 ~ Q11 | MOSFET | 9 | BSS138 | LCSC | [C52895](<https://www.lcsc.com/product-detail/C52895.html>) |
| R1 ~ R9 | 抵抗 | 9 | 100Ω | LCSC | [C122970](<https://www.lcsc.com/product-detail/C122970.html>) |
| R10 ~ R23 | 抵抗 | 14 | 10kΩ | LCSC | [C98220](<https://www.lcsc.com/product-detail/C98220.html>) |
| R24 ~ R51 | 抵抗 | 26 | 100kΩ | LCSC | [C14675](<https://www.lcsc.com/product-detail/C14675.html>) |
| U1 | 電源制御 IC | 1 | TJ7660 | 秋月電子通商 | [112017](<https://akizukidenshi.com/catalog/g/g112017/>) |
| U2 | レギュレータ | 1 | 7808 | LCSC | [C18221171](<https://www.lcsc.com/product-detail/C18221171.html>) |
| U3 | レギュレータ | 1 | 7908 | LCSC | [C128057](<https://www.lcsc.com/product-detail/C128057.html>) |
| U4 | レギュレータ | 1 | 7805 | LCSC | [C110908](<https://www.lcsc.com/product-detail/C110908.html>) |
| U5 | コントローラ | 1 | AE-ATMEGA328-MINI | 秋月電子通商 | [110347](<https://akizukidenshi.com/catalog/g/g110347/>) |
| U6 | アナログスイッチ | 1 | 74HC4066 | 秋月電子通商 | [105673](<https://akizukidenshi.com/catalog/g/g105673/>) |
| U7 | オペアンプ | 1 | NJM324D | 秋月電子通商 | [114178](<https://akizukidenshi.com/catalog/g/g114178/>) |
| U8, U9 | オペアンプ | 2 | NJM4558DD | 秋月電子通商 | [111236](<https://akizukidenshi.com/catalog/g/g111236/>) |

## 部品 - 基板外の部品

| 部品名 | 個数 | 定数・特性・型番 | 調達先 | 調達コード・リンク |
|:----|----:|----:|----:|----:|
| AC インレット | 1 | AC-113 | 秋月電子通商 | [109510](<https://akizukidenshi.com/catalog/g/g109510/>) |
| ヒューズホルダ | 1 | MF-524M | 秋月電子通商 | [107079](<https://akizukidenshi.com/catalog/g/g107079/>) |
| ガラス管ヒューズ | 1 | MF61NR 250V2A 32mm | 秋月電子通商 | [107136](<https://akizukidenshi.com/catalog/g/g107136/>) |
| DC プラグ | 1 | 5.5mm / 2.1mm | 秋月電子通商 | [106712](<https://akizukidenshi.com/catalog/g/g106712/>) |
| プッシュスイッチ | 1 | オルタネート型 | 秋月電子通商 | [115664](<https://akizukidenshi.com/catalog/g/g115664/>) |
| プッシュスイッチ | 1 | モーメンタリ型 | 秋月電子通商 | [104581](<https://akizukidenshi.com/catalog/g/g104581/>) |
| コネクタハウジング | 21 | VHR-2N | 秋月電子通商 | [112811](<https://akizukidenshi.com/catalog/g/g112811/>) |
| コネクタハウジング | 3 | VHR-4N | 秋月電子通商 | [112813](<https://akizukidenshi.com/catalog/g/g112813/>) |
| コンタクト | 1 | SVH-21T-P1.1 | 秋月電子通商 | [112838](<https://akizukidenshi.com/catalog/g/g112838/>) |
| USB シリアル変換モジュール | 1 | AE-TTL-232R | 秋月電子通商 | [111007](<https://akizukidenshi.com/catalog/g/g111007/>) |
| ブラケット LED | 6 | 黄緑色 SLP-721H | 秋月電子通商 | [100046](<https://akizukidenshi.com/catalog/g/g100046/>) |
| ブラケット LED | 2 | 赤色 SLP-711H | 秋月電子通商 | [100044](<https://akizukidenshi.com/catalog/g/g100044/>) |
| モノラルジャック | 6 | 6.3mm MJ-185 | 秋月電子通商 | [115401](<https://akizukidenshi.com/catalog/g/g115401/>) |
| モノラルジャック | 6 | 3.5mm MJ-355 | 秋月電子通商 | [112524](<https://akizukidenshi.com/catalog/g/g112524/>) |
| バナナジャック | 6 | 赤色 MK-628-0 | 秋月電子通商 | [110120](<https://akizukidenshi.com/catalog/g/g110120/>) |
| バナナジャック | 6 | 黒色 MK-628-1 | 秋月電子通商 | [110121](<https://akizukidenshi.com/catalog/g/g110121/>) |
| スイッチング電源 | 1 | 12V 3A | Amazon | [B07CYL1T15](<https://www.amazon.co.jp/dp/B07CYL1T15/>) |
| 圧着端子 | 1 | 1.25Y-3.5 | Amazon | [B0077LGOZU](<https://www.amazon.co.jp/dp/B0077LGOZU/>) |
| 電線 | 1 | 0.75sq | 秋月電子通商 | [117098](<https://akizukidenshi.com/catalog/g/g117098/>) |
| マウントベース | 6 | ASR-5 | 秋月電子通商 | [111455](<https://akizukidenshi.com/catalog/g/g111455/>) |
| タッピングビス | 6 | M3x5 | 秋月電子通商 | [110254](<https://akizukidenshi.com/catalog/g/g110254/>) |
