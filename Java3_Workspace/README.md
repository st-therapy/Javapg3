# My Workspace

仕事・学習・暮らしのタスク、予定、期限を整理するローカルWebアプリです。「予定」タブに日付別のスケジュール、近い期限、すべてのタスクをまとめ、管理の負担を減らします。

## 企画背景と解決したい課題

タスク、予定、期限が別々に管理されると、その日の流れと優先度を一度に把握しにくくなります。本アプリは「予定」画面に日付別スケジュール、今後の期限、全タスクをまとめて表示します。

## ペルソナと提供する価値

仕事・学習・家事を並行し、個人事業の準備や自己学習にも取り組む人を想定しています。少ない操作で予定とタスクを確認でき、実施予定日と期限を一緒に管理できます。

## UX設計・UIデザイン方針

- 起動直後に「予定」タブを開き、今日の日付を選択した状態にします。
- 選択日の予定、予定の編集操作、予定登録、近い期限、全タスクの順にまとめます。
- 「タスク」タブは既存タスクを先に表示し、登録フォームを一覧の下に置きます。
- 完了状態を共通のボタンで表示し、予定とタスクの両方から切り替えられます。
- 期限超過・当日・3日以内を色と文字で案内し、完了済みの期限警告は表示しません。
- 背景 `#F1F2EF`、カード `#FFFFFF`、文字 `#26372F`、アクセント `#536B5D` を使います。完了状態の表示には落ち着いたグリーンを使います。
- 最大幅約768pxの縦一列レイアウトと等幅3タブを採用し、狭い画面では自然に折り返します。
- カテゴリー名には指定色を使い、重要度は共通のチャコール色で `◎ 高`・`○ 通常`・`□ 低` と表示します。

## 実装済み機能

- 予定・タスク・期限の3画面（起動時は予定）
- タスクの登録、一覧、編集、完了/未完了切り替え、削除
- 予定の登録、日付別表示、時刻順表示、編集、削除
- 予定画面での近い期限と全タスクの表示、完了状態の切り替え
- 期限日の警告表示。完了済みタスクには期限警告を表示せず、期限一覧から除外
- カテゴリー色、重要度記号、完了状態ボタンの共通表示
- SQLiteへの保存と再起動後の復元
- `/api/tasks` と `/api/schedules` のGET JSON API
- 空白タイトル、無効な日付、終了時刻が開始時刻以前の予定を拒否
- HTMLエスケープとPreparedStatement

初期カテゴリーは仕事、学習、家事、買い物、生活・健康、その他です。認証、繰り返し予定、月間カレンダー、通知、外部連携は実装していません。

## 使用技術

Java 17以降、Java標準 `HttpServer`、SQLite、JDBC、HTML、CSS、フォーム送信に必要な最小限のブラウザー機能を使用しています。JSON APIはJava標準機能で生成します。Spring Boot、Maven、Gradleは使いません。SQLite JDBCドライバーはTodoアプリ②の `sqlite-jdbc-3.54.1.0.jar` を再利用しています。

## データベース構造

DBファイルはプロジェクト直下の `workspace.db` です。起動時は `CREATE TABLE IF NOT EXISTS` のみ実行し、既存DBを削除・初期化しません。

### `tasks`

| 列 | 型 | 用途 |
|---|---|---|
| id | INTEGER PRIMARY KEY AUTOINCREMENT | 主キー |
| title | TEXT NOT NULL | タイトル |
| category | TEXT NOT NULL DEFAULT 'その他' | カテゴリー |
| scheduled_date | TEXT NULL | 実施予定日 (YYYY-MM-DD) |
| due_date | TEXT NULL | 期限日 (YYYY-MM-DD) |
| priority | TEXT NOT NULL DEFAULT '通常' | 高・通常・低 |
| memo | TEXT NULL | メモ |
| done | INTEGER NOT NULL DEFAULT 0 | 0:未完了、1:完了 |
| created_at | TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP | 登録日時 |

