# `tkz-elements` conic（圆锥曲线）专题手册

> 基于 `tkz-elements` v5.06c 源码 `latex/tkz_elements_conic.lua`、`latex/tkz_elements_functions_conics.lua` 及官方手册 `doc/latex1/TKZdoc-elements-classes-conic.tex` 整理。
> `conic` 类统一了椭圆、抛物线、双曲线三类圆锥曲线的构造与计算，取代了已废弃的旧 `ellipse` 类。

---

## 一、核心概念：焦点—准线—离心率定义

`conic` 采用圆锥曲线的**统一定义**：圆锥曲线是满足「到焦点 F 的距离 / 到准线 L 的距离 = 常数 e」的所有点 P 的轨迹：

```
PF / PL = e
```

其中 **e 为离心率（eccentricity）**，它唯一决定曲线类型：

| 离心率 e | 子类型 `subtype` | 曲线 |
|---|---|---|
| `0 < e < 1` | `"ellipse"` | 椭圆 |
| `e = 1` | `"parabola"` | 抛物线 |
| `e > 1` | `"hyperbola"` | 双曲线 |

### 关键参数（源码约定的几何量）

| 参数 | 含义 | 说明 |
|---|---|---|
| `e` | 离心率 | `e = p / h`，决定曲线类型 |
| `h` | 焦点到准线的距离 `FK` | 有时记作 f |
| `p` | 半通径（semi-latus rectum） | `p = e·h`；过焦点且平行准线的弦的一半 |
| `K` | 焦点 F 在准线上的投影 | 主轴起点 |
| `major_axis` | 主轴 | 椭圆/双曲线为连接两焦点的直线；抛物线为焦点与顶点连线 |
| `c` | 中心到焦点的距离 | 仅椭圆/双曲线有 |
| `a` | 半长轴（中心到顶点） | 仅椭圆/双曲线有 |
| `b` | 半短轴（中心到共顶点） | 仅椭圆/双曲线有；`b/a` 为双曲线渐近线斜率 |

**换算关系**（由 `get_a`、`get_b`、`get_c` 实现）：

- 椭圆（e < 1）：`a = e·h/(1−e²)`，`b = e·h/√(1−e²)`，`c = e²·h/(1−e²)`
- 双曲线（e > 1）：`a = e·h/(e²−1)`，`b = e·h/√(e²−1)`，`c = e²·h/(e²−1)`
- 另外恒有 `c = e·a`、`p = b²/a`；半轴关系为：椭圆 `a² = b² + c²`，双曲线 `c² = a² + b²`（源码顶部注释中椭圆/双曲线段落均写作 `c = √(a²−b²)`，这是笔误，以实际代码 `get_a/get_b/get_c` 与几何定义为准）

---

## 二、创建圆锥曲线

### 2.1 标准构造（推荐）

```lua
CO.name = conic(z.F, L.dir, e)          -- 简写形式
CO.name = conic:new(z.F, L.dir, e)      -- 完全等价的完整形式
```

- `z.F`：焦点（point 对象）
- `L.dir`：准线（line 对象）
- `e`：离心率（正数）

三者决定一条唯一的圆锥曲线。存储表 `CO` 是推荐约定（可自定义其他表名，但需自行初始化；`init_elements()` 会重置 `CO`）。

**示例：同一个焦点、准线，不同离心率得到三种曲线**

```lua
\directlua{
  init_elements()
  z.A = point(0, 0)
  z.B = point(4, -2)
  L.dir = line(z.A, z.B)
  z.F = point(2, 2)
  CO.EL = conic(z.F, L.dir, 0.8)   -- 椭圆
  CO.PA = conic(z.F, L.dir, 1)     -- 抛物线
  CO.HY = conic(z.F, L.dir, 1.2)   -- 双曲线
  PA.EL = CO.EL:points(0, 1, 40)
  PA.PA = CO.PA:points(-5, 5, 40)
  PA.HY = CO.HY:points(-5, 5, 40)
}
\begin{tikzpicture}[scale=.8]
  \tkzGetNodes
  \tkzDrawCoordinates[smooth](PA.EL)
  \tkzDrawCoordinates[smooth](PA.PA)
  \tkzDrawCoordinates[smooth](PA.HY)
\end{tikzpicture}
```

