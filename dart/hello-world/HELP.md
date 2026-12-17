# Help

## テストの実行

依存関係をインストールしましょう。

```sh
dart pub get
```

テストを実行しましょう。

```sh
dart test
```

テストごとのより詳細な出力が必要な場合は、`expanded`レポーターを使います。

```sh
dart test -r expanded
```

ほとんどの演習には複数のテストがあり、最初のテスト以外はデフォルトでスキップされます。
テストを1つずつ進めるには、各テストの`skip: true`を`skip: false`に変えながら進めます。

または、ファイルを編集せずにすべてのテストを一度に実行することもできます。

```sh
dart test --run-skipped
```

提出時には、スキップされたテストも含め、すべてのテストがオンラインのテストランナーによって実行されます。

## 解答の提出

`exercism submit lib/hello_world.dart`コマンドで解答を提出できます。
このコマンドは、解答をExercismのウェブサイトにアップロードし、解答ページのURLを表示します。

未完成の解答を提出することもでき、そうすると次のことが可能になります。

- 他の人がどのようにこの演習を解いたかを見る
- メンターに助けを求める

## 助けが必要ですか？

演習の解き方について助けが必要な場合は、次のページを確認してください。

- [Dartトラックのドキュメント](https://exercism.org/docs/tracks/dart)
- [フォーラムのDartトラックのプログラミングカテゴリ](https://exercism.org/forum/search?q=track:dart)
- [フォーラムのExercismプログラミングカテゴリ](https://exercism.org/forum/programming)
- [よくある質問](https://exercism.org/docs/using/faqs)

それでも足りない場合は、（未完成の）解答を提出してメンタリングを依頼することもできます。

困ったときは、次のリソースを利用して助けを求めることができます：

- [Dart APIドキュメント](https://api.dart.dev/)
- [Dart Gitterチャット](https://gitter.im/dart-lang/home)
- [コミュニティ情報](https://www.dart.dev/community)
- [/r/dartlang](https://www.reddit.com/r/dartlang)は、Dartのサブレディットです。
- [StackOverflow](https://stackoverflow.com/questions/tagged/dart)では、自分の問題を検索して、すでに回答されているかどうかを確認できます。質問したり答えたりすることもできます。