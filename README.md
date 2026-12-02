# mitv-home · 小米电视专用桌面与订阅

> **适用设备：小米电视 MiTV-ASTR0（blueplanet / Amlogic T5M / Android 14 / 1920×1080）**
> 本项目所有配置、脚本与安装包均为这台电视定制，其他机型不要直接套用。

## 这个仓库是什么

小米电视上的自建桌面（`com.ts.launch`）及其全部**自动更新数据**。电视装好之后不依赖任何电脑，
订阅、代理配置、壁纸、版本更新全部由电视自己完成。

## 目录

| 路径 | 内容 | 更新方式 |
|---|---|---|
| `feeds/live.m3u` | 直播源清单（央视/卫视/地方/电影/少儿等） | GitHub Actions 每天 06:00 / 18:00 从 `iptv` 仓库同步 |
| `feeds/fongmi.json` | 影视点播站点配置（FongMi/TVBox 格式） | 手动提交，改动少 |
| `app/version.json` | 桌面 App 版本清单 | 发版时更新 |
| `app/mitv-home.apk` | 桌面 App 安装包 | 随 Release 更新 |
| `clash/config.example.yaml` | 代理配置模板（不含任何账号） | 模板，实际配置由电视本机保存 |
| `wallpapers/manifest.json` | 8 套壁纸的元数据与配色 | 固定 |

## 电视端订阅地址

```
直播： https://cdn.jsdelivr.net/gh/josephwhitney425-dot/mitv-home@main/feeds/live.m3u
点播： https://cdn.jsdelivr.net/gh/josephwhitney425-dot/mitv-home@main/feeds/fongmi.json
版本： https://cdn.jsdelivr.net/gh/josephwhitney425-dot/mitv-home@main/app/version.json
```

备用域名（jsDelivr 抽风时）：把 `cdn.jsdelivr.net/gh/` 换成 `fastly.jsdelivr.net/gh/`。

## 为什么单独建这个仓库

`iptv` 仓库只负责「把公开直播源聚合、探测、发布」。
本仓库负责「这台小米电视怎么消费这些数据」——包括桌面 App、点播配置、壁纸清单、版本清单。
两者分开，直播源每天自动刷新不会把 App 的提交历史冲乱。

## 说明

- 直播源只收录公开可访问的流地址，不托管任何视频内容。
- 仓库内不存放任何代理账号、密码或订阅凭据。
