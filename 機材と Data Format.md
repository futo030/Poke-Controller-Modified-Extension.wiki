# 機材と Data Format

Serial タブの Data の Format は、入力を送る機器に合わせて選びます。

| Format | 対象の機器 | 補足 |
|---|---|---|
| Default | Poke-Controller 用のファームウェアを書き込んだマイコン(Switch など) | 通常はこれを選びます。送るデータの中身は、Poke-Controller の Wiki の[シリアルデータの中身について](https://github.com/KawaSwitch/Poke-Controller/wiki/%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%B8%AD%E8%BA%AB%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)で説明されています |
| NX | NX Macro Controller の形式に対応したマイコン(CH552-SERIAL など) | 11 バイトのデータで送ります。右スティックと、Switch へのキーボード入力にも対応しています |
| Qingpi | [Qingpi](https://qiita.com/u1f992/items/09617ae326288a0df703)(3DS 用の自動化基板) | 画面上でタッチスクリーンを操作できます |
| 3DS Controller(FW:x.4-) / 3DS Controller(FW:-x.3) | 3DS Controller(3DS 用の自動化基板) | ファームウェアの版に合う方を選びます。ボーレートは自動で決まります |
| DS FT (Rev3) / (Rev2) / (Rev1) | FTDI(FT232H など)の GPIO に、DS のボタンを直結した基板 | `ftd2xx` をインストールし、起動時に `--ds_ft` を付けた場合のみ表示されます。基板の配線に合うものを選びます |

## 送っているデータを確かめる

- 右側のパネルの **Serial タブ**(Page 3 の後ろ)に、機器へ送ったデータが `[時刻][Format の名前] 値` の形で表示されます。Show Serial にチェックを入れると、Output にも表示されます。
- 左下の **Status タブ**で、接続している機器の名前(COM ポート)と Baud Rate を確かめられます。
- Default の形式のデータの読み方は、[シリアルデータの中身について](https://github.com/KawaSwitch/Poke-Controller/wiki/%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%B8%AD%E8%BA%AB%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)を参照してください。

## 画面上のコントローラーのレイアウト

Software-Controller は、Switch (Joy-Con) / Switch (Pro Controller) / 3DS / DS / GameCube のレイアウトから選べます。キーボードでの操作のキーの対応(キーコンフィグ)も、ゲーム機ごとに設定できます。

## Switch へのキーボード入力

スクリプトから Switch のキーボード画面に文字を打つ機能(`TypeString` など)は、キーボード入力に対応したファームウェアが必要です。

- Arduino Leonardo: Poke-ControllerForLeonardo の v04 以降
- CH552-SERIAL: ファームウェアの v2.4 以上
- Format が Default または NX の場合に使えます。
- 手動で打つときは、Software-Controller の右下の Keyboard ボタン(または メニューの 操作 > Keyboard を開く)で開く、Keyboard ウィンドウを使います。

## 3DS の自動化

3DS の自動化については、[こちらの記事](https://draco-meteor.hatenablog.com/entry/20240514) を参照してください。
