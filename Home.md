# データベース設計
## 論理モデル
### users（ユーザー）

| フィールド名 | データ型  | 制約     | 説明                        |
|--------------|-----------|----------|-----------------------------|
| user_id      | string    | PK       | ユーザーを一意に識別するID   |
| email        | string    | NOT NULL | ユーザーのメールアドレス     |

---

### goals（目標）

ユーザは複数の目標を設定することができます。

| フィールド名   | データ型  | 制約             | 説明                          |
|----------------|-----------|------------------|-------------------------------|
| title          | string    | NOT NULL         | 目標のタイトル                |
| time_per_week  | int       |                  | 1週間に費やす時間              |
| deadline       | date      |                  | 目標の締め切り日              |
| created_at     | timestamp | DEFAULT NOW()    | 目標が作成された日時           |

---

### chats（チャット）

目標に関するLLMとのやりとりを履歴として残しています。  
タスクを生成する時に過去のやりとりを考慮させるために記録します。

| フィールド名  | データ型  | 制約             | 説明                          |
|---------------|-----------|------------------|-------------------------------|
| role          | string    | NOT NULL         | 発言者の役割（例: user, model）|
| content       | string    |                  | チャットの内容                 |
| loading       | boolean   |                  | チャットが進行中かどうか        |
| status        | string    |                  | チャットの状態                 |
| created_at    | timestamp | DEFAULT NOW()    | チャットが作成された日時        |

---

### tasks（タスク）

目標やチャットの履歴を使って生成されたタスクの一覧です。

| フィールド名   | データ型  | 制約             | 説明                          |
|----------------|-----------|------------------|-------------------------------|
| title          | string    | NOT NULL         | タスクのタイトル               |
| description    | string    |                  | タスクの詳細な説明              |
| priority       | int       |                  | タスクの優先度                 |
| required_time  | int       |                  | タスクを完了するのに必要な時間 |
| deadline       | date      |                  | タスクの締め切り日             |
| completed      | boolean   | DEFAULT FALSE    | タスクが完了しているかどうか    |

## 物理モデル


```mermaid
erDiagram
    users {
        string user_id PK
        string email
        goals[] goals
    }

    goals {
        string title
        int time_per_week
        date deadline
        timestamp created_at
        tasks[] tasks
        chats[] chats
    }

    tasks {
        string title
        string description
        int priority
        int required_time
        date deadline
        boolean completed
    }

    chats {
        string role
        string content
        boolean loading
        string status
        timestamp created_at
    }

    users ||--o{ goals : "contains"
    goals ||--o{ tasks : "includes"
    goals ||--o{ chats : "includes"
```