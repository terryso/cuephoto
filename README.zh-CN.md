# 有迹（CuePhoto）

离线搜索相册里的每一张照片。

[English](README.md) · 简体中文

端侧 AI 将可搜索的关键词直接写入系统相册的照片元数据。无需上传云端，也没有按周订阅。

[已在 App Store 上架（美区）](https://apps.apple.com/us/app/cuephoto-ai-photo-tags/id6849714029) · 需要 iOS 27 或更高版本。

| AI 标注 | 标签词云 |
|:---:|:---:|
| <img src="assets/zh-1-ai-tagging.webp" width="300" alt="有迹为照片推荐的关键词"> | <img src="assets/zh-2-tags-word-cloud.webp" width="300" alt="以词云形式展示的照片标签"> |

## 功能

- **在系统相册里搜索**。有迹将关键词写入照片的 IPTC/XMP 元数据。打开系统「照片」App，输入已保存的关键词，就能找到对应的照片。
- **离线标注**。首次使用时下载一次视觉语言模型。默认情况下，模型通过 Apple 的 MLX 框架在 iPhone 上运行，开启飞行模式也能使用。
- **标签词云与元数据编辑**。通过词云浏览标签。保存前可以检查和修改 AI 生成的关键词与照片描述，也可以轻点一下移除关键词。
- **智能清理**。有迹借助 Apple Vision 的美学评分，筛出模糊照片、截图和其他可能不再需要的图片。每次删除都需要你确认，应用不会自动删除照片。

## 隐私

本地标注时，照片留在你的 iPhone 上。以下两项功能默认关闭。

- **云端引擎**。只有在你配置兼容 OpenAI 的服务地址、填写自己的 API 密钥并选用云端引擎后，有迹才会将所选照片的压缩缩略图直接发送到你指定的服务。
- **添加地名**。有迹先在设备上将照片的 GPS 坐标精度降低到约 1 公里，再通过 Apple MapKit 查询地名。

## 价格

预览建议免费。将关键词和描述保存到系统相册中的一张照片，计为一次写入。

| 方案 | 价格 | 写入次数 |
| --- | --- | --- |
| 免费版 | ¥0 | 50 次 |
| 有迹 Pro 年度订阅 | ¥28/年 | 不限 |
| 有迹 Pro 永久买断 | ¥68 | 不限 |

没有按周订阅，也没有广告。

## 上线活动

2027 年 1 月 1 日前，兑换码 **CUEPHOTO3M** 可以免费兑换 3 个月有迹 Pro（年付方案）。活动结束后方案到期，不会自动续费，也不会扣费。仅限未订阅过的 Apple ID，每个 Apple ID 可兑换一次。

[一键兑换](https://apps.apple.com/redeem?ctx=offercodes&id=6849714029&code=CUEPHOTO3M)，或在 App 内点「升级 Pro」→「兑换优惠码」输入 CUEPHOTO3M（大写）。这个码不能填在 App Store 的「兑换充值卡或代码」里。

## 相关链接

[官网](https://cuephoto.terryso.dev/) · [使用帮助](https://cuephoto.terryso.dev/support) · [隐私政策](https://cuephoto.terryso.dev/privacy) · [使用条款](https://cuephoto.terryso.dev/terms) · [更新日志](CHANGELOG.md)

## 反馈

遇到问题或有功能建议，可以在本仓库提交 GitHub Issue，也可以发邮件到 [oxtiger@gmail.com](mailto:oxtiger@gmail.com)。请勿在公开的 Issue 中附上私人照片或个人信息。
