# CLAUDE.md

ippoan org「CF Worker → Cloud Run proxy → GCP API」2 段構成の共有 Go module
(`github.com/ippoan/go-cloudrun-proxy`)。skeleton (env / auth / JSON helper /
gRPC status mapping / health) を export するだけの薄いライブラリ。
設計の親 issue: [#1](https://github.com/ippoan/go-cloudrun-proxy/issues/1)

## 公開 API (SemVer 対象)

`MustEnv` / `RequireAPIKey` / `WriteJSON` / `WriteJSONError` / `StatusFromGRPC` / `HandleHealth`

詳細 (シグネチャ・用途・consumer 移行 checklist・ブランチ命名規則) は go-cloudrun-proxy-map skill を参照。

## ビルド / テスト

```sh
go vet ./...
go test ./... -race
go build ./...
```

CI は ci-workflows の `go-ci.yml` caller。`coverage_100.toml` で coverage 100% gate 常時有効。

## 規範ルール (必ず守ること)

- **upstream エラー詳細を response body に echo しない** — 固定文言 + log のみ。lib 化で緩めない。test で固定する。
- **shared secret 認証は constant-time 比較 + key 未設定 fail-closed** (`RequireAPIKey`)。
- **function を追加したらテストも同 PR で書くこと** — untestable な fail 経路は注入点を作ってテスト (exclude_funcs に逃がす前に検討)。
- **`main` に直 push しない。** PR を作る。
- **`Closes #N` / `Fixes #N` / `Resolves #N` 禁止 → `Refs #N` を使う** (auto-close 防止)。
- `mcp__github__enable_pr_auto_merge` を reflex で呼ばない (user 明示指示時のみ)。
- PR 作成後は同じ turn で `mcp__github__subscribe_pr_activity` を呼び CI を watch する。
- 公開 API を変える時は consumer (`ippoan/release-wave-gcp`, `ippoan/secrets-inventory-gcp`) の利用箇所を必ず確認。

_共通項を直すときは [`ippoan/claude-md`](https://github.com/ippoan/claude-md) の `CLAUDE.md.template` を更新すること。_
