# 数据字典（Data Dictionary）— v1.1 受控修订版

| 配置管理属性 | 内容 |
| --- | --- |
| 配置项编号 | `GZL-SCM-02` |
| 当前版本 | `v1.1`（自 `v1.0` 初版升级） |
| 所属阶段 | 阶段 1/2 勘误与 CR-01 对齐 |
| 责任人 | 赖俊达（`2024414290312`，任务 C 负责人 / 核心技术实施） |
| 核验依据 | `src/` 全部 14 个 BLL 类 + 32 个页面代码 + `DataBase/Gzl_Data.MDF` 只读字节特征 + 原版 `GZL-DBD-00` 全部 20 张表 |
| 最后更新日期 | 2027-01-01 |

> **说明**：本文件是教学工作量管理系统的跨模块权威数据字典。原版设计文档使用英文概念表名（共 17 张表），而实际源码与 `Gzl_Data.MDF` 使用中文拼音缩写表名（共 16 张物理表 + 4 个视图 + 6 个存储过程）。下文给出逐表逐字段的精确对照、主外键关系与原版设计缺陷勘误结果。因当前主机未安装 SQL Server 运行实例，`Gzl_Data.MDF` 字段线索全部来源于源码静态审计与 MDF 文件 UTF-16LE 标识符只读扫描，不虚构任何未在代码或文档中出现的列。

---

## 1. 文档英文概念表 ↔ 物理库表总对照（17 张文档表 vs 16 张物理表）

| 文档表序 | 原文中文表题 | 原文英文表名（含勘误） | 实际物理表名 | 对应 BLL 类 | 归属模块 | 映射状态与核心差异 |
| :---: | --- | --- | --- | --- | --- | --- |
| T01 | 表2-1 数据表清单 | *(目录索引)* | — | — | 总体 | 目录中 `Department`/`T_class` 与正文 `departmernt`/`T_Clacss` 自相矛盾 |
| T02 | 表2-2 操作员表 | `operator` | `czyb` | `user.cs` (`User`) | 任务 B（系统管理） | 物理表多 `yxmc` 查询关联，文档缺操作员姓名字段 |
| T03 | 表2-3 院系表 | `departmernt` → **`Department`** | `yxb` | `YX.cs` | 任务 B（系统管理） | 原文表名拼写错误（多出 `r`）；字段基本一致 |
| T04 | 表2-4 职称表 | `P_title` | `zcb` | `ZC.cs` | 任务 B（系统管理） | 一一对应（`Bzgzl` 对应 `standard`） |
| T05 | 表2-5 职务表 | `Duty` | `zwb` | **无 BLL 类** | 任务 B（外部基准） | `JS.cs` 与 `pageJsxx.aspx.cs` 直接关联引用；MDF 命中 `zwb`/`zwbh`/`zwlx`/`bzgzlbfb` |
| T06 | 表2-6 教师表 | `Teacher` | `jsb` | `JS.cs` | 任务 B（基本信息） | 原文 `on` 为 SQL 保留字，物理表用 `Zzzt`（在职状态） |
| T07 | 表2-7 专业表 | `Major` | `zyb` | `ZY.cs` | 任务 B（基本信息） | 一一对应 |
| T08 | 表2-8 班级表 | `Class` | `bjb` | `BJ.cs` | 任务 B（基本信息） | 物理表合并年级与班别为 `Bjmc` 字段 |
| T09 | 表2-9 教学班表 | `T_Clacss` → **`T_Class`** | `jxbb` | `JXB.cs` | **任务 C（核心表）** | 原文表名拼写错误；物理表**无 `CS_id` 列**，教学班跨课程复用 |
| T10 | 表2-10 班级教学班关系表 | `CT_relation` | `bj_jxb_gxb` | `JXB.cs` | **任务 C（核心表）** | 一一对应，维护合班必修教学班与行政班多对多关系 |
| T11 | 表2-11 课程表 | `Course` | `kcb` | `KC.cs` | 任务 B（基本信息） | 原文 `CS_typy` → **`CS_type`** 拼写错误 |
| T12 | 表2-12 开课表 | `G_course` *(原 `Tab.4-14`)* | **物理库无对应表** | 无 | 差异项 | 学年/学期/理论与实验学时直接下沉并入 `js_kc_gxb` |
| T13 | 表2-13 教师课程关系表 | `TC_relation` | `js_kc_gxb` | `KCRW.cs` | **任务 C（核心表）** | 物理表含 `kcbh/kbxn/kbxq/llxs/lldxs/syxs/sydxs`，文档缺 `lldxs` 与学期字段 |
| T14 | 表2-14 课程设计表 | `C_design` *(原 `Tab.4-16`)* | `kcsjb` | `KCSJ.cs` | 任务 B（基本信息） | 物理表含 `Kcsjzs`（周数）和 `Yxbz`（有效标志），由 `pageKcxx` 一并维护 |
| T15 | 表2-15 课程设计关系表 | `C_D_relation` *(原 `Tab.4-17`)* | `js_kcsj_gxb` | `KCSJRW.cs` | **任务 C（核心表）** | 原文 `C_D_id` 漏标外键；`C_D_weak` → **`C_D_week`**；物理表含 `jsbh/kbxn/kbxq` |
| T16 | 表2-16 实习表 | `Practice` | `sxb` | `SXRW.cs` | **任务 C（核心表）** | 原文 `P_weak` → **`P_week`**，周数/天数混用无单位；物理表字段为 `sxzsts` |
| T17 | 表2-17 毕业设计表 | `G_project` *(原 `Tabl.2-17`)* | `bysjb` | `BYSJ.cs` | **任务 C（核心表）** | 原文 `GP_weak` → **`GP_week`**，缺课题名称字段；物理表亦无课题名字段 |
| T18 | 表2-18 学年度表 | `A_year` | `xndb` | `XND.cs` | 任务 B（系统管理） | 一一对应；**不存在独立“学期表”父表** |

