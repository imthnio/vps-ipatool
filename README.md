# ipatool 网页一键脚本：浏览器里搜 App，IPA / APK 直接下到你的电脑


## 安装（用 root 运行，一行）

```sh
sh -c 'c(){ command -v "$1" >/dev/null 2>&1; }; c curl || c wget || { for pm in "apk add --no-cache" "apt-get install -y" "dnf install -y" "yum install -y" "pacman -Sy --noconfirm" "zypper --non-interactive install"; do b=${pm%% *}; c $b || continue; [ "$b" = apt-get ] && apt-get update -qq 2>/dev/null; $pm curl ca-certificates 2>/dev/null; break; done; c curl || c wget || { echo "装不上 curl / wget，请手动装一个"; exit 1; }; }; ok=""; for u in https://raw.githubusercontent.com/imthnio/vps-ipatool/main/install.sh https://cdn.jsdelivr.net/gh/imthnio/vps-ipatool@main/install.sh; do (wget -qO /tmp/ipa-web-install.sh "$u" || curl -fsSL -o /tmp/ipa-web-install.sh "$u") 2>/dev/null && [ -s /tmp/ipa-web-install.sh ] && head -n 1 /tmp/ipa-web-install.sh | grep -q "^#!/bin/sh" && grep -q ipaweb-onekey-begin /tmp/ipa-web-install.sh && { ok=1; break; }; rm -f /tmp/ipa-web-install.sh; done; [ -n "$ok" ] || { echo "下载 install.sh 失败，请检查网络"; exit 1; }; sh /tmp/ipa-web-install.sh'
```

装好以后直接运行 `ipa-web` 打开管理菜单。