### 2.2 其他构造途径

构造函数 `conic:new(...)` 是唯一的创建机制，但可借助**辅助函数**把其他几何数据转换为 `(焦点, 准线, 离心率)` 参数：

| 构造方式 | 辅助函数 | 用法 |
|---|---|---|
| 双焦点 + 定和 / 定差 | `EL_bifocal` / `HY_bifocal` | `conic(EL_bifocal(Fa, Fb, a))` |
| 中心 + 顶点 + 共顶点 | `EL_points` | `conic(EL_points(center, vertex, covertex))` |
| 一般二次方程系数 | `define_ellipse` | `conic(define_ellipse(coefficients))` |
| 椭圆上五点 | `EL_five_points` | `conic(EL_five_points(A,B,C,D,E))` |
| 中心 + 半轴长 + 倾角 | `EL_radii` | `conic(EL_radii(center, ra, rb, angle))` |

> 这些辅助函数**本身不构造圆锥曲线**，只返回适合构造函数的参数三元组 `(F, directrix, e)`。

---

## 三、属性（Attributes）

构造函数计算并存储以下字段，全部可直接通过 `CO.xxx` 访问：

| 属性 | 含义 | 适用 |
|---|---|---|
| `type` | 固定为 `"conic"` | 全部 |
| `subtype` | `"parabola"` / `"ellipse"` / `"hyperbola"` | 全部 |
| `Fa` | 主焦点 | 全部 |
| `Fb` | 第二焦点 | 仅椭圆、双曲线 |
| `directrix` | 准线（line） | 全部 |
| `K` | 焦点在准线上的投影 | 全部 |
| `e` | 离心率 | 全部 |
| `h` | `KF` 距离 | 全部 |
| `p` | 半通径 `e·h` | 全部 |
| `major_axis` | 主轴（line，从 K 到 F） | 全部 |
| `minor_axis` | 副轴（line） | 仅椭圆、双曲线 |
| `slope` | 主轴斜率（弧度） | 全部 |
| `a` / `b` / `c` | 半长轴 / 半短轴 / 中心到焦点距离 | 仅椭圆、双曲线 |
| `center` | 中心 | 仅椭圆、双曲线 |
| `vertex` | 主顶点 | 全部 |
| `covertex` | 共顶点 | 仅椭圆、双曲线 |
| `Rx` / `Ry` | 中心到顶点 / 共顶点的半径（= a / b） | 仅椭圆、双曲线 |

### 各类型的属性特点

- **抛物线**（e = 1）：只有一个焦点 `Fa`、无中心 `center`、无共顶点 `covertex`；`p = h`；顶点 `vertex` 是 `[KF]` 的中点。以顶点为原点、主轴为 x 轴的方程为 `y = x²/(2p)`。
- **双曲线**（e > 1）：有 `Fb`、`center`、`covertex`；`a = CS`（中心到顶点），`c = CF`（中心到焦点）。
- **椭圆**（e < 1）：有 `Fb`、`center`、`covertex`，且 `a > c`。

---

## 四、类方法速查

`conic` 类共 19 个方法，按返回值类型分类（与官方手册一致）：

| 返回类型 | 方法 | 作用 |
|---|---|---|
| 点 | `get(i)` | 取出定义要素（顶点 / 中心 / 焦点） |
| 点 | `point(t, swap)` | 参数 t 对应的曲线上点 |
| 点 | `antipode(pt)` | 点 pt 关于中心的对径点 |
| 路径 | `points(ta, tb, nb, swap)` | 参数区间采样，返回 path |
| 路径 | `path(za, zb, nb, mode, dir)` | 两点间圆锥曲线弧 |
| 直线 | `tangent_at(pt)` | 曲线上点 pt 处的切线 |
| 直线（两条） | `tangent_from(pt)` | 过曲线外点 pt 的两条切线 |
| 直线（两条） | `asymptotes()` | 双曲线的两条渐近线 |
| 直线 / 圆 | `orthoptic()` | 正交曲线（准正交点轨迹） |
| 点（两条） | `inter_Pa_line(pa, pb)` | 抛物线与直线交点 |
| 点（两条） | `inter_Hy_line(pa, pb)` | 双曲线与直线交点 |
| 直线（两条） | `common_tangent(E2, which)` | 两椭圆的公切线 |
| 字符串 | `position(pt, EPS)` | 点相对曲线位置：`"IN"` / `"ON"` / `"OUT"` |
| 布尔 | `in_out(pt, EPS)` | 点是否在曲线内部（旧 API，已弃用） |
| 数值 | `get_t_from_point(z)` | 由点反求参数 t（自动分类型） |
| 数值 | `get_t_parabola(z)` / `get_t_ellipse(z)` / `get_t_hyperbola(z)` | 分类型求参数 t |