---

## 2. 逐表字段级对照明细（全部 16 张物理表）

### 2.1 任务 C 核心表（教学任务模块，6 张）

#### (1) `jxbb` — 教学班表（文档 `T_Class`，原误拼 `T_Clacss`）

| 物理字段 | 源码读写/属性 (`JXB.cs`) | 文档对应字段 | 类型/约束（原文档参考） | 说明与核验备注 |
| --- | --- | --- | --- | --- |
| `jxbbh` | `Jxbbh` (PK) | `TC_id` | `char(16)` NOT NULL, PK | 编码规则：`bx`/`gx`/`xx` 前缀 + `yyyyMMddHHmmss` 时间戳 |
| `jxbmc` | `Jxbmc` | `TC_name` | `varchar(100)` NULL | 必修合班为 `班级1\|班级2\|...` 拼接；公选/限选为 `类型名+序号` |
| `jxbzrs` | `Jxbzrs` (`Convert.ToInt32`) | `TC_amount` | `int` NULL | 教学班总人数；必修合班由所选班级 `Bjrs` 自动累加 |
| *(物理表无)* | — | `CS_id` | `char(10)` FK | **结构差异**：文档设计绑定课程，源码实现解耦为可跨课程复用 |

#### (2) `bj_jxb_gxb` — 班级教学班关系表（文档 `CT_relation`）

| 物理字段 | 源码读写 (`JXB.cs`) | 文档对应字段 | 类型/约束（原文档参考） | 说明与核验备注 |
| --- | --- | --- | --- | --- |
| `jxbbh` | `AddBX` / `DeleteBJ` / `LoadDataGX` | `TC_id` | `char(16)` NOT NULL, PK/FK | 引用 `jxbb(jxbbh)` |
| `bjbh` | `AddBX` / `LoadDataGX` | `C_id` | `char(12)` NOT NULL, PK/FK | 引用 `bjb(Bjbh)`；仅 `bx`（必修合班）写入本表 |

