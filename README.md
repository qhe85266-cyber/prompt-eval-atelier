# 提示词评测工坊 · A/B 对照评审

同一份材料换两种提示词，哪一版更适合交付？从七个固定案例入手，对照输出，分别检查清晰度、依据性和合规性。

[使用说明](使用说明书.md) · [源码](src/) · [本地运行](#本地运行)

![提示词评测总览展示七个案例、两套方案的通过数和分项评分](.github/preview.png)

## 试一遍

1. 在总览查看 A、B 两套方案的通过数，打开「退款越权」案例。
2. 对照原文和两份输出，调整一项评分，查看规则建议如何变化。也可以保留不同的人工判断，并写下理由。
3. 回到总览，点「导出报告」和「下载 Markdown」，查看最终结论与评审记录。

案例输出是预先写好的文本，评分结果只适用于这组样例。页面不会调用模型。修改保存在当前浏览器，可以恢复到初始状态。

## 本地运行

推荐 Node.js 22.16 或更高版本。

```sh
git clone https://github.com/qhe85266-cyber/prompt-eval-atelier.git
cd prompt-eval-atelier
npm ci
npm run dev
```

打开终端显示的本地地址。`npm run build` 会依次完成类型检查、七个案例的规则自检和生产构建。 构建完成后可用 `npm run preview` 本地预览。

## 评测规则

[案例数据](src/data/cases.ts)保存两种提示词、固定输出与初始分数。[判定规则](src/lib/verdict.ts)给出建议，[报告模块](src/lib/report.ts)把实际分数与人工决策写入 Markdown。

项目使用 React、TypeScript 和 Vite 构建，采用 [MIT 许可](LICENSE)。
