# Linux 系统设置时区

## 支持 Debian Ubuntu 系统

```bash
# 二选一
apt update && apt install -y tzdata && \
timedatectl set-timezone Asia/Hong_Kong

ln -sf /usr/share/zoneinfo/Asia/Hong_Kong /etc/localtime
echo "Asia/Hong_Kong" > /etc/timezone

```

## 支持 alpine 系统

```bash
apk add --no-cache tzdata && \
ln -sf /usr/share/zoneinfo/Asia/Hong_Kong /etc/localtime && \
echo "Asia/Hong_Kong" > /etc/timezone

```