#### (3) `js_kc_gxb` — 教师课程关系/课程任务表（文档 `TC_relation` + 原 `G_course` 下沉字段）

| 物理字段 | 源码读写/属性 (`KCRW.cs`) | 文档对应字段 | 类型/约束（原文档参考） | 说明与核验备注 |
| --- | --- | --- | --- | --- |
| `jsbh` | `Jsbh` (PK/FK) | `T_id` | `char(4)` NOT NULL, PK/FK | 引用 `jsb(Jsbh)` |
| `kcbh` | `Kcbh` (PK/FK) | `CS_id` *(原 `G_course`)* | `char(10)` NOT NULL, PK/FK | 引用 `kcb(Kcbh)` |
| `jxbbh` | `Jxbbh` (PK/FK) | `TC_id` | `char(16)` NOT NULL, PK/FK | 引用 `jxbb(jxbbh)` |
| `kbxn` | `Kbxn` (PK/FK) | `S_year` *(原 `G_course`)* | `char(9)` NOT NULL | 开办学年（如 `2006-2007`），源自 `Session["xnd"]` |
| `kbxq` | `Kbxq` (PK) | `term` *(原误写 `team`)* | `char(1)` NOT NULL | 开办学期，页面下拉固定取值 `1` / `2` |
| `llxs` | `Llxs` (`int`) | `C_hour` *(原 `G_course`)* | `int` NULL | 理论学时（整数校验） |
| `lldxs` | `Lldxs` (`double`) | `C_coefficient` | `decimal(5,3)` NULL | 理论课当量系数（`KCRW.LoadData` 读取；`pageKcrw.aspx` 未开放直接输入） |
| `syxs` | `Syxs` (`int`) | `E_hour` *(原 `G_course`)* | `int` NULL | 实验学时（整数校验） |
| `sydxs` | `Sydxs` (`double`) | `E_coefficient` | `decimal(2,1)` NULL | 实验系数，`pageKcrw.aspx` `RangeValidator1` 限定 `0.8 ~ 1.6` |
| *(派生/视图计算)* | — | `S_hour` | `decimal(8,2)` NULL | 标准学时由 `viewKcrw` 及存储过程计算输出 |

#### (4) `js_kcsj_gxb` — 教师课程设计任务关系表（文档 `C_D_relation`）

| 物理字段 | 源码读写/属性 (`KCSJRW.cs`) | 文档对应字段 | 类型/约束（原文档参考） | 说明与核验备注 |
| --- | --- | --- | --- | --- |
| `jsbh` | `Jsbh` (PK/FK) | *(文档漏设)* | `char(4)` NOT NULL, PK/FK | 引用 `jsb(Jsbh)` |
| `kcsjbh` | `Kcsjbh` (PK/FK) | `C_D_id` | `char(12)` NOT NULL, PK/FK | **勘误**：原文档将 `C_D_id` 误标为 `外键=No`，应为 `Yes` 引用 `kcsjb` |
| `jxbbh` | `Jxbbh` (PK/FK) | `TC_id` | `char(16)` NOT NULL, PK/FK | 引用 `jxbb(jxbbh)` |
| `kbxn` | `Kbxn` (PK) | *(文档漏设)* | `char(9)` NOT NULL | 开办学年 |
| `kbxq` | `Kbxq` (PK) | *(文档漏设)* | `char(1)` NOT NULL | 开办学期（`1` / `2`） |
| *(在 `kcsjb` 中维护)* | — | `C_D_week` *(原误写 `C_D_weak`)* | `decimal(3,1)` NOT NULL | 物理库中周数存放于 `kcsjb.Kcsjzs` |

#### (5) `sxb` — 实习任务表（文档 `Practice`）

