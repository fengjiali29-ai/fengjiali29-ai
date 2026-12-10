<div align="center">

# Hi, I'm Jiali Feng 👋

**M.S. in Signal & Information Processing @ Xi'an University of Technology (XAUT)**  
**B.E. in Software Engineering @ Xi'an University of Technology (XAUT)**

Focus: **Frontend Engineering · Test Development (SDET) · Data Visualization & Signal Analytics**

</div>

---

### 关于我 / About Me

- 🎓 本科毕业于**西安理工大学 软件工程专业**，现就读于**西安理工大学 信号与信息处理专业**（硕士）
- 💻 关注**前端工程化与性能优化**、**自动化测试与质量保障（QA / SDET）**，以及工业/新能源领域的**时序数据可视化分析**
- 🧭 求职方向：**测试开发工程师（测开） / 前端开发工程师 / 全栈与效能工具开发**

---

### 核心技术栈 / Tech Stack

| 方向 | 技术与工具 |
| :--- | :--- |
| **前端开发** | TypeScript · JavaScript (ES6+) · Vue 3 · Vite · HTML5 / CSS3 · ECharts · Web Worker |
| **测试开发 / QA** | Vitest · Playwright (E2E) · Python · Pytest · 数据质量审计 · GitHub Actions CI/CD |
| **数据处理与信号分析** | Python (NumPy / Pandas) · 时序滤波 · FFT 频谱分析 · 异常检测 · LTTB 降采样 |

---

### 精选原创项目 / Featured Projects

#### 1. [EV Signal Workbench](https://github.com/fengjiali29-ai/ev-signal-workbench) — 动力电池健康与高密度时序信号分析工作台 · [在线演示 (Live Demo)](https://fengjiali29-ai.github.io/ev-signal-workbench/)
- **技术栈**：`Vue 3` · `TypeScript` · `ECharts` · `Web Worker` · `Vitest` · `Playwright` · `GitHub Actions`
- **核心亮点**：
  - 针对新能源汽车电池（SOH/充放电）10 万级采样波形，在浏览器端实现 **LTTB 视觉保真降采样**（压缩 98%+ 点数）与 **Web Worker 离屏信号计算**（$O(N)$ 移动平均滤波、Hann 窗 Radix-2 FFT 频谱、残差 Z-Score 异常检测）；
  - 内置 **CSV 数据质量审计（QA Audit）**（自动识别 BOM、缺失值、列截断、时间戳乱序并生成评分报告）；
  - 配套 Vitest 单元测试 + Playwright E2E 自动化测试 + GitHub Pages 自动部署。

#### 2. [Hot100 ACM Studio](https://github.com/fengjiali29-ai/hot100-acm-studio) — 浏览器端 ACM 模式刷题与沙箱判题工作台 · [在线演示 (Live Demo)](https://fengjiali29-ai.github.io/hot100-acm-studio/)
- **技术栈**：`Vue 3` · `TypeScript` · `Web Worker Sandbox` · `Vitest` · `GitHub Actions`
- **核心亮点**：
  - 面向校招笔试 ACM 标准输入输出模式，设计 **Blob Web Worker 隔离判题沙箱**，支持 `AC / WA / RE / TLE` 判题与死循环硬超时终止；
  - 支持自定义 `stdin` 调试、期望/实际输出 Diff、本地进度与笔记持久化（JSON 导入/导出）以及 Vitest 全量题库自动校验。

---

### GitHub 活跃概览

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=fengjiali29-ai&show_icons=true&hide_border=true&bg_color=00000000" alt="GitHub Stats" height="150" />
</p>
