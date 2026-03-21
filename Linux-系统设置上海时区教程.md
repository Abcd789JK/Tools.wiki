# Linux 系统设置上海时区教程

## 支持 Debian Ubuntu alpine 系统

```bash
cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
echo "Asia/Shanghai" | tee /etc/timezone > /dev/null
```

## Alpine 系统

```bash
apk add --no-cache tzdata && \
cp /usr/share/zoneinfo/Asia/Hong_Kong /etc/localtime && \
echo "Asia/Hong_Kong" > /etc/timezone
```

## Debian 系统
```bash
apt update && apt install -y tzdata && \
timedatectl set-timezone Asia/Hong_Kong
```