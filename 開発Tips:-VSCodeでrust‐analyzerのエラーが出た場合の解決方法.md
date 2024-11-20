# 事象

VSCode の拡張機能「rust-analyzer」で、`Failed to discover workspace` というエラーが出ており、lint等が効かない😢

# 原因

プロジェクトルートに `Cargo.toml` がないため

# 対処方法

`.vscode/settings.json` に、`Cargo.toml` ファイルのあるパスを設定する
- 「rust-analyzer」のエラー表示にも、そうしろと書いてある

```json
{
    // 略
    "rust-analyzer.linkedProjects": [
        "/path/to/Cargo.toml",
    ],
}
```

# 参考

- [RustのCargo.tomlの場所がrootに無い時にVSCodeでrust-analyzerのエラーを回避する方法](https://zenn.dev/razokulover/scraps/17844b5b5c7147)
- [VS Codeのrust-anlyzerでエラー「Failed to discover workspace」が出るときの解決方法](https://1978works.com/2024/09/26/how-to-fix-the-failed-to-detect-workspace-error-when-using-rust-analyser-on-vscode/)