### `schedules`

| 列 | 型 | 用途 |
|---|---|---|
| id | INTEGER PRIMARY KEY AUTOINCREMENT | 主キー |
| title | TEXT NOT NULL | タイトル |
| category | TEXT NOT NULL DEFAULT 'その他' | カテゴリー |
| scheduled_date | TEXT NOT NULL | 実施予定日 |
| start_time | TEXT NOT NULL | 開始時刻 (HH:mm) |
| end_time | TEXT NOT NULL | 終了時刻 (HH:mm) |

日付と時刻はSQLiteで比較しやすいISO形式のTEXTで保存します。すべての更新・登録値はPreparedStatementでバインドします。

## 画面構成

- **予定**：日付・曜日・日付選択、時刻順の予定と編集・削除、予定登録、近い期限、すべてのタスク
- **タスク**：既存タスクの一覧・編集・完了切替・削除を先に表示し、その下に登録フォーム
- **期限**：未完了で期限があるタスクを期限順に表示

## コンパイル・起動方法

JDK 17以降を用意し、ターミナルまたはコマンドプロンプトで `Java3_Workspace` フォルダーに移動してください。ポート8082で起動します。コンパイル済みファイルは `out` に作られます。

### Mac

```sh
mkdir -p out
javac --add-modules jdk.httpserver -encoding UTF-8 -cp "lib/sqlite-jdbc-3.54.1.0.jar" -d out App.java
java --add-modules jdk.httpserver -cp "out:lib/sqlite-jdbc-3.54.1.0.jar" App
```

### Windows (コマンドプロンプト)

```bat
if not exist out mkdir out
javac --add-modules jdk.httpserver -encoding UTF-8 -cp "lib\sqlite-jdbc-3.54.1.0.jar" -d out App.java
java --add-modules jdk.httpserver -cp "out;lib\sqlite-jdbc-3.54.1.0.jar" App
```

起動後に <http://localhost:8082/> を開きます。終了は `Ctrl+C` です。DBの場所は起動時のカレントディレクトリ基準なので、必ずプロジェクト直下から起動してください。

## JSON API

| メソッド | パス | 内容 |
|---|---|---|
| GET | `/api/tasks` | タスクをJSON配列で返す |
| GET | `/api/schedules` | 予定をJSON配列で返す |

例：`http://localhost:8082/api/tasks`。タスクには `id`, `title`, `category`, `scheduledDate`, `dueDate`, `priority`, `memo`, `done` が含まれます。未設定の任意項目は `null` です。予定には `id`, `title`, `category`, `scheduledDate`, `startTime`, `endTime` が含まれます。

## 合格条件と動作確認

今回のUI変更後に実施した確認結果は次のとおりです。実データは使わず、一時フォルダーのテスト用DBを使いました。

- コンパイル成功。テストサーバーはポート18082で起動確認（通常起動時の設定は8082）
- 既定表示が予定、ナビゲーションが3タブ、TODAY'S FOCUSが非表示
- 予定タブの順序（日付、予定、予定編集、予定登録、今後の期限、全タスク）と、タスクタブで一覧が登録フォームより上にあること
- 6カテゴリーの指定色、重要度記号、完了・未完了のボタン表示
- タスク・予定の登録、編集、完了切替、削除がJSON APIの内容に反映されること
- 完了済みタスクが期限一覧から除かれ、予定・タスクの両画面で同じ完了状態になること
- `/api/tasks` と `/api/schedules` がJSONを返すこと

ポート8082は既存プロセスが使用中だったため、テストサーバーは18082で起動しました。既存の `workspace.db` とTodoアプリ②のDBには接続していません。実ブラウザーでの見た目確認、既存DBを使った実データ操作、入力エラーの再試験は未確認です。

## 今後追加したい機能

予定の編集フォームでの入力改善、タスクと予定の検索、月間カレンダー、繰り返し予定、エクスポート・バックアップなどを検討できます。
