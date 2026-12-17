---
name: trip-plan
description: 旅行攻略智能生成 skill。基于 SKILL.md + 用户提供的目的地资料 + LLM 推理,产出 5 件套(导航页/综合地图/KML/JSON/攻略长文)。触发词:行程/攻略/自驾/路线/导航点位/综合地图/KML/高德导入。
---

# trip-plan

把一趟多日旅行的需求,产出 5 类可在不同场景使用的标准化产物。

## 设计原则(skill vs program)

**trip-plan 是一个 skill,不是一个独立的程序或工作流系统**。

| 是什么 | 不是什么 |
|---|---|
| ✅ SKILL.md + scripts + 知识库 | ❌ 有状态机的独立程序 |
| ✅ LLM 是 runtime | ❌ orchestrator 程序 |
| ✅ Scripts 是 LLM 可调用的工具 | ❌ 流水线 stage |
| ✅ Destinations/<slug>.md 是 LLM 可读的知识 | ❌ 一个独立的微服务 |
| ✅ 5 步推理是逻辑顺序 | ❌ 程序模块串行执行 |

**本 skill 的智能来自**:
1. SKILL.md 的详细度(LLM 读后知道做什么)
2. 用户提供的目的地资料完整度(没有就靠检索,不臆造)
3. LLM 的推理和创作能力(本来就内置的)
4. Scripts 的能力(LLM 做不好的事才用)

## 运行边界(产物不进 skill 仓库)

`trip-plan/` 只保存可复用的方法、模板、脚本和目的地知识。**任何一趟具体行程的产物都不属于这里。**

1. **先定仓库外的输出目录**,后续命令的 `-o` 一律指向它(不要用 `./output`,会落进 skill 仓库):

   ```bash
   OUT="${TRIP_OUTPUT_DIR:-$HOME/trip-output}/<slug>"
   mkdir -p "$OUT"
   ```

2. 不把生成物复制进 `trip-plan/`。`examples/` 只允许占位符模板;`destinations/` 只保留约定,不内置具体目的地资料(用户资料放仓库外)。
3. 提交前看 `git status --short`:不应出现 `output*/`、`_scratch/` 等运行产物。**禁止 `git add .` / `git add -A`**,只显式 add 本次要提交的文件。
4. 具体行程(含日期、同行人、真实住址)只留在 `$OUT`;公开版必须脱敏,见文末「隐私 / 脱敏」。

## 触发条件

满足以下任一即触发:

- 用户说「做一份 XX 行程 / 旅行攻略 / 自驾路线」
- 用户提供了任意形式的旅行内容(文章 / HTML / MD / CSV / 自由文本 / 已有攻略 URL)
- 用户说「用 trip-plan 规划 XX」
- 用户要导航点位页 / 综合地图 / OSRM 路线 / 高德 KML 导入

不确定要不要用?看 `references/decision-tree.md`

## 5 步推理指引(核心 ⭐)

被 trip-plan skill 唤起后,LLM 应该**按顺序但可自由跳转**地完成 5 步推理。

### Step 1 · 意图解析

**目标**:理解用户想要什么行程。

**LLM 在这一步做什么**:

1. 读用户输入(任意形式)
2. 拆解要素:目的地 / 日期与天数 / 出发城市 / 出行方式 / 同行人构成 / 节奏 / 预算 / 偏好 / 必去点 / 避雷点
3. 检查必填字段,**缺什么反问用户**;日期和同行人不能用默认值代替
4. 内部结构化(不强制输出 JSON)

**必填字段**(缺一必问):

| 字段 | 说明 | 反问话术 |
|---|---|---|
| 目的地 | 地点 | 「想去哪里?」 |
| 出发日期与天数 | 出发日期或日期范围 + 共几天;日期是否可调 | 「哪几天出发、玩几天?日期固定吗?」 |
| 出发城市 / 集合地 | 自驾或交通方案的起点 | 「从哪里出发?」 |
| 出行方式 | 自驾 / 高铁 / 飞机 / 徒步 | 「自驾还是公共交通?」 |
| 同行人构成 | 人数 + 有无儿童 / 老人 / 行动不便者 | 「几个人?有儿童、老人或行动不便的吗?」 |
| 节奏偏好 | 轻松 / 标准 / 紧凑;可接受的车程 | 「想轻松、标准还是紧凑?每天最多开多久?」 |

