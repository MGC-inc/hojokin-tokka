# hojokin-tokka

林業、木材・木造、GXで使える補助金を探す、AIエージェント用のスキルです。Claude Code、Codex、Cursor などで使えます。

検索には [TOKKA](https://tokka.pages.dev) のMCPを使います。無料の接続リンクは、サイトの「つなぎ方」で発行できます。

## インストール

```bash
npx skills add jaydenbarnescs-tech/hojokin-tokka
```

または

```bash
gh skill install jaydenbarnescs-tech/hojokin-tokka hojokin-tokka
```

## 使い方

```
長野県の林業会社です。2,000万円のハーベスタを買う予定です。使える補助金を探して。
```

スキルは、足りない条件を聞き、データベースを検索し、公式ページで確かめてから、3〜5件に絞って答えます。申請書類の作成や提出の代行は行いません。

## ライセンス

MIT（スキルの説明書のみ。TOKKAのデータとサイトは対象外です）
