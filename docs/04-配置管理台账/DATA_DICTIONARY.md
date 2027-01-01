# 数据字典（Data Dictionary）— v1.0 初版（待核对）

> **基线状态**：本文件基于 `v1.0` 原版文档 `教学工作量系统数据库设计.doc`（`GZL-DBD-00`）提取全部原始设计表格，并与只读审计所得 `src/` 源码及 `Gzl_Data.MDF` 实际表/视图/存储过程建立初步对照标记。**当前状态为“初版待核对”，详细字段级勘误与英文↔拼音全量映射将在 `v1.1` 及后续 CR 中完成。**

## 1. 原版文档 `GZL-DBD-00` 全部表格清单（共 20 表：1 张表目录 + 17 张数据表 + 2 张运行环境表，按原稿顺序）

| 序号 | 维度 (行×列) | 原文中文表题 | 原文英文表题 / 模型表名 | 核对状态 |
| ---: | :---: | --- | --- | :---: |
| T01 | 19×2 | 表2-1 数据表清单 | Tab.2-1 Data Sheet list | 待核对 |
| T02 | 6×6 | 表2-2 操作员表 | Tab.2-2 Operator table (`operator`) | 待核对 |
| T03 | 5×6 | 表2-3 院系表 | Tab.2-3 Department table (`departmernt`，原拼写错误) | 待核对 |
| T04 | 6×6 | 表2-4 职称表 | Tab.2-4 Professional title table (`P_title`) | 待核对 |
| T05 | 5×6 | 表2-5 职务表 | Tab.2-5 Duty table (`Duty`) | 待核对 |
| T06 | 10×6 | 表2-6 教师表 | Tab.2-6 Teacher table (`Teacher`) | 待核对 |
| T07 | 7×6 | 表2-7 专业表 | Tab.2-7 Major table (`Major`) | 待核对 |
| T08 | 8×6 | 表2-8 班级表 | Tab.2-8 Class table (`Class`) | 待核对 |
| T09 | 6×6 | 表2-9 教学班表 | Tab.2-9 Teaching class table (`T_Clacss`，原拼写错误) | 待核对 |
| T10 | 4×6 | 表2-10 班级教学班关系表 | Tab.2-10 The table of class-teaching class relation (`CT_relation`) | 待核对 |
| T11 | 9×6 | 表2-11 课程表 | Tab.2-11 Course table (`Course`) | 待核对 |
| T12 | 9×6 | 表2-12 开课表 | Tab.4-14 Give Courses table (`G_course`，原编号错写) | 待核对 |
| T13 | 7×6 | 表2-13 教师课程关系表 | Tab.2-13 The table of teacher-course relation (`TC_relation`) | 待核对 |
| T14 | 5×6 | 表2-14 课程设计表 | Tab.4-16 Course design table (`C_design`，原编号错写) | 待核对 |
| T15 | 6×6 | 表2-15 课程设计关系表 | Tab.4-17 Course design relation table (`C_D_relation`，原编号错写) | 待核对 |
| T16 | 11×6 | 表2-16 实习表 | Tab.2-16 Practice table (`Practice`) | 待核对 |
| T17 | 10×6 | 表2-17 毕业设计表 | Tabl.2-17 Graduation project table (`G_project`，原拼写错写) | 待核对 |
| T18 | 4×6 | 表2-18 学年度表 | Tab.2-18 Academic year table (`A_year`) | 待核对 |
| T19 | 4×2 | 表3-1 硬件环境 | Tab.3-1 Hardware environment | 待核对 |
| T20 | 3×2 | 表3-2 软件环境 | Tab.3-2 Software environment | 待核对 |

## 2. 源码与 `Gzl_Data.MDF` 只读审计发现的实际数据库对象（待与原文档逐表对齐）

### 2.1 实际数据表（16 张）

