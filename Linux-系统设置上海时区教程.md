# Linux 系统设置上海时区教程

## 支持 Debian Ubuntu alpine 系统

```bash
cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
echo "Asia/Shanghai" | tee /etc/timezone > /dev/null
```