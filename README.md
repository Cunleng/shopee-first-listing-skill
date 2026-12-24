# Shopee First · 马来西亚三平台汽配上架 Skill

从仓库实发清单开始，准备 Shopee MY 新品，逐个规格关联 SiteGiant 库存，再分别复制到 TikTok Shop MY 和 Lazada MY。适合 Cooling Coil、Jimat Set 和单件配件。团队用中文核对，顾客文案默认英文。

**第一次使用只需复制下面两句话。** 先安装，再做离线练习。没有店铺账号也可以练习。

## 1　安装到 Codex

把这一句发给有 Skill Installer 的 Codex。链接固定到本次已测试的版本，便于同事使用相同文件。

```text
请用 $skill-installer 从 https://github.com/Cunleng/shopee-first-listing-skill/tree/c973f882ceb36a7ad90d4fe7604037191136076d/skills/shopee-first-listing 安装 shopee-first-listing。只安装这个 Skill，已有同名版本先比较，不覆盖其他技能。
```

安装后开始新对话。找不到技能时，重启 Codex 再试。若公司电脑由管理员管理，沿用本机的安装审批流程。

**手动安装**　[下载完整 ZIP](https://github.com/Cunleng/shopee-first-listing-skill/archive/refs/heads/main.zip)，解压后把 `skills/shopee-first-listing` 整个文件夹复制到选定项目的 `.agents/skills/`。打开该项目，确认入口是 `.agents/skills/shopee-first-listing/SKILL.md`。只选一种安装方式，保留原技能和本地改动。更新时先比较差异和备份，再替换确认过的版本。

## 2　首次练习

```text
使用 $shopee-first-listing 完成内置练习 A 和 B。只在对话内给出差异、能继续的步骤及必须停下的位置，不连接任何公司系统。
```

<details>
<summary>展开核对练习答案</summary>

- A　两个库存档的干燥器编码不同。封面写成滤芯，需要更正。螺丝分两行，合计两颗一致。单件可继续查重，整条商品尚不能建稿。
- B　TikTok 仍在审核，搜索框文字不代表车型已选。Lazada 重开后适配为空，不能试按可能发布的 Update。包裹依 W / L / H 应为 29 / 43 / 18 cm。

仅练习用的虚构资料不能带入真实商品。

</details>

## 3　开始自己的商品

在**私有工作目录**给 Codex 已有的实拍、配套资料或商品清单。无需先填完表格。以下指令可以分别使用，按本次要做到的阶段选择。

**先查配套**

```text
使用 $shopee-first-listing 核对我提供的车型、系统、配套和旧商品。先只读检查 AutoCount 与 SiteGiant，列出差异、缺图和最少待确认项，不改资料。
```

**只做 Shopee 草稿**

```text
使用 $shopee-first-listing，按本次已核准的清单和图片，在指定 Shopee MY 主店只存新品 Draft。核实每款 Set 描述图和 Instant Delivery，重开后给我逐规格结果。不要转下架或发布。
```

**手动发布后续办**

```text
使用 $shopee-first-listing，从我指定的已发布 Shopee 商品继续。只关联本次清单中核对通过且尚未绑定的既有库存。双向核实后，分别复制到指定的 TikTok MY 和 Lazada MY，只存草稿并重开检查。不整店回传，不发布。
```

最后一条指令会授权实际库存关联和创建目标草稿。仅想核查时用第一条。要发布时，另行指明获准的站点、商品及版本。

## 00–10 流程

| 阶段 | 主要动作 | 审核证据 |
| --- | --- | --- |
| 00–02 | 锁定车型、系统与选项，逐件对照实发清单、Package 和 Kit，查旧品及队列 | [配套查重](skills/shopee-first-listing/references/inventory.md) · 编码、基本单位、用量、赠品、重复风险 |
| 03 | 核对同款实拍、包装贴纸、Set 和 Only 图，沿用店铺英文风格 | [图片与文案](skills/shopee-first-listing/references/content.md) · 一行规格对应一张选项图 |
| 04–05 | 在 Shopee Seller Centre 存草稿，按授权首发 | [Shopee 操作](skills/shopee-first-listing/references/channels.md) · 草稿 ID、图片、配送、售价、包裹、实际状态 |
| 06 | 在 SiteGiant 逐规格 Inventory Linking | 商品端的 Link with inventory 和库存端的 Associated Products |
| 07–08 | 从 Shopee 分别 Copy Listing，按目标店核对适配和必填属性 | TikTok 的 Compatible brands 与 Model，Lazada 的 Make 与 Compatible Car Model |
| 09–10 | 各店独立重开，区分同步回执和实际状态，保留异常 | [核对及交接表](skills/shopee-first-listing/assets/run-sheet.md) · 链接、时间、未做事项与下一步 |

## 使用条件与隐私

- 这是给 Codex 的操作说明和核对模板，安装本身不会操作店铺。实操需要你有权访问的后台、可用的浏览器或电脑操作工具、正确账套与店铺，且在本次授权范围内。缺少访问时只交付可核对的部分。
- 仓库不含真实商品数据、登录信息、品牌素材、定时任务或后台执行程序。平台按钮和必填项会变化，按当前页面核实。不要用真实订单、店铺截图或密钥提交公开 Issue。
- 空白 [规格 CSV](skills/shopee-first-listing/assets/variations.csv) 和 [配件 CSV](skills/shopee-first-listing/assets/components.csv) 供私下核对。复制到私有目录，导入表格时把编码列设为文本。不要上传到本仓库，也不要用它们替代平台的导入模板。

[查看技能入口](skills/shopee-first-listing/SKILL.md) · [离线练习](skills/shopee-first-listing/references/practice.md) · [Codex 官方技能说明](https://developers.openai.com/codex/skills/) · [MIT License](LICENSE)

*English summary.* This Codex skill guides automotive sellers through parts verification, Shopee MY drafts, inventory linking in SiteGiant, and separate TikTok Shop and Lazada drafts. Run the offline exercise before connecting any store. Each write requires authorization for that action and scope.
