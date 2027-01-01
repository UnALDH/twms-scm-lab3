# 变更请求单与影响分析（CR-01）

| 字段 | 内容 |
| --- | --- |
| 变更请求编号 | `CR-TWMS-2027-01`（简称 `CR-01`） |
| 变更标题 | 核心安全/日志/编码缺陷修复与全库文档-源码基线对齐 |
| 提出人 / 实施人 | 赖俊达（`2024414290312`，任务 C 负责人 / 核心技术实施） |
| 提出日期 | 2027-01-01 |
| 基线来源 | `v1.0`（commit `223f815`）→ 目标合并至 `v1.1` / `v1.2` |
| 严重等级 | **高（High）** — 涉及认证状态安全、审计日志失效、导出中文乱码及未授权页面访问 |
| 变更类型 | 纠错性维护（Corrective）+ 规范化对齐（Alignment） |
| 当前状态 | **已实施待合并审计**（工作区 `worktrees/task-c`，分支 `task/c-teaching-task`） |

---

## 1. 变更背景与问题描述

在 `v1.0` 原版基线入库后开展的只读源码审计与文档法医比对中，定位到一批影响系统安全性、可审计性与文档准确性的真实工程缺陷：

1. **教师登录失败日志源拼写错误（高）**：`src/Login.aspx.cs:118` 将事件日志源误写为 `"Glz.Login"`，而管理员登录（`:76`）和系统日志查询页 `pageXtrz.aspx` 下拉筛选值均为 `"Gzl.Login"`，导致教师输错密码的 `FailureAudit` 记录无法在系统日志界面查出。
2. **密码校验前提前写入 Session（高）**：`src/Login.aspx.cs:49-52`（管理员）与 `:99-102`（教师）在比对密码前即向 `Session["login_name"]` 和 `Session["xnd"]` 写入输入值，若恶意用户填写任意账号并输入错误密码，仍会在服务端会话中残留登录名状态。
3. **报表导出字符集冲突（中）**：`src/pageGzlbb.aspx.cs:87-88` 同时设置 `Response.Charset = "GB2312"` 与 `Response.ContentEncoding = System.Text.Encoding.UTF7`，与第 90 行 `UrlEncode(..., Encoding.UTF8)` 矛盾，且 `src/pageGzlbb.aspx` 缺少 `<meta http-equiv="Content-Type" ...>` 声明，导致浏览器或 Excel 打开导出文件时中文易乱码。
4. **5 个弹窗选择页缺少权限校验（高）**：`pageXzbj.aspx.cs`、`pageXzjs.aspx.cs`、`pageXzjxb.aspx.cs`、`pageXzkc.aspx.cs`、`pageXzkcsj.aspx.cs` 的 `Page_Load` 均未调用 `judgeJxms.aspx`，任意未登录访客或教师角色均可直接 URL 访问并读取院系、专业、班级、教师、课程数据（其中 `pageXzjxb.aspx` 甚至可执行 `JXB.AddGXX`/`JXB.AddBX` 写入新教学班）。
5. **文档与物理库/代码严重脱节（高）**：原版 11 份文档中 `GZL-DBD-02` 连封面模块括号都遗漏、`GZL-DDD-02` 实为数据库设计副本，且 17 张英文概念表存在多处拼写错误、伪外键与单位混用，同时缺失 4 视图与 6 存储过程说明。

---

## 2. 变更范围与具体实施内容

### 2.1 源代码最小侵入修复（均保留原 `UTF-8 BOM` 与 `CRLF` 换行，加注 `[CR-01 赖俊达]`）

