# 三丽鸥品牌展示网站

《Web 编程基础》期末大作业，作者：曹译文（2026325011218）。

纯 HTML + CSS 的静态站点，没有 JavaScript、没有框架，6 个页面互相连通，双击 index.html 就能看。

## 页面结构

- `index.html` 网站首页 —— 品牌定位、四个栏目入口、明星的三个特点、8 位主要人物、联系表单、官方账号
- `family.html` 三丽鸥家族 —— 24 位角色的卡片墙，底下是库洛米图集
- `kitty.html` 明星档案 —— Hello Kitty 的基本资料、6 张画廊、4 条趣闻
- `introduction.html` 公司简介 —— 品牌历史、事业范围、门店实景、15 位角色目录、3 段活动视频
- `inquire.html` 店铺查询 —— Vivitix 与 Gift gate 的区别、店铺理念、门店分布表格
- `cooperation.html` 商务合作 —— 授权范围、四类合作方式、在线咨询表单

## 目录

```
css/      base.css 是六页共用的重置、页头、导航、页脚，其余 6 个文件一页一个
images/   位图素材，按页面前缀命名（chara / jiazu / kitty / dianpu / gongsi / ku / shangwu）
media/    3 段活动视频（各 5MB 以内）和它们的封面图
```

## 用到的技术

- 语义化标签：header、nav、main、section、aside、footer、figure + figcaption、dl、table
- 布局用 div + 浮动（float）和清除浮动，宽度按 1200px 版心硬算，没有用 flex / grid
- 导航用 `class="current"` 标当前页，二级菜单靠 `:hover` 展开
- 表格用了 rowspan / colspan / caption / thead
- 表单用了 required、type="email"、type="tel"、pattern 做前端校验
- 三色方案：主色 `#ff8fb1`、辅色 `#ffe9f0`、强调色 `#e75480`，文字色 `#403328`

## 本地查看

下载后双击 `index.html`，或者用浏览器打开。所有资源都是相对路径，整个文件夹挪到别的位置也不会裂图。
