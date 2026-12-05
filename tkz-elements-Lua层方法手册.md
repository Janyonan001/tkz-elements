# `tkz-elements` Lua 层类方法与函数手册

> 基于 v5.06c（2026/04/11）`latex/tkz_elements_*.lua` 全部 31 个模块整理，覆盖 **545 个类方法 + 253 个全局函数**。
> 结合官方文档 `doc/latex1/` 的类章节整理中文说明。命令式 TeX 接口见《tkz-elements 命令汇总》。

---

## 目录与阅读指南

宏包采用面向对象设计：几何对象存于全局表，通过**冒号方法**调用。全局函数（如 `intersection`、`tkz.midpoint`、`polar`）直接用 `函数名(参数)` 调用。

| 全局表 | 存放对象 | 构造示例 |
|---|---|---|
| `z` | 点 point | `z.A = point(0,0)` |
| `L` | 直线 line | `L.AB = line(z.A,z.B)` |
| `C` | 圆 circle | `C.AB = circle(z.A,z.B)` |
| `T` | 三角形 triangle | `T.ABC = triangle(z.A,z.B,z.C)` |
| `CO` | 圆锥曲线 conic | `CO.E = conic(...)` |
| `PA` | 路径 path | `PA.p = path()` |
| `LP` | 点列表 list_point | `LP.p = list_point()` |
| `V` | 向量 vector | `V.v = vector(z.A,z.B)` |
| `M` | 矩阵 matrix | `M.m = matrix(...)` |
| `S`/`R`/`Q`/`RP`/`O` | 正方形/矩形/四边形/正多边形/平行四边形 | — |
| `A` | 角 angle | `A.abc = angle(z.A,z.B,z.C)` |
| `F`/`PF` | 函数/参数函数曲线 | — |

> 约定：`init_elements()` 清空上述所有表；每个图形前调用一次。`EPS` 为数值容差参数，默认取 `tkz.epsilon`。`swap`/`side` 参数取 `"swap"`/`"cw"`/`"ccw"` 控制构造方向。

---

## 第一部分：类方法

### 1. point（点 / 复数）

平面上的点以复数（affix）表示，字段 `re`（横坐标）、`im`（纵坐标）、`type="point"`、`arg`（辐角）、`mod`（模）。存储在全局表 `z` 中，如 `z.A = point(0,0)`。支持 `+ - * / ^ ..` 等运算符重载。

| 方法签名 | 说明 |
|---|---|
`point:PPP(a, b)` | 三点定圆（外接圆）
`point:__add(z1, z2)` | 加法运算符重载
`point:__concat(z1, z2)` | 连接运算符重载（点积）
`point:__div(z1, z2)` | 除法运算符重载
`point:__eq(z1, z2)` | 相等比较重载
`point:__mul(z1, z2)` | 乘法运算符重载
`point:__pow(z1, z2)` | 幂运算符重载（叉积/行列式）
`point:__sub(z1, z2)` | 减法运算符重载
`point:__tonumber(z)` | 数值转换重载
`point:__tostring(z)` | 字符串转换（用于绘图输出）
`point:__unm(z)` | 一元负号重载
`point:abs(z)` | 复数的模（绝对值）
`point:arg(z)` | 复数的辐角
`point:at(z)` | 以指定点为基准放置
`point:conj(z)` | 复数的共轭
`point:east(d)` | 正东方向取点
`point:get(z)` | 取出对象的定义元素或坐标
`point:homothety(coeff, ...)` | 位似变换，以当前点为中心
`point:identity(pt)` | 判断两点是否重合（恒等）
`point:length(p)` | 两点间距离
`point:mod(z)` | 复数的模
`point:new(a, b)` | 构造函数，创建几何对象
`point:norm(z)` | 范数/模长
`point:normalize()` | 单位化/取方向
`point:normalize_from(p)` | 以指定点为基准单位化
`point:north(d)` | 正北方向取点
`point:orthogonal(d)` | 构造正交方向点
`point:polar(radius, phi)` | 极坐标生成点
`point:polar_deg(radius, phi)` | 角度制极坐标生成点
`point:power(z, n)` | 点对圆的幂
`point:print()` | 打印输出
`point:rotation(angle, ...)` | 旋转变换
`point:rotation_pt(angle, pt)` | 绕指定点旋转
`point:scale(kx, ky)` | 缩放
`point:set_rotation(angle, ...)` | 设置旋转变换
`point:set_symmetry(...)` | 设置对称变换
`point:shift_collinear_to(B, dist)` | 沿共线方向平移指定距离
`point:shift_orthogonal_to(B, dist)` | 沿垂直方向平移指定距离
`point:south(d)` | 正南方向取点
`point:sqrt(z)` | 平方根
`point:symmetry(...)` | 对称变换
`point:to_tikz()` | 转为 TikZ 坐标格式
`point:west(d)` | 正西方向取点

### 2. line（直线）

由两点 `pa`、`pb` 定义的有向直线。存储在 `L` 表中，如 `L.AB = line(z.A,z.B)`。对象含 `pa`、`pb`、`type="line"`。

| 方法签名 | 说明 |
|---|---|
`line:LLL(L1, L2, which)` | 三线问题
`line:LLP(L, p)` | 线线点问题
`line:LPP(a, b)` | 线点点问题
`line:_as(a, phi, swap)` | 由底边、边长与邻角构造三角形（从第二端点起算）
`line:a_s(a, phi, swap)` | 由底边、一边及该边的对角构造三角形
`line:abscissa_(pt, EPS)` | 判断点相对直线的横坐标位置
`line:affinity(...)` | 仿射变换
`line:apollonius(k)` | 阿波罗尼斯
`line:barycenter(ka, kb)` | 重心/质心
`line:circle(swap)` | 构造圆
`line:circle_swap()` | 交换圆的圆心与通过点
`line:collinear_at(pt, k)` | 过指定点作平行方向点
`line:collinear_at_distance(d)` | 作距离为 d 的平行线
`line:diameter()` | 直径构造
`line:distance(pt)` | 点到对象的距离
`line:divine(swap)` | 构造 divine（黄金钝角等腰）三角形
`line:egyptian(swap)` | 构造 3-4-5 埃及直角三角形
`line:equidistant_with(L2, choice)` | 等距线
`line:equilateral(swap)` | 以线段为底构造等边三角形
`line:get(i)` | 取出对象的定义元素或坐标
`line:gold(swap)` | 构造黄金比例直角三角形
`line:gold_ratio()` | 黄金比分割点
`line:golden(swap)` | 黄金
`line:half(swap)` | 构造两直角边比 1:2 的直角三角形
`line:harmonic(mode, arg)` | 调和分割统一接口
`line:harmonic_both(k)` | 内外调和分割两点
`line:harmonic_ext(pt)` | 外调和分割点
`line:harmonic_int(pt)` | 内调和分割点
`line:in_out(pt, EPS)` | 内外判定
`line:is_equidistant(p)` | 判断是否等距
`line:is_orthogonal(L)` | 判断是否垂直
`line:is_parallel(L)` | 判断是否平行
`line:isosceles(a, swap)` | 以线段为底构造等腰三角形
`line:ll_from(pt)` | 过指定点作平行线
`line:mediator()` | 中垂线
`line:midpoint()` | 中点
`line:new(za, zb)` | 构造函数，创建几何对象
`line:normalize()` | 单位化/取方向
`line:normalize_inv()` | 反向单位化
`line:on_segment(pt, EPS)` | 点是否在线段上
`line:ortho_from(pt)` | 过指定点作垂线
`line:orthogonal_at(pt, k)` | 过指定点构造正交点
`line:path(nb)` | 生成路径
`line:point(t)` | 取三角形参数点
`line:position(obj, EPS)` | 位置关系判定
`line:position_segment(pt, EPS)` | 点在 segment 上的位置
`line:projection(...)` | 投影
`line:projection_ll(...)` | 平行投影
`line:random()` | 随机取点
`line:reflection(...)` | 轴对称反射
`line:report(d, pt)` | 沿直线方向定距取点
`line:s_a(a, phi, swap)` | 由底边、边长及对角构造三角形
`line:s_s(a, b, swap)` | 由底边与两边长构造三角形
`line:sa_(a, phi, swap)` | 由底边、边长及夹角构造三角形
`line:school(swap)` | 构造 30°-60°-90° 直角三角形
`line:set_affinity(...)` | 设置仿射变换
`line:set_projection(...)` | 设置投影
`line:set_projection_ll(...)` | 设置平行投影
`line:set_reflection(...)` | 设置轴对称反射
`line:set_translation(...)` | 设置平移变换
`line:side_line(pt)` | 判断点位于直线哪一侧
`line:square(swap)` | 正方形
`line:swap_line()` | 交换直线定义点（反向）
`line:symmetry_axial_C(obj)` | 对称
`line:symmetry_axial_L(obj)` | 对称
`line:symmetry_axial_T(obj)` | 对称
`line:translation(...)` | 平移变换
`line:translation_C(obj)` | 平移圆
`line:translation_L(obj)` | 平移直线
`line:translation_T(obj)` | 平移三角形
`line:translation_pt(pt)` | 平移点
`line:two_angles(alpha, beta, swap)` | 角
`line:where_on_line(pt, EPS)` | 点沿有向直线的位置参数

