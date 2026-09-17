## 前準備

### Autoware ECUのセットアップ

- main/latestでビルド、実行ができるようにしておきます。また、AWSIM PCと接続して実行ができるようにしておきます
- 参考：https://automotiveaichallenge.github.io/aichallenge-documentation-racingkart/competition/sim-finals-pc.html

## スクリプトの配置

以下の2つのスクリプトを `~/aichallenge-racingkart` に配置しておきます

- [cleanup_workspace.sh](https://github.com/user-attachments/files/32322490/cleanup_workspace.sh)
    - 不要なファイルを削除して、mainに戻す
- [cleanup_makefile.sh](https://github.com/user-attachments/files/32322487/cleanup_makefile.sh)
    - Makefileから他ROS_DOMAIN_IDに影響を与える可能性のあるコマンドをコメントアウトする

### デフォルトコードのビルド生成物のバックアップ

- ビルド時間短縮のため、デフォルトコードのビルド生成物をバックアップしておきます

```
cd ~/aichallenge-racingkart
./cleanup_workspace.sh backup
```

## 試合開始後

- 下記コマンドで、参加チームのコード削除とリポジトリをクリーナ状態にします
    - ただし、cyclonedds.xmlと.envは除く
- その後、試合中の予期せぬ操作を防ぐために不要なmakeコマンドを削除します

```
cd ~/aichallenge-racingkart
./cleanup_workspace.sh    # y を回答
./cleanup_makefile.sh
```

### 作業後の期待状態

```
~/aichallenge-racingkart$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   Makefile
	modified:   vehicle/cyclonedds.xml

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	cleanup_makefile.sh
	cleanup_workspace.sh
```
