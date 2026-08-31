# outlook-sideload-probe

会社の Microsoft 365 テナントで、**ユーザーがカスタム Outlook アドインをサイドロードできるか**だけを確認するための最小アドイン。

[outlook-reply-assistant](https://github.com/babyslions1226-debug/outlook-reply-assistant) の Entra ID 登録・Graph 権限申請より前に、テナントの制限を切り分けるために使う。

- AI・Microsoft Graph・認証は一切なし
- 権限は `ReadItem` のみ / メール送信不可
- GitHub Pages（public・静的）でホスト。機密情報なし
- 静的 HTML のみ。ビルド不要

## ホスト URL

`https://babyslions1226-debug.github.io/outlook-sideload-probe/`

## 会社PCでの確認手順（Outlook on the web）

1. ブラウザで https://aka.ms/olksideload を開く（Outlook on the web が開き、数秒後に「Outlook 用アドイン」ダイアログが表示される）
2. 左の **マイ アドイン** を選択
3. 下の方の **カスタム アドイン** セクションで **カスタム アドインの追加 → ファイルから追加**
4. この repo の `manifest.xml` を選ぶ → 表示される確認をすべて承諾
5. 受信トレイでメールを1通開く → リボンまたは「その他の操作(…)」に **サイドロード確認** ボタン → 押すと右側ペインに「✅ アドインは正常に読み込まれました」

### 結果の読み方

| 状態 | 意味 |
|---|---|
| 手順3で「カスタム アドインの追加」リンクが無い / 押せない | テナントがユーザーによるカスタムアドイン追加を無効化している → 管理者デプロイが必須 |
| 手順4でアップロードがエラー | 同上、またはマニフェスト検証の問題 |
| 手順5でペインが表示される | ✅ サイドロード可能。本番アドインも同じ方法で入る |

## 削除

「Outlook 用アドイン」ダイアログ → マイ アドイン → カスタム アドイン → 該当アドインの `…` → 削除。
