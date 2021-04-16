Welcome to the ci_sample wiki!

# Jenkins と Github Actionの違い

## スクリプト例（Github Action編）
main.yml

参考ファイルはこちら
https://docs.github.com/ja/actions/reference/workflow-syntax-for-github-actions

```
name: PlatformIO CI   ***#ワークフローの名前***

on: [push] #リポジトリ内の任意のブランチにコードがプッシュされたときにトリガーされる

jobs:  # 1つのワークフロー実行は、1つ以上のジョブからなります。 デフォルトでは、ジョブは並行して実行されます。

  build:　#ジョブの名前
    runs-on: ubuntu-latest    　　# 実行OSを記載 　ubuntu(linux)の最新版を利用

    steps:    # ステップを記載
    - uses: actions/checkout@v2　　　# チェックアウト（ファイルを取得するコマンド）
    - name: Cache pip　　　　　　　　 # pipのキャッシュを再構成するステップの名前
      uses: actions/cache@v2　　　　 #キャッシュを作成する。
      with:
        path: ~/.cache/pip
        key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements.txt') }}
        restore-keys: |
          ${{ runner.os }}-pip-

    - name: Cache PlatformIO　　　　　#名前 PlatformIOをキャッシュするステップの名前
      uses: actions/cache@v2
      with:
        path: ~/.platformio
        key: ${{ runner.os }}-${{ hashFiles('**/lockfiles') }}

    - name: Set up Python
      uses: actions/setup-python@v2　　#pythonをセットアップする。
　
    - name: Install PlatformIO　# PlatformIOをインストールする
      run: |
        python -m pip install --upgrade pip
        pip install --upgrade platformio

    - name: Run PlatformIO　# PlatformIOを実行する。
      run: pio run -e <ID_1> -e <ID_2> -e <ID_N>
```