### 3. circle（圆）

由圆心和圆上一点（through 点）定义，或由圆心与半径定义。存储在 `C` 表中，如 `C.AB = circle(z.A,z.B)`。

| 方法签名 | 说明 |
|---|---|
`circle:CCC(C2, C3, opts)` | 三圆相切问题
`circle:CCC_gergonne(C2, C3, opts)` | 三圆相切（Gergonne 解）
`circle:CCC_viete_core(C2, C3, opts)` | 三圆相切（Vieta 核心）
`circle:CCL(C2, D, EPS)` | 圆圆线问题
`circle:CCL_DDD(C2, D)` | 圆圆线判别式解
`circle:CCL_ISD(C2, D)` | 圆圆线内解
`circle:CCL_ITT(C2, D)` | 圆圆线切解
`circle:CCP(C, p, mode)` | 圆圆点问题（过两点作圆并相切）
`circle:CLL(L1, L2, choice, inside)` | 圆线线问题
`circle:CLL_all(L1, L2)` | 圆线线全部解
`circle:CLL_parallel(L1, L2)` | 圆与平行线相切
`circle:CLP(l, p, which)` | 圆线点问题
`circle:CPP(a, b)` | 点圆圆问题
`circle:antipode(pt)` | 对径点
`circle:are_circles_tangents(C, EPS)` | 判断两圆是否相切
`circle:circles_position(C, EPS)` | 两圆位置关系
`circle:common_tangent(C, mode, EPS)` | 公切线
`circle:diameter(za, zb)` | 直径构造
`circle:draw()` | 绘制圆
`circle:external_similitude(C)` | 外相似中心
`circle:external_tangent(C)` | 外公切线
`circle:get(i)` | 取出对象的定义元素或坐标
`circle:in_disk(p, EPS)` | 点在圆内（含边界）
`circle:in_disk_strict(p, EPS)` | 点在圆内（严格）
`circle:internal_similitude(C)` | 内相似中心
`circle:internal_tangent(C)` | 内公切线
`circle:inversion(...)` | 反演
`circle:inversion_C(C)` | 圆反演
`circle:inversion_L(L)` | 直线反演
`circle:inversion_neg(obj)` | 负反演
`circle:is_disjoint(L)` | 判断是否相离
`circle:is_secant(L, EPS)` | 判断是否相交
`circle:is_tangent(L, EPS)` | 判断是否相切
`circle:line_position(L, EPS)` | 直线与对象的位置关系
`circle:lines_position(L1, L2, mode)` | 直线与圆位置关系
`circle:midarc(z1, z2)` | 弧中点
`circle:midcircle(obj, EPS)` | 中圆
`circle:new(c, t)` | 构造函数，创建几何对象
`circle:on_circle(p, EPS)` | 点是否在圆上
`circle:orthogonal_from(pt)` | 正交圆
`circle:orthogonal_through(pta, ptb, EPS)` | 过两点作垂线
`circle:out_disk_strict(p, EPS)` | 点在圆外（严格）
`circle:path(za, zb, nb)` | 生成路径
`circle:point(t, P, EPS)` | 取三角形参数点
`circle:point_arc(za, zb, t)` | 圆弧上的点
`circle:polar(p)` | 极坐标生成点
`circle:pole(L, EPS)` | 求直线关于圆的极点
`circle:position(obj, EPS)` | 位置关系判定
`circle:position(obj, EPS)` | 位置关系判定
`circle:position_disk(p, EPS)` | 点相对圆盘位置
`circle:power(pt)` | 点对圆的幂
`circle:radical_axis(C)` | 根轴
`circle:radical_center(C1, C2)` | 根心
`circle:radical_circle(C1, C2)` | 根圆
`circle:radius(center, radius)` | 圆半径构造
`circle:random(inside)` | 随机取点
`circle:set_inversion(...)` | 设置反演
`circle:similitude(C, mode)` | 相似中心
`circle:tangent_at(pt)` | 过圆上一点的切线
`circle:tangent_from(pt)` | 从圆外一点引切线
`circle:tangent_parallel(L)` | 平行切线

### 4. triangle（三角形）

由三个顶点定义，提供极其丰富的三角形中心、特殊点、特殊圆、变换方法（约 146 个）。存储在 `T` 表中，如 `T.ABC = triangle(z.A,z.B,z.C)`。三角形还提供 `.ab`、`.bc`、`.ca` 三条边（line 对象）及 `.abc` 等成员。

