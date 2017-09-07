# ヘルプ
vagrant -h
# BOX操作
## BOX追加
vagrant box add ${URL}
## BOX一覧
vagrant box list

# BOZX## box初期化
vagrant init hashicorp/precise64
## あげる
vagrant up
## キャッシュ確認
./.vagrant.d/boxes

# status
# suspend - resume
# halt -up
# reload
# destroy

# 接続
vagrant ssh

sudo yum -y install httpd
sudo chkconfig httpd on
sudo service iptables stop
sudo chkconfig iptables off

