# 実装方針

- `cargo test` するだけでテスト可能！
  - `cargo` は `ubuntu-latest` にインストール済のため、改めてインストールする必要はない
- プロジェクトごとにディレクトリを切っているため、各々のプロジェクトでテストを実行できるようにする
- 各プロジェクトの `Cargo.toml` のパスを `.vscode/settings.json` に記載しているため、これを使う
  - `jq` コマンドで読み取り、各ディレクトリ情報を抽出する
  - GitHub Actions のマトリックス機能で、テスト実行ジョブをディレクトリごとに割り振る

# 実装ポイント

- キー名にピリオド `.` を含む場合、キー名を `["キー名"]` のように指定する必要がある
  - ダブルクォーテーションと角かっこで囲んでないと認識してくれない
- マトリックスのパラメータとして指定するために、ディレクトリ一覧をJSON形式で出力する
  - マトリックスのキーと、値としてディレクトリ一覧の配列を持つ構造（以下のような形式）
    ```json
    { "directories": ["dir1", "dir2"] }
    ```
  - 上記を `fromJSON()` の引数として指定することで、マトリックスのキーと値をまとめて定義することができる
    ```yaml
    matrix: ${{ fromJSON('{ "directories": ["dir1", "dir2"] }') }}    
    ```
    ```yaml
    # 上記のように指定することで、以下のように指定したのと同義となる
    matrix:
      directories: ["dir1", "dir2"]
    ```
  - また、上記ディレクトリを作業ディレクトリ（`working-direcotry`）として指定する

# 参考

- [自分用RustプロジェクトのGitHub Actions CIワークフローを設定してみた](https://qiita.com/Kotabrog/items/0a4617bafceb9a112413)
- [RustにおけるGitHub Actionsベストプラクティス](https://techblog.paild.co.jp/entry/2023/04/10/170218)
- [[ jq ] keyの値にドット(.)が入っているときはどうするか](https://qiita.com/penguin_dream/items/18a414302ccc301f8b54)
- [GitHub Actions でディレクトリ構造にもとづいて並列実行する](https://zenn.dev/leaner_dev/articles/20240229-github-actions-matrix-with-ls)