| 方法签名 | 说明 |
|---|---|
`triangle:LLL(which)` | 三线问题
`triangle:adams_circle()` | 亚当斯圆
`triangle:adams_points()` | 亚当斯点集
`triangle:altitude(arg)` | 高线
`triangle:anti()` | 反三角形
`triangle:anticomplement(p)` | 反补三角形
`triangle:antiparallel(pt, arg)` | 反平行线
`triangle:apollonius_circle(side, EPS)` | 阿波罗尼斯圆
`triangle:apollonius_point()` | 阿波罗尼斯点
`triangle:apollonius_points(side, EPS)` | 阿波罗尼斯点集
`triangle:area()` | 面积
`triangle:barycenter(ka, kb, kc)` | 重心/质心
`triangle:barycentric_coordinates(pt)` | 重心坐标
`triangle:base(u, v)` | 底边
`triangle:bevan_circle()` | Bevan 圆
`triangle:bevan_point()` | Bevan 点
`triangle:bisector(arg)` | 角平分线
`triangle:bisector_ext(arg)` | 外角平分线
`triangle:brocard_axis()` | 布洛卡轴
`triangle:brocard_inellipse()` | 布洛卡、内切椭圆、椭圆
`triangle:brocard_midpoint()` | 布洛卡中点
`triangle:c_c(p, C)` | 见源码注释：Circle tangent to the sides originating from p and to the circle passing through the other two vertices. argument the ve
`triangle:cevian(p)` | 塞瓦线
`triangle:cevian_circle(p)` | 塞瓦圆
`triangle:cevian_point(p, q, eps)` | 塞瓦点
`triangle:check_acutangle(EPS)` | 判断是否锐角三角形
`triangle:check_equilateral(EPS)` | 判断是否等边三角形
`triangle:check_isosceles(EPS)` | 判断是否等腰三角形
`triangle:circum_circle()` | 外接圆
`triangle:circumcevian(pt)` | 塞瓦线
`triangle:complement(p)` | 补三角形
`triangle:contact()` | 接触三角形
`triangle:conway_center()` | 康威中心
`triangle:conway_circle()` | 康威圆
`triangle:conway_points()` | 康威点集
`triangle:ellipse_inscribed(spec, eps)` | 椭圆
`triangle:euler()` | 欧拉
`triangle:euler_circle()` | 欧拉圆（九点圆）
`triangle:euler_ellipse()` | 欧拉、椭圆
`triangle:euler_line()` | 欧拉线
`triangle:euler_points()` | 欧拉点集
`triangle:ex_circle(arg)` | 旁切圆
`triangle:excenter(pt)` | 旁心
`triangle:excentral()` | 旁心三角形
`triangle:extouch()` | 旁切接触三角形
`triangle:fermat_axis()` | 费马轴
`triangle:feuerbach()` | 费尔巴哈
`triangle:feuerbach_apollonius(EPS)` | 阿波罗尼斯、费尔巴哈
`triangle:feuerbach_apollonius_k181(EPS)` | 阿波罗尼斯、费尔巴哈
`triangle:feuerbach_point()` | 费尔巴哈点
`triangle:first_brocard_point()` | 第一布洛卡点
`triangle:first_fermat_point()` | 第一费马点
`triangle:first_lemoine_circle()` | 第一勒穆瓦讷圆
`triangle:first_lemoine_points()` | 第一勒穆瓦讷点集
`triangle:gergonne_point()` | 热尔岗点
`triangle:get(i)` | 取出对象的定义元素或坐标
`triangle:get_angle(arg)` | 求有向角
`triangle:in_circle()` | 内切圆
`triangle:in_out(pt, strict)` | 内外判定
`triangle:incentral()` | 内心三角形
`triangle:intouch()` | 内切接触三角形
`triangle:isodynamic_points()` | 等动力点
`triangle:isogonal(pt)` | 等角共轭
`triangle:isotomic(p)` | 等截共轭
`triangle:kenmotu_circle()` | Kenmotu 圆
`triangle:kenmotu_point()` | Kenmotu 点
`triangle:kenmotu_points()` | Kenmotu 点集
`triangle:kiepert_hyperbola()` | 双曲线
`triangle:kiepert_parabola()` | 抛物线
`triangle:kimberling(n)` | Kimberling 中心点
`triangle:lamoen_circle()` | Lamoen 圆
`triangle:lamoen_points()` | Lamoen 点集
`triangle:lemoine()` | 勒穆瓦讷
`triangle:lemoine_axis()` | 勒穆瓦讷轴
`triangle:lemoine_inellipse()` | 勒穆瓦讷、内切椭圆、椭圆
`triangle:macbeath()` | MacBeath 三角形（MacBeath 内切椭圆的接触三角形）
`triangle:macbeath_inellipse()` | MacBeath、内切椭圆、椭圆
`triangle:macbeath_point()` | MacBeath 点
`triangle:mandart_inellipse()` | 内切椭圆、椭圆
`triangle:medial()` | 中点三角形
`triangle:medial_points()` | 中点集
`triangle:mediator(arg)` | 中垂线
`triangle:mittenpunkt_point()` | 旁心三角形内心（Mittenpunkt）
`triangle:mixtilinear_incircle(arg)` | 混合内切圆
`triangle:morley()` | 莫利三角形
`triangle:nagel_point()` | 纳格尔点
`triangle:napoleon(swap)` | 拿破仑三角形
`triangle:new(za, zb, zc)` | 构造函数，创建几何对象
`triangle:nine_points()` | 九点圆
`triangle:on_triangle(pt, EPS)` | 判断点是否在三角形上
`triangle:orthic()` | 垂足三角形
`triangle:orthic_axis()` | 垂足轴
`triangle:orthic_axis_points()` | 垂足轴点集
`triangle:orthic_inellipse()` | 垂足、内切椭圆、椭圆
`triangle:orthic_points()` | 垂足点集
`triangle:orthopole(l, EPS)` | 正交极
`triangle:parallelogram()` | 平行四边形
`triangle:parameter(p)` | 参数
`triangle:path(p1, p2)` | 生成路径
`triangle:pedal(pt)` | 垂足三角形（一般）
`triangle:pedal_circle(pt)` | 垂足圆
`triangle:point(t)` | 取三角形参数点
`triangle:poncelet_point(pt)` | 庞斯列点
`triangle:position(p, EPS)` | 位置关系判定
`triangle:projection()` | 投影
`triangle:projections(p)` | 投影点集
`triangle:radical_circle()` | 根圆
`triangle:random(inside)` | 随机取点
`triangle:reflection()` | 轴对称反射
`triangle:reflections(p)` | 多个反射
`triangle:second_brocard_point()` | 第二布洛卡点
`triangle:second_fermat_point()` | 第二费马点
`triangle:second_lemoine_circle()` | 第二勒穆瓦讷圆
`triangle:second_lemoine_points()` | 第二勒穆瓦讷点集
`triangle:simson_line(pt)` | 西姆松线
`triangle:soddy(outer)` | 索迪构造
`triangle:soddy_center(outer)` | 索迪中心
`triangle:soddy_circle(outer)` | 索迪圆
`triangle:soddy_line()` | 索迪线
`triangle:soddy_points()` | 索迪点集
`triangle:spieker_center()` | 斯皮克中心
`triangle:spieker_circle()` | 斯皮克圆
`triangle:square_inscribed(permutation)` | 内接正方形
`triangle:steiner_circumellipse()` | 施泰纳、外接椭圆、椭圆
`triangle:steiner_inellipse()` | 施泰纳、内切椭圆、椭圆
`triangle:steiner_line(pt)` | 施泰纳线
`triangle:symmedial_circle()` | 对称中线圆
`triangle:symmedian()` | 对称中线
`triangle:symmedian_line(arg)` | 对称中线
`triangle:symmedian_point()` | 中线的对称中线交点
`triangle:tangential()` | 切线三角形
`triangle:tangential_points()` | 切点集
`triangle:taylor_circle()` | 泰勒圆
`triangle:taylor_points()` | 泰勒点集
`triangle:the_apollonius_center()` | 阿波罗尼斯中心
`triangle:the_apollonius_circle()` | 阿波罗尼斯圆
`triangle:thebault_circles(p)` | Thebault 圆
`triangle:three_apollonius_circles()` | 三个阿波罗尼斯圆
`triangle:three_tangent_circles()` | 三切圆
`triangle:trilinear(a, b, c)` | 三线坐标
`triangle:trilinear_coordinates(pt)` | 三线坐标
`triangle:trilinear_to_d(x, y, z)` | 三线坐标转实际距离
`triangle:trisector(arg)` | 三等分线
`triangle:yiu()` | Yiu 三角形（Yiu 圆圆心构成的三角形）
`triangle:yiu_centers()` | Yiu 中心点
`triangle:yiu_circles()` | 圆

