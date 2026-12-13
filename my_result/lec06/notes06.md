# 第6回：今回のコード関連のやり取り

## 1. `uv sync --frozen`

### ユーザー

uv sync --frozenは何を行っているのか？

### アシスタント

`uv sync --frozen` は、プロジェクトの依存関係を仮想環境に同期するコマンドです。

- `uv sync`: `pyproject.toml` と `uv.lock` に基づいて、必要なパッケージをインストールし、環境を整えます。
- `--frozen`: `uv.lock` を更新せず、その内容を使います。

つまり、実行する人や環境によって依存パッケージのバージョンが変わりにくくなります。なお、`--frozen` はロックファイルを更新しない指定であり、最新状態かどうかを検証する `--locked` とは異なります。

## 2. `mcp_agent.py` から見えるツール名

### ユーザー

mcp_agent.py の中に入っているツールの名称は？

### アシスタント

[mcp_agent.py](/workspaces/lecture-ai-engineering-2026/app/mcp_agent.py) 自体には、ツールの定義はありません。設定された MCP サーバーからツールを読み込みます。

現在の設定では [mcp_server.py](/workspaces/lecture-ai-engineering-2026/app/mcp_server.py) が `search_glossary` を公開しており、エージェント上ではサーバー名の接頭辞が付いて **`glossary_search_glossary`** と表示されます。

なお、`get_lecture_summary` は指示文に出てきますが、サーバー側ではまだ公開されていません（TODO になっています）。

### ユーザー

ツールの名称と聞かれた場合は、**`glossary_search_glossary`**と答えるべきか？それともsearch_glossaryで良いか？

### アシスタント

`mcp_agent.py` から見えるツール名を聞かれたなら、**`glossary_search_glossary`**と答えるのが正確です。[mcp_agent.py](/workspaces/lecture-ai-engineering-2026/app/mcp_agent.py) がサーバー名 `glossary` を付けているためです。

一方、MCP サーバーが公開している元の名前は **`search_glossary`** です。つまり、どちらも正しいですが、指している段階が異なります。

## 3. `app/mcp_servers.json` の読み込み

### ユーザー

app/mcp_servers.jsonを呼び出している部分はどこか？

### アシスタント

実際に `app/mcp_servers.json` を読み込むのは、[read_config](/workspaces/lecture-ai-engineering-2026/app/mcp_agent.py:50) 内の `read_text()` です（53行目）。

呼び出しの流れは次のとおりです。

`main()` → [build_mcp_agent](/workspaces/lecture-ai-engineering-2026/app/mcp_agent.py:98) → [load_mcp_servers](/workspaces/lecture-ai-engineering-2026/app/mcp_agent.py:64) → [read_config](/workspaces/lecture-ai-engineering-2026/app/mcp_agent.py:50)

設定ファイルのパス自体は [MCP_CONFIG](/workspaces/lecture-ai-engineering-2026/app/mcp_agent.py:43) で指定しています。

## 4. Webページ要約時のツール呼び出し

### ユーザー

```text
uv run python -m app.mcp_agent --trace "https://modelcontextprotocol.io/ の冒頭を日本語で3行に要約して"
```

を実行すると[tool call]：glossary_search_glossary({'query': '3レベル'})が出ないが、実行はされているのか？

### アシスタント

その実行のトレースに **`glossary_search_glossary` の `[tool call]` 行がなければ、そのツールは呼び出されていません**。[`print_trace()`](/workspaces/lecture-ai-engineering-2026/app/mcp_agent.py:123) は、実際に行われたツール呼び出しを `[tool call]` として表示します。

ただし、URLの要約では用語集ではなく、設定済みの `fetch` サーバーのツールが呼ばれている可能性があります。[`mcp_servers.json`](/workspaces/lecture-ai-engineering-2026/app/mcp_servers.json:7) に `fetch` が登録されているので、トレース全体で `fetch` の呼び出しがないか確認してください。`answer.md` の例は別の質問に対する呼び出し例です。

### ユーザー

fetch は呼び出されているが、なぜ**`glossary_search_glossary`**は呼び出されないのか？

### アシスタント

`glossary_search_glossary` は、**用語や講座固有の質問に答える前に**使うよう指示されています。[mcp_agent.py](/workspaces/lecture-ai-engineering-2026/app/mcp_agent.py:34)

今回の質問はWebページの要約なので、指示上は内容に合うツールを使えばよく、`fetch` が呼び出されます。用語集を確認する必要がないため、`glossary_search_glossary` は呼び出されません。[同ファイル](/workspaces/lecture-ai-engineering-2026/app/mcp_agent.py:39)

## 5. `uv` / `uvx` とツール選択

### ユーザー

fetchサーバーを動かす際にはuvxコマンドで実行すると思うが、uvコマンドでもサーバーが選択されて実行ができた。もしuvxを使っていた場合には、選択の余地無しに実行されるということか？ コードベース

### アシスタント

いいえ。**`uvx`を使うかどうかと、どのツールを呼び出すかは別の話**です。

[mcp_servers.json](/workspaces/lecture-ai-engineering-2026/app/mcp_servers.json) では、`fetch` サーバーの起動コマンドとして `uvx mcp-server-fetch...` が設定されています。これはサーバーを起動してツールを利用可能にする指定であり、毎回 `fetch` ツールを必ず実行する指定ではありません。

設定されたサーバーのツールはエージェントに渡され、質問に応じてモデルが呼び出すツールを選びます。[load_mcp_servers](/workspaces/lecture-ai-engineering-2026/app/mcp_agent.py:64) は各サーバーのツールを読み込み、[build_mcp_agent](/workspaces/lecture-ai-engineering-2026/app/mcp_agent.py:98) がエージェントに渡しています。実際に呼ばれたかは `--trace` の `[tool call]` を確認します。

つまり、`uv` でも `uvx` でも**サーバーの起動方法が変わるだけで、ツール選択が自動で固定されるわけではありません**。

## 6. JSON の `command` の役割

### ユーザー

サーバーを起動した際に、その先を実行するためにjsonで command に記述している。という理解で正しいか？

### アシスタント

はい、概ねその理解で正しいです。より正確には、JSON の `command` と `args` は、**MCP クライアントがサーバーを起動するためのコマンドと引数**を指定します。

たとえば [mcp_servers.json](/workspaces/lecture-ai-engineering-2026/app/mcp_servers.json) では、用語集サーバーを `uv run ...`、fetch サーバーを `uvx ...` で起動する設定です。起動後、ツールを実際に呼び出すときは、MCP クライアントがサーバーと通信します。つまり、`command` に個々のツール実行を書くのではなく、**サーバーの起動方法を書く**ということです。