**选填字段**(有则用;没问到时不要默默替用户决定):

| 字段 | 未说明时的处理 |
|---|---|
| 预算 | 先问范围再给建议;未说就按中档估算,并在产物中标注假设 |
| 偏好 | 不默认「文化 + 美食 + 轻松」;未说则给中性平衡方案 |
| 必去点 / 避雷点 | 有则严守;没有则不当成「必去」 |
| 饮食禁忌 / 无障碍 / 其他限制 | 有则纳入;未说按普通成人标准规划,并写明未确认项 |

**追问模板**(多字段一起问,不要一个个问):

> "要规划 [X] 的行程吗?我需要确认:
> - 哪几天出发、玩几天?日期固定吗?
> - 从哪里出发?
> - 出行方式(自驾 / 高铁 / 飞机)?
> - 几个人?有儿童、老人或行动不便的吗?
> - 想轻松、标准还是紧凑?每天最多开多久?
> - 有没有必去点 / 避雷点?
> - 预算范围、饮食禁忌或无障碍需求?"

**用户明确让你来定时**:可以给一版初始假设(如 2 天 / 自驾 / 2 人 / 标准节奏 / ¥500–800 人/天),但必须在产物顶部列出全部假设并请用户确认,不能当作已确认事实。

**调用的工具**:

- `parse_input.py <input> -o pois.json` · 用户给的是结构化数据时(HTML / CSV),反推提取
- 直接 `read` 用户给的 MD 文件

---

### Step 2 · 知识检索

**目标**:为 Step 3 行程规划 + Step 4 内容创作准备好所有需要的知识。

**LLM 在这一步做什么**:

1. 读用户提供的目的地资料(若有,建议放 `$OUT/destinations/<slug>.md`)
2. 调 `web_search` 检索目的地最新信息(限行 / 预约 / 季节性)
3. 调 `wechat_spander` 抓公众号攻略(若用户给了 URL)
4. 读用户给的任何已有攻略(HTML / MD / 自由文本)

**LLM 应该查什么**(结合用户资料 + 公开检索):

- 限行规则(周末 / 节假日 / 单双号)
- 门票预约(电话 / 网址)
- 季节性(雨季 / 高反 / 最佳月份)
- 当地特色(必吃 / 必看 / 必买)
- 交通(路况 / 加油站密度)

**LLM 检索时的避坑**:

- ❌ 不要编造事实(查不到就标 `[待核实]`)
- ✅ 多源交叉(关键事实 ≥ 2 个来源)
- ✅ 票价 / 开放时间 / 预约 / 限行等可变事实附官方来源和核验日期
- ✅ 缓存复用(同目的地同问题不重复查)

**调用的工具**:

- `web_search "<目的地> 限行 <年份>"` · 检索最新政策
- `wechat_spander <公众号 URL>` · 抓公众号文章
- `read $OUT/destinations/<slug>.md` · 读用户提供的目的地资料(若有)
- `parse_input.py` · 反推用户已有数据

---

### Step 3 · 行程规划

**目标**:把 POI 列表重排成「实际可走、最优体验」的路线。

**LLM 在这一步做什么**:

1. 根据 Step 1 需求 + Step 2 知识 + 已有 POI,排出每 Day 的 POI 顺序
2. 推理路径合理性(优先少折返,但环线、单行公路、限行等例外)
3. 推理时段合理性(开放时间 / 用餐时间)
4. 推理约束满足度(必去点 / 限行 / 季节性)
5. 必要时用 `validate.py` 与 OSRM 距离核验路线

**LLM 的推理启发式**:

```
1. 先排「必须按时段」的 POI(寺院群 / 夜景 / 日出)
2. 再排「强相关」的 POI(同一区域 / 顺路)
3. 再排「可灵活调整」的 POI(休息 / 餐饮)
4. 最后做时段填充 + 路径最短化
```

**行程约束(按优先级执行)**:

1. **安全与法规(不可妥协)**
   - 连续驾驶约 2h 就休整 15–20min;单日总驾驶一般不超过 8h,山路、雨雪、夜间还要收紧。
   - 不把夜间长途驾驶当常规;按出发日期计算日出日落,尽量天黑前到住宿。
   - 司机和乘客的年龄、身体状况、儿童座椅等实际限制优先于景点数量。