### 5. path（路径 / 点列）

有序点列，是 Lua 计算与 TikZ 绘图之间的桥梁。存储在 `PA` 表中。支持 `__tostring` 以便被绘图宏直接输出。

| 方法签名 | 说明 |
|---|---|
`path:__add(p1, p2)` | 加法运算符重载
`path:__sub(p1, p2)` | 减法运算符重载
`path:__tostring()` | 字符串转换（用于绘图输出）
`path:__unm(p)` | 一元负号重载
`path:add_pair_to_path(z1, z2, decimals)` | 向路径追加一段坐标对
`path:add_point(z, decimals)` | 向路径追加一点
`path:close()` | 闭合路径（末尾重复首点）
`path:concat(sep)` | 拼接坐标字符串
`path:concat_rawpair(sep)` | 拼接原始坐标对字符串
`path:copy()` | 深拷贝对象
`path:count()` | 返回点/顶点数量
`path:get_number_path(i)` | 取路径第 i 点的数值坐标
`path:get_point(i)` | 按索引取出点
`path:get_rawpair_list()` | 取原始 (x,y) 坐标列表
`path:homothety(center, k)` | 位似变换，以当前点为中心
`path:iter()` | 迭代器，返回 (i,x,y)
`path:map(fx, fy)` | 对每个元素应用变换
`path:new(data)` | 构造函数，创建几何对象
`path:rotate(center, theta)` | 旋转
`path:scale(kx, ky)` | 缩放
`path:show()` | 打印对象以调试
`path:sub(i1, i2)` | 取子区间/子路径
`path:translate(dx, dy)` | 平移

### 6. list_point（点列表）

可增长的点容器，支持追加、合并、映射、重心、包围盒等。存储在 `LP` 表中。

| 方法签名 | 说明 |
|---|---|
`list_point:add(p)` | 追加元素
`list_point:as_path()` | 转换为 path 对象
`list_point:barycenter()` | 重心/质心
`list_point:bbox()` | 返回点集的包围盒 (xmin,ymin,xmax,ymax)
`list_point:clear()` | 清空容器
`list_point:extend(pl)` | 合并/扩展点集
`list_point:foreach(f)` | 遍历每个元素
`list_point:get(i)` | 取出对象的定义元素或坐标
`list_point:len()` | 返回元素个数
`list_point:map(f)` | 对每个元素应用变换
`list_point:new(...)` | 构造函数，创建几何对象
`list_point:to_tikz_path()` | 转为 TikZ 路径格式
`list_point:unpack()` | 展开为独立返回值

### 7. vector（向量）

由起点 `tail` 和终点定义，支持加减、数乘、点积、叉积、旋转、正交化等。

| 方法签名 | 说明 |
|---|---|
`vector:__add(v1, v2)` | 加法运算符重载
`vector:__concat(v1, v2)` | 连接运算符重载（点积）
`vector:__mul(a, b)` | 乘法运算符重载
`vector:__pow(v1, v2)` | 幂运算符重载（叉积/行列式）
`vector:__sub(v1, v2)` | 减法运算符重载
`vector:__unm(v)` | 一元负号重载
`vector:add(ve)` | 追加元素
`vector:angle_to(v)` | 两向量夹角
`vector:at(zc)` | 以指定点为基准放置
`vector:cross(v)` | 叉积（行列式）
`vector:dot(v)` | 点积
`vector:get()` | 取出对象的定义元素或坐标
`vector:is_orthogonal(v, EPS)` | 判断是否垂直
`vector:is_parallel(v, EPS)` | 判断是否平行
`vector:is_zero(EPS)` | 是否为零
`vector:new(za, zb)` | 构造函数，创建几何对象
`vector:normalize()` | 单位化/取方向
`vector:orthogonal(side, length)` | 构造正交方向点
`vector:rotate(theta)` | 旋转
`vector:scale(d)` | 缩放

### 8. matrix（矩阵）

以二维数组表示，支持行列式、转置、逆、伴随、齐次坐标、仿射变换矩阵等。

| 方法签名 | 说明 |
|---|---|
`matrix:__add(m1, m2)` | 加法运算符重载
`matrix:__eq(A, B)` | 相等比较重载
`matrix:__mul(m1, m2)` | 乘法运算符重载
`matrix:__pow(m, exp)` | 幂运算符重载（叉积/行列式）
`matrix:__sub(m1, m2)` | 减法运算符重载
`matrix:__tostring(A)` | 字符串转换（用于绘图输出）
`matrix:add_k_mul_row(target_row, source_row, k)` | 行加倍加
`matrix:add_k_mul_row_inplace(target_row, source_row, k)` | 行加倍加（原地）
`matrix:adjugate()` | 伴随矩阵
`matrix:augment_right(B)` | 右侧增广
`matrix:create(rows, cols)` | 创建指定行列数的矩阵
`matrix:diagonalize()` | 对角化
`matrix:gauss_jordan()` | 高斯-约当消元
`matrix:get(i, j)` | 取出对象的定义元素或坐标
`matrix:homogenization()` | 齐次化
`matrix:htm(phi, a, b, c, d)` | 齐次变换矩阵
`matrix:htm_apply(...)` | 应用齐次变换矩阵
`matrix:identity(n)` | 判断两点是否重合（恒等）
`matrix:inverse()` | 逆矩阵
`matrix:is_diagonal()` | 是否对角矩阵
`matrix:is_orthogonal()` | 判断是否垂直
`matrix:is_square()` | 是否正方形
`matrix:k_mul(n)` | 数乘
`matrix:k_mul_row(row, k)` | 行乘以系数
`matrix:k_mul_row_inplace(row, k)` | 行乘以系数（原地）
`matrix:left_block(k)` | 取左块
`matrix:new(value)` | 构造函数，创建几何对象
`matrix:print(style, fmt)` | 打印输出
`matrix:rank()` | 矩阵的秩
`matrix:right_block(k)` | 取右块
`matrix:row_vector(...)` | 取行向量
`matrix:square(n, ...)` | 正方形
`matrix:submatrix(r1, r2, c1, c2)` | 取子矩阵
`matrix:swap_rows(i, j)` | 交换两行
`matrix:swap_rows_inplace(i, j)` | 交换两行（原地）
`matrix:transpose()` | 转置
`matrix:vector(...)` | 向量

### 9. conic（圆锥曲线）

统一处理椭圆(EL)、双曲线(HY)、抛物线(PA)，支持焦点、顶点、离心率、切线、交点等。