---

## 五、方法详解与示例

### 5.1 `get(i)` — 取出定义要素

```lua
CO:get()      -- 返回 (第一要素, 主焦点, 第二焦点)
CO:get(1)     -- 第一要素
CO:get(2)     -- 主焦点 Fa
CO:get(3)     -- 第二焦点 Fb（抛物线为 nil）
```

- 抛物线：`p1 = vertex`，`p2 = Fa`，`p3 = nil`
- 椭圆 / 双曲线：`p1 = center`，`p2 = Fa`，`p3 = Fb`

### 5.2 `points(ta, tb, nb, swap)` — 参数采样生成路径

```lua
PA.curve = CO:points(ta, tb, nb)          -- 直接弧
PA.curve = CO:points(ta, tb, nb, "swap")  -- 对称弧（双曲线另一支）
```

- `ta`、`tb`：参数 t 的起止值；`nb`：采样点数
- 参数 t 的几何意义：抛物线/双曲线中 t 是准线上的有向距离（以 K 为原点）；椭圆中 t 取 0–1（一周）
- 返回 `path` 对象，用 `\tkzDrawCoordinates[smooth](PA.curve)` 绘制
- 内部按类型分派：`get_points_parabola` / `get_points_hyperbola` / `get_points_ellipse`；`"swap"` 时双曲线调用 `get_points_hyperbola_sym`

**抛物线采样示例**（t 为横坐标）：

```lua
\directlua{
  init_elements()
  z.A = point(-2, -1)
  z.B = point(4, 0)
  z.F = point(1, 3)
  L.dir = line(z.A, z.B)
  CO.PA = conic(z.F, L.dir, 1)
  PA.curve = CO.PA:points(-4, 3, 50)
}
\begin{tikzpicture}
  \tkzGetNodes
  \tkzDrawCoordinates[smooth](PA.curve)
\end{tikzpicture}
```

### 5.3 `point(t, swap)` — 取单个曲线上点

```lua
z.M = CO:point(t)              -- 参数 t 对应的点
z.M = CO:point(t, "swap")      -- 双曲线另一支上的对应点
```

- 椭圆：`t ∈ [0,1)`，通过 `get_one_point_ellipse` 用辅助圆经仿射变换得到
- 抛物线：`t` 为准线上有向距离，通过「焦点—准线投影连线的中垂线与主轴平行线交点」构造
- 双曲线：`t` 为准线上有向距离，通过辅助圆与中垂线求得；`"swap"` 时对副轴作轴对称得另一支

**点的几何构造原理**（抛物线）：若 M 在抛物线上，则 FM 与 M 在准线上投影 H 的连线中垂线，是 ∠HMF 的角平分线，即抛物线在 M 处的切线——这一性质同时用于逐点构造与切线计算。

### 5.4 `path(za, zb, nb, mode, dir)` — 两点间圆锥曲线弧

```lua
PA.arc = CO:path(zA, zB, 40)              -- 短弧（默认）
PA.arc = CO:path(zA, zB, 40, "swap")      -- 补弧
PA.arc = CO:path(zA, zB, 40, "direct", "ccw")  -- 指定方向
```

- `za`、`zb`：曲线上的两个点
- `nb`：插值步数（默认 20）
- `mode`：`nil`/`"direct"` 取短弧；`"swap"` 取补弧（椭圆的另一部分）
- `dir`：`"ccw"` / `"cw"`，用于消歧——当两点关于中心对称（对径点）或 za==zb（整圆）时，两段弧等长，需指定方向
- 仅椭圆的参数 t 具有周期性（对 1 取模）；抛物线/双曲线不作周期处理

