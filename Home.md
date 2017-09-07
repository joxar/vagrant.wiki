# ヘルプ
`vagrant -h`
# BOX操作
## BOX追加
`vagrant box add ${URL}`
## BOX一覧
`vagrant box list`

# BOZ内操作
## box初期化
`vagrant init hashicorp/precise64`
## あげる - 下げる
`vagrant up`
`vagrant halt`
## キャッシュ確認
`./.vagrant.d/boxes`
## ステータス
`vagrant status`
## 一時停止 - 再開
`vagrant suspend`
`vagrant resume`
## リロード
`vagrant reload`
## 削除
`vagrant destroy`

# 接続
`vagrant ssh`

`sudo yum -y install httpd`
`sudo chkconfig httpd on`
`sudo service iptables stop`
`sudo chkconfig iptables off`