| 方法签名 | 说明 |
|---|---|
`conic:antipode(pt)` | 对径点
`conic:asymptotes()` | 渐近线
`conic:common_tangent(E2, which)` | 公切线
`conic:get(i)` | 取出对象的定义元素或坐标
`conic:get_t_ellipse(z)` | 椭圆参数 t
`conic:get_t_from_point(z)` | 由点反求参数 t
`conic:get_t_hyperbola(z)` | 双曲线参数 t
`conic:get_t_parabola(z)` | 抛物线参数 t
`conic:in_out(pt, EPS)` | 内外判定
`conic:inter_Hy_line(pa, pb)` | 双曲线与直线交点
`conic:inter_Pa_line(pa, pb)` | 抛物线与直线交点
`conic:new(Fa, Di, ecc)` | 构造函数，创建几何对象
`conic:orthoptic()` | 正交圆
`conic:path(za, zb, nb, mode, dir)` | 生成路径
`conic:point(t, swap)` | 取三角形参数点
`conic:points(ta, tb, nb, swap)` | 三角形顶点集
`conic:position(pt, EPS)` | 位置关系判定
`conic:tangent_at(pt)` | 过圆上一点的切线
`conic:tangent_from(pt)` | 从圆外一点引切线

### 10. angle（角）

由三个点定义（如 `∠ABC`），可判断有向性、取角度。

| 方法签名 | 说明 |
|---|---|
`angle:get()` | 取出对象的定义元素或坐标
`angle:is_direct()` | 判断有向角是否为正（逆时针）
`angle:new(ps, pa, pb)` | 构造函数，创建几何对象

### 11. quadrilateral（四边形）

由四点定义的一般四边形。

| 方法签名 | 说明 |
|---|---|
`quadrilateral:area()` | 面积
`quadrilateral:get()` | 取出对象的定义元素或坐标
`quadrilateral:is_convex(EPS)` | 是否凸
`quadrilateral:is_cyclic()` | 是否共圆
`quadrilateral:new(pa, pb, pc, pd)` | 构造函数，创建几何对象
`quadrilateral:poncelet_point()` | 庞斯列点

### 12. parallelogram（平行四边形）

平行四边形对象。

| 方法签名 | 说明 |
|---|---|
`parallelogram:get()` | 取出对象的定义元素或坐标
`parallelogram:new(pa, pb, pc, pd)` | 构造函数，创建几何对象

### 13. rectangle（矩形）

矩形对象。

| 方法签名 | 说明 |
|---|---|
`rectangle:angle(zi, za, an)` | 角
`rectangle:diagonal(za, zc, swap)` | 对角线
`rectangle:get()` | 取出对象的定义元素或坐标
`rectangle:get_lengths()` | 取得各边长
`rectangle:gold(za, zb, swap)` | 构造黄金比例直角三角形
`rectangle:new(za, zb, zc, zd)` | 构造函数，创建几何对象
`rectangle:side(za, zb, d, swap)` | 边

### 14. square（正方形）

正方形对象。

| 方法签名 | 说明 |
|---|---|
`square:get()` | 取出对象的定义元素或坐标
`square:new(pa, pb, pc, pd)` | 构造函数，创建几何对象

### 15. regular_polygon（正多边形）

正 n 边形对象。

| 方法签名 | 说明 |
|---|---|
`regular_polygon:get(i)` | 取出对象的定义元素或坐标
`regular_polygon:incircle()` | 内切圆
`regular_polygon:name(nm)` | 对象名称
`regular_polygon:new(za, zb, nb)` | 构造函数，创建几何对象

### 16. fct（函数曲线）

用于绘制函数图像的对象。

| 方法签名 | 说明 |
|---|---|
`fct:compile()` | 编译
`fct:eval(x)` | 求值
`fct:half_tangents(x0, h)` | 半切线
`fct:new(expr_or_fn)` | 构造函数，创建几何对象
`fct:path(xmin, xmax, n)` | 生成路径
`fct:point(x)` | 取三角形参数点
`fct:set_scale(sx, sy)` | 设置缩放
`fct:tangent(x0, h, tol)` | 切线

### 17. pfct（参数函数曲线）

参数方程曲线对象。

| 方法签名 | 说明 |
|---|---|
`pfct:compile()` | 编译
`pfct:eval(t)` | 求值
`pfct:file(tmin, tmax, n, filename)` | 文件
`pfct:jobfile(tmin, tmax, n, suffix)` | 任务文件名
`pfct:map(fn)` | 对每个元素应用变换
`pfct:new(exprx, expry, env)` | 构造函数，创建几何对象
`pfct:path(tmin, tmax, n)` | 生成路径
`pfct:point(t)` | 取三角形参数点
`pfct:scale(sx, sy)` | 缩放
`pfct:set_map(fn)` | 设置映射
`pfct:set_scale(sx, sy)` | 设置缩放
`pfct:x(t)` | 取横坐标
`pfct:y(t)` | 取纵坐标

### 18. occs（运算记录）

记录运算过程的对象。

| 方法签名 | 说明 |
|---|---|
`occs:coordinates(pt)` | 坐标处理（抛物线构造上下文）
`occs:new(L, zO)` | 构造函数，创建几何对象

### 19. tkz（全局工具命名空间）

提供全局函数：交点、变换、点构造、数值工具等，是宏包的核心算法集合。

| 方法签名 | 说明 |
|---|---|
`tkz:GetNodes()` | 导出节点到 TikZ
`tkz:altitude(a, b, c)` | 高线
`tkz:angle_between_vectors(a, b, c, d)` | 两向量夹角
`tkz:angle_normalize(an)` | 角度归一化
`tkz:approx(x, y, EPS)` | 近似相等
`tkz:barycenter(...)` | 重心/质心
`tkz:bisector(a, b, c)` | 角平分线
`tkz:bisector_ext(a, b, c)` | 外角平分线
`tkz:cramer(...)` | 克拉默法则
`tkz:derivative(f, x0, accuracy)` | 导数
`tkz:display(z)` | 显示对象
`tkz:dot_product(a, b, c)` | 点积
`tkz:flush_coord_warnings()` | 输出坐标越界警告
`tkz:fsolve(f, a, b, n, opts)` | 数值求根
`tkz:get_angle(a, b, c)` | 求有向角
`tkz:get_angle_normalize(a, b, c)` | 归一化角
`tkz:inner_angle(pa, pb, pc)` | 求内角
`tkz:is_Inf(x)` | 是否无穷大
`tkz:is_NaN(x)` | 是否 NaN
`tkz:is_direct(pa, pb, pc)` | 判断有向角是否为正（逆时针）
`tkz:is_integer(x)` | 判断是否为整数
`tkz:is_linear(z1, z2, z3)` | 是否线性
`tkz:is_ortho(z1, z2, z3)` | 判断是否正交
`tkz:is_zero(x)` | 是否为零
`tkz:length(a, b)` | 两点间距离
`tkz:line_coefficients(xa, ya, xb, yb)` | 直线一般式系数
`tkz:midpoint(a, b)` | 中点
`tkz:midpoints(...)` | 多个中点
`tkz:near_integer(x, EPS)` | 是否接近整数
`tkz:nodes_from_paths(PAcenters, PAthrough, wbase, tbase, indice)` | 从路径生成节点
`tkz:notDef(x)` | 是否未定义
`tkz:orient2d(x1, y1, x2, y2, x3, y3)` | 三点定向（有符号面积）
`tkz:orthopole(a, b, c, l)` | 正交极
`tkz:parabola(a, b, c)` | 抛物线
`tkz:poncelet_point(a, b, c, d)` | 庞斯列点
`tkz:range(a, b, step)` | 范围
`tkz:register_coord_warning(name, x, y)` | 登记坐标越界警告
`tkz:reset_defaults()` | 重置默认值
`tkz:residue(x)` | 取余
`tkz:round(num, idp)` | 四舍五入
`tkz:set_nb_dec(n)` | 设置小数位数
`tkz:set_zero(x)` | 置零
`tkz:solve(...)` | 求解
`tkz:solve_cubic_(a, b, c, d)` | 解三次方程
`tkz:solve_cx_quadratic(a, b, c)` | 解复系数二次方程
`tkz:solve_linear_system(M, N)` | 解线性方程组
`tkz:solve_quadratic_(a, b, c)` | 解二次方程
`tkz:trisector(pa, pb, pc)` | 三等分线

