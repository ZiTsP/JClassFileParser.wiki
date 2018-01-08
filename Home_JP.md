このプロジェクトの目的は、JavaClassFileを構成するバイト列を、JVM仕様に基づいた「意味のあるブロック」に分割することです。

- [Java Virtual Machine Specification - Chapter 4](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-4.html)

Apache Common-BCELでパースしたClassFileの情報を、JVM仕様に基づいたもとの並びに戻してすことで分割しています。

- [Apache Common-BCEL](https://github.com/apache/commons-bcel)

## 使用方法

1. GradleでexecutableJarタスクを実行してください。
    - まだ特にバージョン指定を記述していませんが、Java8以上が必要です。
    - `JClassFileParser$ gradle clean executableJar`
    - build/libs/フォルダに'ClassFileParser-*.jar'が作成されます。
        - (JClassFileParser.jarではない方です。)
1. javaコマンドで実行します。
    - 引数に渡したClassFileをパースして表示します。
    - `java -jar [JarPATH]/ClassFileParser-*.jar bar.class`
    - 実行時のオプションがあります。
        - `-b/--byte` ブロックの名前を表示しない(バイトの表示のみ)
        - `-o/--output FOO.txt` 出力先ファイルを指定します。
            - (出力先は一つ。パース対象ファイルは複数可。)
        - `-a/--auto` 他のオプションより優先されます。
            - 入力ファイル名の拡張子(.class)を.pctxt(parsed class text)に置き換えたファイルに出力します。
            - `--byte`オプションで実行します。
    - 複数の対象ClassFileを引数に渡すことができます。
        - `--output`オプションの次のファイル名は出力先ですが、それ以外のClassFileはパース対象ファイルとみなします。
        - 例 : `find [Path] -name "*.calss" | xargs java -jar [JarPATH]/ClassFileParser-*.jar`

## 予定

- Stringの参照が気に入らないので、修正すると思います。
- (実行時)descriptionやhelpの表示を追加します。