# CentOS 7.3 に Redmine、Gitlab セットアップし連携する（2/2）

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

[前へ](redmine3)

## ５.OAuth 認証共通化

Redmine ユーザーで Gitlab ログイン

参考サイト  
[RedmineのアカウントでGitLabにログインする設定（OAuth認証）](http://kengo700.hatenablog.com/entry/2016/03/28/Redmine%E3%81%AE%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%A7GitLab%E3%81%AB%E3%83%AD%E3%82%B0%E3%82%A4%E3%83%B3%E3%81%99%E3%82%8B%E8%A8%AD%E5%AE%9A%EF%BC%88OAuth%E8%AA%8D%E8%A8%BC%EF%BC%89)

### Redmine プラグインインストール

    # cd /var/lib/redmine/plugins/
    # git clone git://github.com/suer/redmine_oauth_provider.git
    # bundle install --no-deployment
    # bundle update
    # bundle exec rake redmine:plugins:migrate RAILS_ENV=production

Redmine 再起動

    # touch /var/lib/redmine/tmp/restart.txt

### Redmine プラグイン設定

管理者アカウントで Redmine にログイン後、下記 URL を開く  
http://ホスト名/redmine/oauth_clients/

「アプリケーションの登録」をクリック  
下記内容を入力し、「登録する」  
表示される「Consumer Key」と「Consumer Secret」の値をメモ

| 項目                      | 入力値                       |
|---------------------------|------------------------------|
| 名前                      | 適当な名前                   |
| メインアプリケーションURL | http://ホスト名:8000/gitlab/ |
| コールバックURL           | http://ホスト名:8000/gitlab/ |

### Gitlab ライブラリインストール

Gitlab 停止し、ライブラリインストール

    # gitlab-ctl stop
    # gem install omniauth-redmine

Gemfile ファイルに、 `gem "omniauth-redmine"` を追加

    /opt/gitlab/embedded/service/gitlab-rails/Gemfile
    gem 'jwt',                    '~> 1.5.6'
    gem 'omniauth-redmine', :path => '/usr/local/lib/ruby/gems/2.3.0/gems/omniauth-redmine-0.0.2'

gitlab.yml ファイルの編集

    /var/opt/gitlab/gitlab-rails/etc/gitlab.yml
    ## OmniAuth settings
    omniauth:
      # Allow login via Twitter, Google, etc. using OmniAuth providers
      # enabled: false
      enabled: true

      # Uncomment this to automatically sign in with a specific omniauth provider's without
      # showing GitLab's sign-in page (default: show the GitLab sign-in page)
      auto_sign_in_with_provider: 

      # CAUTION!
      # This allows users to login without having a user account first. Define the allowed
      # providers using an array, e.g. ["saml", "twitter"]
      # User accounts will be created automatically when authentication was successful.
      # allow_single_sign_on: ["saml"]
      allow_single_sign_on: true

      # Locks down those users until they have been cleared by the admin (default: true).
      # block_auto_created_users: 
      block_auto_created_users: false
      # Look up new users in LDAP servers. If a match is found (same uid), automatically
      # link the omniauth identity with the LDAP account. (default: false)
      # auto_link_ldap_user: 
      auto_link_ldap_user: false

      providers:
         - { name: 'redmine',
             app_id: '「メモした Consumer Key」',
             app_secret: '「メモした Consumer Secret」',
             args: { redmine_base_url: 'http://ホスト名/redmine/' } }

devise.rb ファイルの編集

    /opt/gitlab/embedded/service/gitlab-rails/config/initializers/devise.rb
    # ==> ORM configuration
      # Load and configure the ORM. Supports :active_record (default) and
      # :mongoid (bson_ext recommended) by default. Other ORMs may be
      # available as additional gems.
      require 'devise/orm/active_record'
    
      config.omniauth :redmine, "「メモした Consumer Key」", "「メモした Consumer Secret」", :redmine_base_url => "http://ホスト名/redmine/"

インストールとプリコンパイル

    # cd /opt/gitlab/embedded/service/gitlab-rails
    # bundle install

**Gitlab の bundle でエラーになる場合**

参考サイト  
[gitlab 入れて bundle まわすと多分遭遇する](http://d.hatena.ne.jp/donbulinux/20150707/1436267028)

エラー解消して bundle install

    # yum install icu.x86_64 libicu-devel.x86_64
    # yum install cmake
    # bundle install

Gitlab 起動

    # gitlab-ctl start

Gitlab ログイン画面から「Sign in with Redmine」ボタン押下し  
「許可」ボタン押下して Gitlab にログインする

    Redmine に未ログイン状態の場合、Redmine の ID/PW 入力画面が表示されるので
    Redmine の ID/PW でログイン後、「許可」ボタン押下


## ６.リポジトリ共通化

Gitlab リポジトリを Redmine から参照可能にする

redmine 実行 apache ユーザ に git root グループを追加

    # usermod -aG git apache
    # usermod -aG root apache

Gitlab リポジトリパスのパーミッション変更

    # chmod 770 /var/opt/gitlab/git-data

Redmine 再起動

    # touch /var/lib/redmine/tmp/restart.txt

Redmine プロジェクトの設定 -> リポジトリ タブを開き、「新しいリポジトリ」を追加  
**プロジェクト毎に設定必要**

| 項目                   | 入力値                                                                          |
|------------------------|---------------------------------------------------------------------------------|
| バージョン管理システム | Git                                                                             |
| メインリポジトリ       | チェック                                                                        |
| 識別子                 | 適当な名前                                                                      |
| リポジトリのパス       | /var/opt/gitlab/git-data/repositories/Gitlabグループ名/Gitlabプロジェクト名.git |
| パスのエンコーディング | 未設定（デフォルト値有効）                                                      |

### コミット内容を Redmine チケットに即時反映する

Redmine 設定

管理 > 設定の「リポジトリ」タブを開き
1. 「リポジトリ管理用のWebサービスを有効にする」を ON にする
1. 「APIキー」ラベル右にある「キーの生成」をクリックする
1. Redmine リポジトリ API キーを確認する

git フックスクリプトを追加  
**プロジェクト毎に設定必要**

参考サイト  
[git pushした際にRedmine側の「リポジトリ」の情報も更新する](http://blog.iss.ms/2011/08/30/125938)

    # su - git
    # cd /var/opt/gitlab/git-data/repositories/グループ名/プロジェクト名.git
    # mkdir custom_hooks
    # vi custom_hooks/post-receive

    wget -q -O /dev/null http://ホスト名/redmine/sys/fetch_changesets?key=「Redmine リポジトリ API キー」&id=「Redmine プロジェクト識別子」

    # chmod u+x custom_hooks/post-receive


## ７.Issue 連携

Gitlab Issue を Redmine Issue に連携

Gitlab プロジェクトの「Integrations」を開き、画面下部の「Redmine issue tracker」を設定  
**プロジェクト毎に設定必要**

| 項目          | 入力値                                                                |
|---------------|-----------------------------------------------------------------------|
| Active        | チェック                                                              |
| トリガー      | チェック                                                              |
| Description   | Redmine issue tracker                                                 |
| Project url   | http://ホスト名/redmine/projects/Redmineプロジェクト識別子/issues     |
| Issues url    | http://ホスト名/redmine/issues/:id                                    |
| New issue url | http://ホスト名/redmine/projects/Redmineプロジェクト識別子/issues/new |