| 序号 | 配置项文件 | 修改行范围 | 变更前 | 变更后 |
| :---: | --- | :---: | --- | --- |
| 1 | `src/Login.aspx.cs` | 管理员登录 `btnAdmin_ServerClick` | 校验密码前调用 `Session.Add("login_name", ...)` 与 `Session.Add("xnd", ...)` | 移入 `if (user.Dlmm == password)` 校验通过分支内，使用 `Session[...] = ...` 赋值（避免重复键异常） |
| 2 | `src/Login.aspx.cs` | 教师登录 `brnTeacher_ServerClick` | ① 校验密码前提前写入 Session；② `:118` `new MyEventsLog("Glz.Login")` | ① 移入 `if (js.Dlmm == password)` 通过分支内；② 修正为 `new MyEventsLog("Gzl.Login")` |
| 3 | `src/pageGzlbb.aspx.cs` | `Export()` 第 87-96 行 | `Charset="GB2312"` + `Encoding.UTF7` | 统一为 `Charset="UTF-8"` + `Encoding.UTF8`，输出前补充 UTF-8 `<meta>` 头 |
| 4 | `src/pageGzlbb.aspx` | `<head>` 区域 | 缺字符集 `<meta>` 声明 | 补齐 `<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />` |
| 5 | `src/pageXzbj.aspx.cs` | `Page_Load` 入口 | 无权限校验 | 入口执行 `Server.Execute("judgeJxms.aspx");`（覆盖首次加载与 PostBack） |
| 6 | `src/pageXzjs.aspx.cs` | `Page_Load` 入口 | 无权限校验 | 入口执行 `Server.Execute("judgeJxms.aspx");` |
| 7 | `src/pageXzjxb.aspx.cs` | `Page_Load` 入口 | 无权限校验 | 入口执行 `Server.Execute("judgeJxms.aspx");` |
| 8 | `src/pageXzkc.aspx.cs` | `Page_Load` 入口 | 无权限校验 | 入口执行 `Server.Execute("judgeJxms.aspx");` |
| 9 | `src/pageXzkcsj.aspx.cs` | `Page_Load` 入口 | 无权限校验 | 入口执行 `Server.Execute("judgeJxms.aspx");` |

> **说明（为何未改 `brnTeacher_ServerClick` 方法名）**：`Login.aspx` 前台控件事件属性硬绑定为 `onserverclick="brnTeacher_ServerClick"`，为保证最小侵入性避免引入回归风险，保留该方法名并在文档中登记为低优先级代码异味。

### 2.2 文档与配置管理台账联动更新

- `GZL-SRS-02`（教学任务模块需求规格说明书，`v1.0 → v1.1`）：勘误错字图号、扩充 5 个业务页与 5 个弹窗页细则、安全鉴权需求与控制表。
- `GZL-DBD-02`（教学任务模块数据库设计说明书，`v1.0 → v1.1`）：补全封面模块名、区分 6 张核心表与外部基准表、修正拼写与外键/单位缺陷。
- `GZL-DDD-02`（教学任务模块详细设计说明书，`v1.0 → v1.1`）：彻底重构，补充 5 个 BLL 类真实接口签名、页面流程、校验规则与弹窗页鉴权补丁设计。
- `GZL-SCM-02`（`docs/04-配置管理台账/DATA_DICTIONARY.md`，`v1.0 → v1.1`）：完成全库 16 物理表 + 4 视图 + 6 存储过程 ↔ 17 英文概念表完整对照与勘误表。

---

## 3. 影响分析（Impact Analysis）

| 影响维度 | 评估结论 | 说明 |
| --- | --- | --- |
| 任务 A（总体） | 需联动更新 | `GZL-DDD-00` 总体安全与日志章节应引用 `Gzl.Login` 与弹窗统一鉴权规则 |
| 任务 B（系统与基础信息） | 需联动更新 | `pageXtrz` 系统日志模块可正常检索教师登录失败记录；`DATA_DICTIONARY.md` 澄清 `zwb` 无 BLL 类 |
| 任务 C（教学任务，本任务） | 直接变更 | 5 个弹窗选择页全部受 `judgeJxms.aspx` 保护；3 份模块文档升级至 `v1.1` |
| 任务 D（查询与报表） | 需联动更新 | `pageGzlbb` 导出统一为 UTF-8，任务 D 详细设计需同步更新编码说明 |
| 兼容性 / 数据迁移 | 无破坏性变更 | 未修改任何数据库表结构、存储过程签名或 `web.config` |