| 物理字段 | 源码读写/属性 (`SXRW.cs`) | 文档对应字段 | 类型/约束（原文档参考） | 说明与核验备注 |
| --- | --- | --- | --- | --- |
| `jsbh` | `Jsbh` (PK/FK) | `T_id` | `char(4)` NOT NULL, PK/FK | 引用 `jsb(Jsbh)` |
| `bjbh` | `Bjbh` (PK/FK) | `C_id` | `char(12)` NOT NULL, PK/FK | 引用 `bjb(Bjbh)`（按行政班安排，不走教学班） |
| `yxbh` | `Yxbh` (FK) | `D_id` | `char(2)` NOT NULL, FK | 开办院系编号，引用 `yxb(Yxbh)` |
| `sxmc` | `Sxmc` | `P_name` | `varchar(50)` NOT NULL | 实习名称 |
| `sxlx` | `Sxlx` (PK) | `P_type` | `varchar(16)` NOT NULL | 枚举：`本市实习` / `外市实习` / `分散实习` |
| `sxzsts` | `Sxzsts` (`double`) | `P_week` *(原误写 `P_weak`)* | `decimal(3,1)` NOT NULL | **勘误**：原表注明“实习周数/天数”却无单位字段；建议增加 `unit` 标识或统一换算为周/天口径 |
| `kbxn` | `Kbxn` (PK) | `S_year` | `char(9)` NOT NULL | 开办学年 |
| `kbxq` | `Kbxq` (PK) | `term` *(原误写 `team`)* | `char(1)` NOT NULL | 开办学期（`1` / `2`） |

#### (6) `bysjb` — 毕业设计任务表（文档 `G_project`）

| 物理字段 | 源码读写/属性 (`BYSJ.cs`) | 文档对应字段 | 类型/约束（原文档参考） | 说明与核验备注 |
| --- | --- | --- | --- | --- |
| `jsbh` | `Jsbh` (PK/FK) | `T_id` | `char(4)` NOT NULL, PK/FK | 引用 `jsb(Jsbh)` |
| `yxbh` | `Yxbh` (FK) | `D_id` | `char(2)` NOT NULL, FK | 开办院系编号，引用 `yxb(Yxbh)` |
| `bysjlx` | `Bysjlx` (PK) | `GP_type` | `varchar(8)` NOT NULL | 枚举：`本科工科` / `本科文科` / `专科工科` / `专科文科` |
| `bysjzs` | `Bysjzs` (`double`) | `GP_week` *(原误写 `GP_weak`)* | `decimal(3,1)` NOT NULL | 毕业设计周数 |
| `cjrs` | `Cjrs` (`int`) | `amount` | `int` NOT NULL | 参加人数（整数校验） |
| `kbxn` | `Kbxn` (PK) | `S_year` | `char(9)` NOT NULL | 开办学年 |
| `kbxq` | `Kbxq` (PK) | `term` *(原误写 `team`)* | `char(1)` NOT NULL | 开办学期（`1` / `2`） |
| *(缺失说明)* | — | *(未设课题名称)* | — | **勘误**：原表与物理表均未保存课题名称/题目明细，若按个人课题核对需在后续版本扩展 |

---

### 2.2 外部基准引用表（任务 B：系统管理与基本信息模块，10 张）

