
# API定義

```python
class Task(BaseModel):
    """タスクのスキーマ定義"""

    title: str = Field(..., description="タスクのタイトル", max_length=50)
    description: str = Field(..., description="タスクの説明")
    deadline: date = Field(..., description="タスクの期限")
    requiredTime: int = Field(..., description="タスクの所要時間（分）", gt=0)
    priority: int = Field(..., description="タスクの優先度（1-5、1が最優先）", ge=1, le=5)


class GoalGenerateRequest(BaseModel):
    """目標生成リクエストのスキーマ定義"""

    prompt: str = Field(..., description="ユーザーが入力した目標")
    userId: str = Field(..., description="ユーザーID Firebase Auth ID")
    goalId: Optional[str] = Field(None, description="ユーザが設定した目標ID")
    deadline: Optional[str] = Field(None, description="目標の期日 (YYYY-MM-DD形式) 目標をいつまでに達成したいか")
    weeklyHours: Optional[int] = Field(None, description="週あたりの作業時間 (時間) 目標を達成するために1週間にかける時間")


class GoalGenerateResponse(BaseModel):
    """目標生成レスポンスのスキーマ定義"""

    status: str = Field(..., description="処理の状態 (success/error)")
    tasks: List[Task] = Field(..., description="生成されたタスクリスト")
    goalId: str = Field(..., description="目標ID")
    error: Optional[str] = Field(None, description="エラーが発生した場合のメッセージ")
```

# データベース設計
## 論理モデル
### Users（ユーザー）
| フィールド名 | データ型  | 制約     | 説明                        |
|--------------|-----------|----------|-----------------------------|
| userID       | string    | PK       | ユーザーを一意に識別するID   |
| email        | string    | NOT NULL | ユーザーのメールアドレス     |

---

### Goals（目標）
| フィールド名  | データ型  | 制約             | 説明                          |
|---------------|-----------|------------------|-------------------------------|
| goalID        | string    | PK               | 目標を一意に識別するID         |
| userID        | string    | FK (users.userID)| この目標を所有するユーザーのID |
| title         | string    | NOT NULL         | 目標のタイトル                |
| timePerWeek   | int       |                  | 1週間に費やす時間              |
| deadline      | date      |                  | 目標の締め切り日              |
| createdAt     | timestamp | DEFAULT NOW()    | 目標が作成された日時           |

---

### Chats（チャット）
| フィールド名 | データ型  | 制約             | 説明                          |
|--------------|-----------|------------------|-------------------------------|
| chatID       | string    | PK               | チャットを一意に識別するID     |
| goalID       | string    | FK (goals.goalID)| 関連付けられた目標のID         |
| role         | string    | NOT NULL         | 発言者の役割（例: user, model）|
| content      | string    |                  | チャットの内容                 |
| loading      | boolean   |                  | チャットが進行中かどうか        |
| status       | string    |                  | チャットの状態                 |
| createdAt    | timestamp | DEFAULT NOW()    | チャットが作成された日時        |

---

### Tasks（タスク）
| フィールド名  | データ型  | 制約             | 説明                          |
|---------------|-----------|------------------|-------------------------------|
| taskID        | string    | PK               | タスクを一意に識別するID       |
| goalID        | string    | FK (goals.goalID)| 関連付けられた目標のID         |
| title         | string    | NOT NULL         | タスクのタイトル               |
| description   | string    |                  | タスクの詳細な説明              |
| priority      | int       |                  | タスクの優先度                 |
| requiredTime  | int       |                  | タスクを完了するのに必要な時間 |
| deadline      | date      |                  | タスクの締め切り日             |
| completed     | boolean   | DEFAULT FALSE    | タスクが完了しているかどうか    |

## 物理モデル

```mermaid
erDiagram
    Users {
        string userID PK
        string email
        Goals[] goals
    }

    Goals {
        string goalID PK
        string title
        int timePerWeek
        date deadline
        timestamp createdAt
        Tasks[] tasks
        Chats[] chats
    }

    Tasks {
        string taskID PK
        string title
        string description
        int priority
        int requiredTime
        date deadline
        boolean completed
    }

    Chats {
        string chatID PK
        string role
        string content
        boolean loading
        string status
        timestamp createdAt
    }

    Users ||--o{ Goals : "contains"
    Goals ||--o{ Tasks : "includes"
    Goals ||--o{ Chats : "includes"


```

