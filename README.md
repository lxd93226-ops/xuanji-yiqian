# 玄机一签 · 玄学测算与运势分享（网页应用 v1）

移动端优先的玄学测算 Web App。依据《玄学测算与运势分享小程序/网页开发需求文档》落地，
采用**纯前端 SPA + 客户端规则引擎**架构：零后端即可运行，引擎层按前后端分离组织，可无缝迁移到 Node/FastAPI 后端。

## 一、如何运行

无需构建步骤，任意静态服务器即可：

```bash
# 方式 1：Node
node -e "const http=require('http'),fs=require('fs'),path=require('path');const root=__dirname;const mime={'.html':'text/html','.js':'text/javascript','.css':'text/css'};http.createServer((q,r)=>{let p=decodeURIComponent(q.url.split('?')[0]);if(p==='/')p='/index.html';const f=path.join(root,p);if(!f.startsWith(root)||!fs.existsSync(f)){r.writeHead(404);r.end();return;}r.writeHead(200,{'Content-Type':(mime[path.extname(f)]||'application/octet-stream')+'; charset=utf-8'});fs.createReadStream(f).pipe(r);}).listen(8790,()=>console.log('http://localhost:8790'));"

# 方式 2：Python
python3 -m http.server 8790
```

> 注意：使用了 ES Modules，必须通过 http(s) 访问（不能直接双击 file://）。

## 二、目录结构

```
xuanxue-app/
├── index.html          # SPA 外壳（顶栏 / 内容区 / 底部 TabBar）
├── css/style.css       # 新中式·深色玄学主题（墨黑/暗金/朱砂红/米白）
└── js/
    ├── data.js         # 数据层：64卦库 / 干支五行 / 十神 / 星座 / 文案模板（全原创白话）
    ├── engines.js      # 引擎层：六爻·八字·月运·画像·卦象解释 五大引擎
    ├── store.js        # 历史记录（8 类）+ 隐私删除（localStorage 模拟 DB）
    ├── poster.js       # Canvas 分享海报（古风/国潮/星盘/简约/深色玄学 5 模板）
    └── app.js          # 路由 + 页面渲染 + 表单校验 + 分享
```

## 三、已实现功能（对照需求验收标准）

| 模块 | 状态 | 说明 |
|------|------|------|
| 六爻·铜钱起卦 | ✅ | 6爻×3铜钱→老阳/老阴/少阳/少阴换算，纳甲世应六亲，本卦/变卦/动爻 |
| 六爻·数字起卦 | ✅ | 上卦·下卦·动爻三数字成卦 |
| 六爻结果页 | ✅ | 卦象图、用神/世应/动爻/变卦分析、白话建议、可展开推导 |
| 八字·出生信息排盘 | ✅ | 干支历转换（节气/真太阳时近似），五行/十神/藏干/身强弱/格局/用神 |
| 八字·四柱直接录入 | ✅ | 已知四柱时结果精准 |
| 八字运势分析 | ✅ | 过去/现在/未来 + 事业·健康·工作·感情·财运，含完整推导 |
| 月运分析 | ✅ | 日柱天干→7维度（含单身/有伴侣分栏） |
| 人物画像 | ✅ | 普通/进阶/精通三通道，精通支持太阳/月亮/上升星座 |
| 六爻卦象解释 | ✅ | 64卦搜索/下拉 + 事项（事业/感情/工作/寻物） |
| 历史记录 | ✅ | 8 类记录保存/查看/删除 |
| 分享海报 | ✅ | Canvas 5 模板，含免责声明 + 二维码占位 |
| 个人中心/隐私 | ✅ | 数据删除、用户协议、隐私政策、免责声明 |
| 合规风控 | ✅ | 绝对化用语过滤 + 全局免责声明（健康/财运/感情不绝对化） |

## 四、算法准确性（已验证）

- **六爻**：以「两正一反=少阳静、三正=老阳动…」换算，京房八宫定世应，纳甲定地支六亲。
  示例 doc 17.1 → 本卦水火既济 / 变卦风雷益 / 动爻三爻·上爻（世应六亲全部正确）。
- **八字**：日柱以儒略日锚定（2000-01-07=甲子，已校验）；月柱五虎遁、时柱五鼠遁。
  示例 1995-08-15 午时 → 乙亥·甲申·戊寅·戊午（与万年历一致）。

## 五、v1 范围与后续

**本版聚焦"可运行的网页前端 + 五大计算引擎"**。以下为需求文档中标注的后续精细化项：

- 八字节气、真太阳时、起运的精算（v1 为基础近似，已在 UI 标注；可改"四柱直接录入"获精准结果）
- 管理后台（理论规则/文案模板/卦象库的可视化管理）
- 真实后端服务 + MySQL/PostgreSQL + Redis + 对象存储（接口契约见下）

## 六、迁移到后端的接口契约

各引擎导出函数即为 API 实现，迁移时把函数体换成 fetch 即可，契约不变：

| 前端函数 | 对应 API（需求第 17 章） |
|----------|--------------------------|
| `liuyao.coin()` | `POST /api/liuyao/coin` |
| `liuyao.number()` | `POST /api/liuyao/number` |
| `bazi.chart()` | `POST /api/bazi/chart` |
| `bazi.luck()` | `POST /api/bazi/luck-analysis` |
| `monthly.analyze()` | `POST /api/monthly-luck/analyze` |
| `portrait.analyze()` | `POST /api/portrait/analyze` |
| `hexagram.explain()` | `POST /api/hexagram/explain` |

`store.js` 的 8 类记录结构对齐需求第 16 章的 SQL 建表（users / liuyao_records / bazi_records / …）。

## 七、版权与合规

理论内容（《增删卜易》《子平真诠》《滴天髓》等）仅作**规则参考**，
所有卦义、性格、运势文案均为**原创白话表达**，不含任何书籍原文摘录。
全站测算结果仅供娱乐与参考，不构成医疗/法律/投资/心理咨询等专业建议。
