# Dart トラック

共通の決まりはリポジトリ直下の `CLAUDE.md`。ここには Dart 固有のことだけを書く。

## 版と根拠

- 手元は Dart 3 系(`dart --version` で確かめる)。演習の `pubspec.yaml` の `environment.sdk` も見る
- 標準ライブラリの関数の有無・引数・戻り値は、手元の SDK のソースか `https://api.dart.dev/` で確かめる
- 言語仕様は `https://dart.dev/language` を示す

## テスト

- 初回は演習ディレクトリで `dart pub get`
- `dart test` は最初の 1 件だけを実行する。残りは `skip: true` になっている
- 進め方は 2 通り。どちらにするかはユーザーが決める
  - テストファイルの `skip: true` を 1 件ずつ `skip: false` に変えながら進める(変えるのはユーザー)
  - `dart test --run-skipped` で全件を実行する
- **提出前には必ず `dart test --run-skipped` を通す**。Exercism 側はスキップ分も含めて全件を実行する
- 解答は `lib/<exercise_name>.dart` に書く

## 実行時の動きを添えて教える項目

構文だけ見せても書けるようにならない項目。教えるときは「実行時に何が起きるか」を必ず添える。

- null safety(`T` と `T?`、`?.` / `??` / `!` がそれぞれ何をするか)
- `var` / `final` / `const` の違い(再代入できるか、いつ値が決まるか)
- `List` / `Set` / `Map` と `Iterable` の遅延評価(`map` や `where` がいつ実行されるか)
- `String` の単位(UTF-16 のコードユニット、`runes` との違い)
- `int` と `double`、`/` と `~/` の違い
- クラス・コンストラクタの書き方(名前付き引数、初期化リスト)
- `Future` と `async` / `await`(必要になる演習でだけ)

## 学習ログ

`dart/LEARNED.md`
