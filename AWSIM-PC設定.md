## 基本情報とAutoware PCの設定

https://automotiveaichallenge.github.io/aichallenge-documentation-racingkart/competition/sim-finals-pc.html#byod


## AWSIM PCの設定

- `~/.bashrc` でROS2の設定をしていたら無効にします（たとえば、以下の環境変数が設定されていたらコメントアウトする）

```
ROS_DOMAIN_ID
ROS_LOCALHOST_ONLY
RMW_IMPLEMENTATION
CYCLONEDDS_URI
```


### ネットワーク設定

- AWSIM PCはインターネットに接続されているネットワークインターフェイス（ `IF_INTERNET` ) と、スイッチングハブ経由でAutoware PCに接続されているインターフェイス（ `IF_LOCAL` ) の2つのネットワークインターフェイスを持ちます
- `IF_INTERNET` によるインターネット接続を `IF_LOCAL` に共有します
- 「NAT＋転送の許可」はクライアントPCでping 8.8.8.8に失敗したら行います。起動するたびに必要になる可能性があります

```
# nmcli -t -f NAME,DEVICE,TYPE connection show

IF_INTERNET=wlo1    # 要変更
IF_LOCAL=enp44s0    # 要変更
NAME_LOCAL=$(nmcli -g GENERAL.CONNECTION dev show "$IF_LOCAL")
echo $NAME_LOCAL

sudo nmcli connection modify "$NAME_LOCAL" \
    ipv4.method shared \
    ipv4.addresses 192.168.10.1/24 \
    ipv6.method ignore

# 反映（有線を張り直す）
sudo nmcli connection up "$NAME_LOCAL"

# NAT＋転送の許可（Dockerが FORWARD を DROP にしているため必須）
sudo iptables -t nat -A POSTROUTING -s 192.168.10.0/24 ! -o "$IF_LOCAL" -j MASQUERADE
sudo iptables -I FORWARD -i "$IF_LOCAL" -o "$IF_INTERNET" -j ACCEPT
sudo iptables -I FORWARD -i "$IF_INTERNET" -o "$IF_LOCAL" -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
```

### ROS2設定

- cyclonedds.xmlにインターフェイス指定を追加します

```
IF_LOCAL=enx3c18a059f0d4    # 要変更
cd ~/aichallenge-racingkart/
./setup.bash network if $IF_LOCAL
```

または、下記ファイルを直接編集します

```
# ホストのcyclonedds.xml（ホスト側でROS 2 が無効であれば不要）
<NetworkInterface autodetermine="false" name="enx3c18a059f0d4" priority="default" multicast="default" />

# ~/aichallenge-racingkart/vehicle/cyclonedds.xml
<NetworkInterface autodetermine="false" name="enx3c18a059f0d4" priority="default" multicast="default" />
```


