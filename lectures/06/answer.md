# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：MCPサーバーをCodex CLIから使う場合の設定を調べた。
- 結果：
調べたソフトウェア：OpenAI Codex CLI（GitHub Codespacesのターミナルで使用する場合）  
調査日：2026年11月29日

| 調べた項目 | 演習 | Codex CLI |
|---|---|---|
| 設定を書く場所 | プロジェクト内の `app/mcp_servers.json` に記述 | プロジェクト直下に `.codex` フォルダーを作成し、その中の `config.toml` に記述 |
| コマンドで起動する書き方 | `mcpServers` の下にサーバー名を置き、`command` に実行コマンド、`args` に引数を記述。`glossary` は `uv`、`fetch` は `uvx` で起動。 | `mcp_servers.<server-name>` の記述となるため、 `[mcp_servers.glossary]` や `[mcp_servers.fetch]` の下に `command` と `args` を記述。実行コマンドと引数は演習と同じで、標準入出力を使って利用する。 |
| URLで接続する書き方 | `aws` の `url` にAWS Knowledge MCP Serverの接続先を記述。 | `[mcp_servers.aws]` の下に `url = "https://knowledge-mcp.global.api.aws"` と記述。CodexからAWSが運用するサーバーにHTTPで接続する。 |
| 有効になる範囲 | このファイルを読み込む演習アプリで有効。 | `.codex/config.toml` はCodexで信頼した当該プロジェクトに適用される。`~/.codex/config.toml` はユーザー共通のデフォルト設定で、同じCodespace内で別のプロジェクトを開いたときに利用できる。 |

演習はJSON、Codex CLIはTOML形式で記述する。サーバー登録の記述方法は異なるが、コマンド起動には `command` と `args`、URL接続には `url` を使う点は共通している。

参照した公式ドキュメント
- OpenAI「Model Context Protocol」 
  <https://learn.chatgpt.com/docs/extend/mcp?surface=cli>
- AWS Labs「AWS Knowledge MCP Server」 
  <https://awslabs.github.io/mcp/servers/aws-knowledge-mcp-server>

- 気づき・疑問：
細かな記法は異なるが、演習と同様の手順で別のソフトウェアからMCPサーバーを使用することができた。