# ZoneId Cleaner

[English](HOWTOBUILD.md) | **日本語**

---

## ビルド方法

Windows に標準で含まれる C# コンパイラ (`csc.exe`) を使います。追加のツールのインストールは不要です。

```
build.bat
```

`ZoneId-Cleaner.exe` が生成されます。ビルドには次のファイルを使います。

| ファイル | 内容 |
| --- | --- |
| `ZoneId-Cleaner.cs` | アプリ本体のソース |
| `ZoneId-Cleaner.Strings.cs` | 画面に表示する文言の言語別テーブル (日本語・英語) |
| `ZoneId-Cleaner.ico` | アプリのアイコン |
| `ZoneId-Cleaner.manifest` | 高 DPI 対応の宣言 |
| `build.bat` | ビルド用バッチ |
| `make-icon.cs` | アイコン (`.ico`) を作り直すためのソース (通常のビルドには不要) |

### 言語を追加するには

`ZoneId-Cleaner.Strings.cs` に、英語の辞書 (`En`) と同じキーを持つ辞書を足し、`Select()` に言語の分岐を 1 行足します。足りないキーは英語で表示されます。
