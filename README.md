# Wealth Advisor - 理财经理投顾系统

> 为银行/券商/独立财富机构的理财经理提供专业投顾工具。Excel 批量导入导出。

## 解决什么问题？

| 现状 | 用 Wealth Advisor |
|------|-----------------|
| 客户太多跟不过来 | 持仓穿透 + 分层管理 |
| 数据整理太慢 | Excel 批量导入 |
| 不知道风险在哪 | 5层诊断 + 业绩归因 |
| 想给客户看出配置 | 智能建议 + 报告导出 |

## 核心功能

| 功能 | 说明 |
|------|------|
| 客户管理 | CRUD + Excel 批量导入 |
| 持仓穿透 | 深度分析持仓 |
| 业绩归因 | 收益来源分析 |
| 配置建议 | 智能资产配置 |
| 报告导出 | Markdown 格式 |

## 快速开始

Excel 模板见 excel-templates/ 目录。开发：cd backend && npm install && npm run dev

## 触发词映射

| 用户说 | 调用 |
|--------|------|
| "导入客户" | ClientService.import() |
| "持仓诊断" | HoldingService + DiagnosisService |
| "业绩归因" | ReportService |
| "配置建议" | FundAllocator |
| "流失预警" | viral_growth（见 investment-buddy-pet） |

## FAQ

Q：需要付费数据源吗？A：不需要，基于 Excel 数据。

## ⚠️ 免责声明

本系统仅供辅助参考，不构成投资建议。

*版本：v2.0 | MIT*
