# Changelog

## [v0.6.4](https://github.com/yteraoka/yabumi/compare/v0.6.3...v0.6.4) - 2026-12-26

- Update Songmu/tagpr action to v1.22.1 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/142
- Update actions/create-github-app-token action to v3.5.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/143

## [v0.6.3](https://github.com/yteraoka/yabumi/compare/v0.6.2...v0.6.3) - 2026-12-16

- Update actions/setup-go action to v7.1.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/132
- Update actions/create-github-app-token action to v3.4.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/134
- Update zizmorcore/zizmor-action action to v0.9.1 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/135
- Update zizmorcore/zizmor-action action to v0.9.2 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/136
- Update go toolchain directive to v1.27.5 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/137
- Update dependency go to v1.27.5 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/138
- GitHub App トークンの権限を必要なものに限定 by @yteraoka in https://github.com/yteraoka/yabumi/pull/140
- GitHub Actions の workflow lockfile を有効化 by @yteraoka in https://github.com/yteraoka/yabumi/pull/139
- tarpr 向けの token 取得の permission-issues を read に変更 by @yteraoka in https://github.com/yteraoka/yabumi/pull/141

## [v0.6.2](https://github.com/yteraoka/yabumi/compare/v0.6.1...v0.6.2) - 2026-11-17

- Update Songmu/tagpr action to v1.21.4 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/125
- Update zizmorcore/zizmor-action action to v0.8.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/127
- Update zizmorcore/zizmor-action action to v0.8.1 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/128
- Update Songmu/tagpr action to v1.22.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/129
- Update go toolchain directive to v1.27.4 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/130
- Update dependency go to v1.27.4 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/131

## [v0.6.1](https://github.com/yteraoka/yabumi/compare/v0.6.0...v0.6.1) - 2026-10-27

- README にインストール方法とリトライ挙動を記載 by @yteraoka in https://github.com/yteraoka/yabumi/pull/114
- Update go toolchain directive to v1.27.2 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/116
- Update dependency go to v1.27.2 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/117
- Update actions/create-github-app-token action to v3.3.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/118
- Update goreleaser/goreleaser-action action to v7.3.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/119
- Update zizmorcore/zizmor-action action to v0.7.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/120
- Update zizmorcore/zizmor-action action to v0.7.1 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/121
- Update Songmu/tagpr action to v1.21.3 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/122
- Update go toolchain directive to v1.27.3 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/123
- Update dependency go to v1.27.3 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/124

## [v0.6.0](https://github.com/yteraoka/yabumi/compare/v0.5.1...v0.6.0) - 2026-10-14

- Fix --pretext and --title-link not being set in attachment by @yteraoka in https://github.com/yteraoka/yabumi/pull/93
- Exit with status 0 when --help is given by @yteraoka in https://github.com/yteraoka/yabumi/pull/95
- Redact webhook URL from error messages by @yteraoka in https://github.com/yteraoka/yabumi/pull/96
- Include the cause in the final error message by @yteraoka in https://github.com/yteraoka/yabumi/pull/97
- Retry on 429 Too Many Requests honoring Retry-After by @yteraoka in https://github.com/yteraoka/yabumi/pull/98
- Include response body in error messages by @yteraoka in https://github.com/yteraoka/yabumi/pull/99
- Allow webhook URL to be set by SLACK_WEBHOOK_URL by @yteraoka in https://github.com/yteraoka/yabumi/pull/100
- Extract run function from main for testability by @yteraoka in https://github.com/yteraoka/yabumi/pull/101
- Clean up tests and drop go-simplejson dependency by @yteraoka in https://github.com/yteraoka/yabumi/pull/102
- Run tests on push to main and add go vet and race detector by @yteraoka in https://github.com/yteraoka/yabumi/pull/103
- Minimize GITHUB_TOKEN permissions in workflows by @yteraoka in https://github.com/yteraoka/yabumi/pull/104
- Add zizmor workflow to audit GitHub Actions by @yteraoka in https://github.com/yteraoka/yabumi/pull/106
- Add golangci-lint configuration by @yteraoka in https://github.com/yteraoka/yabumi/pull/107
- Check go.mod tidiness in CI instead of running go mod tidy at release by @yteraoka in https://github.com/yteraoka/yabumi/pull/108
- Disable Go cache in release workflow to prevent cache poisoning by @yteraoka in https://github.com/yteraoka/yabumi/pull/109
- Apply markdown setting to attachments via mrkdwn_in by @yteraoka in https://github.com/yteraoka/yabumi/pull/110
- Update Songmu/tagpr action to v1.21.1 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/111
- Update Songmu/tagpr action to v1.21.2 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/112
- 入力値の検証とタイムアウト・リトライ回数のオプション化 by @yteraoka in https://github.com/yteraoka/yabumi/pull/113

