# OpenWrt-Internet-LED

OpenWrt ルーターの LED で、インターネット接続の不通を知らせるスクリプトです。

10 秒ごとに IPv4（8.8.8.8）と IPv6（2001:4860:4860::8888）へ ping を送り、3 回連続で失敗したら対応する LED を点灯します。復旧したら消灯します。

- IPv4 不通時: `amber:power` 点灯
- IPv6 不通時: `green:power` 点灯

## 注意

LED 名は機種ごとに異なります。使う前に `ls /sys/class/leds/` で自分の機種の LED 名を確認し、`usr/bin/internet-led` の冒頭にある `LED4` / `LED6` を書き換えてください。

## 設置方法

リポジトリの `etc/` と `usr/` を、ルーターの同じパスへコピーします。

```sh
cp etc/init.d/internet-led /etc/init.d/internet-led
cp usr/bin/internet-led /usr/bin/internet-led
chmod +x /etc/init.d/internet-led /usr/bin/internet-led
/etc/init.d/internet-led enable
/etc/init.d/internet-led start
```

## sysupgrade での保持

Attended Sysupgrade / owut で更新しても消えないよう、保持対象に登録してください。

```sh
cat >> /etc/sysupgrade.conf <<'EOF'
/etc/init.d/internet-led
/usr/bin/internet-led
/etc/rc.d/S99internet-led
EOF
sysupgrade -l | grep internet-led
```

## アンインストール

```sh
/etc/init.d/internet-led stop
/etc/init.d/internet-led disable
rm /etc/init.d/internet-led /usr/bin/internet-led
```

あわせて `/etc/sysupgrade.conf` から上記の 3 行を削除してください。

## ライセンス

MIT License（[LICENSE](LICENSE) を参照）