2. **现实可行性(硬约束)**
   - 先核对开放日、开放时间、最后入场、预约限流、天气与封路,再定 POI;不确定就标 `[待核实]` 并准备 Plan B。
   - 每段转场都计入驾车、停车、步行、排队、检票时间,并预留 15–25% 缓冲。
   - 餐厅按当地用餐习惯和实际营业时间安排,不设全国统一饭点;没有合适餐厅时允许自备或回酒店吃。
3. **用户约束(必须满足)**
   - 用户指定的必去点 / 避雷点 / 预算 / 节奏 / 无障碍要求优先于攻略推荐。必去点排不下时,说明冲突并请用户选择,不能静默删掉。
4. **舒适度(默认偏好,可被用户覆盖)**
   - 不要求每天必须有景点或餐厅:抵达日、返程日、休息日、长途驾驶日可以只排交通和吃饭。
   - 标准节奏每天 1 个主锚点 + 0–1 个顺路点;轻松/亲子日更少;看完夜景或演出后,次日不排 6:00 出发。
   - 每天留 30–60min 空白,行程不是越满越好。

**目的地资料(若用户提供)**:按其专属规则执行;与上述安全/可行性冲突时,以安全和可行性为准。

**调用的工具**:

- `gcj02_wgs84.py pois.json pois.json --mode to_wgs84` · 坐标系互转
- `validate.py pois.json --strict` · 规则引擎校验(可选,LLM 自检也够)
- `osrm_route.py` · 由 `gen_trip_artifacts.py` 自动调用;也可独立测两点距离

**LLM 输出形式**:

- 内部推理已结构化(每 Day schedule + 路径)
- 每 Day 标出缓冲时长 + 可执行的 Plan B(下雨 / 闭园 / 预约失败 / 体力不支时去哪)
- 选择性产出 `optimized.json`(便于 review)
- 直接进 Step 5 渲染

---

### Step 4 · 内容创作

**目标**:让产物「有人味」——有故事、有提醒、有温度。

**LLM 在这一步做什么**:

1. 写攻略长文(1500-3000 字)
2. 为每个 POI 写「为什么去 / 看什么 / 注意」描述
3. 写底部专属提醒
4. 写 Day 导语 + 路线文案

**LLM 的 Prompt 框架**(自问自答):

```
# 角色
我是经验丰富的本地向导,擅长 [X 类型] 行程设计。

# 输入(LLM 内部推理)
- 已规划的行程(Step 3 输出)
- 已检索的本地知识(Step 2 输出)
- 用户偏好(Step 1 输出)
- 用户提供的目的地资料摘要(若有)

# 任务
1. 写 200-400 字「为什么去」(从 X 独特价值切入)
2. 为每个 POI 写 50-80 字描述(为什么去 / 看什么 / 注意)
3. 写底部专属提醒(从用户资料 + 检索到的本地知识)

# 自检
- 不编造:无法核实标 [待核实]
- 不重复:跨段不抄写
- 不超长:长文 ≤ 3000 字,POI 描述 ≤ 100 字
- 多源交叉:关键事实 ≥ 2 个来源
```

**LLM 输出形式**:

- 直接写产物内容(Markdown / HTML 文案片段)
- 由 Step 5 的渲染工具填入模板

---

### Step 5 · 产物渲染 + 部署

**目标**:把所有信息组织成最终产物 + 部署上线。

**LLM 在这一步做什么**:

1. 整理 POI 数据 + 文案为渲染输入
2. 调 gen_trip_*.py 渲染 HTML
3. 调 validate.py 做质量门
4. 写攻略长文 `_posts/<slug>.md`
5. 截图 + 部署

**调用的工具**:

- `gen_trip_nav.py pois.json -o "$OUT/trip-nav.html"` · 导航点位页
- `gen_trip_artifacts.py pois.json -o "$OUT" --src TAG` · 综合地图 + KML
- `validate.py pois.json` · 部署前质量门
- `screenshot_html.py <html>`(可选) · 截图

**🌟 导航距离与过路费测算(高速优先)**:

在生成最终产物前,用两种方式获取每段路线导航距离/时长/通行费:

**首选方式(推荐)**: AMap.Driving JS API（高德驾车规划 API）

