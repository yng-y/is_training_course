# 第２回

## 課題1: ファイルとディレクトリの作成

- ファイル・ディレクトリ構成を Linux コマンドを用いて作成してください。
1. 実行したコマンドと出力
```shell
$ mkdir linuz_practice
$ cd linuz_practice/
$ mkdir memo
$ mkdir data
$ cd memo
$ touch note1.txt
$ touch note2.txt
$ cd ../data
$ touch sample1.txt
$ touch sample2.txt
$ touch sample3.txt
```
2. 主要な利用コマンドの簡単な説明
- `cd`
    - ディレクトリの移動
- `mkdir`
    - 新規ディレクトリの作成
- `touch`
    - 新規ファイルの作成

## 課題2: ファイルのコピー・移動・名前変更・検索

- 課題1で作成した linux_practice の中で、以下を行ってください。
1. data/sample1.txt を memo/sample1_backup.txt としてコピーする。
`cp sample1.txt ../memo/sample1_backup.txt`
2. data/sample2.txt を data/result.txt に名前変更する。
`mv sample2.txt result.txt`
3. data/sample3.txt を memo/ に移動する。
`mv sample3.txt ../memo/`
4. memo/note1.txt へのシンボリックリンク data/link_to_note1.txt を作成する。 作成後、cat linux_practice/data/ link_to_note1.txt でリンク先の中身を読めることを確認する。
    - 確認のため、note1.txtに事前にhelloと書き込んでおく。
```shell
$ ln -s ../memo/note1.txt link_to_note1.txt
$ cat link_to_note1.txt 
hello
```
5. find linux_practice -type f を実行し、通常ファイルの一覧を確認する。
```shell
$ find linux_practice -type f
linux_practice/memo/note2.txt
linux_practice/memo/sample3.txt
linux_practice/memo/note1.txt
linux_practice/memo/sample1_backup.txt
linux_practice/data/sample1.txt
linux_practice/data/result.txt
```
6. find linux_practice -type l を実行し、シンボリックリンクの一覧を確認する。
```shell
$ find linux_practice -type l
linux_practice/data/link_to_note1.txt
```

- コピー、移動、名前変更、シンボリックリンクの違いについての簡単な説明
    - コピー：元のファイルと同じものを新たに複製
    - 移動：元のファイルを削除し。指定されたディレクトリに新たに複製
    - 名前変更：元のファイルを削除し。同ディレクトリの別ファイルとして新たに複製
    - シンボリックリンク：参照元へのショートカットの作成

## 課題3: テキストファイルの作成・置換・比較・集計

- 以下を行ってください。
1. cat または less を使って、data.txt の中身を確認する。
```shell
$ cat data.txt 
apple 80 red
banana 120 yellow
apple 80 red
cherry 150 red
```
2. awk を使って、data.txt の1列目と3列目だけを表示する。
```shell
$ awk '{ print $1, $3 }' data.txt
apple red
banana yellow
apple red
cherry red
```
3. awk を使って、2列目が100より大きい行だけを表示する。
```shell
$ awk '$2 > 100 { print $0 }' data.txt
banana 120 yellow
cherry 150 red
```
4. sort data.txt | uniq -c を実行し、重複行を集計する。
```shell
$ sort data.txt | uniq -c
      2 apple 80 red
      1 banana 120 yellow
      1 cherry 150 red
```
5. sed を使って、apple を orange に置換したファイル data_replaced.txt を作成する。
```shell
$ sed 's/apple/orange/g' data.txt > data_replaced.txt
$ cat data_replaced.txt 
orange 80 red
banana 120 yellow
orange 80 red
cherry 150 red
```
6. diff data.txt data_replaced.txt を実行し、置換前後の差分を確認する。
```shell
$ diff data.txt data_replaced.txt
1c1
< apple 80 red
---
> orange 80 red
3c3
< apple 80 red
---
> orange 80 red
```

- awk, sort, uniq, sed, diff がそれぞれ何をしているかの簡単な説明
    - awk：テキストファイルを行単位で読み込み、列ごとに分割して処理を行う。
    - sort：テキストファイルの行を並べ替える。
    - uniq：連続する重複行を削除する。
    - sed：テキストファイル中の文字を置き換え、新しいファイルに書き込む。
    - diff：２つのテキストファイルを行単位で読み込み、違いのある箇所を表示する。

## 課題4: 不可視文字のセキュリティリスク
- 不可視文字や Unicode 文字に関連するセキュリティリスクについて調査し、1段落程度で概要をまとめてください。

- Glass Worm
    - 2025年10月頃から活動が確認されているワーム型マルウェア
    - 改ざんされたnpm／PyPIパッケージやVS Code拡張機能、GitHubのコードなどから感染し、2026年３月にも第３波として影響が確認されている
    - 機能としては、情報窃盗、プログラムの改ざん及び自己拡散、不可視のUnicode文字を用いた、悪意あるコードの隠ぺい、拡張機能の追加導入と継続的な監視などが挙げられる。
    - 対策として、VS Code拡張機能やGitHubトークンの再確認、force-push保護の有効化、２要素認証などがある。

    - https://eset-info.canon-its.jp/malware_info/malware_index/260513.html
    - https://qiita.com/nogataka/items/9952280fe6fddfd14ddf