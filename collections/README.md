# /collections/ — "What's Inside"

站点的合集总览页：11 个 Patreon 合集，每个 3 张预览图，全部指向 Patreon。

## 目录结构

```
collections/
├── index.html          页面本体（手工生成，见下）
├── <collection_id>/
│   ├── p1.jpg          封面预览
│   ├── p2.jpg
│   └── p3.jpg
```

`<collection_id>` 就是 Patreon 的 `patreon.com/collection/<id>` 里的数字，方便对账。

## 图片从哪来

- **The Archive**（2498281）：取自 `editions/volN/cover_thumb.jpg`（vol1 / vol16 / vol28）
- **其余合集**：从 `/Volumes/Data/素材/Post/Patreon/<合集目录>/` 的视频里抽帧
  - `ffmpeg -ss <时长×0.5> -i xxx.mp4 -frames:v 1` → 裁成 **4:5 竖版 600×750**
  - 竖屏素材必须按 4:5 裁，按 16:10 裁会把头切掉
  - **抽帧要人工过一遍**：自动抽会撞到字幕、黑场、AI 生成的动物/儿童画面

## 更新方式

合集增减或换图时，直接改 `collections/index.html` 里的列表（每个合集一段 `<a class="coll">`），
新图放到 `collections/<id>/p1..p3.jpg`。没有构建步骤，改完提交即可。

## 注意

- 图片路径是相对路径（`<id>/p1.jpg`），因为页面就在同一层
- 全站共 33 张图，约 1.7MB，全部 `loading="lazy"`
- 篇数（如 "640 posts"）是 2026-12 抓的，Patreon 上会继续涨；改版时顺手更新
