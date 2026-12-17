# [igniteui-angular 12.0.0 新機能] IgxDatePickerのプロパティ名の変更について

IgxDatePicker の日付選択ダイアログのヘッダーを縦向きで表示するサンプルです。
IgxDatePicker の `vertical` プロパティは、12.0.0 で `headerOrientation` プロパティに名前が変わりました。
`headerOrientation` には `"vertical"` または `"horizontal"` を指定できます。
このサンプルでは、`mode="dialog"` のダイアログ表示で、ヘッダーを縦向きにしています。

詳しい解説は、KB 記事「[[igniteui-angular 12.0.0 新機能] IgxDatePickerのプロパティ名の変更について](https://kb.jp.infragistics.com/?p=7016)」を参照してください。

## ポイント

- [src/app/home/home.html](src/app/home/home.html): `igx-date-picker` に `headerOrientation="vertical"` と `mode="dialog"` を指定しています。
- [src/app/home/home.ts](src/app/home/home.ts): 日付選択の値を保持する `signal` と、IgxDatePicker のディレクティブ群 (`IGX_DATE_PICKER_DIRECTIVES`) の import を用意しています。

## 実行方法

Node.js と npm が必要です。以下のコマンドで実行できます。

```powershell
npm ci
npm run dev
```

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
