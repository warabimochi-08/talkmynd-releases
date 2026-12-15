# TalkMynd インストーラー

チャットに書いたメモがマインドマップに育つアプリ「TalkMynd」のインストーラーの配布場所です。
このリポジトリにソースコードは含まれません。

- 公式サイト: https://talkmynd.talkmynd.workers.dev/
- Microsoft Store: https://apps.microsoft.com/detail/9NLTLT2GTGW5 （おすすめ。自動で更新されます）

## ダウンロード

Windows 版は [Microsoft Store](https://apps.microsoft.com/detail/9NLTLT2GTGW5) からの入手をおすすめします。
Store を使わない場合は [最新のリリース](https://github.com/warabimochi-08/talkmynd-releases/releases/latest) からインストーラーを入手できます。

| OS | ファイル |
|---|---|
| Windows 10 / 11（x64） | `TalkMynd-Setup-x64.exe` |

インストーラーには署名がないため、初回に「Windows によって PC が保護されました」と表示されることがあります。
「詳細情報」→「実行」で進められます。

## 改ざんの確認

各リリースに `SHA256SUMS.txt` を添付しています。

```
sha256sum -c SHA256SUMS.txt
```