### 5.5 `tangent_at(pt)` — 曲线上一点的切线

```lua
L.t = CO:tangent_at(z.M)
```

- 抛物线：取 M 在准线上的投影 H，`FH` 的中垂线即切线（顶点处特殊处理为准线的平行线）
- 双曲线：用 `in_center_(pt, Fb, Fa)` 求角平分线方向
- 椭圆：用焦点 F、点 M、另一焦点 Fb 的内角平分线，再垂直得到切线
- 返回 `line` 对象

### 5.6 `tangent_from(pt)` — 过外点引两条切线

```lua
L.t1, L.t2 = CO:tangent_from(z.P)
```

- 抛物线：在以顶点为原点的坐标系中解二次方程 `tkz.solve_quadratic_(h, -2Xb, 2Yb)`，得到两切点的参数
- 双曲线：以 Fb 为圆心、`2a` 为半径作辅助圆，结合中垂线与对称求切点
- 椭圆：从 Fa 出发作距离 `2a` 的点，与辅助圆求交，经中垂线求切点
- 返回两条 `line`

### 5.7 `position(pt, EPS)` 与 `in_out(pt, EPS)` — 点的位置判定

```lua
s = CO:position(z.M)      -- "IN" / "ON" / "OUT"
b = CO:in_out(z.M)        -- true / false（旧 API，已弃用）
```

- `EPS` 省略时取 `tkz.epsilon`
- `"IN"` 的含义依曲线类型：
  - 椭圆（e<1）：内部有界区域
  - 抛物线（e=1）：凸侧区域
  - 双曲线（e>1）：两支之间的区域
- 实现分派：`EL_position_`（椭圆，比较点到中心距离与射线交点距离）、`PA_position_` / `HY_position_`（抛物线/双曲线，过 pt 作主轴垂线，判断 pt 是否落在两交点之间的弦上），`ON` 由容差判定

### 5.8 `orthoptic()` — 正交曲线

```lua
CO_result = CO:orthoptic()
```

正交曲线（orthoptic）是「从该点引出的两条切线互相垂直」的点集：

- 抛物线：返回其**准线**（line）
- 椭圆：返回以中心为圆心的圆，半径 `√(a²+b²)`
- 双曲线：仅当 `1 < e < √2` 时返回圆，半径 `√(a²−b²)`

> 当 e = √2 时双曲线为等轴（直角）双曲线，其渐近线为 y = ±x。

### 5.9 `asymptotes()` — 双曲线渐近线

```lua
L.a1, L.a2 = CO.HY:asymptotes()
```

- 仅双曲线有效；其他类型会调用 `tex.error("It's not an hyperbola")`
- 原理：在焦点连线上取点 `pa`，作长度为 b 的正交方向点，再关于中心对称得到渐近线上的两点

### 5.10 `antipode(pt)` — 对径点

```lua
z.P2 = CO:antipode(z.P1)     -- 2·center − pt
```

- 椭圆/双曲线：返回点关于中心的对称点
- 抛物线：无中心，调用会报 `tex.error("Undefined antipode for a parabola.")`

### 5.11 `inter_Pa_line(pa, pb)` / `inter_Hy_line(pa, pb)` — 与直线的交点

```lua
z.S1, z.S2 = CO.PA:inter_Pa_line(z.A, z.B)   -- 抛物线与直线
z.S1, z.S2 = CO.HY:inter_Hy_line(z.A, z.B)   -- 双曲线与直线
```

- 先把 pa、pb 转换到以主轴/顶点（双曲线为中心）为基准的局部坐标系（`occs:new(...)` + `sys:coordinates`）
- 在该坐标系中解「曲线方程与直线方程」联立（抛物线化为二次方程 `tkz.solve_quadratic_`）
- 返回的交点按到 pa 的距离由近到远排序；无实交点时返回 `false, false`（抛物线）或 `pa, pb`（双曲线）