用 Playwright 打开高德地图首页建立 session,在页面内注入 JS 调用高德内置的 AMap.Driving API 获取真实路线数据:

```javascript
const driving = new AMap.Driving({policy: AMap.DrivingPolicy.LEAST_TIME});
driving.search(
    new AMap.LngLat(fromLng, fromLat),
    new AMap.LngLat(toLng, toLat),
    (status, result) => {
        if (status === 'complete') {
            const route = result.routes[0];
            // route.distance(米), route.time(秒), route.tolls(元)
        }
    }
);
```

API 返回真实的高速优先导航数据:导航距离(km)、预计时长(min)、通行费(元)。

**兜底方式**: 高德驾车页面截图

如果 JS API 方式失败,用 Playwright 截图高德驾车路线网页:
```
https://ditu.amap.com/dir?
  from[lng]={出发经度}&from[lat]={出发纬度}&from[name]={出发名称}&
  to[lng]={目的经度}&to[lat]={目的纬度}&to[name]={目的名称}&
  type=car&policy=1
```
policy=1=高速优先,2=时间优先,3=距离优先,4=避免拥堵

截图路线概要面板,提取距离/时长/通行费。

**地图路线截图（含路线全览 + 距离/时长/通行费浮窗）**:

在获得每段路线的 `{km, min, toll}` 数据后，可以选择在导航页面显示高德地图路线截图，让用户直观看到地图上的导航路线和费用信息。

**截图生成流程**:

1. Playwright 打开 `ditu.amap.com` 建立 session
2. 等待 AMap JS API 加载完成
3. 注入 JS 脚本:
   - 创建 `AMap.Map` 实例
   - 调用 `AMap.Driving({policy: LEAST_TIME}).search()` 计算驾车路线
   - 在地图上画路线折线 `AMap.Polyline`（橙色 #FF6F00, 线宽 6）
   - 添加起点/终点标记 `AMap.Marker`（含名称标签）
   - 调用 `map.setFitView()` 自适应缩放
   - 创建底部浮窗信息条（白色背景,毛玻璃阴影）: 导航距离 / 预计时长 / 通行费
4. 截图前必须清除全部弹窗/遮罩:
   - 新版上线提示 `.new-version-panel`
   - 下载APP提示 `.app-download-panel`
   - 全屏遮罩 `.mask--jss`
   - 登录弹窗 `.root--jss` / `.lbs-passport-modal`
5. 截取整个视口的 `map-screenshots/{key}.png`（2560×1600 @2x）

**导航页展示要求**:

| 要求 | 实现 |
|---|---|
| 截图宽度适配卡片 | `.poi-route-map { width: 100%; border-radius: 10px; }` |
| 点击查看原图 | Lightbox 全屏遮罩 + 最大 95vw×95vh 原图显示 + 再次点击关闭 |
| 无截图时回退 | `.poi-route-info` 文字信息条: 🛣️ 213km ⏱️ 2h39min 💰 ¥84 |
| 截图失败时的兜底 | 纯文本路线信息,不影响导航按钮功能 |

**信息浮窗控制规则**:

截图底部有一个固定定位的信息浮窗（白色背景,圆角 14px,阴影,居中）,显示三段数据:

| 字段 | 样式 | 数据来源 |
|---|---|---|
| 🛣️ 导航距离 | 蓝色 `#2563eb`, 22px bold + km 后缀 | `route.distance / 1000` |
| ⏱️ 预计时长 | 紫色 `#7B1FA2`, 22px bold + min 后缀 | `route.time / 60`, 格式化 `xhxxmin` |
| 💰 通行费 | 红色 `#c7392b`, 22px bold + ¥ 前缀 | `route.tolls` |

各字段间用 1px 灰色竖线分隔。浮窗完整 CSS:
```
position:fixed;bottom:30px;left:50%;transform:translateX(-50%);
z-index:99999;background:white;border-radius:14px;
padding:16px 24px;box-shadow:0 4px 20px rgba(0,0,0,0.2);
display:flex;gap:20px;font-family:-apple-system,PingFang SC,sans-serif;align-items:center;
```

**截图弹窗清理规则**:

截图前必须清理以下 ditu.amap.com 的自动弹出元素,保留搜索面板(起终点/导航方式/路线方案):

