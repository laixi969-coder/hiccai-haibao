# hiccai-haibao

用于商业海报、品牌主视觉、活动招贴和电商首图的中文排版与配色技能。提供商品图、定稿文案和投放画幅，即可从版式草图、中文用字层级和带用途的色板开始设计。[技能入口](SKILL.md)

例如，给同一款商品做新品首发和门店促销两张海报，首发稿可以让视线顺着商品轮廓找到标题，促销稿则把价格和自提条件放进同一读区。下方案例库可按实际设计问题查阅。需要用实拍制作单图或批量比较多种版式时，可使用仓库自带的 24 种版式渲染器。

## 目录结构

```text
hiccai-haibao/
├── SKILL.md                          # 商业海报设计、改稿与交付入口
├── agents/openai.yaml                # 技能显示名称与简介
├── README.md                         # 本说明文件
├── references/
│   ├── layout.md                     # 版式草图、中文断行与字级
│   ├── color.md                      # 品牌色、商品色、字色与实用色板
│   ├── mechanisms.md                 # 13 种构图机制
│   ├── poster-cases.md               # 50 个海报版例
│   ├── commercial-cases.md           # 57 条适用于静态设计的商业课例
│   ├── layout-families.md            # 24 大商业版式家族全图鉴（10 满幅 + 4 撞色色块 + 10 平面画册）
│   ├── color-and-blocking.md         # 渲染器的配色、色块与文字对比度
│   ├── social-copy-playbook.md       # 真社交货币文案铁律与四级商业闭环
│   └── editorial-kv.md               # 杂志编辑风与概念 KV 专项指南（按需启用）
├── scripts/
│   ├── poster_engine.py              # 零项目依赖的独立 24 家族参数化排版引擎
│   └── render_poster.py              # 命令行一键出单图 / 批量联排对比图 CLI
└── assets/
    └── fonts/                        # 捆绑思源黑体 / 思源宋体 / Barlow Condensed（OFL 开源商用）
```

## 本地渲染环境

本地出图使用 Python 3.10+、Pillow、NumPy 和 fontTools。在仓库根目录执行下面的命令安装渲染依赖。

```bash
pip install pillow numpy fonttools
```

## 本地渲染示例

```bash
# 查看全部 24 大版式家族
python3 scripts/render_poster.py --list-families

# 生成单张满幅商业海报
python3 scripts/render_poster.py \
  --photo ./strawberry.jpg \
  --brand "果小鲜水果铺" \
  --title "一人吃一半，别抢中间那颗" \
  --subtitle "果小鲜水果铺 · 丹东红颜现摘29.9元/盒" \
  --cta "周末两天到店自取" \
  --offer "29.9元/盒" \
  --family social_sticker_zine \
  --ratio 3:4 \
  --output ./poster.png

# 批量生成 4 大满幅中文商业爆款联排对比图（支持 curated_cn / fullbleed / colorblock / editorial / all）
python3 scripts/render_poster.py \
  --photo ./strawberry.jpg \
  --brand "果小鲜水果铺" \
  --title "一人吃一半，别抢中间那颗" \
  --subtitle "果小鲜水果铺 · 丹东红颜现摘29.9元/盒" \
  --cta "周末两天到店自取" \
  --offer "29.9元/盒" \
  --preset curated_cn \
  --sheet ./poster_sheet.jpg \
  --output-dir ./posters/
```

原有渲染器的技能元数据标注为 MIT。随附字体各自的许可见[字体目录](assets/fonts/)。