> 更通用的做法是直接用全局 `intersection(L, CO)`，宏包会根据曲线类型自动分派，目前仅支持直线与圆锥曲线的交点。

**直线与圆锥曲线交点示例**（官方）：

```lua
\directlua{
  init_elements()
  z.A = point(0,0)  z.B = point(4,-2)
  L.dir = line(z.A,z.B)
  z.F = point(2,2)
  CO.EL = conic(z.F,L.dir,0.8)
  CO.PA = conic(z.F,L.dir,1)
  CO.HY = conic(z.F,L.dir,1.2)
  PA.EL = CO.EL:points(0,1,50)
  PA.PA = CO.PA:points(-5,5,50)
  PA.HY = CO.HY:points(-5,5,50)
  z.x = L.dir:report(-3, CO.EL.K)
  z.y = L.dir:report(3, CO.EL.K)
  z.r = point(0,4)
  z.s = z.r + point(0,2)
  L.rs = line(z.r,z.s)
  z.I_1 = intersection(L.rs, CO.EL)
  z.I_2 = intersection(L.rs, CO.PA)
  z.I_3, _ = intersection(L.rs, CO.HY)
}
```

### 5.12 `common_tangent(E2, which)` — 两椭圆公切线

```lua
L.t1, L.t2 = CO.E1:common_tangent(CO.E2)              -- 外公切线（默认）
L.t1, L.t2 = CO.E1:common_tangent(CO.E2, "internal")  -- 内公切线
```

- 仅当两条曲线都是椭圆时有效，否则返回 `nil, nil`
- 在 E1 的局部坐标系中参数化 E2，用椭圆「内积」判别式 `D(t) = ⟨p,p'⟩² − ⟨p',p'⟩(⟨p,p⟩−1)` 求切点，再用 `tkz.fsolve` 数值求解 `t ∈ [−π, π]`
- 返回 E1 侧与 E2 侧各一条直线（`line:new(a,b)`、`line:new(c,d)`）

### 5.13 `get_t_from_point(z)` 与分类型求参

```lua
t = CO:get_t_from_point(z.M)    -- 自动按 e 分派
t = CO:get_t_parabola(z.M)
t = CO:get_t_ellipse(z.M)
t = CO:get_t_hyperbola(z.M)
```

- 抛物线/双曲线：把点投影到准线，取到 K 的有向距离
- 椭圆：先用 `inverse_affinity_ellipse` 把点映射回辅助圆，再用归一化角 `a/tkz.tau` 得到 t ∈ [0,1)

---

## 六、全局辅助函数（`functions_conics.lua`）

### 6.1 参数换算函数

| 函数 | 作用 |
|---|---|
| `get_a(h, e)` | 由 h、e 求半长轴 a（e=1 返回 nil） |
| `get_b(h, e)` | 求半短轴 b |
| `get_c(h, e)` | 求中心到焦点距离 c |
| `get_subtype(e)` | 由 e 返回 `"parabola"` / `"ellipse"` / `"hyperbola"` |
| `next_focus(F, K, e, h)` | 求第二焦点 Fb |
| `conic_center(F, K, e, h)` | 求中心 |
| `get_vertex(F, K, e, h)` | 求顶点（抛物线为 KF 中点） |
| `get_covertex(F, K, e, h)` | 求共顶点 |
| `get_minor_axis(F, K, e, h)` | 求副轴（过共顶点及其对称点） |

### 6.2 采样函数

| 函数 | 作用 |
|---|---|
| `get_points_conic_(Co, ta, tb, nb)` | 按类型分派采样 |
| `get_points_sym_conic_(Co, ta, tb, nb)` | 对称采样（双曲线另一支） |
| `get_points_parabola(C, ta, tb, nb)` | 抛物线逐点构造 |
| `get_points_hyperbola(C, ta, tb, nb)` | 双曲线逐点构造 |
| `get_points_hyperbola_sym(C, ta, tb, nb)` | 双曲线对称支逐点构造 |
| `get_points_ellipse(C, x, y, nb)` | 椭圆逐点构造（辅助圆 + 仿射） |
| `get_one_point_conic_(C, t)` | 按类型分派取单点 |
| `get_one_point_parabola` / `get_one_point_hyperbola` / `get_one_point_ellipse` | 分类型取单点 |
| `get_one_point_hyperbola_ii(C, t)` | 双曲线另一支单点 |