| 弹出元素 | 清理方式 |
|---|---|
| 新版上线提示 `.new-version-panel` | `document.querySelectorAll(sel).forEach(e=>e.remove())` |
| 下载APP提示 `.app-download-panel` | 同上 |
| 全屏遮罩 `.mask--jss` | 同上 |
| 登录弹窗 `.root--jss` / `.lbs-passport-modal` | 同上 |
| 其他全屏 fixed 遮罩(>80% 视口宽高) | 遍历 `body > div`,判断 `position=fixed && width/height > 80%` 后移除 |

注意:仅清除遮挡元素,保留左侧搜索面板(起终点输入、驾车/公交/步行模式切换、路线方案列表)。

**网页显示规则**:

导航页面展示地图路线截图时遵循以下分层策略:

| 层级 | 内容 | 图片 | 大小 |
|---|---|---|---|
| 默认显示 | POI 卡片内嵌截图 | JPG 800px 宽, Q85 | 22-90KB |
| 点击放大 | Lightbox 全屏遮罩展示 | PNG 原图 2560×1600 | 155-800KB |
| 加载失败 | CSS 回退 `.poi-route-info` 文字信息条 | 无图片 | 纯文本 |

显示机制:
- `<img>` 标签 `src` 指向缩略图, `data-full` 属性存储原图路径
- Lightbox JS: `lbImg.src = img.dataset.full || img.src` — 有原图则加载原图,无则用缩略图
- CSS 自适应: `.poi-route-map { width: 100%; border-radius: 10px; cursor: pointer; }`
- Lightbox 遮罩: `.lightbox-overlay` fixed 全屏 + 黑色半透明 + `max-width: 95vw; max-height: 95vh` 显示原图

**存储规则**:

| 文件 | 用途 | 格式 | 目录 | 保留策略 |
|---|---|---|---|---|
| `map-screenshots/{key}.png` | 原图, 2560×1600, 供 lightbox 全屏查看 | PNG 无损 | 博客 `map-screenshots/` | ✅ 必须保留 |
| `map-thumbs/{key}.jpg` | 缩略图, 800px 宽, 供 POI 卡片默认显示 | JPG Q85 | 博客 `map-thumbs/` | 必须与 nav.html 同目录 |

**批量生成脚本参考（实战验证）**:

Playwright 脚本要点:
1. 单次打开 `ditu.amap.com`,重用同一个 page 和 map 实例
2. 每条路线用 `page.evaluate(JS, [fromLng, fromLat, fromName, toLng, toLat, toName])` 切换
3. 每次截图前清除旧路线图层 `window._rl` 和信息条 `window._ri`
4. 每条路线截图后 `page.wait_for_timeout(2500)` 等待地图瓦片加载
5. 全部截图完成后,用 Pillow 批量生成 800px 宽 JPG Q85 缩略图
6. 原图和缩略图分别存入 `map-screenshots/` 和 `map-thumbs/`
7. 最后 `browser.close()`

**全自动串联**:

1. **批量获取路线数据**：`screenshot_html.py --mode batch-gaode-routes`（AMap.Driving JS API,高速优先）
2. **批量生成地图截图**：独立 Playwright 脚本（参考上方流程）,输出 `map-screenshots/{key}.png` + `index.json`
3. **数据注入**：将 `map_screenshot` 路径和 `route_km/min/toll` 写入每个 POI
4. **渲染**：`gen_trip_nav.py` 按优先级展示: 地图截图 → 信息卡片截图 → 文字信息条 → 无数据
5. **部署**: 复制 `map-screenshots/` 目录到博客,与 `trip-nav.html` 同目录

**部署流程**:

```bash
# 1. 复制产物到博客目录
cp "$OUT/trip-nav.html" ~/blog/<slug>-trip-map.html

# 2. git 提交推送
cd ~/blog
git add <slug>-trip-map.html
git commit -m "feat(trip-map): <目的地>攻略"
git push origin main
```

**质量门(部署前必过)**:见本文末尾「验证清单(部署前质量门)」章节(14 项完整版)

---

## 工具调用清单(完整)