### 20. utils（工具模块）

数值检查、取整、格式化等底层工具。

| 方法签名 | 说明 |
|---|---|
`utils:almost_equal(a, b, EPS)` | 近似相等
`utils:build_param_path_(g, tmin, tmax, n)` | 构造参数路径
`utils:build_path_(f, xmin, xmax, n)` | 构造路径
`utils:clamp(x, min_val, max_val)` | 限幅
`utils:compile_ft_(exprx, expry)` | 编译函数表
`utils:compile_fx_(expr)` | 编译表达式
`utils:format_coord(x, decimals)` | 格式化坐标
`utils:format_number(x, decimals)` | 格式化数值
`utils:format_point(z, decimals)` | 格式化点
`utils:parse_point(str)` | 解析点描述字符串
`utils:sign(x)` | 符号函数
`utils:table_len_contiguous(t)` | 连续表长度
`utils:w(...)` | 见源码注释：Logging helpers Print formatted message to terminal and log.
`utils:wlog(...)` | 不失一般性

### 附：内部辅助方法

**cls**

| 方法签名 | 说明 |
|---|---|
`cls:is_a(klass)` | 类型判断

---

## 第二部分：全局函数（算法库）

全局函数无需通过对象调用，直接以 `函数名(参数)` 使用（如 `intersection(L1,L2)`、`tkz.midpoint(A,B)`）。

### 1. `conic.lua` — 圆锥曲线内部辅助函数

| 函数签名 | 说明 |
|---|---|
`EL_position_(CO, pt, EPS)` | 位置关系
`HY_position_(HY, pt, EPS)` | 位置关系
`PA_position_(PA, pt, EPS)` | 位置关系

### 2. `functions_circles.lua` — 圆相关函数

| 函数签名 | 说明 |
|---|---|
`act_(O1, T1, O2, T2, opts)` | 运算操作
`antipode_(c, pt)` | 对径点
`are_inverses_(a, b, x, y, EPS)` | 判断两点是否互为反演
`circle_point_position_(C, p, EPS)` | 点相对圆的位置（内部）
`circle_sector_signature_(i, u, up, v, vp, o, r)` | 圆与扇区关系签名
`circle_single_sector_(i, u, up, v, vp, o, r)` | 单扇区判定
`circle_touched_sectors_(i, u, up, v, vp, o, r)` | 相切扇区判定
`circlepoint_(c, t, k)` | 点、圆
`circles_position_(o1, r1, o2, r2, EPS)` | 两圆位置关系
`classify_by_sector_(i, u, up, v, vp, circles)` | 按扇区分类
`common_tangent_(C1, C2, mode, EPS)` | 公切线
`diameter(a, b, option)` | 直径构造
`external_similitude_(c1, r1, c2, r2)` | 外相似中心
`in_disk_(o, t, p, EPS)` | 点在圆内（含边界）
`in_disk_strict_(o, t, p, EPS)` | 点在圆内（严格）
`in_out_(o, t, p, EPS)` | 内外判定
`in_out_disk_(a, b, pt)` | 点相对圆的位置
`internal_similitude_(c1, r1, c2, r2)` | 内相似中心
`inversion_(c, p, pt, EPS)` | 反演
`is_tangent_(a, b, o, t, EPS)` | 判断是否相切
`left_of_ray_(i, a, p)` | 点是否在射线左侧
`line_circle_position_(L, C, EPS)` | 直线与圆的位置关系
`line_position_(c, r, a, b, EPS)` | 直线与对象的位置关系
`lines_parallel_circle_(o, r, a, b, c, d)` | 平行线判定
`lines_secant_circle_(o, r, a, b, c, d)` | 割线判定
`midarc_(o, a, b)` | 弧中点
`midcircle_cc_(o1, t1, o2, t2, EPS)` | 两圆的中圆
`midcircle_cl_(O, T, x, y, EPS)` | 圆与直线的中圆
`north_pole_(c, p)` | 北极点
`on_circle_(o, t, p, EPS)` | 点是否在圆上
`orient_ray_(i, a, b)` | 有向射线
`orthogonal_circle_through_(a, b, x, y, EPS)` | 过一点的正交圆
`orthogonal_from_(a, b, p)` | 正交圆
`orthogonal_through_(a, b, x, y, EPS)` | 过两点作垂线
`out_disk_strict_(o, t, p, EPS)` | 点在圆外（严格）
`point_circle_position_(o, t, p, EPS)` | 点相对圆的位置
`point_in_open_sector_(i, a, b, p)` | 点是否在开扇区内
`radical_axis_(c1, p1, c2, p2)` | 根轴
`radical_center3(C1, C2, C3)` | 三圆根心
`radical_center_(c1, p1, c2, p2)` | 根心
`south_pole_(c, p)` | 南极点
`tangent_at_(a, p)` | 过圆上一点的切线
`tangent_from_(c, p, pt)` | 从圆外一点引切线
`tangent_point_two_circles_(c1, r1, c2, r2)` | 两圆的公切点
`through(c, r, an)` | 过三点作圆
`touch_border_(ray_label, a)` | 边界接触判定

### 3. `functions_conics.lua` — 圆锥曲线函数

| 函数签名 | 说明 |
|---|---|
`EL_bifocal(Fa, Fb, x)` | 双焦点定义椭圆
`EL_five_points(z1,z2,z3,z4,z5)` | 五点定义椭圆
`EL_in_out(CO, pt)` | 椭圆内外判定
`EL_points(center, vertex, covertex)` | 椭圆点集
`EL_radii(center_point, ra, rb, angle)` | 椭圆半径
`HY_bifocal(Fa, Fb, x)` | 双焦点定义双曲线
`HY_in_out(HY, pt)` | 双曲线内外判定
`PA_dir(F, A, B)` | 抛物线准线
`PA_focus(D, pA, pB)` | 抛物线焦点
`PA_in_out(PA, pt)` | 抛物线内外判定
`conic_center(F, K, e, h)` | 圆锥曲线中心
`define_ellipse(coefficients)` | 定义椭圆
`ellipse_axes_angle(coefficients)` | 椭圆轴倾角
`get_a(h, e)` | 取双曲线的半实轴长 a
`get_b(h, e)` | 取双曲线的半虚轴长 b
`get_c(h, e)` | 取双曲线的焦距 c
`get_covertex(F, K, e, h)` | 取共顶点
`get_minor_axis(F, K, e, h)` | 取短轴
`get_one_point_conic_(C, t)` | 圆锥曲线单点采样
`get_one_point_ellipse(C, t)` | 椭圆单点采样
`get_one_point_hyperbola(C, T, LT)` | 双曲线单点采样
`get_one_point_hyperbola_ii(C, t)` | 双曲线单点采样 II
`get_one_point_parabola(C, T, LT)` | 抛物线单点采样
`get_points_conic_(Co, ta, tb, nb)` | 圆锥曲线取点
`get_points_ellipse(C, x, y, nb)` | 椭圆取点
`get_points_hyperbola(C, ta, tb, nb)` | 双曲线取点
`get_points_hyperbola_sym(C, ta, tb, nb)` | 对称双曲线取点
`get_points_parabola(C, ta, tb, nb)` | 抛物线取点
`get_points_sym_conic_(Co, ta, tb, nb)` | 对称圆锥曲线取点
`get_subtype(e)` | 取子类型
`get_vertex(F, K, e, h)` | 取顶点
`inverse_affinity_ellipse(C, z)` | 椭圆的逆仿射
`matrix_conic(coefficients)` | 圆锥曲线矩阵
`next_focus(F, K, e, h)` | 取另一焦点
`search_center_ellipse(coefficients)` | 搜索椭圆中心
`search_ellipse(...)` | 搜索椭圆
`search_ellipse_(...)` | 搜索椭圆
`test_angle_major(Center, radius, temp_angle, A, B, C, D, E, F)` | 判定长轴角
`test_ellipse(pt, coefficients)` | 判定椭圆

