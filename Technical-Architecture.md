# 带薪摸鱼·时间变现仪表盘 - 技术架构

## 1. 架构设计

```mermaid
flowchart TD
    subgraph 浏览器层
        A[单页 HTML 文件]
        B[内联 CSS 样式]
        C[内联 JavaScript 逻辑]
    end
    subgraph 数据层
        D[LocalStorage]
    end
    A --> B
    A --> C
    C --> D
```

## 2. 技术选型

- **前端**：纯静态 HTML5 + CSS3 + JavaScript（ES6+），无外部框架
- **构建工具**：无需构建工具，直接以单个 `.html` 文件交付
- **后端**：无
- **数据库**：无，使用浏览器 LocalStorage 持久化用户设置与历史数据
- **外部依赖**：无 CDN、无外部图片，全部资源内联

## 3. 页面路由

| 路径/状态 | 说明 |
|-----------|------|
| 主仪表盘 | 默认显示的收益计算界面 |
| 设置面板 | 通过模态框覆盖在主界面上 |
| 伪装皮肤 | 通过切换全屏遮罩层显示 Excel 风格待办界面 |

## 4. 数据模型

### 4.1 LocalStorage 结构

```json
{
  "hourlyRate": 45.00,
  "startTime": "09:00",
  "endTime": "18:00",
  "deductLunch": true,
  "lunchDuration": 60,
  "dailyGoal": 500,
  "firstVisit": false,
  "monthlyTotal": 12345.67,
  "yearlyTotal": 98765.43,
  "records": {
    "2026-07": 12345.67,
    "2026": 98765.43
  },
  "savedDate": "2026-07-08"
}
```

### 4.2 运行时数据结构

| 字段 | 类型 | 说明 |
|------|------|------|
| `todayEarned` | number | 今日已赚金额，运行时计算 |
| `workSeconds` | number | 今日已工作秒数 |
| `lastMilestone` | number | 上一次触发金币特效的整数里程碑 |
| `isBossMode` | boolean | 是否处于伪装模式 |
| `isWorking` | boolean | 当前是否处于计薪时段 |

## 5. 核心算法

### 5.1 每秒收益

```
每秒收益 = 时薪 / 3600
```

### 5.2 今日已赚计算

以当前时间戳为基准，从今日上班时间开始累计工作秒数，扣除午休时段（若启用），乘以每秒收益：

```
今日已赚 = 已工作秒数 × (时薪 / 3600)
```

### 5.3 时间校准

使用 `performance.now()` 记录每次 tick 的实际经过时间，配合 `Date.now()` 做绝对时间校准，避免浏览器后台冻结导致计时偏差。

## 6. 性能约束

- 页面总大小控制在 200KB 以内
- 动画优先使用 CSS transforms 和 opacity，确保 60fps
- 金币粒子使用 DOM 元素池复用，避免频繁创建销毁
- `setInterval` 间隔 200ms，结合时间戳差值计算，保证精度同时降低 CPU 占用

## 7. 兼容性

- Chrome / Edge / Firefox 现代浏览器
- 适配 1920×1080 与 1366×768 分辨率
- 支持键盘快捷键 Ctrl+Shift+H
- 支持双击页面空白区域触发老板键
