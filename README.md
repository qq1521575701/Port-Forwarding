# Port-Forwarding

## 打开 IP 转发（必须）
    sysctl -w net.ipv4.ip_forward=1

## 永久生效
    echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf
    sysctl -p

## 添加 DNAT（端口转发）

    iptables -t nat -A PREROUTING -p tcp --dport 1525 -j DNAT --to-destination 192.168.1.122:3389

    iptables -t nat -A PREROUTING -p udp --dport 1525 -j DNAT --to-destination 192.168.1.122:3389
    
## SNAT / MASQUERADE
    iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
