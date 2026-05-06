# SharePoint × Azure AI Search × Content Understanding インデックス構築

## リポジトリ概要

SharePoint に保存された Word 文書 (.docx) を **Azure AI Search** のインデックスとして取り込み、**Azure Foundry IQ** のナレッジソースとして活用するための REST API 操作ファイル集です。

表・図を含む文書を正確にテキスト化するために、**Azure Content Understanding スキル** (`#Microsoft.Skills.Util.ContentUnderstandingSkill`) を使用します。このスキルは表を Markdown 形式で保持しつつ、ページをまたがる表も1ユニットとして扱えるため、構造化されたドキュメントのインデックス精度が向上します。

```
SharePoint (Word 文書)
    │
    ▼ SharePoint インデクサー (allowSkillsetToReadFileData: true)
    │
    ▼ Content Understanding スキル
    │   ・テキスト抽出 (Markdown 形式)
    │   ・表: 構造を保持した Markdown テーブルとして出力
    │   ・図: キャプション・説明をテキスト化
    │   ・ページまたぎの表も単一ユニットで抽出
    │   ・意味的チャンク分割 (最大 2,000 文字)
    │
    ▼ Azure OpenAI Embedding スキル
    │   ・チャンクごとにベクトル埋め込みを生成
    │
    ▼ Index Projections (インデックス投影)
    │   ・チャンクを独立したインデックスドキュメントに変換
    │
    ▼ Azure AI Search インデックス
        ・全文検索 (日本語アナライザー)
        ・ベクトル検索 (HNSW)
        ・セマンティック検索
            │
            ▼ Foundry IQ ナレッジソース
```

---

## 目的

| 目的 | 説明 |
|------|------|
| 表・図の理解 | Content Understanding スキルで Word 文書内の表・図を Markdown テキストに変換してインデックス化 |
| RAG 対応 | ベクトル検索とセマンティック検索の組み合わせにより、Foundry IQ による高精度な回答生成をサポート |
| 増分更新 | SharePoint のファイル更新を検知し、変更分のみ再インデックス (2時間間隔) |
| チャンク検索 | Index Projections によりチャンク単位で検索でき、回答の根拠を正確にトレース可能 |

---

## 前提条件

### Azure リソース