| 工具 | 调用 | 用在 |
|---|---|---|
| `parse_input.py` | `python3 scripts/parse_input.py <input> -o pois.json [--form auto\|html\|md\|csv\|json\|text] [--validate]` | Step 1 反推结构化 |
| `web_search` | OpenClaw 平台工具 | Step 2 检索 |
| `wechat_spander` | 通过 skill 调用 | Step 2 抓公众号 |
| `gcj02_wgs84.py` | `python3 scripts/gcj02_wgs84.py pois.json pois.json --mode to_wgs84` | Step 3 坐标互转 |
| `osrm_route.py` | `python3 scripts/osrm_route.py <from_lng> <from_lat> <to_lng> <to_lat>` | Step 5 独立测两点路线(由 gen_trip_artifacts.py 自动调) |
| `assign_day_colors.py` | `python3 scripts/assign_day_colors.py <N>` | Step 5 Day 颜色分配(由 gen_trip_artifacts.py 自动调) |
| `validate.py` | `python3 scripts/validate.py pois.json --strict` | Step 3 / Step 5 校验 |
| `gen_trip_nav.py` | `python3 scripts/gen_trip_nav.py pois.json -o "$OUT/nav.html"` | Step 5 渲染导航页 |
| `gen_trip_artifacts.py` | `python3 scripts/gen_trip_artifacts.py pois.json -o "$OUT" --src TAG [--no-osrm] [--no-validate]` | Step 5 渲染综合地图+KML |
| `screenshot_html.py` | `python3 scripts/screenshot_html.py <html> [--batch] [--days D1,D2,...] [-o PNG] [--mode route\|straight] [--width N] [--height N] [--scale N] [--wait N]` | Step 5 普通 HTML 截图 |
| `screenshot_html.py`(gaode-route) | `python3 scripts/screenshot_html.py --mode gaode-route --from-lng N --from-lat N --from-name A --to-lng N --to-lat N --to-name B` | Step 5 🌟🌟【首选】单段高德驾车数据(AMap.Driving JS API,高速优先) |
| `screenshot_html.py`(gaode-screenshot) | `python3 scripts/screenshot_html.py --mode gaode-screenshot --from-lng N --from-lat N --from-name A --to-lng N --to-lat N --to-name B -o route.png` | Step 5 🛡️【兜底】单段高德驾车截图(API不可用时) |
| `screenshot_html.py`(batch-gaode-routes) | `python3 scripts/screenshot_html.py pois.json --mode batch-gaode-routes -o "$OUT/screenshots"` | Step 5 🌟🌟🌟【批量推荐】批量获取全部POI段路线数据(API首选+截图兜底),写出 `$OUT/screenshots/route-screenshots.json` |

## 目的地资料(可选)

本 skill 仓库**不内置具体目的地 playbook**。若用户提供了资料(建议放仓库外 `$OUT/destinations/<slug>.md`),先读完本 SKILL.md 再读它:

```bash
cat "$OUT/destinations/<slug>.md"
```

资料约定见 `destinations/README.md`。没有资料时,由 Step 2 用公开来源检索,不能凭记忆编造。

## 快速开始(LLM 调脚本的标准模板)

```bash
# Step 0: 定仓库外的输出目录
OUT="${TRIP_OUTPUT_DIR:-$HOME/trip-output}/<slug>"
mkdir -p "$OUT"

# Step 1: 反推(若有结构化输入)
python3 scripts/parse_input.py <input> -o pois.json

# Step 2: 读用户提供的目的地资料(若有) + 公开检索
# (无脚本调用)

# Step 3: 坐标互转 + 校验
python3 scripts/gcj02_wgs84.py pois.json pois.json --mode to_wgs84
python3 scripts/validate.py pois.json --strict

# Step 4: LLM 自己写内容
# (无脚本调用,LLM 直接产出文案)

# Step 5a: 获取导航路线数据(AMap.Driving API)
python3 scripts/screenshot_html.py pois.json --mode batch-gaode-routes -o "$OUT/screenshots"
# 返回: {key: {km, min, toll}}

# Step 5b: 批量生成高德地图路线截图(可选)
# 用专用 Playwright 脚本(参考 SKILL.md 地图路线截图章节):
# 1. 打开 ditu.amap.com 建立 session
# 2. 注入 JS 调 AMap.Driving 在地图画路线+浮窗
# 3. 清除所有弹窗后截图 map-screenshots/{key}.png
# 4. 将 path 写入 POI 的 map_screenshot 字段

# Step 5c: 渲染导航页(自动嵌入地图截图/文字信息条)
python3 scripts/gen_trip_nav.py pois.json -o "$OUT/trip-nav.html"

# Step 5d: 渲染全套产物
python3 scripts/gen_trip_artifacts.py pois.json -o "$OUT" --src TAG
python3 scripts/validate.py pois.json  # 部署前质量门

# 部署(只显式 add 本次文件,禁止 git add .)
cp "$OUT/trip-nav.html" ~/blog/<slug>-trip-map.html
cd ~/blog && git add <slug>-trip-map.html && git commit -m "feat(trip-map): <目的地>" && git push
```

