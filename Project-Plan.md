# 项目计划

> 最后更新：2026-11-24 · 维护人：待定

## 六个阶段

| 阶段 | 核心任务 | 状态 |
|---|---|---|
| 一 | 数据集调研、环境搭建、基础算法复现 | TODO |
| 二 | 时间对齐与轨迹补偿 | TODO |
| 三 | 姿态先验辅助跨视角空间配准 | TODO |
| 四 | 轻量化重识别与时空联合关联 | TODO |
| 五 | 系统集成、真实无人机实验 | TODO |
| 六 | 综合实验、论文专利、项目结题 | TODO |

## 第一阶段的验收标准

先定这个，其他阶段才有参照。

- [ ] 数据集确定并能在本机跑通
- [ ] 一个检索或匹配基线能输出结果
- [ ] 四个人的环境都通过完整检查

## 还没定的事

- **目标范围**：只做区域定位，还是加动态人车关联
- **查询形式**：地面端只交单张照片，还是允许短视频
- **硬件路线**：地面 SDK 计算 vs 机载计算
- **数据集**：候选已对比（OffNadirLoc / UniGeoRS / DenseUAV / UAV-VisLoc / LACV / AnyVisLoc），尚未确定

---

全文（阶段拆分、每个角色在各阶段的具体任务）：[docs/proposals/project-arrangement.md](https://github.com/ruzhai/GeoReg-CV/blob/main/docs/proposals/project-arrangement.md)
