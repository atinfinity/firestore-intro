# チュートリアル: PythonでToDoアプリ

`todos` コレクションにToDoを保存し、追加・一覧・完了・削除できる小さなコマンドを作ります。所要時間は30〜45分が目安です。Firebaseコンソールのボタン名は変わることがあるので、似た表記を探してください。

## ステップ1: Firebaseプロジェクトとデータベースを作る

1. [Firebaseコンソール](https://console.firebase.google.com/)を開き、「プロジェクトを作成」で新しいプロジェクトを作る（例: `todo-tutorial`）。
2. 左メニューの「構築」→「Firestore Database」→「データベースを作成」を押す。
3. エディションは **Standard**、ロケーションは日本なら `asia-northeast1`（東京）を選ぶ。ロケーションは後から変更できない。
4. セキュリティルールは「本番環境モード」でOK。今回使うAdmin SDKはルールの影響を受けないためです。

## ステップ2: サービスアカウント鍵を取得する

1. 歯車アイコン →「プロジェクトの設定」→「サービスアカウント」タブを開く。
2. 「新しい秘密鍵の生成」を押し、ダウンロードされたJSONを作業フォルダに `serviceAccountKey.json` という名前で置く。
3. この鍵は「何でもできる合鍵」です。他人に渡さず、Gitを使うなら `.gitignore` に必ず追加します。

```
# .gitignore
serviceAccountKey.json
.venv/
```

## ステップ3: Pythonの準備と接続

仮想環境を作り、Firebase Admin SDKをインストールします（Windowsの場合、有効化は `.venv\Scripts\activate`）。

```bash
python -m venv .venv
source .venv/bin/activate
pip install --upgrade firebase-admin
```

`db.py` を作り、接続部分をまとめておきます。以降のコードは `from db import db, todos, firestore` で使います。

```python
# db.py
import firebase_admin
from firebase_admin import credentials, firestore

cred = credentials.Certificate("serviceAccountKey.json")
firebase_admin.initialize_app(cred)

db = firestore.client()          # Firestoreにつなぐための窓口
todos = db.collection("todos")   # todosコレクションへのリファレンス
```

## ステップ4: 作成（Create）

IDを自動で付けるなら `add()`、自分で決めるなら `document("ID").set()` を使います。

```python
# step4_create.py
from db import todos, firestore

# 自動IDで追加（戻り値は 書き込み時刻 と リファレンス の組）
_, ref = todos.add({
    "title": "牛乳を買う",
    "done": False,
    "priority": 2,
    "created_at": firestore.SERVER_TIMESTAMP,
})
print("追加しました:", ref.id)

# IDを指定して追加（同じIDがあれば上書きされる）
todos.document("todo-001").set({
    "title": "記事を読む",
    "done": False,
    "priority": 3,
    "created_at": firestore.SERVER_TIMESTAMP,
})
```

実行後、FirebaseコンソールのFirestore画面を開くと `todos` コレクションができています。コレクションを事前に作らなくてもよいことを確かめてください。

## ステップ5: 読み取り（Read）

```python
# step5_read.py
from db import todos

# 1件だけ読む
snap = todos.document("todo-001").get()
if snap.exists:
    print(snap.id, snap.to_dict())
else:
    print("見つかりません")

# 全件読む
for snap in todos.stream():
    print(snap.id, snap.to_dict())
```

`get()` や `stream()` を呼んだ瞬間に初めて通信が起きます。`todos.document(...)` を作っただけでは何も読まれません。

## ステップ6: 更新（Update）と削除（Delete）

```python
# step6_update_delete.py
from db import todos

# doneフィールドだけ書き換える（他のフィールドはそのまま）
todos.document("todo-001").update({"done": True})

# ドキュメントごと削除
todos.document("todo-001").delete()
```

`set()` はドキュメント全体を置き換え、`update()` は指定したフィールドだけを変えます。`update()` は存在しないドキュメントに使うとエラーになります。

## ステップ7: クエリ（検索・並べ替え）

```python
# step7_query.py
from google.cloud.firestore_v1.base_query import FieldFilter
from db import todos, firestore

# 未完了のToDoだけ
for snap in todos.where(filter=FieldFilter("done", "==", False)).stream():
    print("未完了:", snap.to_dict()["title"])

# 優先度の高い順に3件
q = todos.order_by("priority", direction=firestore.Query.DESCENDING).limit(3)
for snap in q.stream():
    print("優先:", snap.to_dict()["title"])

# 未完了 × 優先度順 → 初回は「インデックスが必要」エラーになる
q = (todos.where(filter=FieldFilter("done", "==", False))
          .order_by("priority", direction=firestore.Query.DESCENDING))
for snap in q.stream():
    print(snap.to_dict()["title"])
```

最後のクエリは「`done` で絞り込み、`priority` で並べ替え」と別々のフィールドを使うため、**複合インデックス**が必要です。エラーメッセージに作成用のURLが含まれているので、開いて「インデックスを作成」を押し、数分待ってから再実行してください。

## ステップ8: リアルタイムで変化を受け取る

```python
# step8_listen.py
from db import todos

def on_change(col_snapshot, changes, read_time):
    for change in changes:
        # ADDED / MODIFIED / REMOVED のいずれか
        print(change.type.name, change.document.id, change.document.to_dict())

watch = todos.on_snapshot(on_change)
input("監視中… Enterで終了\n")
watch.unsubscribe()
```

このスクリプトを動かしたまま、別のターミナルで `step4_create.py` を実行したり、コンソールで値を書き換えたりしてみてください。最初の呼び出しでは、既存のドキュメントがすべて `ADDED` として届きます。

## ステップ9: まとめ — ToDoコマンドを完成させる

ここまでの部品を1つのコマンドにまとめます。

```python
# todo.py
import sys
from db import todos, firestore

def add(title):
    _, ref = todos.add({"title": title, "done": False,
                        "created_at": firestore.SERVER_TIMESTAMP})
    print(f"追加: {ref.id}")

def show():
    for snap in todos.order_by("created_at").stream():
        t = snap.to_dict()
        mark = "x" if t.get("done") else " "
        print(f"[{mark}] {snap.id}  {t['title']}")

def done(todo_id):
    todos.document(todo_id).update({"done": True})
    print(f"完了: {todo_id}")

def remove(todo_id):
    todos.document(todo_id).delete()
    print(f"削除: {todo_id}")

if __name__ == "__main__":
    cmd, *args = sys.argv[1:] or ["list"]
    if cmd == "add":
        add(" ".join(args))
    elif cmd == "done":
        done(args[0])
    elif cmd == "rm":
        remove(args[0])
    else:
        show()
```

```bash
python todo.py add 部屋を片付ける
python todo.py            # 一覧
python todo.py done <ID>  # 完了にする
python todo.py rm <ID>    # 削除
```

`order_by("created_at")` は `created_at` フィールドを持たないドキュメントを結果に含めません。一覧に出ないToDoがあれば、そのフィールドがあるか確認してください。