### 4. `functions_intersections.lua` — 交点计算

| 函数签名 | 说明 |
|---|---|
`intersection(X, Y, opts)` | 交点
`intersection_cc(Ca, Cb, EPS)` | 交点
`intersection_cc_(ca, pa, cb, pb, EPS)` | 交点
`intersection_lc(D, C, EPS)` | 交点
`intersection_lc_(pa, pb, c, p, EPS)` | 交点
`intersection_le(L, E, EPS)` | 直线与椭圆交点
`intersection_ll(la, lb ,EPS)` | 交点
`intersection_ll_(a, b, c, d, EPS)` | 交点

### 5. `functions_lines.lua` — 直线相关函数

| 函数签名 | 说明 |
|---|---|
`affinity_(pa, pb, pc, pd, k, pt)` | 仿射变换
`collinear_at_(za, zb, pt, k)` | 过指定点作平行方向点
`collinear_at_distance_(za, zb, d)` | 作距离为 d 的平行线
`distance_(a, b, pt)` | 点到对象的距离
`div_harmonic_both_(a, b, k)` | 调和分割两点（内部）
`div_harmonic_ext_(a, b, n)` | 外调和分割（内部）
`div_harmonic_int_(a, b, n)` | 内调和分割（内部）
`equilateral_tr_(a, b)` | 见源码：triangle specific
`euclide_tr_(a, b)` | 构造欧几里得三角形（内部）
`gold_segment_(a, b)` | 黄金分割线段
`gold_tr_(a, b)` | 构造黄金三角形（内部）
`golden_ratio_(a, b)` | 黄金比
`golden_tr_(a, b)` | 黄金
`in_segment_(a, b, pt)` | 点是否在线段内部
`is_equidistant_(a, b, p)` | 判断是否等距
`is_orthogonal_(pa, pb, pc, pd)` | 判断是否垂直
`is_parallel_(pa, pb, pc, pd)` | 判断是否平行
`isosceles_right_tr_(a, b)` | 构造等腰直角三角形（内部）
`length_(a, b)` | 两点间距离
`line_in_out_(a, b, pt)` | 直线内外判定
`line_on_(a, b, pt, EPS)` | 点是否在直线上
`lines_equidistant_(L1, L2, choice)` | 等距线集合
`ll_from_(p, a, b)` | 过指定点作平行线
`mediator_(a, b)` | 中垂线
`midpoint_(z1, z2)` | 中点
`normalize_(a, b)` | 单位化/取方向
`on_segment_(a, b, pt, EPS)` | 点是否在线段上
`online_(a, b, t)` | 直线
`ortho_from_(p, a, b)` | 过指定点作垂线
`orthogonal_at_(za, zb, pt, k)` | 过指定点构造正交点
`projection_(pa, pb, pt)` | 投影
`projection_ll(Dt1, Dt2, pt)` | 平行投影
`projection_ll_(pa, pb, pc, pd, pt)` | 平行投影
`report_(za, zb, d, pt)` | 沿直线方向定距取点
`set_symmetry_axial_(u, v, ...)` | 设置轴对称变换
`slope_(a, b)` | 求直线斜率（内部）
`square_(a, b)` | 正方形
`symmetry_axial_(pa, pb, pt)` | 轴对称变换

### 6. `functions_maths.lua` — 数学与角度工具

| 函数签名 | 说明 |
|---|---|
`angle_normalize_(a)` | 角度归一化
`checknumber_(x)` | 数值检查
`det3pt_(z1, z2, z3)` | 三点行列式
`dot_product_(z1, z2, z3)` | 点积
`get_angle_(a, b, c)` | 求有向角
`get_angle_normalize_(a, b, c)` | 归一化角
`inner_angle_(a, b, c)` | 求内角
`is_integer_(x)` | 判断是否为整数
`is_zero_(x)` | 是否为零
`islinear_(z1, z2, z3)` | 直线
`isortho_(z1, z2, z3)` | 判断是否正交（内部）
`near_integer_(x)` | 是否接近整数
`oriented_area2_(x1, y1, x2, y2, x3, y3)` | 有向面积的二倍
`parabola_(xa, ya, xb, yb, xc, yc)` | 抛物线
`residue_(x)` | 取余
`set_zero_(x)` | 置零
`tkz_angle_between_vectors_(a, b, c, d)` | 两向量夹角（内部）
`tkz_display_(z)` | 显示（内部）
`tkz_round_(num, idp)` | 四舍五入（内部）

### 7. `functions_matrices.lua` — 矩阵函数

| 函数签名 | 说明 |
|---|---|
`add_matrix(A, B)` | 矩阵加法
`adjugate_(A)` | 伴随矩阵
`check_square_matrix(A)` | 检查方阵
`determinant(A)` | 行列式
`diagonalize_(A)` | 对角化
`get_element_(A, i, j)` | 取矩阵元素
`get_htm_point(A)` | 齐次变换点
`homogenization_(A)` | 齐次化
`htm_apply_(A, z)` | 应用齐次变换矩阵
`htm_apply_C_(A, obj)` | 对圆应用齐次变换
`htm_apply_L_(A, obj)` | 对直线应用齐次变换
`htm_apply_Q_(A, obj)` | 对四边形应用齐次变换
`htm_apply_T_(A, obj)` | 对三角形应用齐次变换
`id_matrix(n)` | 单位矩阵
`inv_matrix(A)` | 逆矩阵
`isDiagonal_(A)` | 是否对角矩阵
`isOrthogonal_(A)` | 是否正交矩阵
`k_mul_matrix(n, A)` | 矩阵数乘
`mul_matrix(A, B)` | 矩阵乘法
`print_array(matrix)` | 打印数组
`print_matrix(m, mstyle, fmt)` | 打印矩阵
`transposeMatrix(A)` | 转置矩阵

### 8. `functions_parallelogram.lua` — 平行四边形函数

| 函数签名 | 说明 |
|---|---|
`parallelogram_fourth_(za, zb, zc)` | 平行

### 9. `functions_points.lua` — 点构造与变换函数