| リソース | 要件 | 備考 |
|----------|------|------|
| **Azure AI Search** | Basic 以上のプラン | ベクトル検索・セマンティック検索を使用するため Standard 以上を推奨 |
| **Microsoft Foundry リソース** (API kind: AIServices) | Content Understanding の[サポートリージョン](https://learn.microsoft.com/ja-jp/azure/ai-services/content-understanding/language-region-support) | Content Understanding の課金・処理に使用。AI Search サービスのマネージドID に `Cognitive Services User` および `Cognitive Services OpenAI User` ロールを RBAC 付与 |
| **Azure OpenAI** (または Foundry リソース) | `text-embedding-3-small` モデルをデプロイ済み | Foundry リソースのエンドポイント・マネージドID で認証。API キー不要 |

### SharePoint / Microsoft 365

- **SharePoint in Microsoft 365** (クラウドサービス。OneDrive は対象外)
- ドキュメントライブラリに Word 文書 (.docx) が格納済み

### Microsoft Entra アプリ登録 (推奨: アプリケーション権限)

1. Microsoft Entra ID でアプリ登録を作成
2. API 権限を追加:
   - `Files.Read.All` (アプリケーション権限)
   - `Sites.Read.All` (アプリケーション権限)
3. **テナント管理者による同意を付与**
4. クライアントシークレットを生成し安全な場所に保存
5. 認証 > 「パブリック クライアント フローを許可する」を `はい` に設定

### 開発ツール

- [Visual Studio Code](https://code.visualstudio.com/)
- [REST Client 拡張機能](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) (humao.rest-client)

---

## リポジトリ構成

```
.
├── .vscode/
│   └── settings.json.example     # REST Client 環境変数 (要編集)
├── rest/
│   ├── 01_create_datasource.http # SharePoint データソース作成
│   ├── 02_create_index.http      # AI Search インデックス作成
│   ├── 03_create_skillset.http   # スキルセット作成 (Content Understanding)
│   ├── 04_create_indexer.http    # インデクサー作成
│   └── 05_run_and_check.http     # 実行・確認・検索テスト
├── .gitignore                    # リポジトリのファイル指定
└── README.md                     # 本ドキュメント
```

---

## 利用手順

### Step 1: マネージドID の有効化と RBAC 設定 (管理者作業)

スキルセットは Content Understanding への接続にキーを使わず、AI Search サービスの**マネージドID** を使用します。事前に以下の設定を管理者に依頼してください。

1. Azure Portal で AI Search サービスを開く
2. **「ID」** メニュー > **システム割り当て** タブで「状態: オン」に設定して保存
3. Foundry リソースを開く
4. **「アクセス制御 (IAM)」** > **「ロールの割り当ての追加」** で以下を設定:
   - ロール: **Cognitive Services User** → AI Search マネージドID（Content Understanding 用）
   - ロール: **Cognitive Services OpenAI User** → AI Search マネージドID（埋め込みモデル用）

### Step 2: 環境変数の設定

`.vscode/settings.json.example` からコピーした `.vscode/settings.json` の `rest-client.environmentVariables` > `development` 内のプレースホルダーを実際の値に書き換えます。

```json
{
  "rest-client.environmentVariables": {
    "development": {
      "SEARCH_SERVICE_NAME": "your-search-service-name",
      "SEARCH_API_KEY": "your-search-admin-api-key",
      "EMBEDDING_DEPLOYMENT": "text-embedding-3-small",
      "FOUNDRY_ENDPOINT": "https://your-foundry-resource-name.services.ai.azure.com",
      "AI_SERVICES_ENDPOINT": "https://your-ai-services-resource.services.ai.azure.com",
      "SHAREPOINT_SITE_URL": "https://yourcompany.sharepoint.com/sites/YourSite",
      "SHAREPOINT_TENANT_ID": "your-azure-ad-tenant-id",
      "ENTRA_APP_ID": "your-entra-app-registration-client-id",
      "ENTRA_APP_SECRET": "your-entra-app-client-secret",
      "SHAREPOINT_LIBRARY": "defaultSiteLibrary",
      ...
    }
  }
}
```

**各キーの用途:**

| 変数 | 用途 |
|---------|------|
| `SEARCH_API_KEY` | AI Search REST API の全リクエストに必要な管理者キー |
| `ENTRA_APP_SECRET` | SharePoint ドキュメントライブラリへのアクセス用の Entra アプリ認証 |

書き換え後、VS Code で環境を選択します:

1. `.http` ファイルを開く
2. VS Code のステータスバー右下の `No Environment` をクリック
3. `development` を選択

### Step 3: データソース作成

`rest/01_create_datasource.http` を開き、`### データソース作成` の上にある `Send Request` をクリックします。

**期待されるレスポンス:**
```
HTTP/1.1 201 Created
```

### Step 4: インデックス作成

`rest/02_create_index.http` を開き、`### インデックス作成` の `Send Request` をクリックします。

**期待されるレスポンス:**
```
HTTP/1.1 201 Created
```

### Step 5: スキルセット作成

`rest/03_create_skillset.http` を開き、`### スキルセット作成` の `Send Request` をクリックします。

**期待されるレスポンス:**
```
HTTP/1.1 201 Created
```

### Step 6: インデクサー作成・実行

`rest/04_create_indexer.http` を開き、`### インデクサー作成` の `Send Request` をクリックします。

インデクサーが作成されると **自動的にインデックス作成が開始**されます。

> 📌 アプリケーション権限を使用している場合は、デバイスコード認証は不要です。

**期待されるレスポンス:**
```
HTTP/1.1 201 Created
```

### Step 7: インデックス状況の確認

`rest/05_run_and_check.http` を開き、`### インデクサーのステータス確認` の `Send Request` をクリックします。

レスポンスの `status` フィールドを確認します:
- `running` - 処理中
- `success` - 完了
- `transientFailure` - 一時的なエラー (委任権限の場合はデバイスコード認証が必要)
- `persistentFailure` - 恒久的なエラー (設定を確認)

### Step 8: 検索テスト

インデックス作成完了後、`05_run_and_check.http` 内の各検索リクエストで動作を確認します。

---

## Foundry IQ ナレッジソースとしての設定

Azure AI Foundry ポータル (`https://ai.azure.com`) にて以下の手順でナレッジソースを追加します。

1. **Foundry プロジェクト** を開く
2. **エージェント** または **プレイグラウンド** > **ナレッジ** を選択
3. **+追加** > **Azure AI Search** を選択
4. 以下を設定:
   - 検索サービス: 本手順で使用した AI Search サービス
   - インデックス: `sp-docs-cu-index`
   - 検索タイプ: **ハイブリッド (ベクトル + キーワード)**
   - セマンティックランキング: **有効**
5. **保存**

> 💡 インデックスのフィールドマッピング: Foundry IQ は `chunk` フィールドをコンテンツとして、`title`/`source_path` を引用元メタデータとして自動認識します。

---

## スキルセット詳細

### Content Understanding スキル

| パラメーター | 設定値 | 説明 |
|-------------|--------|------|
| `@odata.type` | `#Microsoft.Skills.Util.ContentUnderstandingSkill` | Content Understanding スキル |
| `extractionOptions` | `["images", "locationMetadata"]` | 画像とページ位置メタデータを抽出 |
| `chunkingProperties.maximumLength` | `2000` 文字 | チャンクの最大文字数 |
| `chunkingProperties.overlapLength` | `200` 文字 | チャンク間のオーバーラップ |

### cognitiveServices (Foundry リソース接続)

| パラメーター | 設定値 | 説明 |
|-------------|--------|------|
| `@odata.type` | `#Microsoft.Azure.Search.AIServicesByIdentity` | マネージドID 認証 (キーレス、プレビュー) |
| `subdomainUrl` | `https://<resource>.services.ai.azure.com` | Foundry リソースの直接エンドポイント |
| `identity` | `null` | システム割り当てマネージドID を使用 |

> **注意**: Content Understanding スキルは他のビルトインスキルと異なり、課金だけでなく「処理」にも Foundry リソースを直接使用します。そのため `subdomainUrl` には Foundry リソースの直接エンドポイント (`services.ai.azure.com` または `cognitiveservices.azure.com`) を指定する必要があります。APIM 経由の URL は使用できません。

**Content Understanding スキルが DocumentLayout スキルより優れている点:**

- 表を Markdown 形式で保持 (LLM が理解しやすい)
- ページをまたぐ表を単一ユニットとして抽出
- チャンクがページ境界に縛られない (意味的な区切りで分割)
- コスト効率が高い (Document Layout スキルより安価)

### Azure OpenAI Embedding スキル

| パラメーター | 設定値 |
|-------------|--------|
| モデル | `text-embedding-3-small` |
| 次元数 | `1536` |
| コンテキスト | `/document/text_sections/*` (チャンク単位) |
| `resourceUri` | `{{FOUNDRY_ENDPOINT}}` (Foundry リソースの直接エンドポイント) |
| 認証 | `authIdentity: null` (システム割り当てマネージドID)、API キー不要 |

---

## トラブルシューティング

### インデクサーが `transientFailure` になる (委任権限の場合)

デバイスコード認証が必要です:
1. `05_run_and_check.http` の `getIndexerStatus` を実行
2. レスポンスの `errorMessage` に含まれるデバイスコードを確認
3. `https://microsoft.com/devicelogin` にアクセスしてコードを入力・認証

### Content Understanding スキルエラー: `401 Unauthorized` または `403 Forbidden`

マネージドID の RBAC 設定が不足しています:
1. AI Search サービスのシステム割り当てマネージドID が有効か確認
2. Foundry リソースの IAM で `Cognitive Services User` ロールが付与されているか確認
3. ロール付与後、反映に数分かかる場合があります

### Content Understanding スキルエラー: `file_data が見つからない`

SharePoint インデクサーでの `allowSkillsetToReadFileData: true` が効かない場合、以下の代替手法を検討してください:

1. **Azure Blob Storage 経由**: SharePoint から Blob Storage にファイルをコピーし、Blob インデクサーを使用
2. **Logic Apps 利用**: SharePoint コネクターで Blob Storage に同期後、Blob インデクサーで処理

### ベクトルフィールドのサイズエラー

`EMBEDDING_DIMENSIONS` の値とデプロイしたモデルの次元数が一致していることを確認してください:
- `text-embedding-3-small`: 1536
- `text-embedding-3-large`: 3072
- `text-embedding-ada-002`: 1536

### 日本語が正しく検索されない

インデックスのテキストフィールドに `"analyzer": "ja.microsoft"` が設定されていることを確認してください。

---

## API バージョン

本リポジトリでは **`2025-11-01-preview`** を使用しています。

- SharePoint インデクサーはプレビュー機能のため、プレビュー版 API バージョンが必要です
- Content Understanding スキルは `2025-09-01` (GA) 以降で利用可能です

---

## 関連ドキュメント

- [SharePoint ドキュメントライブラリのデータのインデックス作成](https://learn.microsoft.com/ja-jp/azure/search/search-how-to-index-sharepoint-online)
- [Azure Content Understanding スキル](https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-content-understanding)
- [マルチモーダル検索の概要](https://learn.microsoft.com/ja-jp/azure/search/multimodal-search-overview)
- [インデックス投影 (Index Projections)](https://learn.microsoft.com/ja-jp/azure/search/index-projections-concept-intro)
- [Azure AI Content Understanding とは](https://learn.microsoft.com/ja-jp/azure/ai-services/content-understanding/overview)
- [スキルセットへの課金リソースのアタッチ](https://learn.microsoft.com/ja-jp/azure/search/cognitive-search-attach-cognitive-services)
- [Foundry IQ でナレッジソースを追加する](https://learn.microsoft.com/ja-jp/azure/ai-foundry/concepts/retrieval-augmented-generation)
