# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：
  - 調べたソフトウェア：Claude Code（普段使っているもの）
  - 調べた日：2026-11-30
  - 参照した公式ドキュメント：https://code.claude.com/docs/en/mcp
  - 演習の `app/mcp_servers.json`（STEP 4 まで書き足した形）と、Claude Code の設定方法を、問題の 4 つの点で比べた。演習側は、設定ファイルを読む `app/mcp_agent.py` の処理も見た
  - ドキュメントの読み取りと下書きには AI（Claude Code）を使った
- 結果：

| 調べること | 演習（`app/mcp_servers.json`） | Claude Code |
|---|---|---|
| 設定を書く場所 | リポジトリの `app/mcp_servers.json`。エージェント（`app/mcp_agent.py`）が起動するたびに読む | `claude mcp add` コマンドで登録する。保存先はスコープで変わり、local と user は `~/.claude.json`、project はプロジェクト直下の `.mcp.json`。JSON を直接渡す `claude mcp add-json <name> '<json>'` もある |
| コマンドで起動する書き方 | `"command"` と `"args"`（`"env"` も読む） | 同じく `"command"`・`"args"`・`"env"`。`"type": "stdio"` も書ける。コマンドでは `claude mcp add [options] <name> -- <command> [args...]` で、`--` より前が Claude Code の設定、後ろが起動するコマンド |
| URL で接続する書き方 | `{"url": "..."}` だけ。`"url"` があれば Streamable HTTP で接続する | `"type": "http"` と `"url"` を書く（ヘッダーは `"headers"`）。コマンドでは `claude mcp add --transport http <name> <url>`。SSE も書けるが、非推奨と書かれている |
| 有効になる範囲 | リポジトリの中のファイルなので、このプロジェクトだけ。git で共有される | local（既定）：今のプロジェクトだけ・自分だけ。project：今のプロジェクトだけ・`.mcp.json` を git で共有。user：自分のすべてのプロジェクト・自分だけ |

- 気づき・疑問：
  - 一番大きい違いは `"type"` の扱い。演習のエージェントは `"url"` があるかどうかで接続のしかたを決めるので、`{"url": "..."}` だけで動く。Claude Code のドキュメントには、`url` があって `type` がない項目は設定の誤りになり、`type` がない項目は stdio のサーバーとして読む、と書いてある。演習の `"aws"` の行をそのまま `.mcp.json` に写すと動かないので、`"type": "http"` を足す必要がある
  - いちばん外側の `"mcpServers"` と、`command`・`args`・`env` の書き方は同じだった。コマンドで起動するサーバー（glossary、fetch）は、`.mcp.json` にほぼそのまま写せそう（実際には試していない）
  - 演習の設定ファイルは「プロジェクトに置いて git で共有する」形で、Claude Code の project スコープに近い。Claude Code には、共有しない local スコープと、すべてのプロジェクトで使う user スコープもある
  - Claude Code の `.mcp.json` では、`${VAR}` や `${VAR:-default}` の形で環境変数を使える（`command`・`args`・`env`・`url`・`headers`）。API キーをファイルに直接書かずに済む。演習の `app/mcp_agent.py` には、この置き換えの処理は見当たらなかった
  - 疑問：演習のエージェントは URL のサーバーを Streamable HTTP で接続している。SSE にしか対応していないサーバーには接続できるのか
