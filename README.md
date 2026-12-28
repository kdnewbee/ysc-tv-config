# 影视仓 · 点播、直播与弹幕

[复制订阅地址](https://raw.githubusercontent.com/kdnewbee/ysc-tv-config/main/tv.json)（长按或右键复制链接）。已订阅这个地址的设备只需刷新配置。原有两条点播线路和[直播列表](live.txt)保留，弹幕用于点播。

## 开启弹幕

适用于 [LuckyWDGS 影视仓 3.9.0](https://github.com/LuckyWDGS/YingShiCang) 对应源码支持的弹幕搜索协议。其他同名应用和 6.x 版本的菜单、协议可能不同。

1. 在「设置 → 弹幕」打开「弹幕加载」。想换集时自动匹配，再打开「自动搜索弹幕」。
2. 播放时打开弹幕显示。可先用《狂飙》（2023）第 1 集测试，选爱奇艺的「指导组入驻京海调查」。
3. 没出现或版本不对，打开「更多 → 换弹幕」，按片名、年份和集数选择。比如《三体剧版》改搜「三体」，选腾讯视频 2023 年电视剧版。《凡人修仙传》真人剧选优酷 2025 年电视剧版。正片、重剪版和动画的时间轴可能不同。

## 手动填入搜索接口

如果客户端已有自定义弹幕地址，它会优先使用该地址。确认客户端支持 [name 和 episode 模板](https://github.com/LuckyWDGS/YingShiCang/blob/e05001782208df704b43d93e12354ff5b951eaf4/app/src/main/java/com/fongmi/android/tv/api/DanmakuApi.java#L135-L148) 后，可在「弹幕搜索接口」填入以下整行，保留花括号。

```text
https://uzdm.616222.xyz/danmaku?name={name}&episode={episode}
```

这是弹幕搜索地址，不能当成点播订阅。若应用没有弹幕搜索功能，请先核对版本。协议说明见 [danmu_api](https://github.com/huangxd-/danmu_api)，配置读取见 [VodConfig](https://github.com/LuckyWDGS/YingShiCang/blob/e05001782208df704b43d93e12354ff5b951eaf4/app/src/main/java/com/fongmi/android/tv/api/config/VodConfig.java#L431-L448)。

## 来源与隐私

弹幕通过 [mydm 公开配置](https://github.com/goodcommunication/mydm/blob/main/dm.json) 中列出的 UZ 公益服务检索。仅引用 HTTPS 接口，不加载该项目的 JAR。平台名称来自第三方候选列表，服务并非各视频平台的官方接口。本仓库不托管视频和弹幕正文。请仅在授权范围内使用。

启用搜索会向第三方发送片名和集名，对方也可以看到请求 IP。若不希望发送，请关闭弹幕加载和自动搜索。也可以改用[未配置弹幕的原版订阅](https://raw.githubusercontent.com/kdnewbee/ysc-tv-config/26b5e50eb378f23c8e728dd177645a33cdb71ebb/tv.json)。

公益服务可能限流或返回空弹幕。遇到 429 请稍后再试，避免连续刷新。弹幕数量和时间轴随具体剧集及版本而异。
