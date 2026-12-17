# LayerBill · 3D 打印阶梯报价指南

**[在面包多购买 LayerBill 1.0 离线版 · ¥19.90](https://mbd.pub/o/bread/YZaZkp9xZg==)**　一次购买，下载 ZIP 后解压，用电脑 Edge 或 Chrome 打开 LayerBill.html。

[爱发电创作主页](https://afdian.com/a/layerbillfdm)

同一份 STL，客户从 1 件改成 10 件，应该给多少折扣？先把每单只发生一次的费用拆出来。

**[在线拖动数量，比较 1 到 50 件的报价](https://layerbill-fdm.snappy-charm-8664.chatgpt.site)**

## 一笔 PLA 桌面支架模拟订单

切片给出每件 68 g、2 小时 15 分钟。每公斤 75 元，光算耗材只要 5.10 元。但把这个数字直接乘个倍数，可能连开机准备和运费都覆盖不了。

| 数量 | 每件分摊准备费与运费 | 未税单价 | 整单报价 | 预计利润 |
|---:|---:|---:|---:|---:|
| 1 | ¥20.00 | ¥51.70 | ¥51.70 | ¥15.51 |
| 5 | ¥4.00 | ¥27.90 | ¥139.50 | ¥42.13 |
| 10 | ¥2.00 | ¥24.90 | ¥249.00 | ¥75.17 |
| 25 | ¥0.80 | ¥23.10 | ¥577.50 | ¥174.26 |
| 50 | ¥0.40 | ¥22.50 | ¥1,125.00 | ¥339.43 |

从 1 件增至 10 件，每件少分摊 18 元。从 10 件再增至 50 件，每件只再省 1.60 元。量越大，单靠分摊固定费用能给的折扣越有限。

## 自己复算

1. 每单准备 20 分钟，时薪 36 元，加运费 8 元，固定费用共 20 元。
2. 每小时机时费 1.80 元，平均用电 0.12 千瓦，电费每度 0.65 元。假设 8% 的尝试需要从头重打，单件材料与机电期望成本约为 (5.10 + 2.25 × (1.80 + 0.12 × 0.65)) ÷ 0.92 ≈ 10.14 元。
3. 每件另加后处理 5 分钟和包装 1.50 元，共 4.50 元。计算时保留中间精度。
4. 手续费占售价 3%，目标利润占售价 30%。用整单成本除以 0.67 再除以数量，单价向上取整到 0.10 元。实际费率和失败损耗请替换为自己的数据。

## 离线版与使用范围

LayerBill 离线完整版可自填切片数据、保存订单、导出内部 CSV 和打印不含成本的客户报价单。中英双语，电脑浏览器使用，售价人民币 19.90 元，需手动输入切片数据，不解析 STL 或 G-code。此仓库仅提供公开算例与教程。

在页面上方选择 **Watch → Custom → Releases** 订阅版本消息。欢迎在 Issues 提交计算疑问，请勿上传客户资料、未公开模型或真实订单。

## English

A worked FDM pricing example for a 68 g PLA stand. Setup and shipping are shared across the order. At 10 units the quote falls to CNY 24.90 per part, versus CNY 51.70 for one. The demo uses fixed assumptions. The offline edition supports editable rates, project files and printable quotes. [Buy the offline edition for CNY 19.90](https://mbd.pub/o/bread/YZaZkp9xZg==).