| 物理表名 | BLL 类 | 源码已验证核心字段 | 文档英文表 | 关键勘误说明 |
| --- | --- | --- | --- | --- |
| `czyb` | `user.cs` (`User`) | `czy`, `dlmm`, `qx`, `yxmc` (`yxbh` 写入) | `operator` | 原文档缺操作员姓名字段；“登陆密码”应为“登录密码” |
| `yxb` | `YX.cs` | `Yxbh`, `Yxmc`, `Yxbz` | `Department` *(原 `departmernt`)* | 原表题多出字母 `r`；`Yxbz=1` 表示有效院系 |
| `zcb` | `ZC.cs` | `Zcbh`, `Zcmc`, `Zclx`, `Bzgzl` | `P_title` | `Bzgzl` 为职称标准工作量（整数） |
| `zwb` | **无 BLL 类** | `zwbh`, `zwlx`, `bzgzlbfb` *(MDF 命中)* | `Duty` | `JS.cs` 与 `pageJsxx.aspx.cs` 直接 JOIN/写入 `zwbh`；缺独立维护页 |
| `xndb` | `XND.cs` | `Xnd`, `Mrxn` | `A_year` | `Mrxn=1` 标识当前默认学年，供登录写入 `Session["xnd"]` |
| `jsb` | `JS.cs` | `Jsbh`, `Jsxm`, `Jsxb`, `Yxmc`/`yxbh`, `Zcmc`/`zcbh`, `Zwlx`/`zwbh`, `Dlmm`, `Zzzt` | `Teacher` | 原文档 `on` 为 SQL 保留字，建议改 `is_on_duty` 或方括号转义；`Zzzt=1` 仅在职教师可选 |
| `zyb` | `ZY.cs` | `Zybh`, `Zymc`, `Zylx`, `Yxbz` | `Major` | `pageXzjxb`/`pageXzbj` 按 `Zybh` 前缀匹配院系（需与编码规则一致） |
| `bjb` | `BJ.cs` | `Bjbh`, `Bjmc`, `Bjrs`, `Yxbz` | `Class` | `Bjrs` 用于必修合班自动求和；`Yxbz=1` 表示有效班级 |
| `kcb` | `KC.cs` | `Kcbh`, `Kcmc`, `Kcxz`, `Kclx`, `Fdkcsj`, `Yxbz` | `Course` | 原文档 `CS_typy` → **`CS_type`**；`Fdkcsj` 标识是否附带课程设计 |
| `kcsjb` | `KCSJ.cs` | `Kcsjbh`, `Kcsjmc`, `Kcsjzs`, `Yxbz` | `C_design` | 物理表含周数 `Kcsjzs` 与有效标志 `Yxbz` |

---

## 3. 实际视图与存储过程清单（原版文档全部缺失定义）

### 3.1 数据库视图（4 个，供教师端与查询详情页调用）

| 视图名称 | 关联基础表 | 调用页面与代码行 | 主要用途 |
| --- | --- | --- | --- |
| `viewKcrw` | `js_kc_gxb`、`jsb`、`kcb`、`jxbb` 等 | `pageJsGzlxx.aspx.cs:38`、`teacher.aspx.cs:40` | 按 `jsbh`、`kbxn` 展示教师课程任务明细与标准学时 |
| `viewKcsjrw` | `js_kcsj_gxb`、`jsb`、`kcsjb`、`jxbb` 等 | `pageJsGzlxx.aspx.cs:43`、`teacher.aspx.cs:45` | 按 `jsbh`、`kbxn` 展示教师课程设计任务明细 |
| `viewSxrw` | `sxb`、`jsb`、`bjb`、`yxb` 等 | `pageJsGzlxx.aspx.cs:48`、`teacher.aspx.cs:50` | 按 `jsbh`、`kbxn` 展示教师实习任务明细 |
| `viewBysjrw` | `bysjb`、`jsb`、`yxb` 等 | `pageJsGzlxx.aspx.cs:53`、`teacher.aspx.cs:55` | 按 `jsbh`、`kbxn` 展示教师毕业设计任务明细 |

### 3.2 存储过程（6 个，供汇总查询与报表导出调用）

