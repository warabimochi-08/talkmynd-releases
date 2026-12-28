# TalkMynd Releases

TalkMynd のインストーラーの配布場所です。アプリの紹介は **[公式リポジトリ（warabimochi-08/talkmynd）](https://github.com/warabimochi-08/talkmynd)** をご覧ください。

This is where TalkMynd installers are published. For an overview of the app, see the **[official repository (warabimochi-08/talkmynd)](https://github.com/warabimochi-08/talkmynd)**.

- 公式サイト / Website: https://talkmynd.talkmynd.workers.dev/
- 不具合・要望 / Issues: https://github.com/warabimochi-08/talkmynd/issues

## ダウンロード / Download

<a href="https://apps.microsoft.com/detail/9NLTLT2GTGW5"><img src="https://get.microsoft.com/images/ja%20dark.svg" width="200" alt="Microsoft Store から入手 / Get it from Microsoft"></a>

Windows 版は [Microsoft Store](https://apps.microsoft.com/detail/9NLTLT2GTGW5) からの入手をおすすめします（自動で更新されます）。
Store を使わない場合は [最新のリリース](https://github.com/warabimochi-08/talkmynd-releases/releases/latest) からインストーラーを入手できます。

We recommend getting the Windows version from the [Microsoft Store](https://apps.microsoft.com/detail/9NLTLT2GTGW5) (updates automatically).
Otherwise, download the installer from the [latest release](https://github.com/warabimochi-08/talkmynd-releases/releases/latest).

| OS | ファイル / File |
|---|---|
| Windows 10 / 11（x64） | `TalkMynd-Setup-x64.exe` |

インストーラーには署名がないため、初回に「Windows によって PC が保護されました」と表示されることがあります。「詳細情報」→「実行」で進められます。

The installer is not signed, so Windows may show "Windows protected your PC" the first time. Click "More info" → "Run anyway" to continue.

## 改ざんの確認 / Verify the download

各リリースに `SHA256SUMS.txt` を添付しています。 / Each release includes `SHA256SUMS.txt`.

```
sha256sum -c SHA256SUMS.txt
```

---

<sub>このリポジトリはインストーラーの配布場所で、ソースコードは含みません。 / This repository distributes installers only; it does not contain source code.</sub>
