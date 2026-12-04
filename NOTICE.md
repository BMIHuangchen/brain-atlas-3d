# 中文版改动清单

原始项目：[luminolous/pial-atlas](https://github.com/luminolous/pial-atlas)
原始文件：`dist/Pial-Atlas.html`（5,368,663 字节）
中文版文件：`brain-atlas-zh.html`（5,387,294 字节）

## 一、数据层改动

内嵌数据以 `window.__ATLAS_DATA__` 保存，格式为 gzip 压缩后 base64 编码，解压后是 5.3 MB 的 JSON。

| 项目 | 改动 |
|---|---|
| `structures[].name` | 27 个深部结构名全部译为中文，如 `Left hippocampus` → `左侧海马` |
| `structures[].name_en` | **新增字段**，保留原英文名，便于对照 |
| `parcels[].name` | 274 个分区名全部译为中文 |
| `parcels[].name_en` | **新增字段**，保留原英文名 |

**几何数据、顶点坐标、三角面索引、颜色值、分区归属，一律未改。**

## 二、界面层改动

| 部分 | 改动 |
|---|---|
| 页面标题、品牌名 | `Pial Atlas` → `大脑图谱`，副标题译为「交互式神经解剖」 |
| 搜索框、按钮、滑块标签 | 全部译为中文 |
| 左侧结构树 | 分组名（前脑 / 小脑 / 脑干 / 脑室系统 / 间脑 / 深部核团）、计数单位（「3 个分区」「1 个结构」）译为中文 |
| 右侧检查器面板 | 字段名（半球 / 方案 / 上级 / 来源）、按钮（聚焦 / 单独显示 / 隐藏 / 上级 ↑）译为中文 |
| 底部表面形态控制 | 5 种形态名（软脑膜面 / 白质面 / 膨胀面 / 球面 / 展平图）及说明译为中文 |
| 引导漫游 | 7 步文案全部重写为中文 |
| 数据说明对话框 | 全文译为中文，保留原始文献 DOI 链接 |
| 视角按钮 | Home → 复位；Lateral / Medial / Dorsal / Ventral / Anterior / Posterior → 外侧 / 内侧 / 背侧 / 腹侧 / 前 / 后 |

## 三、未改动

- Three.js 引擎与全部着色器（GLSL）
- 渲染管线、光照、材质
- 交互逻辑（点击选中、抬起、剖切、隔离、导出）
- 缓动曲线与动画时长
- 数据来源与许可声明（仅翻译，不删改）

## 四、保留英文的部分

以下为专有名词或学术名称，按惯例保留原文：

- `FreeSurfer`、`MNI152`、`RAS`、`aseg`、`fsaverage6`、`PNG`
- `Desikan–Killiany`、`Destrieux`、`Yeo 2011`（分区方案名）
- `DK 重叠`（Desikan–Killiany 的缩写）

## 五、复现方法

处理脚本思路（Python）：

1. 正则提取 `window.__ATLAS_DATA__="..."` 的 base64 内容
2. base64 解码 → gzip 解压 → `json.loads`
3. 按翻译表替换 `structures[].name` 与 `parcels[].name`，原值存入 `name_en`
4. `json.dumps(ensure_ascii=False)` → gzip（`mtime=0` 保证可复现）→ base64
5. 原位替换回 HTML
6. 对 HTML 明文与 JS 代码段做逐条字符串替换（界面文案、引导漫游数组、数据说明对话框）

验证方式：无头 Chrome 打开，检查结构树、检查器面板、抬起深部结构、数据说明四处，确认中文显示正常、模型渲染正常、无报错。
