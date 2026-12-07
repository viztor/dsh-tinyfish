<p align="right">
  <a href="README.md">English</a> | <a href="README.zh.md">简体中文</a> | <strong>日本語</strong>
</p>

<div align="center">
  <img src="icon.svg" alt="TinyFish logo" width="120" />
  <h1>dsh-tinyfish</h1>
  <p><strong>DeepSeek Harness 用の無料 Web 検索・フェッチ。</strong><br />エージェントにライブな Web を — 1回あたり $0 で。</p>

[![npm](https://img.shields.io/npm/v/dsh-tinyfish.svg)](https://www.npmjs.com/package/dsh-tinyfish) [![downloads](https://img.shields.io/npm/dm/dsh-tinyfish.svg)](https://www.npmjs.com/package/dsh-tinyfish) [![ci](https://github.com/viztor/dsh-tinyfish/actions/workflows/ci.yml/badge.svg)](https://github.com/viztor/dsh-tinyfish/actions/workflows/ci.yml) [![license](https://img.shields.io/npm/l/dsh-tinyfish.svg)](https://github.com/viztor/dsh-tinyfish/blob/main/LICENSE)

</div>

---

エージェントはすでに推論できます。このプラグインが与えるのは、推論の _材料_ です。ライブな検索結果ときれいなページ本文を、ハーネス標準の `web_search` と `web_fetch` に直接つなぎます。[TinyFish](https://agent.tinyfish.ai/sign-up?ref=v1.dXNlcl8zSnh2TDJGaldOV2FQYWhnaDRqbTIzc0dqZTE.KxSdeNUG14oJKVFVFWLkOwn3-Pia7QI5BuaxiJ_iEVY) による提供 — 両エンドポイントとも無料なので、ホストの Web 経路が呼び出しごとの課金から解放されます。

| 変更前 | 変更後 |
| --- | --- |
| 検索のたびに課金される | **$0**、ずっと無料 |
| 取得したページは HTML のまま届き、変換が不格好 | **クリーンな Markdown**、ブラウザー級の抽出エンジンから直接取得 |
| プロバイダーの切り替えには再インストールが必要 | 設定ファイルの**2ワード**書き換えだけ、再インストール不要 |
| プロバイダーはクエリしか受け付けない | **常駐のデフォルト** — ドメイン、言語、鮮度、日付範囲、キャッシュ TTL、セレクター |

## 📊 他の手段との比較

| ユースケース | 選択肢 | コスト |
| --- | --- | --- |
| ネイティブツール内で検索とフェッチを無料で使う | **dsh-tinyfish**、どちらのチャネルでも | **$0** — direct なら TinyFish のキー、Monid ならプラットフォームのキー。ペイロードは同一です |
| 出荷時デフォルト | `deepseek-official` + `http` | 検索は呼び出しごとに課金。取得した HTML には turndown 変換のコストがかかります |
| プロバイダー固有の SERP 詳細（地域・ボリューム・順位）やバルククエリが必要 | `monid_run` 経由の Monid SERP ミラー | 1回あたり約 $0.002–$0.18（プロバイダー次第）— その詳細が必要なタスクでのみ使います |
| `fetch` では読めないページ（JS 中心、ログイン、操作が必要） | CLI の `tinyfish agent` / `browser` | 従量課金（$0.016/step、$0.002/min）— 空の fetch 結果からのみエスカレーションします |

## 🚀 クイックスタート

### 方法 1: Web UI から直接インストール（推奨）

DeepSeek Harness では、ターミナルに触れずに Web 画面から直接プラグインをインストールできます。

1. DSH Web を開き、サイドバーで **Plugins**（プラグイン）を選びます。
2. **Add plugin**（プラグインを追加）をクリックします。
3. パッケージ名 `dsh-tinyfish`（または `@viztor/dsh-tinyfish`）を入力します — 自由入力欄で、レジストリ検索ではありません。
4. **Install**（インストール）をクリックします — DSH が npm からパッケージを取得し、それが宣言するバンドルパッチを読み込みます。live プロファイル（出荷時の Web プロファイルは HMR をマウントしています）では即座に反映され、そうでなければ DSH が「次回起動時に有効」と表示します。
5. その **Plugins** ページで **Tinyfish** カードを開き、チャネル（`direct` または `monid`）を選び、キーを入力（両方でも可）して **Save**（保存）を押します！
6. インストールはこれで完了です — バンドルが検索・フェッチ両方の Web 経路を TinyFish に向けます。別の選び方は[選択する](#select-it)を参照してください。
7. エージェントに時事的な質問をしてみましょう。生きた検索結果が返ってきます。結果自体はプロバイダー名を示しません — 失敗時のエラーが `tinyfish` を示します。

---

### 方法 2: ターミナル / プロファイルの `package.json`

ヘッドレス環境、サーバー、バージョン管理したい dotfiles 向けの方法です。

```sh
cd ~/.dsh/profiles/web
npm install dsh-tinyfish   # or: npm install @viztor/dsh-tinyfish — same thing
```

**どちらか一方**の名前を選んで一度だけインストールします。両方の tarball は同じビルド成果物を同梱し、同じ設定を読みます（プロバイダーは `tinyfish` として登録され、設定は行 ID `dsh-tinyfish` の下に、資格情報は同じ2つの参照先に置かれます）— 後から名前を変えても何も失われませんが、両方をマウントするとバンドルが二重に読み込まれます。スコープ付き tarball は manifest とパッチの `name` が異なり、loader がスコープ下で解決できるようになっています。`dsh-tinyfish` は DSH の慣例に沿った名前であり、このドキュメントでも使います。

<details>
<summary><strong>📦 GitHub Packages からインストールする</strong></summary>

<br />

すべてのリリースは `@viztor/dsh-tinyfish` を GitHub Packages にミラーしています — npmjs.org に届かない場合の第二の取得元であり、リポジトリのサイドバーに表示されるのもこちらです。ミラーされるのはスコープ付きの名前だけです。GitHub はオーナースコープでパッケージをリポジトリにひも付けるからです。npmjs とは異なり、GitHub Packages は公開パッケージでも認証が必須です。認証なしのリクエストはパッケージの有無を示さず 404 になります。`read:packages` 権限を持つトークンがあれば使えます。

```ini
# project-local .npmrc is better than global for a token
@viztor:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=ghp_xxx
```

`npm install @viztor/dsh-tinyfish` でミラーから解決されるようになります。npmjs が停止中でもない限り、npmjs を使ってください。トークンも追加設定も不要です。
</details>

**マウントします** — そのプロファイルの `package.json` に追加し、DSH を再起動します。

```jsonc
{
  "dependencies": { "dsh-tinyfish": "^0.11.0" },
  "dsh": {
    "profile": {
      "bundles": [
        "@deepseek-ai/dsh-base",
        "@deepseek-ai/dsh-web-app",
        "dsh-tinyfish",
      ],
    },
  },
}
```

> `package.json` 経由でインストールしたバンドルは起動時に解決されるため、ここでは DSH を再起動してください — パッチのリロードだけでは読み込まれません。

**キーを追加します** — 下からチャネルを選んで保存し、エージェントに時事的な質問をします（_直近の F1 レースで優勝したのは？_）。生きた検索結果が返ることが、行が検証され資格情報が解決された証拠です。結果自体はプロバイダー名を示さないので、プロファイルパッチの `searchProvider` / `fetchProvider` で確認するか、あえて失敗させてください — エラーメッセージが `tinyfish` を示します。

### 選択する

**バンドルはデフォルトで両方の Web kind に TinyFish を選択します**。そのため、新規インストールはパッチを編集しなくても動作します。仕組みは、Web シームの `searchProvider` / `fetchProvider` を行 ID で指定することです。これがプラグインに許された唯一の方法です。`dsh-web` はこの2つのフィールドをコンストラクターで一度だけ解決し、プロバイダーが自ら名乗り出るための API は公開していません。

別の選択にするには、プロファイルの `cordis.patch.yml` で上書きします。このファイルはすべてのバンドルパッチの後に適用されるため、こちらが優先されます。

```yaml
- id: web
  config:
    searchProvider: deepseek-official
    fetchProvider: http
```

2つの kind は独立したフィールドなので、検索は TinyFish 経由、フェッチは出荷時標準の `http` プロバイダーのままにしたり、その逆にしたりできます。どちらの場合もプラグインはマウントされたまま待機します。ホスト側で `DSH_WEB_SEARCH_PROVIDER` / `DSH_WEB_FETCH_PROVIDER` を設定する方法もあります — 同じフィールドに供給され、両方が指定された場合は設定値が優先されるため、出荷時プロファイルでは常にベースパッチが勝ちます。

## 🔑 2つのチャネル、1つのプラグイン

| 項目 | Direct _(デフォルト)_ | Monid 経由 |
| --- | --- | --- |
| 背後にあるもの | TinyFish 自身の API | 同じ TinyFish エンドポイントを、Monid ウォレット経由で利用 |
| 必要なもの | [tinyfish.ai](https://agent.tinyfish.ai/sign-up?ref=v1.dXNlcl8zSnh2TDJGaldOV2FQYWhnaDRqbTIzc0dqZTE.KxSdeNUG14oJKVFVFWLkOwn3-Pia7QI5BuaxiJ_iEVY) の無料キー | [app.monid.ai](https://app.monid.ai) のプラットフォームキー |
| 最速のセットアップ | `tinyfish auth login` | `monid keys add` |
| コスト | $0 | $0 |

デフォルトは `direct` です。パッケージ名が TinyFish 由来なので、新規インストールではその名前が示す資格情報を求めます。Monid がよい場合（Monid MCP マウントが保持するプラットフォームキーを再利用できます）は、プロファイルパッチで固定します。

```yaml
- id: dsh-tinyfish
  config:
    channel: monid
```

両方のキーは共存できます — 一方を保存しても他方が上書きされることはなく、チャネルを切り替えても何も失われません。

## ⚙️ プラグインカード

**Plugins → Tinyfish**（プラグイン → Tinyfish）です。GUI から編集できるものはすべてここにあります。TinyFish が検索とフェッチに応答するかどうか、チャネル選択、キー、検索のランク付け条件、試行回数です。変更はまとめてステージされ、一緒に保存されます。入力したキーはハーネスが保管し、プロファイルには保存されません。

両方のキーフィールドがページ上に同時に表示され、それぞれが認証対象のサービス名でラベル付けされています。Monid 側のヒントにはその参照名が書かれ、Direct 側の参照名はその下の説明行に表示されます — そのため Direct 選択中でも Monid キーを設定でき、行ったり来たり切り替えずにどちらが存在するかを確認できます。

> この行は TinyFish の動作を設定するものであり、選択するものではありません。バンドルはすでに `searchProvider`/`fetchProvider` を `tinyfish` に向けているので、新規インストールはパッチを編集せずに Web 経路に乗ります — 別のものを使うには、自分のパッチ層でこの2つのフィールドを上書きしてください。[選択する](#select-it)を参照してください。

<details>
<summary><strong>📖 設定の完全リファレンス</strong></summary>

<br />

すべては1つの行 `dsh-tinyfish` に集約されています。この行は検証されるため、範囲外の値は黙って丸められるのではなく、メッセージ付きで拒否されます。

| キー | デフォルト | 意味 |
| --- | --- | --- |
| `channel` | `direct` | `monid` または `direct` |
| `apiKey` | _(未設定)_ | どちらのチャネルにも使えるリテラルの資格情報。参照を使うことが推奨されます |
| `apiKeyEnv` | `TINYFISH_API_KEY` | `direct` 用の資格情報参照、または環境変数 |
| `monidKeyEnv` | `MONID_API_KEY` | `monid` 用の資格情報参照、または環境変数 |
| `purpose` | _(未設定)_ | すべての検索・フェッチに添える目的文。TinyFish はこれに基づいてランク付けします。最大2000文字 |
| `attempts` | `3` | 一時的な失敗や空の検索に対する総試行回数（1–5）。`3` なら最大2回のリトライ |
| `filters.domainType` | _(未設定)_ | `web` \| `news` \| `research_paper` — パッチファイルでのみ指定 |
| `filters.language` / `.location` | _(未設定)_ | 地理ターゲティング — パッチファイルでのみ指定 |
| `filters.includeDomains` / `.excludeDomains` | _(未設定)_ | カンマ区切り — パッチファイルでのみ指定 |
| `filters.recencyMinutes` | _(未設定)_ | 鮮度ウィンドウ（分単位、1–5256000）。上流では `.afterDate` と相互排他 — パッチファイルでのみ指定 |
| `filters.afterDate` | _(未設定)_ | 日付の下限 `YYYY-MM-DD`。`research_paper` には使えません — パッチファイルでのみ指定 |
| `filters.pubYearMin` | _(未設定)_ | 出版年の下限（0–9999）。`research_paper` 専用 — パッチファイルでのみ指定 |
| `fetchOptions.ttl` | _(未設定)_ | キャッシュ許容秒数。`0` はライブフェッチを強制、未設定はあらゆるキャッシュを許容 — パッチファイルでのみ指定 |
| `fetchOptions.perUrlTimeoutMs` | _(未設定)_ | URL ごとの制限時間（ミリ秒、1–110000）— パッチファイルでのみ指定 |
| `fetchOptions.excludeSelectors` | _(未設定)_ | 抽出前に除去するカンマ区切りの CSS セレクター（1–20件 × 各1000文字以内）。直接の PDF/CSV ダウンロードでは拒否されます — パッチファイルでのみ指定 |
| `monidBase` / `searchBase` / `fetchBase` | 上流規定値 | エンドポイントの上書き。ステージング用です |
| `search` / `fetch` | `true` | この kind を提供するかどうか。`false` は登録解除せずに利用不可として報告します |

一方をオフにすると _missing_ ではなく _unavailable_ として報告されます — ハーネスは両者を区別し、後者のみが「インストールが壊れている」という意味です。ただし _unavailable_ が黙ってフォールスルーすることはありません。`searchProvider`/`fetchProvider` がまだ TinyFish を指している場合、その呼び出しは失敗します。一方を使うには、そのツールを別のプロバイダーに向けてください。

```yaml
- id: dsh-tinyfish
  config:
    search: true
    fetch: false # TinyFish stays registered but unavailable for fetch; point fetchProvider elsewhere to use another fetch
```

#### マニフェストのメタデータであり、設定ではありません

マニフェストには `dsh.compatibility` も含まれています。Node と DSH の対応範囲を明示し、カタログが確認する DSH バージョンごとに `compatible`、`incompatible`、`unknown` のいずれかの判定を付けます。

**DSH 自身はこれを読みません。**ハーネス内のどのコードも `dsh.compatibility` を読まず、`dshReleases` マップもハーネス内のどこにも登場しないため、これらのフィールドがプラグインの読み込み・登録・動作を変えることはありません。DSH 自身の互換性の仕組みは別物で、マニフェストが `engines.dsh` を宣言していれば loader はそれだけを読み（その範囲が単独で判定し、peer は無視されます）、宣言がなければ `@deepseek-ai/dsh*` の peer をすべて確認します。例外はプロファイルの `compatibility.json` に記録されます。これらのフィールドの存在理由は、一覧表示で実際に検証済みの内容を述べられるようにすることです。ここの判定は願望ではなく実測に基づきます。ピンはホストに従います — `0.2.3-alpha.4` がこのリポジトリのすべてのビルドとテストが対象とするバージョンで、インストールできるのは 1 つだけです。一方、`engines.dsh`、`dsh.compatibility.dsh`、peer 範囲は同じ 1 本の union 範囲で、**サポートする各ラインの公開済み両チャネル**（`rc` と `alpha` を区別なく）を対象にします。ホストはどちらでも動きうるからです。両チャネルは同じ方法で検証済みです（5 つの harness devDependencies をすべてそのバージョンに固定してゲートを実行）：`0.2.2-rc.5`（`latest`/`next`）と `0.2.3-alpha.4`（`alpha`）。`0.2.1-rc.2`、`0.2.1-alpha.5`、`0.2.1-alpha.2`、`0.2.2-alpha.2` も同様です。`0.2.1-rc.5`、`0.2.1-alpha.1`、`0.2.3-alpha.3` は `unknown` です。範囲は受け付けますが、ここでは一度も実行していません。`0.1.7-rc.2` は下限を下回るものです。

### フィルターとフェッチオプションはパッチファイルに書きます

`filters` と `fetchOptions` はネストしたオブジェクトであり、設定フォームはフィールドごとに1つのフラットなキーしか扱いません — そのため検索とフェッチの調整はオペレーターレベルのままです。

```yaml
- id: dsh-tinyfish
  config:
    channel: monid
    filters:
      domainType: research_paper
      language: zh
      includeDomains: arxiv.org,openreview.net
      pubYearMin: 2023
    fetchOptions:
      ttl: 0 # force a live fetch instead of accepting a cached page
      excludeSelectors: nav, .cookie-banner
```

両セクションは常に解決されます。未設定のセクションはリクエストに何も追加しない空のグループになり、使用できないメンバーは上流に送らず、未設定に落とします。上流由来の3つの注意点は、強制ではなく文書化された動作としてそのまま通します。

- `recencyMinutes` と `afterDate` は TinyFish の API では相互排他です。行に両方を書いた場合は両方とも送られます。
- `excludeSelectors` は直接の PDF/CSV ダウンロードには適用できません。設定中は `selector_unsupported` が返ります。
- 各日付範囲は上流が `domainType` と突き合わせます。`recencyMinutes` と `afterDate` は `research_paper` では拒否され、`pubYearMin` はこの用途専用です。誤った組み合わせが設定されている間は検索全体が拒否されます。

### 資格情報の取得元

呼び出しごとに解決されます（**per call**）— ローテーションしたキーは次の検索から有効になり、再起動は不要です。最初に一致したものが使われます。

1. 行内の `apiKey` リテラル（設定内のシークレット。2–3が推奨されます）
2. 資格情報サービス — 設定 UI から保存した `apiKeyEnv`（direct）または `monidKeyEnv`（monid）
3. 起動環境（DSH 起動前に export されたもの）
4. ライブ環境 — まず設定された参照名（`apiKeyEnv` / `monidKeyEnv`。独自の変数名でも可）、次に `MONID_API_KEY` / `MONID_MCP_TOKEN` / `TINYFISH_API_KEY`（Monid の変数はどちらでも `monid` チャネルに対応します）
5. チャネルごとの CLI ストア（`monid keys add` / `tinyfish auth login`）

サービスが失敗した場合は検索を失敗させず、次の取得元にフォールスルーします。

### エンドポイントの取得元

行、環境変数、組み込みデフォルトの順です — ステージングはパッチなしで向き先を変えられます。

| 設定         | 環境変数                   |
| ------------ | -------------------------- |
| `monidBase`  | `TINYFISH_MONID_BASE_URL`  |
| `searchBase` | `TINYFISH_SEARCH_BASE_URL` |
| `fetchBase`  | `TINYFISH_FETCH_BASE_URL`  |

</details>

<details>
<summary><strong>🔍 知っておきたい動作</strong></summary>

<br />

- **404 はエラーではなく結果です。**URL ごとのフェッチ失敗はステータス付きで返ります。それはモデルが必要とするリソースの状態だからです。
- **`publishedAt` は正直です。**TinyFish は人間向けの日付（`"Apr 30, 2026"`、`"1 year ago"`）を報告します。パースできたものは ISO-8601 になり、できなかったものは作らずに落とします。時刻を含まずタイムゾーンもない日付だけを UTC として読むため、同じページはどこでも同じ日付で報告されます。時刻を含む値はそのままパースされます。
- **空の検索はリトライします。**上流は有効なクエリにも3回に1回ほど空で答えます — 空の結果は試行予算（`attempts`、総試行回数）を使い切るまでリトライしてから確定します。
- **ブロックされた実行は終了です。**Monid のワークスペース制御が実行を止めた場合、エラーに理由とチャージ先リンクが示されます。リトライはしません。
- **オフは _unavailable_ であり、消滅ではありません。**オフにした kind は登録されたまま辞退します。プロファイルがそのツールを Tinyfish に固定したままだと、黙って迂回されることなく明示的に失敗します — 一方を使うにはツールを別のプロバイダーに向けてください。何も固定していなければ、退いた Tinyfish は単に譲ります。自動選択が残りのプロバイダーを選び、1つの kind をオフにすることが "ambiguous provider" の膠着を単一候補に解消する方法です。
- **_Unavailable_ には3つの原因と1つのメッセージがあります。**シームが見ているのは真偽値だけなので、"switched off"、"no credential"、"bad base URL" は下流では同じに見えます。カード上では区別できます — カードのスイッチとキーバッジを確認し、エンドポイントの上書きは行または環境で確認してください。
- **`purpose` はすべてのリクエストに付く一文です。**シームのリクエストには目的を入れる枠がありません — 検索は `{query}`、フェッチは `{url}` のみ — そのためハーネスを変更しない限り呼び出しごとの目的指定はできません。設定した一文はすべての検索とフェッチにそのまま付きます。タスクごとの指示ではなく、常駐のバイアスです。

TinyFish の `agent` と `browser` サーフェスは**公開していません**。従量課金でウォレット請求であり、検索でもフェッチでもないからです。ページにどうしても実ブラウザーが必要な場合は `tinyfish` CLI を直接使ってください。

</details>

<details>
<summary><strong>🛠 開発</strong></summary>

<br />

ツールチェインは [Vite+](https://viteplus.dev) です。`vp pack` は tsdown でビルド、`vp test` は Vitest を実行、`vp lint` / `vp fmt` は型対応の Oxlint と Oxfmt です。lint と format は `vite.config.ts` にあり — Vite+ は単独の設定ファイルを無視します。

```sh
pnpm install
pnpm test               # hermetic — no network, no credential
pnpm run check          # format + lint + types
pnpm run release:gate   # build, then the full gate incl. the package checks
pnpm run test:live      # the real APIs, still $0, needs credentials
```

**DSH `^0.2.0-rc.1 || >=0.2.1-0 <0.3.0 || >=0.2.2-0 <0.3.0 || >=0.2.3-0 <0.2.4-0`** と **Node 24+** が必要です。このリポジトリのすべてのビルドとテストは **`0.2.3-alpha.4`**（ホストが動かしているバージョン）に対して実行されており、公開済みの両チャネルを検証済みです：`0.2.2-rc.5`（npm `latest`/`next`）と `0.2.3-alpha.4`（npm `alpha`）がそれぞれ同じゲートを通ります。`0.2.1-rc.2`、`0.2.1-alpha.5`、`0.2.1-alpha.2` も同じ方法で検証済みです。範囲は**サポートする各ラインの両チャネル**（最新の `rc` と最新の `alpha` を区別なく）を対象とし、patch 行ごとに節を持ちます。npm が同じ major.minor.patch の prerelease を範囲側に持つ場合しか prerelease を通さないためです。`^0.2.0-rc.1` は 0.2.0 の prerelease を、`>=0.2.1-0` は 0.2.1 ラインの両チャネルとその安定版を、`>=0.2.2-0` は 0.2.2 について同じことを担当し、`>=0.2.3-0` は 0.2.3 の alpha と rc を担当します。各節は記述しない次のラインの手前で止まるため、次の patch ラインには独自の節が必要です — 範囲の拡張は規則で考えるのではなく `semver.satisfies` で確認してください。プロセスと不変条件の全体は [`AGENTS.md`](./AGENTS.md)、コントリビュートは [`CONTRIBUTING.md`](./CONTRIBUTING.md) を参照してください。

</details>

## ライセンス

MIT
