# Grass Interpreter with Debugger

これは、[Grass](http://www.blue.sky.or.jp/grass/) 言語のC言語によるインタプリタです。
[youz/grasses](https://github.com/youz/grasses) の実装をベースに、デバッグ機能を強化するための改変を行っています。

This is a C interpreter for the [Grass](http://www.blue.sky.or.jp/grass/) programming language.
It is based on [youz/grasses](https://github.com/youz/grasses) and modified to add debugging features.

## Added Features (追加機能)

オリジナル版に対し、以下の機能を追加しました：

* **Step Execution**: 1命令ずつのステップ実行が可能になりました。
* **Stack Trace**: エラー発生時にスタックトレースを表示し、デバッグを容易にしました。

## Usage (使い方)

`grass -s source.grass` でステップ実行を開始します。インタラクティブに1命令ずつ実行できます。

`grass -t source.grass` で末尾再帰の最適化を無効にして実行します。最適化により失われる可能性のあるエラー時のスタックトレースの全情報が表示されるようになります。

Use `grass -s source.grass` to start single-step execution. Runs the program interactively one instruction at a time.

Use `grass -t source.grass` to run with tail-call (tail recursion) optimization disabled. This preserves and displays the full stack trace for errors that would otherwise lose frames due to optimization.

## License

This software is released under the 2-Clause BSD License.
See [LICENSE](./LICENSE) file for details.

## Credits / Original Work

This project is a fork of part of the **grasses** repository by Yousuke Ushiki.

* **Original Implementation**: [youz/grasses](https://github.com/youz/grasses) (Copyright (C) 2020 Yousuke Ushiki)
* **Grass Language Definition**: [http://www.blue.sky.or.jp/grass/](http://www.blue.sky.or.jp/grass/)
