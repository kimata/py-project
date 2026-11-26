# Changelog

このプロジェクトの注目すべき変更点をすべてこのファイルに記載します。

このファイルのフォーマットは [Keep a Changelog](https://keepachangelog.com/ja/1.1.0/) に基づいており、
このプロジェクトは [Semantic Versioning](https://semver.org/spec/v2.0.0.html) に準拠しています。

## [Unreleased]

### ✨ Added

- `pyproject.pyright_include` オプションを追加
    - コードを `src/` 以外に置くプロジェクト向けに `tool.pyright.include` を置き換える (`pytest_cov_target` と同様の位置づけ)

### 🔄 Changed

- `ubuntu_image` / `ci_node_image` のダイジェストを各リポジトリで Renovate が適用済みの最新値に更新 (ubuntu:24.04@68ee220、node:24.21@3d27e5c)
    - テンプレート適用時に Renovate の更新が巻き戻るのを防ぐ
- gitlab-ci テンプレート (fleama / docker / library) に `PYRIGHT_PYTHON_NODE_VERSION: lts` を追加
    - nodejs.org の配布一覧にプレリリース (v27.0.0-alpha) が載り、nodeenv 1.10 系が「最新版」のパースに失敗して型チェックジョブが落ちる問題を回避
- m5paper-aqua: pyright の検査対象を `flask/src`・`tests` に設定し、型チェックジョブの `allow_failure` を解除。ruff の isort に `aqua_display` (first-party) と `flask` (third-party) を明示

## [v0.1.1] - 2026-01-24

### ✨ Added

- LICENSE ファイル自動設定機能を追加
    - デフォルトで Apache-2.0 ライセンスを適用
    - プロジェクトごとに異なるライセンスタイプを選択可能

### 🔄 Changed

- uv-dynamic-versioning によるバージョン管理に移行

## [v0.1.0] - 2026-01-17

- 初回リリース
