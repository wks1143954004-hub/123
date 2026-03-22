# TouchDesigner 粒子云视觉搭建方案（TOP / SOP / CHOP）

## 目标效果
- 流动的抽象粒子云（艺术装置风格）
- 粒子受 Noise / Flow Field 控制
- 蓝 → 紫渐变
- 带拖尾（Feedback）
- 可选音频驱动

---

## 一、总体网络结构
建议按 4 个 Container COMP 分层：

1. `geo_system`（SOP + MAT + Geo）
2. `sim_control`（CHOP 控制参数）
3. `render_fx`（TOP 渲染与反馈拖尾）
4. `audio_mod`（可选音频驱动）

最后在 `/project1/out1` 输出。

---

## 二、SOP 粒子系统（核心运动）

### 1) 粒子源
在 `geo_system` 里：

1. `grid1`（Grid SOP）
   - Rows/Cols：如 `300 x 300`（≈90k 粒子，可按性能降到 150x150）
2. `scatter1`（Scatter SOP，可选）
   - 若不想规则网格，可对 `grid1` 做 scatter
3. `add1`（Add SOP）
   - 保持为点（Delete Geometry but Keep Points）

> 简化路径：`grid1 -> add1`，直接把网格点当粒子。

### 2) Noise / Flow Field 运动
推荐两条路线，任选其一：

#### 路线 A（更直观）：SOP 级位置噪声
- `point1`（Point SOP）
  - Position 页：
    - `tx = P(0) + op('../sim_control/noise_tx')[0]`
    - `ty = P(1) + op('../sim_control/noise_ty')[0]`
    - `tz = P(2) + op('../sim_control/noise_tz')[0]`
- `noise1`（Noise SOP）
  - 维度 3D，动画通过 Offset Z 或 Transform 驱动

结构：`add1 -> noise1 -> point1`

#### 路线 B（更标准流场）：SOP Solver 累积位移
- `null_source`（初始粒子）
- `solver1`（SOP Solver）
  - 前一帧位置 + 当前流场速度 * dt
- 在 solver 内：
  - 用 `pointvop1` 或 `attribute noise` 生成 `v@vel`
  - `p@P += v@vel * ch('speed')`

结构：`null_source -> solver1 -> null_particles_out`

> 如果你追求“云团流动感”，优先路线 B。

### 3) 颜色属性（蓝→紫）
在粒子 SOP 链末端加：

- `point1_color`（Point SOP）或 `attribcreate1`（Attribute Create SOP）
  - 创建 `Cd`（RGB）
  - 方法：按噪声值或高度 remap 到 0~1，再做渐变：
    - 蓝：`(0.1, 0.3, 1.0)`
    - 紫：`(0.6, 0.1, 1.0)`
  - 线性插值：
    - `Cd = mix(blue, purple, t)`

在 TouchDesigner 可通过 Ramp TOP + CHOP 查表，或直接在 GLSL MAT 里实现渐变。

---

## 三、CHOP 控制层（参数驱动）
在 `sim_control` 里建立统一控制：

1. `noise1`（Noise CHOP）
   - 通道：`tx ty tz`
   - Period：慢速（如 8~20）
   - Amplitude：0.05~0.3（取决于场景尺度）
2. `math1`（Math CHOP）
   - 缩放速度/幅度
3. `lag1`（Lag CHOP）
   - 平滑突变
4. `null_noise_out`（Null CHOP）
   - 供 SOP/TOP 参数引用

可再加：
- `lfo1` 控制整体呼吸感（粒子 size、亮度、反馈衰减）

---

## 四、渲染（Geo + Camera + Light + TOP）

### 1) 几何与材质
- `geo1`（Geo COMP）
  - SOP 指向 `null_particles_out`
  - Instancing 可选（若要精灵粒子）
- `cam1`（Camera COMP）
- `light1`（Light COMP，可弱光）

材质建议：
- `pointSprite MAT` 或 `Phong MAT + Additive` 风格
- 开启 Additive Blending（更像能量粒子）
- 点大小按深度或噪声变化

### 2) 渲染链
在 `render_fx` 里：

1. `render1`（Render TOP）
2. `level_pre`（Level TOP）
   - 提升对比与亮度
3. `feedback1`（Feedback TOP）
4. `transform1`（Transform TOP）
   - Scale 稍微小于 1（如 0.995）制造吸入拖影
5. `level_decay`（Level TOP）
   - Opacity / Brightness 衰减（如 0.92~0.98）
6. `composite1`（Composite TOP）
   - `feedback` 与 `render1` 用 Add/Over 混合
7. `blur1`（Blur TOP，可选微弱）
8. `null_out`（Null TOP）

连接方式（经典反馈回路）：
- 主链：`render1 -> composite1 -> blur1 -> null_out`
- 反馈支路：`null_out -> feedback1 -> transform1 -> level_decay -> composite1`

> 注意避免反馈爆亮：用 `level_decay` 降亮并夹紧值。

---

## 五、音频驱动（可选）
在 `audio_mod`：

1. `audiofilein1` 或 `audiodevin1`
2. `analyze1`（Analyze CHOP）
   - 提取 RMS / Peak
3. `filter1`（Filter CHOP）
4. `math_audio`（Math CHOP）
   - 映射到 0~1 或目标参数范围
5. `null_audio_out`

把音频通道导出到这些参数：
- 粒子速度（`sim_control` 中 noise amplitude）
- 粒子大小（Geo MAT point size）
- 颜色偏移（蓝紫梯度中的 `t` 偏移）
- 反馈衰减（`level_decay` brightness）

推荐映射：
- 低频（bass）→ 粒子尺度 / 拖尾长度
- 中高频 → 颜色偏移 / 噪声频率

---

## 六、性能建议
- 先用 20k~50k 粒子调参数，再提到 100k+
- Feedback 分辨率可先降到 1280x720
- Blur 强度不要太高（成本高）
- 用 `Performance Monitor` 找瓶颈（通常在 SOP Solver 或高分辨率 TOP）

---

## 七、可直接复刻的最小版本（MVP）

### SOP
`grid1 -> add1 -> noise1 -> null_particles_out`

### COMP
`geo1(sop=.../null_particles_out) + cam1 + light1`

### TOP
`render1 -> composite1 -> null_out`

反馈环：
`null_out -> feedback1 -> transform1(scale=0.995) -> level_decay(opacity=0.95) -> composite1`

### CHOP
`noise_chop(tx ty tz) -> math -> lag -> export 到 noise1 offset / amplitude`

### 颜色
- 在 MAT/GLSL 中按点索引或噪声值做蓝紫插值。

---

## 八、参数起始值（可抄）
- 粒子数：`200 x 200`（40k）
- Noise SOP：
  - Element Size：`0.15`
  - Amplitude：`0.08`
  - Time Slice 动画速度：`0.12`
- Feedback：
  - Transform Scale：`0.996`
  - Decay Brightness：`0.96`
- Blur：`1.2`
- Additive 混合：开启

如果你愿意，我下一步可以给你一个**按节点命名的“逐步点击清单”**（例如每个参数在 UI 哪一页怎么填），你可以边看边在 TouchDesigner 里 1:1 搭建。
