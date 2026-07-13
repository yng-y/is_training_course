# 第一回

## 課題1: ターミナル操作のショートカット
- 以下の操作をターミナル上で実行し、なるべく少ないキーストロークで完了させてください。
```shell
$ echo "This is a very very long command for practice"
This is a very very long command for practice
$ echo "This is yet another very very long command for practice"
This is yet another very very long command for practice
$ echo "This is a command for practice"
This is a command for practice
```

- `echo "This is a very very long command for practice" `
    - 自分で打つ
- `echo "This is yet another very very long command for practice"`
    - １つ上との変更点は a -> yet another の部分である
    - そのため、文頭から３単語後ろまで行って書き換える
- `echo "This is a command for practice"`
    - ２つ上との変更点は very very long が消えたことである。
    - 文末から３単語前に行き、３単語消去する

## 課題2: 環境変数
1. bash コマンドのファイル名を確認してください。
```shell
$ which bash
/usr/bin/bash
```
- 環境変数PATHの節を参照
- bash と指定した時に呼び出される実行ファイルを表示

2. 1の場所に bash というファイルが存在することを確認してください。
- 1の結果より、binの中にbashが入っていることが確認できる

3. 1の場所が環境変数 PATH に含まれていることを確認してください。
```shell
$ which -a bash
/usr/bin/bash
/bin/bash
```
- 環境変数PATHの節を参照
- PATHに含まれる全ての実行ファイルを表示

## 課題3: ヘルプの利用
1. コマンド ls は何を目的とするコマンドでしょうか。
- List  information  about  the  FILEs
    - ファイルの情報をリスト化するコマンド

2. コマンド ls でファイルサイズを人間に読める単位 (human readable) で表示するには、どのオプションを使えばいいでしょうか。
`ls -h`

## 課題4: コマンドのエラー
- 以下のコマンドを実行し、出力されるエラーメッセージを読んでそれぞれの意味を説明してください。
```shell
$ ls no_such_file.txt
$ not_a_real_command
$ rm
$ cd /no/such/dir
```
- 一行づつ出力と説明を書く

- `ls: cannot access 'no_such_file.txt': No such file or directory`
    - 'no_such_file.txt'というファイルが存在しない

- `not_a_real_command: command not found`
    - このようなコマンドが存在しない

- `rm: missing operand`
    - 引数を間違えている

- `bash: cd: /no/such/dir: No such file or directory`
    - /no/such/dir というファイルやディレクトリは存在しない