# 共通
### SSHやgitの設定を行います。既に実施済みの人はスキップしてOKです。

## SSH鍵の生成と登録
ターミナルで以下を実行します。

```
$ cd ~/.ssh
$ ssh-keygen -t rsa
(以下、想定する出力とそれに対する入力)
Generating public/private rsa key pair.
Enter file in which to save the key (/home/vboxuser/.ssh/id_rsa): (デフォルトのままでよいので何も入力せずEnterを押す)
Enter passphrase (empty for no passphrase): (パスワードを入力)
Enter same passphrase again): (同じパスワードを入力)
```

生成された公開鍵をGitHubに登録します。

https://github.com/ にアクセス（ログイン）
右上アイコンをクリックしてメニューから「Settings」を選ぶ
「SSH and GPG keys」を選択
「New SSH key」ボタンをクリック
「Title」に任意の名前を入力（「NaCl 2023 Intern」など、なんでもいい）
「Key」に ~/.ssh/id_rsa.pub の内容をコピペ
「Add SSH key」ボタンをクリック
接続確認します。

```
$ ssh -T git@github.com
(想定する出力とそれに対する入力)
Enter passphrase for key '/home/vboxuser/.ssh/id_rsa': (鍵生成時に入力したパスワードを入力)
Hi XXXXXX! You've successfully authenticated, but GitHub does not provide shell access.
```

git configの設定
必要に応じて以下を設定します。

```
  $ git config --global user.name "First-name Family-name"
  $ git config --global user.email "username@example.com"
```

また、必要な人はgitのエディタも設定します。

```
  $ git config --global core.editor 'vim -c "set fenc=utf-8"'
```