### 6.3 位置判定函数（内部）

| 函数 | 作用 |
|---|---|
| `EL_in_out(CO, pt)` / `PA_in_out(PA, pt)` / `HY_in_out(HY, pt)` | 布尔内外判定（旧 API 底层） |
| `EL_position_` / `PA_position_` / `HY_position_` | 三态位置判定（`"IN"`/`"ON"`/`"OUT"`，新 API 底层） |

### 6.4 特殊构造辅助函数

| 函数 | 语法 | 作用 |
|---|---|---|
| `EL_bifocal` | `EL_bifocal(Fa, Fb, x)` | 双焦点 + 定和构造椭圆；x 为数（2a）或椭圆上一点 |
| `HY_bifocal` | `HY_bifocal(Fa, Fb, x)` | 双焦点 + 定差构造双曲线；x 为数或曲线上一点 |
| `EL_points` | `EL_points(center, vertex, covertex)` | 中心 + 顶点 + 共顶点构造椭圆 |
| `EL_radii` | `EL_radii(center, ra, rb, angle)` | 中心 + 半轴长 + 倾角构造椭圆 |
| `PA_dir` | `PA_dir(F, A, B)` | 由焦点 F 与准线上两点 A、B 求抛物线准线（两圆的公切线） |
| `PA_focus` | `PA_focus(D, pA, pB)` | 由准线 D 与两点求抛物线焦点（两圆交点） |

**双焦点构造椭圆示例**：

```lua
\directlua{
  init_elements()
  z.A = point(-2, 0)  z.B = point(2, 0)   -- 两焦点
  z.M = point(0, 2)                        -- 椭圆上一点（定和 = MA+MB）
  CO.EL = conic(EL_bifocal(z.A, z.B, z.M))
  PA.curve = CO.EL:points(0, 1, 60)
}
\begin{tikzpicture}
  \tkzGetNodes
  \tkzDrawCoordinates[smooth](PA.curve)
  \tkzDrawPoints(A,B,M)
\end{tikzpicture}
```

### 6.5 一般二次方程（系数表）工具

二次方程形式：`A·x² + B·x·y + C·y² + D·x + E·y + F = 0`

| 函数 | 作用 |
|---|---|
| `search_ellipse(s1,...,s5)` | 由 z 表中五个点的**名字**求系数表 `{A,B,C,D,E,F}` |
| `search_ellipse_(z1,...,z5)` | 由五个 point 对象求系数表 |
| `matrix_conic(coefficients)` | 由系数表生成 3×3 矩阵 |
| `search_center_ellipse(coefficients)` | 求二次曲线的中心 |
| `ellipse_axes_angle(coefficients)` | 求中心、半长轴 ra、半短轴 rb、倾角 angle |
| `test_ellipse(pt, coefficients)` | 代入点检验（返回结果用于判定在曲线上否） |
| `test_angle_major(...)` | 判定长轴角度 |
| `define_ellipse(coefficients)` | 由系数表构造 `(F, L, e)` 参数三元组 |
| `EL_five_points(z1,...,z5)` | 由五点直接求 `(F, L, e)`，供 `conic()` 使用 |
| `inverse_affinity_ellipse(C, z)` | 把椭圆上的点映射回辅助圆 |

**五点定椭圆示例**：

```lua
\directlua{
  init_elements()
  z.A = point(-3,0)  z.B = point(3,0)
  z.C = point(0,2)   z.D = point(0,-2)
  z.E = point(2,1.5)
  CO.EL = conic(EL_five_points(z.A,z.B,z.C,z.D,z.E))
  PA.curve = CO.EL:points(0, 1, 80)
}
\begin{tikzpicture}
  \tkzGetNodes
  \tkzDrawCoordinates[smooth](PA.curve)
  \tkzDrawPoints(A,B,C,D,E)
\end{tikzpicture}
```

---

## 七、完整示例：三种曲线、切线与渐近线