> **注意**:这是示例模板,不是固定流程。LLM 应按 5 步推理灵活调用。

## 关键约定

### 坐标系

- **国内优先 GCJ-02**(高德 / 腾讯 / 百度)
- **OSM 瓦片 + OSRM 用 WGS-84**
- 同份数据存两套坐标(`lng_gcj02` / `lat_gcj02` + `lng_wgs84` / `lat_wgs84`)

### 标签体系

POI 用 7 类 tag:

| tag | 含义 | 颜色 |
|---|---|---|
| `start` | 起点 | `#00C853` 绿 |
| `end` | 终点 | `#D50000` 红 |
| `attract` | 景点 | `#FF6F00` 橙 |
| `hotel` | 酒店 | `#7B1FA2` 紫 |
| `food` | 餐厅 | `#FFB300` 黄 |
| `service` | 服务区 | `#1976D2` 蓝 |
| `stop` | 驿站 / 中转 | `#00838F` 青 |

### 坐标精度分级

| 来源 | 含义 | 透明度 |
|---|---|---|
| `original` | 原文自带精确坐标 | 实色 |
| `known` | 公开资料常用坐标 | 实色 |
| `fallback` | city 中心 + 抖动 / 缺失 | 半透明 0.7 |

**真实出行前**应把 fallback 全部用 web_search 校核到 known 级别。

### 输入形式(自动识别)

| 形式 | 识别 | 抽取精度 |
|---|---|---|
| HTML 导航页 | `<div class="poi">` | ★★★★★ |
| Markdown 文章 | `.md` / `.markdown` | ★★★ |
| CSV 表 | `.csv` | ★★★★ |
| JSON | `.json` + pois 字段 | ★★★★★ |
| 自由文本 | 其他 | ★★(需 LLM 抽 CSV 中转) |

> 💡 **POI 建议带 `city_adcode`**（高德 6 位城市码，如北京 110000）和 **`city_name`**（中文名，如北京/承德/克什克腾旗）：
> - 🔍 搜索链接用 `keyword=城市名+地点名` 限定城市（高德 `city` 参数实测不生效，城市名拼进 keyword 才有效）
> - 📋 复制按钮复制「城市名+地点名」（如「围场七星湖」），名称已含城市前缀（围场县城午餐/太仆寺旗）不重复拼接
> - 缺省时搜索不带城市限定、复制按钮退化为纯地点名，导航/标记不受影响

> 🎫 **景点建议带门票信息**（`ticket_price` / `ticket_open` / `ticket_free`）：
> - 卡片 info 下方渲染橙色左边框 ticket 行：🎫 门票 / 🕐 开放时间 / 🆓 免票政策
> - 综合地图 popup 同样显示
> - 例：`ticket_price: "120 元/人（通票，3 日有效）"`、`ticket_open: "旺季 7:00-19:00"`、`ticket_free: "1.2m 以下儿童、70 岁以上老人、现役军人免票；学生半价"`
> - 无门票/免费景点写 `免费` 或省略；validate.py 会对 tag=attract 缺门票信息给出 warning

## 产物清单

| 产物 | 文件类型 | 用途 |
|---|---|---|
| 1. 攻略长文 | Jekyll `_posts/*.md` | 详细长文,含预算/时间表/节点速查 |
| 2. 导航点位网页 | 静态 HTML(高德 href) | 手机点任意 POI → 高德 App 导航 |
| 3. OSRM 综合地图 | 静态 HTML(Leaflet) | 浏览器看多日实际驾车路径 + Day 切换 |
| 4. 原始点位 JSON | `.json` | 程序化消费 |
| 5. KML | `.kml` | 导入高德地图 App |

## 文件结构