| 存储过程名称 | 参数顺序（依据源码调用） | 调用页面与代码行 | 主要用途 |
| --- | --- | --- | --- |
| `proYxbhZgzlJs` | `@yxbh, @xnd` | `pageGzlcx.aspx.cs:67` | 按院系编号 + 学年度汇总教师总工作量 |
| `proYxmcZgzlJs` | `@yxmc, @xnd` | `pageGzlcx.aspx.cs:68` | 按院系名称 + 学年度汇总教师总工作量 |
| `proJsbhZgzlJs` | `@jsbh, @xnd` | `pageGzlcx.aspx.cs:69` | 按教师编号 + 学年度汇总教师总工作量 |
| `proJsxmZgzlJs` | `@jsxm, @xnd` | `pageGzlcx.aspx.cs:70` | 按教师姓名 + 学年度汇总教师总工作量 |
| `proJsZgzlJs` | `@jsbh, @xnd` | `pageJsGzlxx.aspx.cs:28`、`teacher.aspx.cs:30` | 查询单个教师某学年度总工作量摘要行 |
| `proYxGzlBb` | `@xnd, @yxmc` | `pageGzlbb.aspx.cs:73` | 生成院系/全校年度工作量汇总报表（13 列 GridView 导出 `.xls`） |

---

## 4. 原版文档数据模型缺陷与勘误汇总表

| 缺陷编号 | 涉及对象 | 缺陷类型 | 原文内容 | 修正/处置方案 | 状态 |
| :---: | --- | --- | --- | --- | :---: |
| DB-E01 | 表2-3 | 表名拼写 | `departmernt` | 改为 `Department`（物理表 `yxb`） | 已修正(v1.1) |
| DB-E02 | 表2-6 | SQL 保留字 | `on` (`bit`) | 标记方括号转义/建议改为 `is_on_duty`（物理表 `Zzzt`） | 已修正(v1.1) |
| DB-E03 | 表2-9 | 表名拼写 | `T_Clacss` | 改为 `T_Class`（物理表 `jxbb`） | 已修正(v1.1) |
| DB-E04 | 表2-11 | 字段拼写 | `CS_typy` | 改为 `CS_type`（物理表 `kcb.Kclx`） | 已修正(v1.1) |
| DB-E05 | 表2-12 | 编号/拼写/假外键 | `Tab.4-14`、`team`、`外键=Yes`（无学期表） | 编号改 `Tab.2-12`；`team`→`term`；去掉无效外键标记并说明物理库已并入 `js_kc_gxb` | 已修正(v1.1) |
| DB-E06 | 表2-14 | 英文表题错号 | `Tab.4-16` | 改为 `Tab.2-14`（物理表 `kcsjb`） | 已修正(v1.1) |
| DB-E07 | 表2-15 | 错号/漏标外键/拼写 | `Tab.4-17`、`C_D_id 外键=No`、`C_D_weak` | 改 `Tab.2-15`；补标 `FK -> C_design(C_D_id)`；改 `C_D_week` | 已修正(v1.1) |
| DB-E08 | 表2-16 | 拼写/单位混用 | `P_weak`、`team`，“实习周数/天数”无单位 | 改 `P_week`、`term`；明确标注单位混用风险及物理表 `sxzsts` 口径说明 | 已修正(v1.1) |
| DB-E09 | 表2-17 | 错号/拼写/缺字段 | `Tabl.2-17`、`GP_weak`、`team`、缺课题名称 | 改 `Tab.2-17`、`GP_week`、`term`；记录缺课题名称扩展建议 | 已修正(v1.1) |
| DB-E10 | 表2-2/2-6 | 错别字/缺字段 | `登陆密码`、`operator` 缺姓名 | 改“登录密码”，标注物理表/后续扩展建议 | 已修正(v1.1) |
| DB-E11 | 视图/存储过程 | 文档遗漏 | 完全缺失 | 增补 4 视图 + 6 存储过程清单与源码调用位置 | 已补齐(v1.1) |
| DB-E12 | `zwb` | 架构缺口 | 文档有 `Duty`，源码无 `ZW.cs` BLL 类 | **CR-02 仲裁融合结论**：v2.0 短期基线维持 `zwb` 现网只读字典表定位与 `JS.cs` JOIN 兼容（不修改表结构与既有逻辑）；同时明确二期重构路线：在具备 SQL Server 联调环境后补建 `App_Code/BusinessLogicLayer/ZW.cs` 只读封装并收紧 `jsb.Zwlx` / `zwbh` 外键校验约束 | 已闭环(v1.2/CCB) |
