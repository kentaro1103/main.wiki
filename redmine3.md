# CentOS 7.3 に Redmine、Gitlab セットアップし連携する（1/2）

## 概要
1. CentOS 7.3 セットアップ
1. Redmine セットアップ
1. Gitlab セットアップ
1. Gitlab 日本語化
1. OAuth 認証共通化 - Redmine ユーザーで Gitlab ログイン
1. リポジトリ共通化
1. Issue 連携 - Gitlab Issue を Redmine Issue に連携

## 動作確認環境
- ESXi 5.1
- CentOS 7.3 x86_64（最小限のインストール）
- Redmine 3.3.2.stable.16384
- GitLab Community Edition 8.17.3 f0c970e

## １.CentOS 7.3（最小限のインストール）セットアップ
下記サイトを参考にセットアップ
- [CentOS 7 インストール　Linuxを始めるにはインストールからがお勧め
](http://www.rem-system.com/centos-install/)

## ２.Redmineセットアップ
Ansible プレイブックを利用したセットアップ  
最小構成でインストールした CentOS に Redmine を自動インストールするための Ansible プレイブック。  
コマンド５個実行するだけで、あとはしばらく放置すればインストールが完了。

参考サイト
- [Redmine 3.3をCentOS 7.3にインストールする手順](http://blog.redmine.jp/articles/3_3/install/centos/)
- [RedmineをCentOSに自動インストールためのAnsibleプレイブック](https://github.com/farend/redmine-centos-ansible)

インストール直後の CentOS 7.3 に root でログイン

    # yum install -y epel-release
    # yum install -y ansible git
    # git clone https://github.com/farend/redmine-centos-ansible.git

PostgreSQL に設定するパスワードの変更

    /root/redmine-centos-ansible/group_vars/redmine-servers
    # ----------------------------------------------------------------------
    # データベースの redmine ユーザーのパスワード (変更推奨)
    db_passwd_redmine: redmine

playbook 実行

    # cd redmine-centos-ansible
    # ansible-playbook -i hosts site.yml

セットアップ確認

    http://ホスト名/redmine
    admin/admin

## ３.Gitlab セットアップ

参考サイト
- [CentOS7へGitlabを公式ドキュメントに従いインストールする](http://to-developer.com/blog/?p=1726)


gitlab インストール

    # sudo yum install curl policycoreutils openssh-server openssh-clients
    # sudo systemctl enable sshd
    # sudo systemctl start sshd
    # sudo yum install postfix
    # sudo systemctl enable postfix
    # sudo systemctl start postfix
    # curl -sS https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.rpm.sh | sudo bash
    # sudo yum install gitlab-ce

設定ファイルの編集

    /etc/gitlab/gitlab.rb
    ## GitLab URL
    ##! URL on which GitLab will be reachable.
    ##! For more details on configuring external_url see:
    ##! https://docs.gitlab.com/omnibus/settings/configuration.html#configuring-the-external-url-for-gitlab
    external_url 'http://ホスト名:8000/gitlab'
    
    gitlab_rails['time_zone'] = 'Asia/Tokyo'

ファイアウォール設定

    # sudo firewall-cmd --permanent --add-port=8000/tcp
    # sudo systemctl reload firewalld

GitLab の設定と起動

    # sudo gitlab-ctl reconfigure


セットアップ確認

    http://ホスト名:8000/gitlab
    root/5iveL!fe

## ４.Gitlab 日本語化

参考サイト  
[GitLab Community Editionを勝手に日本語化していくプロジェクト](https://github.com/ksoichiro/gitlab-i18n-patch)

wget インストール

    # yum -y install wget

パッチファイルをダウンロード

    # wget https://raw.githubusercontent.com/ksoichiro/gitlab-i18n-patch/master/patches/v8.17.3/app_ja.patch

パッチ適用

    # cd /opt/gitlab/embedded/service/gitlab-rails
    # patch -p1 < ~/app_ja.patch

パッチ適用確認

    http://ホスト名:8000/gitlab

**プリコンパイルし直す場合、bundle エラーとなるため NodeJS 7.x セットアップ**

参考サイト  
[CentOS 7にNodeJS 7.xをインストールする](https://www.metachris.com/2017/01/how-to-install-nodejs-7-lts-on-ubuntu-and-centos/)

    # curl -sL https://rpm.nodesource.com/setup_7.x | bash -
    # yum install nodejs

*bundle エラー内容*

    # bundle exec rake assets:precompile RAILS_ENV=production
    rake aborted!
    Bundler::GemRequireError: There was an error while trying to load the gem 'coffee-rails'.
    Gem Load Error is: Could not find a JavaScript runtime. See https://github.com/rails/execjs for a list of available runtimes.
    Backtrace for gem load error is:

[次へ](redmine3_customize)