| 函数签名 | 说明 |
|---|---|
`barycenter_(...)` | 重心/质心
`get_points(obj)` | 取点集
`homothety_(c, t, p)` | 位似变换，以当前点为中心
`midpoint_(a, b)` | 中点
`midpoints_(...)` | 多个中点
`midpoints_chain_(...)` | 链式中点
`midpoints_cycle_(...)` | 环形中点
`polar(radius, phi)` | 极坐标生成点
`polar_(radius, phi)` | 极坐标生成点
`polar_deg(radius, phi)` | 角度制极坐标生成点
`random_point_(lower, upper)` | 随机生成点
`rotation_(c, a, pt)` | 旋转变换
`set_homothety_(c, coeff, ...)` | 设置位似变换
`set_rotation_(c, angle, ...)` | 设置旋转变换
`set_symmetry_(c, ...)` | 设置对称变换
`set_translation_(u, ...)` | 设置平移变换
`symmetry_(c, pt)` | 对称变换
`translation_(u, p)` | 平移变换

### 10. `functions_regular.lua` — 正多边形函数

| 函数签名 | 说明 |
|---|---|
`regular_(c, th, s)` | 正多边形

### 11. `functions_square.lua` — 正方形函数

| 函数签名 | 说明 |
|---|---|
`square_by_rotation_(zi, za)` | 旋转、正方形
`square_from_side_(pa, pb, swap)` | 正方形

### 12. `functions_triangles.lua` — 三角形相关函数

| 函数签名 | 说明 |
|---|---|
`anti_tr_(a, b, c)` | 构造反三角形（内部）
`area_(pa, pb, pc)` | 面积
`area_heron_(a, b, c)` | 海伦公式面积
`barycentric_(pa, pb, pc, x, y, z)` | 重心坐标
`barycentric_coordinates_(a, b, c, pt)` | 重心坐标
`bisector_(a, b, c)` | 角平分线
`bisector_ext_(a, b, c)` | 外角平分线
`centroid_(a, b, c)` | 重心
`cevian_(a, b, c, p)` | 塞瓦线
`check_acutangle_(A, B, C, EPS)` | 判断是否锐角三角形
`check_equilateral_(A, B, C, EPS)` | 判断是否等边三角形
`check_isosceles_(A, B, C, EPS)` | 判断是否等腰三角形
`circum_center_(a, b, c)` | 外心
`circum_circle_(a, b, c)` | 外接圆
`euler_center_(a, b, c)` | 欧拉中心
`euler_circle_(a, b, c)` | 欧拉圆（九点圆）
`euler_line_(a, b, c)` | 欧拉线
`euler_points_(a, b, c)` | 欧拉点集
`ex_center_(a, b, c)` | 旁心
`ex_circle_(a, b, c)` | 旁切圆
`excentral_tr_(a, b, c)` | 旁心三角形
`extouch_tr_(a, b, c)` | 旁切接触三角形
`feuerbach_point_(a, b, c)` | 费尔巴哈点
`feuerbach_tr_(a, b, c)` | 费尔巴哈
`find_angle_(a, b, c)` | 角
`find_foot_bisector_(a, b, c)` | 角平分线
`find_orientation_(za, zb, zc)` | 判定三角形定向（内部）
`gergonne_point_(a, b, c)` | 热尔岗点
`in_center_(a, b, c)` | 内心
`in_circle_(a, b, c)` | 内切圆
`in_out_(a, b, c, pt, EPS)` | 内外判定
`in_out_strict_(a, b, c, pt, EPS)` | 严格内外判定
`incentral_tr_(a, b, c)` | 内心三角形
`intouch_tr_(a, b, c)` | 内切接触三角形
`lemoine_point_(a, b, c)` | 勒穆瓦讷点
`medial_tr_(a, b, c)` | 中点三角形
`mediators_(a, b, c)` | 多条中垂线
`nagel_point_(a, b, c)` | 纳格尔点
`orthic_axis_(a, b, c)` | 垂足轴
`orthic_tr_(a, b, c)` | 垂足三角形
`ortho_center_(a, b, c)` | 垂心
`parallelogram_(a, b, c)` | 平行四边形
`radius_excircle_(a, b, c)` | 旁切圆半径
`resolve_triangle_index(self, arg)` | 解析三角形顶点索引
`soddy_center_(a, b, c)` | 索迪中心
`spieker_center_(a, b, c)` | 斯皮克中心
`square_inscribed_(a, b, c)` | 内接正方形
`steiner_(a, b, c)` | 施泰纳
`tangential_tr_(a, b, c)` | 切线三角形
`trilinear_(pa, pb, pc, x, y, z)` | 三线坐标
`trilinear_coordinates_(a, b, c, pt)` | 三线坐标
`trilinear_to_d_(x, y, z, a, b, c)` | 三线坐标转实际距离

### 13. `functions_vectors.lua` — 向量函数

| 函数签名 | 说明 |
|---|---|
`scale_(v, d)` | 缩放
`scaled_head_(v, d)` | 缩放后的起始段

### 14. `line.lua` — 直线内部辅助函数

| 函数签名 | 说明 |
|---|---|
`line_line_position_(L1, L2, EPS)` | 两直线的位置关系

### 15. `main.lua` — 包初始化

| 函数签名 | 说明 |
|---|---|
`init_elements()` | 初始化并清空全部全局对象表

---

## 第三部分：常用几何算法速查

| 需求 | 推荐方法 / 函数 |
|---|---|
| 两点中点 | `tkz.midpoint(z.A, z.B)` |
| 两线交点 | `intersection(L.AB, L.CD)` |
| 线圆交点 | `intersection(C.AB, L.AB, {near=z.A})` |
| 线段参数点 | `L.AB:point(t)`（t∈[0,1]） |
| 路径采样 | `L.AB:path(n)`、`C.AB:path(za,zb,n)` |
| 点在直线上投影 | `L.AB:projection(z.M)` |
| 以 A 为中心旋转 B | `z.A:rotation(angle, z.B)` 或 `z.B:rotation(angle, z.A)` |
| 对称点 | `z.A:symmetry(z.B)`（中心对称）/ `L.AB:reflection(z.M)`（轴对称） |
| 三角形中心 | `T.ABC.circumcenter` / `.incenter` / `.orthocenter` / `.centroid` 或对应方法 |
| 三角形特殊圆 | `T.ABC:euler_circle()` / `.incircle()` / `.circum_circle()` |
| 圆上点 | `C.AB:point(t)` / `C.AB:random()` |
| 数值取整 / 格式化 | `tkz_round_(x, n)`、`utils_checknumber_(x)` |
| 极坐标点 | `polar(r, phi)` / `polar_deg(r, degrees)` |
| 点列表重心 | `LP.p:barycenter()` |
| 角度计算 | `get_angle_(a,b,c)`、`inner_angle_(a,b,c)`、`angle_normalize_(a)` |
| 圆幂 / 根轴 | `C.AB:power(z.M)` / `C.AB:radical_axis(C.CD)` |

---

## 备注

- 源码路径：`D:\tkz-elements506\latex\tkz_elements_*.lua`。
- 官方完整手册：`D:\tkz-elements506\doc\tkz-elements5.03EN.pdf`，类方法章节源码在 `doc/latex1/TKZdoc-elements-classes-*.tex`。
- 部分方法为内部辅助函数（名称以 `_` 结尾），一般用户无需直接调用，表中仍予以列出以便查阅。
- 某些方法存在历史别名（如 `circle:radius`/`diameter` 标记 Deprecated），以官方文档说明为准。