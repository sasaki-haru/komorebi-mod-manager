[こもれびに戻る](../README.md)

# データの扱いと不具合の報告

## この PC に残るもの

選んだ Mods の場所は `%LOCALAPPDATA%\KomorebiS4\Mods.txt` に記録されます。お気に入り、タグ、コーデ、更新確認用の URL、操作履歴は [管理先のフォルダ](guide.md#restore) に保存します。クラウド同期をお使いのときは、事前にファイルを端末に保存してください。別の端末と同じ項目を変更していたら上書きを保留します。一覧に戻り、F5 で読み込み直してください。

セーブやマイライブラリのデータは読み取り専用で、シム名や世帯情報をコーデに自動保存しません。コーデに自分で付けた名前と、着用パーツや色などの組み合わせは保存されます。

一覧の検索、試着、重複の確認は PC 内で処理します。「更新確認」で接続先を確認して実行すると、指定した作者の公開ページを読み取ります。更新候補は作者のページでも確認してください。MOD を自動で入れ替えたり、セーブや MOD を送信したりする機能はありません。

## ダウンロードした ZIP の照合

この版はコード署名を付けていません。配布元とファイル名を確認し、必要に応じて同じリリースの `.sha256` と照合できます。Windows の PowerShell で、ダウンロード先のフォルダから次を実行します。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Komorebi-2.1.0-Public-Windows-x64.zip'
```

表示される Hash と `.sha256` の先頭の 64 文字を比較します。大文字・小文字の違いは無視できます。値が異なる場合は実行せず、もう一度配布元を確認してください。

## 不具合の報告

報告には、次の情報があると再現しやすくなります。

- こもれびとゲーム本体のバージョン、Windows のバージョン
- どの画面で何を押したか
- 期待した結果と実際に起きたこと
- 毎回起きるか、特定の服や部位だけで起きるか

公開の場には、セーブ、世帯ファイル、MOD 本体、操作履歴、管理フォルダを添付しないでください。画像やエラーメッセージは、個人名、シム名、ファイル名、パスを隠してから掲載してください。

## 参考にした技術資料

- [The Sims 4 Modders Reference の DBPF 仕様](https://thesims4moddersreference.org/reference/dbpf-format/) と [リソースの種類](https://thesims4moddersreference.org/reference/resource-types/)
- [TS4 SimRipper](https://github.com/CmarNYC-Tools/TS4SimRipper) のシム保存形式、顔や体型の変形に関する実装資料

こもれびは独立した非公式ツールです。ゲーム本体、追加パック、他の作者の MOD は含まれません。利用にあたっては [EA の MOD ポリシー](https://help.ea.com/en/articles/the-sims/the-sims-4/mods-policy/) と各作者の利用条件をご確認ください。

This project is not endorsed by or affiliated with EA or its licensors.
