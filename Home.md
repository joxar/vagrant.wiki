# ヘルプ
```
vagrant -h
```

# BOX操作
## BOX追加
```
vagrant box add ${boxname} ${URL}
```
## BOX一覧
```
vagrant box list
```

# BOZ内操作
## box初期化
```
vagrant init hashicorp/precise64
```
## あげる - 下げる
```
vagrant up
vagrant halt
```
## キャッシュ確認
```
./.vagrant.d/boxes
```
## ステータス
```
vagrant status
```
## 一時停止 - 再開
```
vagrant suspend
vagrant resume
```
## リロード
```
vagrant reload
```
## 削除
```
vagrant destroy
```

# 接続
```
vagrant ssh
sudo /bin/systemctl start httpd.service
sudo chkconfig httpd on
sudo service firewalld stop
sudo chkconfig iptables off
```

# サイトを立ち上げる
## ホームページ書いておく
```
cd /var/www/html
sudo vi index.html
cat index.html
```

## プライベートネットワークの有効化
Vagrantfileの編集（config.vm.network :private_network, ip: "192.168.33.10"）
```
vagrant reload
```

# ディレクトリ共有
```
vagrant ssh
cd /vagrant/
ls
```

Vagrantfile
## ローカルと共有されているディレクトリにリンクを貼る
```
sudo ln -fs /vagrant /var/www/html
```

# プロビジョニング
## Vagrantファイルに直書き
```
config.vm.provision :shell, :inline=> "echo hello world"
```

## Vagrantファイルからreference
```
sudo yum -y install httpd
sudo /bin/systemctl start httpd.service
sudo /bin/systemctl stop firewalld
```
で
```
vagrant provision
```

# BOXを作る
## パッケージング
```
vagrant package
vagrant box add ${boxname} package.box
ls -l ~/.vagrant.d/boxes/
```
->OK
```
rm package.box
```

# プラグイン
```
vagrant plugin list
vagrant plugin -h
vagrant pulugin install ${packagename}
```

# saharaプラグイン
## on
```
vagrant sandbox on
vagrant sandbox status
```
## ロールバック
(変更-start)
```
vagrant ssh
touch test.txt
ls
exit
(変更-end)
vagrant sandbox rollback
```
## コミット
```
vagrant suspend
vagrant sandbox commit
```