## [v0.5.1](https://github.com/yteraoka/yabumi/compare/v0.5.0...v0.5.1) - 2026-09-30

- feat: renovate で minimumReleaseAge を 7 days に設定 by @yteraoka in https://github.com/yteraoka/yabumi/pull/48
- Update goreleaser/goreleaser-action action to v7.1.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/49
- Update goreleaser/goreleaser-action action to v7.2.1 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/50
- Update dependency go to v1.26.3 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/51
- Update actions/create-github-app-token action to v3.2.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/52
- Update goreleaser/goreleaser-action action to v7.2.2 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/53
- Update golangci/golangci-lint-action action to v9.2.1 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/54
- Update dependency go to v1.26.4 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/55
- Update actions/checkout action to v6.0.3 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/56
- Update actions/checkout action to v7 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/57
- Update actions/setup-go action to v6.5.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/58
- Update goreleaser/goreleaser-action action to v7.2.3 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/59
- Update golangci/golangci-lint-action action to v9.3.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/60
- Rename homebrew-tap repository to homebrew-cask by @yteraoka in https://github.com/yteraoka/yabumi/pull/63
- Update dependency go by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/61
- Update actions/setup-go action to v7 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/62
- Update actions/checkout action to v7.0.1 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/64
- Update dependency go to v1.27.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/65
- tagpr ワークフローの追加と GitHub App シークレット名の変更 by @yteraoka in https://github.com/yteraoka/yabumi/pull/66
- tagpr 専用の GitHub App を使う by @yteraoka in https://github.com/yteraoka/yabumi/pull/68
- Renovate: minor 以下の更新を auto merge する by @yteraoka in https://github.com/yteraoka/yabumi/pull/67
- Update go toolchain directive to v1.27.1 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/70
- Update dependency go to v1.27.1 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/71
- Update Songmu/tagpr action to v1.20.3 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/72
- Update Songmu/tagpr action to v1.20.4 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/73
- Update Songmu/tagpr action to v1.21.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/74

## [v0.5.0](https://github.com/yteraoka/yabumi/compare/v0.4.0...v0.5.0) - 2026-04-11

- Update actions/create-github-app-token action to v3.1.1 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/46
- fix: create-github-app-token の app-id を client-id に変更 by @yteraoka in https://github.com/yteraoka/yabumi/pull/47
- Update dependency go to v1.26.2 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/45
- Update actions/setup-go action to v6.4.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/44

## [v0.4.0](https://github.com/yteraoka/yabumi/compare/v0.3.1...v0.4.0) - 2026-03-24

- fix: parseField() で区切り文字が不足する入力時に panic が発生する問題を修正 by @yteraoka in https://github.com/yteraoka/yabumi/pull/38
- fix: エラーハンドリングを統一し一貫性を持たせる by @yteraoka in https://github.com/yteraoka/yabumi/pull/39
- test: テストカバレッジを拡充する by @yteraoka in https://github.com/yteraoka/yabumi/pull/40
- feat: リトライに exponential backoff を追加し 4xx はリトライしないようにする by @yteraoka in https://github.com/yteraoka/yabumi/pull/41
- ci: PR 時に Go テストを実行する GitHub Actions ワークフローを追加 by @yteraoka in https://github.com/yteraoka/yabumi/pull/42
- refactor: 定数化・HTTP クライアント再利用・parseBool 簡略化 by @yteraoka in https://github.com/yteraoka/yabumi/pull/43

