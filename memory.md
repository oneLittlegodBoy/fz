# 记忆文件

## 2026-04-18 对话记录

### 需求确认
- 用户要做完整的仿真系统，不是飞行仿真
- 基于 Cesium 数字地球

### 系统功能需求
1. 支持各种模型加载（空、陆地、海、房屋建筑等）
2. 实体属性设置（飞机：基础信息、油箱、油耗、武器、飞行路线等）
3. 天气系统（风雨雷电、泥石流、台风等自然灾害）
4. 数据融合（倾斜摄影、点云、BIM、瓦片、金字塔、无人机数据、街景等）
5. 多媒体（视频、音频、实时监控）
6. 数字地球 Cesium

### 参考项目分析
- Go-Cesium-View: Vue + Cesium 低代码平台
- mars3d-vue-example: Mars3D (国产 Cesium) + Vue3 + TS
- cesium-vue3-vite: Vue3 + Vite + Cesium，919 stars (最热)
- ThreeJs-Examples: Three.js 原生示例，100+ 示例

### 选型结果
主技术栈: Vue3 + Vite + TypeScript + CesiumJS + Three.js

### 生成文档
- doc/design.md - 初始设计方案（飞行仿真风格）
- doc/report-projects.md - 四项目对比报告
- doc/simulation-system-design.md - 完整仿真系统设计方案

### 关键参考
- UI 风格参考: flight.tarmizi.id (军事绿色风格)
- 项目结构: cesium-vue3-vite
- 数据加载: mars3d-vue-example
- Three.js 特效: ThreeJs-Examples