| 实际表名 | 源码引用主要字段线索 | 对应 BLL 类 | 原文档对应关系 | 状态 |
| --- | --- | --- | --- | :---: |
| `yxb` | `Yxbh, Yxmc, Yxbz` | `YX.cs` | 待对齐 `departmernt`（原拼写错误） | 待核对 |
| `zcb` | `Zcbh, Zcmc, Zclx, Bzgzl` | `ZC.cs` | 待对齐职称表 | 待核对 |
| `zwb` | `Zwlx` 等 | **无 BLL 类** | 原文档未见独立清晰映射 | 待核对 |
| `czyb` | `czy, dlmm, qx, yxmc/yxbh` | `user.cs` (`User`) | 待对齐 `operator`（原缺姓名字段） | 待核对 |
| `xndb` | `Xnd, Mrxn` | `XND.cs` | 待对齐学年表 | 待核对 |
| `jsb` | `Jsbh, Jsxm, Jsxb, Yxmc, Zcmc, Zwlx, Dlmm, Zzzt` | `JS.cs` | 待对齐教师表 | 待核对 |
| `zyb` | `Zybh, Zymc, Zylx, Yxbz` | `ZY.cs` | 待对齐专业表 | 待核对 |
| `bjb` | `Bjbh, Bjmc, Bjrs, Yxbz` | `BJ.cs` | 待对齐行政班表 | 待核对 |
| `kcb` | `Kcbh, Kcmc, Kcxz, Kclx, Fdkcsj, Yxbz` | `KC.cs` | 待对齐课程表 | 待核对 |
| `kcsjb` | `Kcsjbh, Kcsjmc, Kcsjzs, Yxbz` | `KCSJ.cs` | 待对齐课程设计表 | 待核对 |
| `jxbb` | `jxbbh, jxbmc, jxbzrs` | `JXB.cs` | 待对齐 `T_Clacss`（原拼写错误） | 待核对 |
| `bj_jxb_gxb` | `jxbbh, bjbh` | `JXB.cs` | 待对齐班级-教学班关系表 | 待核对 |
| `js_kc_gxb` | `jsbh, kcbh, jxbbh, kbxn, kbxq, llxs, lldxs, syxs, sydxs` | `KCRW.cs` | 待对齐授课任务关系表 | 待核对 |
| `js_kcsj_gxb` | `jsbh, kcsjbh, jxbbh, kbxn, kbxq` | `KCSJRW.cs` | 待对齐 `C_D_relation`（原漏标 FK） | 待核对 |
| `sxb` | `jsbh, bjbh, sxmc, sxlx, sxzsts, kbxn, kbxq` | `SXRW.cs` | 待对齐 `Practice`（原 `P_weak` 无单位标识） | 待核对 |
| `bysjb` | `jsbh, bysjlx, bysjzs, cjrs, kbxn, kbxq` | `BYSJ.cs` | 待对齐 `G_project`（原缺课题名称） | 待核对 |

### 2.2 实际视图（4 个，原版文档均缺失定义）

- `viewKcrw`（课程任务视图）
- `viewKcsjrw`（课程设计任务视图）
- `viewSxrw`（实习任务视图）
- `viewBysjrw`（毕业设计任务视图）

### 2.3 实际存储过程（6 个，原版文档均缺失定义）

- `proYxbhZgzlJs`、`proYxmcZgzlJs`、`proJsbhZgzlJs`、`proJsxmZgzlJs`、`proJsZgzlJs`、`proYxGzlBb`

## 3. 原版文档已识别的数据模型缺陷（待 `v1.1` 修正）

- 字段/表名拼写与保留字问题：`departmernt`、`T_Clacss`、`CS_typy`、`C_D_weak`/`P_weak`/`GP_weak`（应为 `week`）、`team`（应为 `term`）。
- 主外键与约束问题：`C_D_relation.C_D_id` 漏标外键；原文档引用“学期”但无独立学期父表；英文表题编号错乱（`Tab.4-14`/`4-16`/`4-17`/`Tabl.2-17`）。
- 缺失字段：`operator` 缺操作员姓名；`G_project` 缺课题名称；`Practice` 的周数/天数混用单一字段无单位。
