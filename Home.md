# ヘルプ
vagrant -h

# BOX追加
vagrant box add ${URL}

# box初期化
vagrant init hashicorp/precise64

# あげる
vagrant up

# BOX一覧
vagrant box list

# キャッシュ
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

