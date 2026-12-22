# 央视频 M3U（自动更新）

央视频 CCTV + 卫视直播的 M3U 播放列表，每 2 小时自动刷新一次鉴权令牌。

## 订阅地址

```
https://raw.githubusercontent.com/agesky/ysp-m3u/main/yangshipin.m3u
```

国内访问 raw 不稳时可改用 jsDelivr：

```
https://cdn.jsdelivr.net/gh/agesky/ysp-m3u@main/yangshipin.m3u
```

## 说明

- 每个频道地址带央视频原生鉴权令牌（`revoi`），有效期约 3.2 小时，由 GitHub Actions 每 2 小时重新生成。
- M3U 内附 `#EXTVLCOPT:http-user-agent=qqlive` 与 `#EXTHTTP:{"User-Agent":"qqlive"}`。
- 播放列表由私有仓库 `ysp-m3u-src` 的 Actions 自动发布，本仓库只保存生成的 `yangshipin.m3u`。
