# データモデルの全体像

Firestoreは「プロジェクト → データベース → コレクション → ドキュメント → フィールド」という入れ子でデータを持ちます。

```mermaid
flowchart TB
  subgraph P["プロジェクト: todo-tutorial"]
    subgraph DB["データベース: (default)"]
      subgraph C1["コレクション: todos"]
        D1["ドキュメント: todo-001<br/>title: 記事を読む<br/>done: false<br/>priority: 3"]
        D2["ドキュメント: aB3xK9…（自動ID）<br/>title: 牛乳を買う<br/>done: false"]
      end
      subgraph C2["コレクション: users"]
        U1["ドキュメント: alice<br/>name: Alice"]
        subgraph SC["サブコレクション: todos"]
          T1["ドキュメント: t1<br/>title: 資料を作る"]
        end
        U1 --> SC
      end
    end
  end
```

ドキュメントの下にさらにコレクション（サブコレクション）を作れるので、`users/alice/todos/t1` のように階層を深くできます。パスはコレクションとドキュメントが交互に並びます。チュートリアルではトップレベルの `todos` コレクションだけを使います。

## どこから読み書きするか

```mermaid
flowchart LR
  B["ブラウザ・スマホアプリ<br/>（クライアントSDK）"] --> R["セキュリティルール<br/>誰が何をできるか判定"] --> F[("Cloud Firestore")]
  A["Pythonスクリプト<br/>（Admin SDK・今回のチュートリアル）"] -- "ルールを通らない（管理者権限）" --> F
  F -. "変更をリアルタイムに通知（リスナー）" .-> B
```

ブラウザやスマホからのアクセスは、セキュリティルールが「誰が何をできるか」を判定します。今回のPythonスクリプトはAdmin SDKを使うので、ルールを通らず管理者権限で動きます。どちらの経路でも、リスナーを仕掛ければ変更がリアルタイムに届きます。