## [v0.3.1](https://github.com/yteraoka/yabumi/compare/v0.3.0...v0.3.1) - 2026-03-17

- homebrew-tools を homebrew-tap に rename by @yteraoka in https://github.com/yteraoka/yabumi/pull/30
- Update dependency go to v1.26.1 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/31
- Update actions/setup-go action to v6.3.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/32
- Update actions/create-github-app-token action to v3 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/34
- golangci-lint の指摘を修正 by @yteraoka in https://github.com/yteraoka/yabumi/pull/35
- GitHub Actions に golangci-lint ワークフローを追加 by @yteraoka in https://github.com/yteraoka/yabumi/pull/36
- Update golangci/golangci-lint-action action to v9 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/37

## [v0.3.0](https://github.com/yteraoka/yabumi/compare/v0.2.1...v0.3.0) - 2026-03-02

- Update actions/checkout action to v6 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/22
- Update actions/setup-go action to v6.1.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/21
- Update dependency go to v1.25.5 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/19
- Update actions/checkout action to v6.0.2 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/25
- Update actions/setup-go action to v6.2.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/23
- Update dependency go to v1.25.6 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/24
- Homebrew casks 対応 by @yteraoka in https://github.com/yteraoka/yabumi/pull/28
- Update dependency go to v1.26.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/26
- Update goreleaser/goreleaser-action action to v7 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/27
- README 更新 by @yteraoka in https://github.com/yteraoka/yabumi/pull/29

## [v0.2.1](https://github.com/yteraoka/yabumi/compare/v0.2.0...v0.2.1) - 2025-10-25

- Update actions/checkout action to v4.3.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/14
- Update actions/checkout action to v5 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/15
- Update goreleaser/goreleaser-action action to v6.4.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/17
- Update actions/setup-go action to v6 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/18
- Update dependency go to v1.25.3 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/16

## [v0.2.0](https://github.com/yteraoka/yabumi/compare/v0.1.6...v0.2.0) - 2025-08-09

- delete arm binary in make clean by @yteraoka in https://github.com/yteraoka/yabumi/pull/5
- go mod tidy by @yteraoka in https://github.com/yteraoka/yabumi/pull/6
- Configure Renovate by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/7
- Update module github.com/bitly/go-simplejson to v0.5.1 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/8
- Update module github.com/jessevdk/go-flags to v1.5.0 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/9
- Update module github.com/jessevdk/go-flags to v1.6.1 by @renovate[bot] in https://github.com/yteraoka/yabumi/pull/11
- use goreleaser by @yteraoka in https://github.com/yteraoka/yabumi/pull/12
- update go.mod by @yteraoka in https://github.com/yteraoka/yabumi/pull/13

## [v0.1.6](https://github.com/yteraoka/yabumi/compare/v0.1.5...v0.1.6) - 2019-04-03

- build arm binary by @yteraoka in https://github.com/yteraoka/yabumi/pull/4

## [v0.1.5](https://github.com/yteraoka/yabumi/compare/v0.1.4...v0.1.5) - 2019-04-03

- go module by @yteraoka in https://github.com/yteraoka/yabumi/pull/3

## [v0.1.4](https://github.com/yteraoka/yabumi/compare/v0.1.3...v0.1.4) - 2018-12-06

- Add `-m` / `--message` option by @yteraoka in https://github.com/yteraoka/yabumi/pull/1
- Bump version to 0.1.4 by @yteraoka in https://github.com/yteraoka/yabumi/pull/2

## [v0.1.3](https://github.com/yteraoka/yabumi/compare/v0.1.2...v0.1.3) - 2018-09-24

## [v0.1.2](https://github.com/yteraoka/yabumi/compare/v0.1.1...v0.1.2) - 2018-09-24

## [v0.1.1](https://github.com/yteraoka/yabumi/commits/v0.1.1) - 2018-09-24
