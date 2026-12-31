---
name: update-project-dependencies
description: Polygon Face の npm 依存関係を手動で更新する。Expo と関連パッケージの互換性を揃える場合や、MediaPipe、Testing Library などを個別に更新する場合に使う。
---

# 依存関係の手動更新

## 作業開始

`git status --short --branch` で既存の変更を確認する。main を起点にする場合は、既存の変更に影響しない作業ツリーで次を実行する。

```sh
git switch main
git pull --ff-only
git switch -c chore/update-dependencies
```

`package.json` と `package-lock.json` で現在のバージョンを確認する。更新前に `npm outdated` を実行し、`Current`、`Wanted`（現在の指定範囲内の最新版）、`Latest`（npm の `latest` タグ）を確認する。候補があるときの終了コード 1 は通常の動作。

```sh
npm outdated
npm view expo@latest version
```

Expo を同じ SDK メジャー内で更新する場合は、現行メジャーの公開バージョンも確認し、安定版の最新を候補にする。以下の `58` は現行メジャーに置き換える。

```sh
npm view 'expo@58' version
```

## 更新の判断

1. スキルを実行するたびに、上記のコマンドで対象パッケージの最新安定版を確認する。メジャー更新がある場合も、現在のメジャー内の最新安定版を調べる。`Wanted` が現在の指定範囲に制限される場合は、`npm view '対象パッケージ@現行メジャー' version` で確認する。
2. パッチ・マイナー更新はユーザーへの確認なしで進める。Expo 関連は下記の手順で互換性を揃え、検証まで行う。
3. メジャー更新がある場合は、パッチ・マイナー更新とその検証を終えてから、更新後の状態を基準に公式リリースノートと移行ガイドを調べる。破壊的変更、利用中の API や依存関係への影響、必要な修正と追加検証を整理してユーザーに伝え、更新するか尋ねる。回答を得てからメジャー更新に着手する。

## Expo と関連パッケージ

対象 SDK の公式ドキュメントを確認する。次は Expo 58.1.5 に上げる例。実際の更新先に置き換える。本体を据え置いて互換性だけ揃える場合は 2 行目を実行する。

```sh
npx expo install expo@58.1.5
npx expo install --fix
```

Expo Router、React Native、Worklets などは Expo CLI の推奨バージョンに揃える。SDK メジャーを上げる場合は対象 SDK のリリースノートと [Expo SDK の更新ガイド](https://docs.expo.dev/workflow/upgrading-expo-sdk-walkthrough/)も確認する。

## Expo 以外のパッケージ

対象とバージョンを指定し、開発用依存関係には `--dev` を付ける。次は PR #39 と同じバージョンへの更新例。

```sh
npx expo install @mediapipe/tasks-vision@1.5.0
npx expo install --dev @testing-library/react-native@14.2.0
```

MediaPipe の実行時バージョンも更新する場合は、`docs/architecture.md` を読み、CDN の参照先と Web 同梱ファイルを確認する。

## 検証

```sh
npm ci
CI=1 npx expo install --check
npx expo lint
npx tsc --noEmit
npm test -- --ci
git diff -- package.json package-lock.json
```

互換性チェックが失敗したら、表示された推奨バージョンを確認して調整し、再検証する。差分を確認し、検証が通ったらコミットと PR 作成に進む。

## コミットと PR 作成

更新用ブランチで、今回の依存関係更新に必要なファイルだけをステージする。`package.json` と `package-lock.json` は同じコミットに含める。作業前からあった変更は、今回の変更と区別できることを確認してからステージする。

```sh
git add -- package.json package-lock.json
git diff --cached
git commit -m "chore: update project dependencies"
git push -u origin HEAD
```

更新内容と検証結果を PR 本文に記載し、`gh pr create --base main --title ... --body-file ...` で PR を作成する。同じブランチの PR がすでにあれば、その PR を使用する。PR の URL と検証結果を報告する。更新差分がない場合は、確認結果を報告する。

メジャー更新の判断を待つ場合は、検証済みのパッチ・マイナー更新で先に PR を作成する。メジャー更新の調査結果を添えて、実施するか確認する。