---

## 4. 未在本次 CR-01 修改、登记为后续改进观察项（Backlog）的真实缺陷

以下问题已通过源码审计证实，为控制本次变更范围不在 `CR-01` 中一并改动，建议在后续迭代立项处理：

1. **高危 — `Encrypt.cs:22-28` 伪加密缺陷与明文/弱密钥**：双层 XOR 循环在偶数字节密钥下等于原文，且以工号作密钥；建议后续替换为加盐哈希（`PBKDF2`/`SHA-256`）。
2. **高危 — 全项目 0 处 `SqlParameter`**：存在 56 处字符串拼接 SQL；建议整体改造为参数化查询。
3. **高危 — 其余业务页 PostBack 鉴权缺口**：`pageGlysz`/`pageXndsz`/`pageYxsz`/`pageZcsz`/`pageAdminPwd`/`pageJxb`/`pageKcrw`/`pageKcsjrw`/`pageSxrw`/`pageBysjrw` 等页面仅在 `if (!IsPostBack)` 内调用 `Server.Execute("judge*.aspx")`，后续可将校验统一上移至 `Page_Load` 首行或基类 `BasePage`。
4. **中危 — `pageBysjrw.aspx.cs` 提示文案 Bug**：第 275 行存在中文左引号 `alert(‘添加失败...')`，导致 JS 语法错误无法弹窗；第 314 行添加成功后误提示 `alert('删除成功')`。
5. **中危 — `pageKcrw.aspx` 与 `pageBysjrw.aspx` 验证控件文案/绑定错误**：`pageKcrw.aspx` 的 `RequiredFieldValidator8` 绑定 `txtKbxn` 却提示“理论学时不可为空”；`pageBysjrw.aspx` 的 `RequiredFieldValidator6` 提示“毕业设计开办学期不可为空”却错绑 `txtJsbh`。
6. **低危 — 编码不统一与目录拼写错误**：`src/` 下仍存 8 个 GBK/GB18030 文件（含 `App_Code` 底层文件）及 `App_Code\DataAccessLayeer\` 拼写错误。

---

## 5. 验证方法与限制说明

- **环境限制（诚实披露）**：本机未安装 SQL Server 运行服务与 `msbuild`/`csc`（.NET Framework 2.0 编译器），因此无法直接启动 IIS 与附加 `.MDF` 执行端到端运行时测试。
- **已执行的静态核验**：
  1. 编码一致性校验：8 个修改文件全部保持 `UTF-8 BOM` + `CRLF`，无中文乱码或混用换行；
  2. 语法与引号配对核查：逐行审查 `git diff`，确认大括号、`if/else` 分支、`Server.Execute` 语句与 HTML `<meta>` 标签闭合完整；
  3. 鉴权覆盖核查：确认全部 5 个 `pageXz*.aspx.cs` 的 `Page_Load` 首行均已执行 `Server.Execute("judgeJxms.aspx");`；
  4. 日志源一致性核查：全局检索 `Glz\.Login` 命中数为 `0`，`Gzl\.Login` 与 `pageXtrz.aspx` 下拉值完全一致。

---

## 6. CCB 评审与签核栏

| 角色 | 姓名（学号） | 评审意见 | 签字/状态 | 日期 |
| --- | --- | --- | --- | --- |
| 变更提出/实施人 | 赖俊达（`2024414290312`） | 已按最小侵入原则完成源码修复与文档对齐 | 已提交工作区 | 2027-01-01 |
| 配置管理负责人（CMO） | 待合并签核 | 核对 diff、编码与关联文档版本号后合入 `develop` | 待审核 | 2027-01-01 |
| 质量/审计验证人 | 独立审计员 | 按第 5 节静态核验项复查 | 待复核 | 2027-01-01 |