```lua
% !TEX TS-program = lualatex
\documentclass{standalone}
\usepackage{xcolor}
\usepackage[mini]{tkz-euclide}
\usepackage{tkz-elements}
\begin{document}
\directlua{
  init_elements()
  z.A = point(0,0)  z.B = point(4,-2)
  L.dir = line(z.A,z.B)
  z.F = point(2,2)
  CO.EL = conic(z.F,L.dir,0.8)
  CO.PA = conic(z.F,L.dir,1)
  CO.HY = conic(z.F,L.dir,1.2)

  PA.EL = CO.EL:points(0,1,60)
  PA.PA = CO.PA:points(-5,5,60)
  PA.HY = CO.HY:points(-5,5,60)

  z.X1 = CO.EL:point(0.3)
  z.X2 = CO.PA:point(3)
  z.X3 = CO.HY:point(3)
  L.t1 = CO.EL:tangent_at(z.X1)
  L.t2 = CO.PA:tangent_at(z.X2)
  L.t3 = CO.HY:tangent_at(z.X3)

  L.a1, L.a2 = CO.HY:asymptotes()
  z.K = CO.EL.K
}
\begin{tikzpicture}[scale=.7]
  \tkzGetNodes
  \tkzDrawCoordinates[smooth,blue](PA.EL)
  \tkzDrawCoordinates[smooth,red](PA.PA)
  \tkzDrawCoordinates[smooth,green](PA.HY)
  \tkzDrawLines[add=.5 and .5,dashed](a1,a2)
  \tkzDrawPoints(F,K,X1,X2,X3)
  \tkzLabelPoints(F,K,X1,X2,X3)
\end{tikzpicture}
\end{document}
```

---

## 八、注意事项与常见错误

1. **旧 `ellipse` 类已废弃**：统一使用 `conic`。旧的「中心 + 顶点 + 共顶点」定义仍可用，但需经 `EL_points` / `EL_bifocal` 等辅助函数转换。
2. **抛物线无中心、无第二焦点**：访问 `center`、`covertex`、`Fb`、`a`、`b`、`c` 会得到 `nil`；调用 `antipode()` 会报错。
3. **`asymptotes()` 仅双曲线有效**：其他类型会 `tex.error`。
4. **`orthoptic()` 对双曲线有条件**：仅 `1 < e < √2` 时返回圆；e ≥ √2 时函数返回 nil（源码无返回分支）。
5. **参数 t 的含义因类型而异**：椭圆 t ∈ [0,1)（周期参数）；抛物线/双曲线 t 为准线上的有向距离。不要混用。
6. **`in_out` 已弃用**：新代码推荐 `position()` 获得 `"IN"`/`"ON"`/`"OUT"` 三态结果。
7. **`intersection` 目前仅支持直线与圆锥曲线**，曲线与曲线交点需用专门方法（如 `common_tangent`）或自行求解。
8. **采样点数 `nb`**：越大越平滑但编译越慢，常用 40–80；绘制时配合 `\tkzDrawCoordinates[smooth]`。
9. **自定义存储表**：若不沿用 `CO`，自定义表需自行初始化；`init_elements()` 只重置约定表名。
10. **common_tangent 仅两椭圆**：使用数值求解 `tkz.fsolve`，复杂位置关系下可能无解并返回 nil。

---

## 附录：源码位置对照

| 内容 | 文件 | 行号范围 |
|---|---|---|
| conic 类定义与 19 个方法 | `latex/tkz_elements_conic.lua` | 41–674 |
| 参数换算（`get_a/b/c` 等） | `latex/tkz_elements_functions_conics.lua` | 6–94 |
| 逐点采样函数 | `latex/tkz_elements_functions_conics.lua` | 98–228 |
| 位置判定（`EL/PA/HY_in_out`） | `latex/tkz_elements_functions_conics.lua` | 230–264 |
| 特殊构造（双焦点、五点等） | `latex/tkz_elements_functions_conics.lua` | 266–333, 476–521 |
| 二次方程系数工具 | `latex/tkz_elements_functions_conics.lua` | 335–474 |
| 官方类文档 | `doc/latex1/TKZdoc-elements-classes-conic.tex` | 2618 行 |