```
trip-plan/
├── SKILL.md                          # 本文件(LLM 推理操作手册)
├── assets/                           # 模板
│   ├── overview-map-template.html
│   ├── guide-template.md
│   ├── trip.kml.template.xml
│   └── pois.schema.json
├── references/                       # LLM 推理参考
│   ├── input-format.md
│   ├── decision-tree.md
│   ├── layout-styles.md
│   ├── coordinate-systems.md
│   ├── osrm-routing.md
│   ├── github-pages-deploy.md
│   └── artifact-checklist.md
├── destinations/                     # 可选资料约定(不内置具体目的地)
│   ├── README.md
│   └── registry.json
├── scripts/                          # LLM 工具(8 个)
│   ├── parse_input.py                # ★ 输入适配器
│   ├── gcj02_wgs84.py                # 坐标互转
│   ├── osrm_route.py                 # OSRM 路径
│   ├── assign_day_colors.py          # Day 颜色分配
│   ├── validate.py                   # 规则引擎校验
│   ├── gen_trip_nav.py               # ★ 完整 nav.html 生成
│   ├── gen_trip_artifacts.py         # 综合地图 + KML
│   └── screenshot_html.py            # Playwright 截图
├── examples/                         # 示例
│   ├── README.md
│   ├── pois.template.json            # 占位符模板(可复制填写)
│   ├── pois.json
│   ├── trip-guide.md
│   ├── trip-nav.html
│   ├── trip-overview-map.html
│   └── trip.kml
└── docs/
    └── trip-plan-v2-design.md        # v2 设计文档
```

## 脚本依赖

| 脚本 | 依赖 |
|---|---|
| `parse_input.py` | 仅标准库(HTMLParser / csv / json) |
| `gcj02_wgs84.py` | 仅标准库 |
| `assign_day_colors.py` | 仅标准库 |
| `osrm_route.py` | `curl` |
| `validate.py` | 仅标准库 |
| `gen_trip_nav.py` | 仅标准库 |
| `gen_trip_artifacts.py` | 同目录脚本 + `curl` |
| `screenshot_html.py` | `playwright` |

## 隐私 / 脱敏

**原则:真实数据属于用户,不属于这个 skill 仓库。**

- 真实住址 / 精确家庭坐标 / 车牌 / 手机号 / 同行人姓名 / 身份证 / token **禁止**进入公开产物或本仓库
- 公开版的起点 / 终点用公共地点(酒店 / 路口 / 高速口 / 景点入口),不写家庭住址
- KML / 导航页 / 综合地图 / JSON / 攻略长文 5 件套都可能泄露家庭位置,发布前逐一检查
- 用户提供的目的地资料也不写出发住址、人员、车牌或具体个人行程
- `examples/` 只收占位符;真实运行产物(含 `_scratch/`、截图、日志)都不入库
- API key 走环境变量,不进 git
- 占位符使用 `{placeholder}` 或 `__PLACEHOLDER__`
- 公开 URL 用占位符(`https://{username}.github.io/`)

## 验证清单(部署前质量门)

LLM 在 Step 5 必须自检:

- [ ] 所有 POI 有有效坐标(`coord_source != fallback` 或已标核实)
- [ ] 所有链接可达(高德 / 官网 / 预约电话)
- [ ] 移动端预览通过(截图自检)
- [ ] LLM 文案无幻觉 / 无重复(关键事实标源)
- [ ] 路线几何完整(D1 / D2 都有 OSRM 路径)
- [ ] 用户必去点已满足;若排不下,已说明冲突并请用户确认
- [ ] 时段无冲突(用餐 / 开放时间)
- [ ] 目的地提醒完整(≥ 3 项,来自已核验来源)
- [ ] 日期、同行人构成、节奏偏好已确认,或假设已在产物顶部标明
- [ ] 每 Day 有缓冲 + 可执行的 Plan B;车程 / 开放时间 / 用餐时段按当地实际
- [ ] 长文 ≤ 3000 字,POI 描述 ≤ 100 字
- [ ] 攻略长文 + 导航页 + 综合地图 + JSON + KML 全部产出
- [ ] 输出目录在 skill 仓库外,`git status --short` 无运行产物
- [ ] 已脱敏:公开产物无真实住址 / 家庭精确坐标 / 车牌 / 同行人信息

---

_本文件是 trip-plan skill 的 LLM 推理操作手册。代码变更应严格对齐本文件;任何偏离需更新本文件先。_
