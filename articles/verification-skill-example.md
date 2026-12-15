---
title: 【解説】AIエージェントにUIを「検証」させるスキル設計 ― poteto/verification-skill-example を読む
tags:
  - AIエージェント
  - cursor
  - e2e
  - テスト
  - ClaudeCode
private: false
updated_at: '2026-12-15T11:34:38+09:00'
id: a22a5a6df483eb972a31
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

# はじめに

この記事は、[poteto さんの verification-skill-example](https://github.com/poteto/verification-skill-example) を読み解く解説記事です。

このリポジトリは、大規模なデスクトップアプリを題材に、**AIエージェントに UI の動作確認をさせるための「プロジェクト専用スキル」と「機能マップ」** の作り方を示したサンプルです。

:::note warn
題材の「Atlas」というアプリ、「Harbor Labs」という会社、`control-atlas` という CLI はすべて架空のものです。README にもあるとおり、**見るべきなのは中身ではなく構成**です。CLI 本体（`control-atlas.mjs`）もわざと含まれていないので、そのままでは動きません。
:::

# リポジトリの構成

```text
README.md
.cursor/skills/verify-atlas/
  SKILL.md                    # 起動・事前チェック・操作・証拠の取り方・後片付け
  references/features/
    README.md                 # 目次、共通ルール、回帰テストの順番
    *.md                      # 機能領域ごとに1ファイル（約30）
```

ファイルは2層に分かれています。

| 層 | 役割 | 読むタイミング |
|---|---|---|
| `SKILL.md` | アプリの**動かし方**（起動、ヘルスチェック、コマンド一覧、証拠の基準） | 毎回 |
| `references/features/*.md` | アプリの**機能一覧**（何があり、どう辿り着き、どう操作し、どこでハマるか） | 変更に関係するファイルだけ |

# なぜ Wiki ではないのか

README では、この設計を採る理由が次のように説明されています。

> A wiki is great for humans. Agents pay for every token they reread.

人が読む Wiki なら、網羅的で長くても問題ありません。しかしエージェントは**読み直すたびにトークン（＝コストとコンテキスト）を消費します**。そこで次の4つの性質が重視されています。

- **範囲を絞れる**：変更に関係する機能ファイルだけを開けばよい
- **すぐ行動に移せる**：どのファイルも「何があるか / ユーザーはどう辿り着くか / CLI でどう操作するか / どこでハマるか」の4点に答えている
- **全体を順に回せる**：`features/README.md` を上から順にたどると、そのまま回帰テストの手順になる
- **コードと同じように管理する**：UI を変えたら、同じ PR で機能マップも直す

# SKILL.md：アプリの動かし方

## フロントマター

```yaml
---
name: verify-atlas
description: "Drive the Atlas workspace UI in a running Harbor Labs desktop build via CDP. ..."
disable-model-invocation: true
---
```

`disable-model-invocation: true` に注目してください。モデルが自分の判断でこのスキルを呼び出すことはなく、**人が明示的に呼んだときだけ**使われます。実際のアプリを操作する重いスキルなので、勝手に起動されないようにしているわけです。

## 2種類の実行環境

`.git` がファイルかディレクトリかで、今いるのが隔離したチェックアウトなのかメインのワークスペースなのかを判別します。

```bash
test -f .git && echo checkout
```

- **メインのワークスペース**：CDP ポート 9222 と共有のユーザーデータを使う
- **隔離したチェックアウト**：すべてのコマンドに `--checkout` を付け、ポートとユーザーデータをそのチェックアウト専用に分ける

チェックアウトの中で `--checkout` を付け忘れると、**コマンドが拒否されます**。エージェントがユーザーの普段使いのセッションを操作したり、ログイン情報を上書きしたりする事故を、仕組みの側で防いでいる点が実践的です。

## まず `doctor`

> Run `doctor` first when anything looks off.

`doctor` は、今どのチェックアウトにいるか、CDP ポートをどのプロセスが使っているか、ファイル監視が生きているか、ビルドが古くないかを報告します。**古いビルドに対して撮った動画は証拠にならない**、という考え方が全体に通っています。

# 証拠の基準（Proof bar）

このリポジトリで一番参考になるのがこの部分だと思います。

> Do not submit "look, it opens" captures.

エージェントに「確認して」と頼むと、「画面が開きました」というスクショ1枚で終わりがちです。それを明確に禁止し、次のことを求めています。

1. **実際のユーザーと同じ経路で操作する**：UI、登録済みのショートカット、メニューを使う。`eval` で内部の関数を直接呼ぶのは証拠にならない（`eval` は操作のあとで状態を**読む**ためだけに使う）
2. **最初に `doctor`**：ビルドが最新であることを保証する
3. **網羅する**：機能ファイルに書かれた入口・モード・フラグで切り替わる経路と、成功／キャンセル／エラー／空／永続化の各パターンを、変更の影響範囲に応じて試す
4. **操作と最終状態を同じ録画に収める**
5. **見た目ではなく副作用を確かめる**：DOM 属性、クリップボード、ネットワーク／RPC ログ、ファイルの中身、リロードや画面切り替えのあとも状態が残るか

さらに `features/README.md` には、**確認できなかった部分の報告方法**も決められています。

> When a path is unreachable, name it, say whether account, OS, entitlement, or native driver blocks it, and cover the closest real path that remains.

確認できない経路があれば、その経路の名前と、何が妨げているか（アカウント、OS、権限、ドライバー）を書き、代わりに一番近い経路を確認する、というルールです。エージェントが黙って確認を飛ばすのを防げます。

# 機能マップ：4つの見出しで統一

各機能ファイルは、必ず同じ4つの H2 見出しで書かれています。

1. `Sub-features`：どんな機能があるか
2. `How to get to it (user POV)`：ユーザーはどうやってその機能に辿り着くか
3. `Driving it with control-atlas`：CLI でどう操作するか
4. `Gotchas`：ハマりどころ、手動でしか確認できない部分

`prompt-box.md`（プロンプト入力欄）を例に見てみます。

```markdown
## Driving it with control-atlas

- Prompt root: `[data-component="prompt-box"]` (or the live equivalent from `snapshot`).
- Mentions: `type "@READ"` then `press "Enter"` on the selected row. Assert a mention chip before submit.
- Images: `upload-image /path/to/fixture.png` rather than OS drag.

## Gotchas

- Mention menus are async; snapshot the live rows before choosing.
- OS drag of Finder/Explorer files is manual. Use `upload-image` / `add-context` and mark native drag as a gap.
```

ポイントは、**ソースコードを読まなくても実行できる粒度**で書かれていることです。セレクタは `data-component` や ARIA ラベルを優先し、CSS クラスは最後の手段にしています。

# 回帰テストを丸ごと回す

`features/README.md` は目次であると同時に、**上から下へたどると回帰テストの手順になる**ように並んでいます。

```text
アカウントと外枠 → 左サイドバーとセッション → プロンプトと返答 → レイアウト
→ ソース管理 → 各ペイン → ホスト／リモート実行 → 設定と拡張 → システム UX
→ 機能をまたぐシナリオ
```

最後の `multi-surface-journeys.md` では、1つの機能ファイルでは扱いきれないシナリオを確認します。

- **スレッド同士が干渉しないか**：スレッド A が応答を生成している間にスレッド B で送信し、A に戻っても両方の状態が保たれているか
- **楽観的な作成と送信待ち**：サーバーの応答前に追加メッセージを送っても、取りこぼしも二重送信も起きないか
- **ショートカットの一括確認**：各フォーカス状態でショートカットを順に押し、選択中のスレッドと入力中の下書きが残るか
- **ドラッグ＆ドロップ**：OS からのドラッグは手動扱い。`upload-image` などで代用したものはドラッグの確認に**数えない**

# 自分のプロジェクトに取り入れるには

この構成を真似するなら、次の順番がおすすめです。

1. **`SKILL.md` を1枚書く**：起動方法、ヘルスチェック、証拠の基準だけで十分始められる
2. **よく変更する機能から3〜5ファイル作る**：最初から全部そろえる必要はない
3. **4見出しのテンプレートを守る**：書き方がそろっていると、エージェントが迷わない
4. **UI の PR で機能マップも更新する**：古くなった機能マップは、ないより悪い

# おわりに

verification-skill-example は、「エージェントに確認させる」ことを**証拠の基準**と**読む範囲の設計**で仕組みにしたサンプルです。コードは含まれていませんが、そのぶん構成と書き方の型がはっきり見えます。エージェントに E2E 確認を任せたいプロジェクトなら、まず `SKILL.md` 1枚と、よく触る機能のファイル数枚から始めてみてください。

- 元リポジトリ：https://github.com/poteto/verification-skill-example
