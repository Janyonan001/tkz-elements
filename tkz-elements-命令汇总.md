# `tkz-elements` v5.06c 命令参考手册

> 依据 `D:\tkz-elements506\latex\tkz-elements.sty`（2026/04/11，v5.06c）及其配套 Lua 模块、官方手册源码整理。
> 作者 / 维护者：Alain Matthes　许可证：LPPL-1.3c

---

## 一、宏包定位与总体架构

`tkz-elements` 是一个**用 Lua 做几何计算、用 TikZ / tkz-euclide 做图形渲染**的欧氏几何库：

- 所有几何对象的定义与数值计算都在 **Lua** 中完成（点、线、圆、圆锥曲线、三角形、路径等）；
- 绘图交给 **tkz-euclide**（推荐）或原生 TikZ；
- `tkz-elements.sty`（182 行）本身只是**桥接层 / 胶水层**：它加载 Lua 引擎，并定义一批把 Lua 数据"搬运"到 TeX/TikZ 的宏。

因此，本宏包"封装的命令"应分两层理解：

| 层次 | 内容 | 位置 |
|---|---|---|
| **TeX 接口层** | 17 个 LaTeX 宏（本文第二～四节详述） | `tkz-elements.sty` |
| **Lua 计算层** | 点、线、圆、三角形、路径等 20+ 个类及大量几何函数 | `latex/tkz_elements_*.lua`（共 12866 行） |

TeX 接口层的核心使命有三项：

1. 安全地把 Lua 计算出的**数值**打印到 TeX 流中；
2. 把 Lua 中的**几何对象**（点、路径、圆）转换为 TikZ 可识别的节点或绘图指令；
3. 在 Lua 计算完成后简化绘图阶段的工作。

---

## 二、加载机制与启用条件（重要）

### 2.1 加载流程

`tkz-elements.sty` 的加载顺序如下：

```tex
\ProvidesPackage{tkz-elements}[2026/04/11 v5.06c Graphic Object Library]
\RequirePackage{iftex}
\ifluatex\else
  \PackageError{tkz-elements}{This package requires LuaLaTeX.}{...}
\fi
\directlua{
  require "tkz_elements_main"
  init_elements()
}
\makeatletter
\let\percentchar\@percentchar
\@ifpackageloaded{tkz-euclide}{%
  \@ifpackagelater{tkz-euclide}{2024/04/19}{%
    % ... 17 个接口宏中的绝大多数在此定义 ...
  }{% 版本过旧 → PackageWarning
  }%
}{% 未加载 tkz-euclide → 空分支，无警告
}%
% \tkzGetNodesMP 在此无条件定义
\endinput
```

要点：

- **强制要求 LuaLaTeX**：用 `pdflatex` / `xelatex` 编译会直接报 `PackageError` 并中止。
- **自动初始化**：包加载时已在 Lua 侧执行 `init_elements()`，清空 `z`、`L`、`C`、`PA` 等全局表。但官方建议在**每个图形开始前**再次显式调用 `\directlua{init_elements()}`，避免多个图形间对象名冲突。
- `tkz_elements_main` 会依次 `require` 21 个核心模块和 13 个函数模块（见第五节）。

### 2.2 命令可用性矩阵

这是使用时最容易踩坑的地方——**大部分宏只在满足版本条件时才被定义**：

| 环境 | 可用命令 |
|---|---|
| 已加载 `tkz-euclide` 且版本 ≥ **5.10c / 2024-04-19** | 本文全部 17 个宏 |
| 已加载 `tkz-euclide` 但版本过旧 | 仅 `\percentchar`、`\tkzGetNodesMP`；发出 `PackageWarning` |
| **未加载** `tkz-euclide` | 仅 `\percentchar`、`\tkzGetNodesMP`；**不发出警告**（但 `\tkzPrintNumber` 等依赖 pgf 的宏会失效） |

推荐导言区写法（`xcolor` 须在 `tkz-euclide` **之前**加载）：

```tex
% !TEX TS-program = lualatex
\usepackage{xcolor}
\usepackage[mini]{tkz-euclide}
\usepackage{tkz-elements}
```

---

## 三、命令速查表

| # | 命令 | 语法 | 作用 |
|---|---|---|---|
| 1 | `\tkzGetNodes` | `\tkzGetNodes` | 把 Lua 表 `z` 中所有点导出为 TikZ 坐标节点 |
| 2 | `\tkzUseLua` | `\tkzUseLua{<Lua 表达式>}` | 求值并把结果打印到 TeX 流 |
| 3 | `\tkzPrintNumber` | `\tkzPrintNumber[<精度>]{<Lua 表达式>}` | 按 pgf 定点格式打印数值（默认 2 位小数） |
| 4 | `\tkzPN` | `\tkzPN[<精度>]{<Lua 表达式>}` | `\tkzPrintNumber` 的简写别名 |
| 5 | `\tkzEraseLuaObj` | `\tkzEraseLuaObj{<Lua 对象表达式>}` | 将 Lua 全局对象置空，释放名称 |
| 6 | `\tkzPathCount` | `\tkzPathCount(<Lua 路径>){<宏名>}` | 取路径顶点数，存入 TeX 宏 |
| 7 | `\tkzGetPointFromPath` | `\tkzGetPointFromPath(<路径>,<序号>){<点名>}` | 导出路径中第 i 个顶点为 TikZ 点 |
| 8 | `\tkzGetPointsFromPath` | `\tkzGetPointsFromPath(<路径>,<前缀>)` | 批量导出路径顶点，命名为 `前缀_1`、`前缀_2`… |
| 9 | `\tkzDrawCoordinates` | `\tkzDrawCoordinates[<TikZ 选项>](<Lua 路径>)` | 用 `plot coordinates` 绘制路径折线 |
| 10 | `\tkzDrawPath` | `\tkzDrawPath[<TikZ 选项>](<Lua 路径>)` | `\tkzDrawCoordinates` 的别名 |
| 11 | `\tkzDrawPointsFromPath` | `\tkzDrawPointsFromPath[<选项>](<Lua 路径>)` | 画出路径上所有点（不导出名称） |
| 12 | `\tkzDrawSegmentsFromPaths` | `\tkzDrawSegmentsFromPaths[<选项>](<路径1>,<路径2>)` | 逐点配对画线段 |
| 13 | `\tkzDrawCirclesFromPaths` | `\tkzDrawCirclesFromPaths[<选项>](<圆心路径>,<经过点路径>)` | 逐点配对画圆 |
| 14 | `\tkzDrawFromPointToPath` | `\tkzDrawFromPointToPath[<选项>](<TikZ 点>,<Lua 路径>)` | 从一点向路径上每点连线 |
| 15 | `\tkzDrawLuaEllipse` | `\tkzDrawLuaEllipse[<选项>](<中心>,<X 轴点>,<Y 轴点>)` | 由中心和两个 Lua 点确定椭圆 |
| 16 | `\tkzGetNodesMP` | `\tkzGetNodesMP{<文件名>}` | 把 `z` 表导出为 MetaPost `.mp` 文件 |
| 17 | `\percentchar` | `\percentchar` | 输出百分号 `%` 字符（`\@percentchar` 的公开别名） |

另有 7 个内部辅助宏 `\tkz@DrawLuaEllipse`、`\tkz@DrawCoordinates`、`\tkz@PrintNumber`、`\tkz@DrawSegmentsFromPaths`、`\tkz@DrawPointsFromPath`、`\tkz@DrawCirclesFromPaths`、`\tkz@DrawFromPointToPath`，由对应的公开宏通过 `\pgfutil@ifnextchar` 检测可选参数后调用，用户一般无需直接使用。

---

## 四、命令详解

### 4.1 `\tkzGetNodes` — Lua 点 → TikZ 节点

```tex
\tkzGetNodes
```

- **功能**：遍历 Lua 全局表 `z`，为每个点生成 `\coordinate (<名字>) at (<x>,<y>);`。必须放在 `tikzpicture` 环境的开头。
- **底层实现**（`tkz_elements_tkz.lua` 第 573 行）：遍历 `z`，读取每个点的 `re` / `im`（点用复数 affix 表示），用 `tex.sprint` 输出 `\coordinate`。
- **两个特殊行为**：
  1. 名字末尾的 `p` 会转换为 `'`，`pp` 转换为 `''`（如 `z.Ap` → 节点 `A'`），方便表示派生点；
  2. **坐标安全保护**：若 `|x|` 或 `|y|` 超过 `tkz.max_coord_safe`，该点被替换为 `(0,0)`，并登记警告；随后由 `\tkzGetNodes` 内部调用的 Lua 函数 `tkz.flush_coord_warnings()` 输出 `PackageWarning`。这是为了防止 TikZ 因极端坐标值出错。
- **注意**：本宏在 `.sty` 中被**重新定义**（覆盖 `tkz-euclide` 的旧版本），新版本在调用后额外执行 `tkz.flush_coord_warnings()`。
- **示例**：

```tex
\directlua{
  z.A = point(0,0)
  z.B = point(2,0)
  z.C = point(1,1.2)
}
\begin{tikzpicture}
  \tkzGetNodes
  \tkzDrawPolygon(A,B,C)
  \tkzDrawPoints(A,B,C)
  \tkzLabelPoints(A,B,C)
\end{tikzpicture}
```

---

### 4.2 `\tkzUseLua` — 打印 Lua 表达式的值

```tex
\tkzUseLua{<Lua 表达式>}
```

- **功能**：执行 `\directlua{tex.sprint(#1)}`，即求值 Lua 表达式并把结果直接插入 TeX 流。
- **设计约定**：适用于**标量值**（数字、布尔、字符串）。对于点、线、圆、路径等对象，应使用专用的传输/绘图宏，或先调用返回标量的 Lua 方法。
- **底层实现**：`\def\tkzUseLua#1{\directlua{tex.sprint(#1)}}`——整个宏只有一行，是所有数值传递的基础设施。
- **示例**：

```tex
\directlua{init_elements()
  z.A = point(0,0)
  z.B = point(4,2)
}
The slope is \tkzUseLua{(z.B.im-z.A.im)/(z.B.re-z.A.re)}.

% 更常见的用法：把计算结果写进标签
\tkzLabelSegment[sloped](a,b){ab = \tkzUseLua{len}}
\tkzLabelPoint(A){\tkzUseLua{position(z.A)}}
```

---

### 4.3 `\tkzPrintNumber` / `\tkzPN` — 定点格式打印数值

```tex
\tkzPrintNumber[<小数位数>]{<Lua 表达式>}
\tkzPN[<小数位数>]{<Lua 表达式>}     % 完全等价的简写
```

- **功能**：用 pgf 的 `fixed` 数字格式输出 Lua 表达式的值，**默认精度 2 位小数**。
- **底层实现**：在局部组内设置 `\pgfkeys{/pgf/number format/.cd,fixed,precision=#1}`，然后调用 `\pgfmathprintnumber{#2}`。`#1` 默认值为 `2`（由 `\pgfutil@ifnextchar` 检测可选参数决定）。
- **依赖**：需要 `tkz-euclide` 已加载（它加载了 pgf），这正是该宏位于条件块内的原因。
- **示例**：

```tex
\tkzPrintNumber{pi}          % 输出 3.14
\tkzPrintNumber[4]{sqrt(2)}  % 输出 1.4142
$\alpha = \tkzPN{x}$.

% 自定义宏封装（官方手册中的写法）
\def\wangle#1{\tkzPN[2]{% ... }}
```

---

### 4.4 `\tkzEraseLuaObj` — 删除 Lua 对象

```tex
\tkzEraseLuaObj{<Lua 对象表达式>}
```

- **功能**：把指定的 Lua 对象从全局存储表中移除（实现为 `\directlua{#1 = nil}`）。
- **参数**：必须是**合法的 Lua 左值表达式**，如 `z.A`、`T.ABC`、`L.AB`。
- **用途**：在长文档或同一名称跨图形复用时避免命名冲突。注意它与 `init_elements()` 的区别：后者一次性清空 `z`、`L`、`C`、`PA` 等全部表格。
- **示例**：

```tex
\tkzEraseLuaObj{z.A}
\tkzEraseLuaObj{T.ABC}
```

---

### 4.5 `\tkzPathCount` — 读取路径顶点数

```tex
\tkzPathCount(<Lua 路径>){<TeX 宏名>}
```

- **功能**：调用 Lua 路径的 `:count()` 方法，把结果写入一个 TeX 宏（用 `\edef` 定义，**不带反斜杠**给出宏名）。
- **参数**：
  - `<Lua 路径>`：`path` 对象的标识符，如 `PA.AB`；
  - `<TeX 宏名>`：要定义的宏名，如 `N` → 得到 `\N`。
- **底层实现**：`tex.print("\\edef\\"..宏名.."{"..计数.."}")`。
- **示例**（配合 `\tkzGetPointFromPath` 遍历）：

```tex
\directlua{
  z.A = point(0,0)  z.B = point(5,4)
  L.AB = line(z.A, z.B)
  PA.AB = L.AB:path(3)
}
\tkzPathCount(PA.AB){N}
\foreach \i in {1,...,\N}{
  \tkzGetPointFromPath(PA.AB,\i){P\i}
  ...
}
```

---

### 4.6 `\tkzGetPointFromPath` — 导出路径的单个顶点

```tex
\tkzGetPointFromPath(<Lua 路径>,<序号>){<TikZ 点名>}
```

- **功能**：取路径第 i 个顶点的坐标，用 `\tkzDefPoint(x,y){<点名>}` 定义为一个 TikZ 点。
- **参数**：`<序号>` 可以是数字或数字宏（源码中经 `\number#2` 规范化）；索引从 **1** 开始。
- **底层实现**：`local cx,cy = #1:get_number_path(i)`，再 `tex.print` 出 `\tkzDefPoint`。
- **示例**：

```tex
\tkzGetPointFromPath(PA.A,3){P3}   % 第 3 个顶点命名为 P3

% 在循环中使用时需要 \expandafter（索引是宏）
\tkzPathCount(PA.A){N}
\foreach \i in {1,...,\N}{
  \expandafter\tkzGetPointFromPath\expandafter(PA.A,\i){P\i}
}
```

---

### 4.7 `\tkzGetPointsFromPath` — 批量导出路径顶点

```tex
\tkzGetPointsFromPath(<Lua 路径>,<名字前缀>)
```

- **功能**：把路径上所有顶点导出为 TikZ 点，命名为 `<前缀>_1`、`<前缀>_2`、……
- **底层实现**：调用路径的 `:concat_rawpair(",")` 方法生成 `x/y, x/y, ...` 形式的列表，再用 `\foreach[expand list][count=\i] \r/\s in {...}` 逐个 `\tkzDefPoint(\r,\s){<前缀>_\i}`。
- **示例**：

```tex
\directlua{
  init_elements()
  PA.g = path({ "(0,0)", "(1,0)", "(1,1)" })
}
\begin{tikzpicture}
  \tkzGetPointsFromPath(PA.g,A)
  \tkzDrawPolygon(A_1,A_2,A_3)
  \tkzDrawPoints(A_1,A_2,A_3)
\end{tikzpicture}
```

> **手册勘误**：官方手册把语法写作 `\tkzGetPointsFromPath[<options>](<path>,<basename>)`，但 `.sty` 源码中该宏**没有可选参数**，实际签名是 `(<路径>,<前缀>)`。请按源码写法使用。

---

### 4.8 `\tkzDrawCoordinates` / `\tkzDrawPath` — 绘制 Lua 路径

```tex
\tkzDrawCoordinates[<TikZ 选项>](<Lua 路径>)
\tkzDrawPath[<TikZ 选项>](<Lua 路径>)     % \let\tkzDrawPath\tkzDrawCoordinates
```

- **功能**：用 TikZ 的 `\draw[#1] plot coordinates {...};` 把 Lua `path` 对象中的点连成折线/曲线。
- **设计理念（官方原文）**："Lua 计算 — TikZ 绘制"。Lua `path` 是计算对象（存储坐标、采样、变换、拼接结果），`plot coordinates` 只是图形指令；绘图阶段不做任何额外几何解释，从而保证计算结果与图形严格一致。
- **底层实现**：`\draw[#1] plot coordinates {\directlua{tex.print(#2)}};`——直接把 Lua 路径对象 print 出来，依赖其 `__tostring` 元方法输出坐标列表。
- **选项**：`<TikZ 选项>`原样传给 `\draw`，如 `blue`、`thick`、`smooth`、`fill=purple!20` 等。
- **示例**：

```tex
\tkzDrawCoordinates[orange,thick](PA.path)
\tkzDrawPath[red,thick,smooth](PA.spiral)
```

---

### 4.9 `\tkzDrawPointsFromPath` — 画路径上的所有点

```tex
\tkzDrawPointsFromPath[<TikZ 选项>](<Lua 路径>)
```

- **功能**：对路径中每个点调用 `\tkzDrawPoint[#1](x,y)`，只绘制不导出名称。
- **底层实现**：`\foreach[expand list] \r/\s in {\directlua{tex.sprint(#2:concat_rawpair(","))}}` 逐个调用 `\tkzDrawPoint`。
- **选项**：传给 `\tkzDrawPoint`，常用 `red`、`blue`、`size=2` 等。
- **示例**：

```tex
\tkzDrawPointsFromPath[red,size=2](PA.curve)
\tkzDrawPointsFromPath[blue, size=2](PA.spiral)
```

---

### 4.10 `\tkzDrawSegmentsFromPaths` — 两条路径逐点连线段

```tex
\tkzDrawSegmentsFromPaths[<TikZ 选项>](<起点路径>,<终点路径>)
```

- **功能**：对两条路径中索引相同的点两两配对，逐对画线段。
- **底层实现**：Lua 端循环 `i = 1, P:count()`，分别从两条路径取 `get_number_path(i)`，临时定义 `\tkzDefPoint(...){start}` / `{end}`，再执行 `\tkzDrawSegment[<选项>](start,end)`。
- **前提**：两条路径应有**相同的点数**；循环次数由第一条路径决定。
- **示例**（从圆外一点作两条切线的动态展示）：

```tex
\tkzDrawSegmentsFromPaths[draw,red](PA.c,PA.u)
\tkzDrawSegmentsFromPaths[draw,red](PA.c,PA.v)

% 阿基米德螺线示例：圆心 → 半径端点
\tkzDrawSegmentsFromPaths[draw,teal](PA.center,PA.ray)
```

---

### 4.11 `\tkzDrawCirclesFromPaths` — 两条路径逐点画圆

```tex
\tkzDrawCirclesFromPaths[<TikZ 选项>](<圆心路径>,<经过点路径>)
```

- **功能**：第一条路径提供各圆圆心，第二条路径提供每个圆必须经过的点，逐对生成圆。
- **底层实现**：Lua 循环 `i = 1, P:count()`，取 `(cx,cy)` 作圆心、`(tx,ty)` 作经过点，输出 `\node[<选项>,circle through={(tx,ty)}] at (cx,cy) {};`。
- **示例**：

```tex
\tkzDrawCirclesFromPaths[draw,red](PA.center,PA.through)
\tkzDrawCirclesFromPaths[draw,orange!50](PA.center,PA.through)
```

---

### 4.12 `\tkzDrawFromPointToPath` — 从一点向路径所有点连线

```tex
\tkzDrawFromPointToPath[<TikZ 选项>](<TikZ 点名>,<Lua 路径>)
```

- **参数**：
  - `<options>`（可选）：传给线段绘制的 pgf/TikZ 选项（颜色、线宽等）；
  - `<point-tikz>`：**已经定义好的 TikZ 点名**（不是 Lua 对象）；
  - `<lua-path>`：Lua `path` 对象标识符。
- **底层实现**：遍历路径的 `P:iter()`，对每个点临时定义 `tmp`，再画 `\tkzDrawSegment[<选项>](<点名>,tmp)`。
- **示例**：

```tex
\tkzDrawFromPointToPath[orange](O,PA.A)
\tkzDrawFromPointToPath[draw,teal](O,PA.A)
```

---

### 4.13 `\tkzDrawLuaEllipse` — 由中心与两个点绘制椭圆

```tex
\tkzDrawLuaEllipse[<TikZ 选项>](<中心点>,<X 轴参考点>,<Y 轴参考点>)
```

- **功能**：以 `<中心点>` 为椭圆中心，用 `z.<X 轴参考点>` 与 `z.<Y 轴参考点>` 两个 Lua 点确定两个半轴的长度与旋转角。
- **底层实现**：

```tex
\draw[#1](#2) ellipse [
  x radius=\tkzUseLua{length_(z.#3,z.#2)},
  y radius=\tkzUseLua{length_(z.#4,z.#2)},
  rotate=\tkzUseLua{math.deg(slope_(z.#3,z.#2))}
];
```

  其中 `#2` 同时作为 TikZ 点名和 `z` 表中的键；`#3`、`#4` 是 `z` 表中的键名。
- **注意**：此宏依赖 `tkz-euclide` 的 `tkzUseLua`，因此在 `.sty` 中位于条件块内，且仅在新版本中提供。

---

### 4.14 `\tkzGetNodesMP` — 导出点数据到 MetaPost（实验性）

```tex
\tkzGetNodesMP{<文件名>}
```

- **功能**：把 Lua `z` 表中所有点写入 `<文件名>.mp`，供 MetaPost 使用。
- **输出格式**：先输出一行 `pair A, B, ...;` 声明，再逐点输出 `A := (1.0cm,2.0cm);`；变量名经过 `table.sort` 排序，结果稳定可复现。
- **底层实现**：`io.open("#1.mp","w")`，遍历 `z` 并把 `V.re` / `V.im` 写成带 `cm` 单位的 MetaPost pair。
- **定位**：官方明确标注这是**实验性、非官方支持**的功能，仅演示"通过外部文件把 Lua 几何数据传给其他绘图系统"的思路。
- **示例**：

```tex
\directlua{z.A = point(0,1)  z.B = point(2,0)}
\tkzGetNodesMP{myfic}

\begin{mplibcode}
  input myfic.mp ;
  pickup pencircle scaled 1mm;
  draw A; draw B;
  pickup defaultpen;
  draw A--B;
\end{mplibcode}
```

- **与 `\tkzGetNodes` 的差异**：此宏**不做** `p` → `'` 的名称转换，也不做坐标越界保护；它是无条件定义的，不依赖 tkz-euclide 版本。

---

### 4.15 `\percentchar`

```tex
\percentchar
```

- **功能**：输出字面量 `%`。它是 LaTeX 内核 `\@percentchar` 的公开别名，由 Sanskar Singh 提出此改进。
- **用途**：在需要写出 `%` 符号（而不会被当作注释符）的场景中使用。无条件定义。

---

## 五、命令背后的 Lua 对象体系

理解 TeX 接口宏的操作对象，才能正确使用它们。

### 5.1 全局存储表（`init_elements()` 清空的对象）

| 表 | 通常存放的对象 |
|---|---|
| `z` | **点**（point，内部为复数 affix，字段 `re` / `im`） |
| `L` | 直线（line） |
| `C` | 圆（circle） |
| `CO` | 圆锥曲线（conic） |
| `T` | 三角形（triangle） |
| `PA` | 路径（path） |
| `LP` | 点列表（list_point） |
| `V` | 向量（vector） |
| `M` | 矩阵（matrix） |
| `S` | 正方形（square） |
| `Q` / `R` / `RP` | 四边形 / 矩形 / 正多边形 |
| `O` | 平行四边形 |
| `A` | 角（angle） |
| `F` / `PF` | 函数 / 参数函数 |
| `P` | 通用点对象 |

### 5.2 加载的核心模块

`tkz_elements_main.lua` 加载 21 个核心类/工具模块：

`angle`、`circle`、`conic`、`line`、`matrix`、`occs`、`parallelogram`、`path`、`point`、`list_point`、`quadrilateral`、`rectangle`、`regular_polygon`、`square`、`tkz`、`triangle`、`utils`、`vector`、`function`、`param_function`

随后加载 13 个函数库：

`functions_maths`、`functions_intersections`、`functions_points`、`functions_lines`、`functions_circles`、`functions_triangles`、`functions_regular`、`functions_matrices`、`functions_conics`、`functions_vectors`、`functions_square`、`functions_parallelogram`、`tkz`（接口层）

### 5.3 接口宏常用的 Lua 方法

| 方法 | 含义 | 被谁使用 |
|---|---|---|
| `path:count()` | 路径顶点数 | `\tkzPathCount`、`\tkzDrawSegmentsFromPaths`、`\tkzDrawCirclesFromPaths` |
| `path:get_number_path(i)` | 第 i 个顶点的数值坐标 | `\tkzGetPointFromPath`、`\tkzDrawSegmentsFromPaths`、`\tkzDrawCirclesFromPaths` |
| `path:concat_rawpair(",")` | 生成 `x/y` 形式坐标列表 | `\tkzGetPointsFromPath`、`\tkzDrawPointsFromPath` |
| `path:iter()` | 迭代 `(i, x, y)` | `\tkzDrawFromPointToPath` |
| `point.re` / `point.im` | 点的横 / 纵坐标 | `\tkzGetNodes`、`\tkzGetNodesMP`、`\tkzUseLua` |

---

## 六、典型工作流

```tex
% !TEX TS-program = lualatex
\documentclass{standalone}
\usepackage{xcolor}
\usepackage[mini]{tkz-euclide}
\usepackage{tkz-elements}

\begin{document}
\directlua{
  init_elements()                       % 1) 清空 Lua 表
  z.A = point(0, 0)
  z.B = point(6, 0)
  z.C = point(1, 4)
  T.ABC = triangle(z.A, z.B, z.C)
  z.M = T.ABC.bc.mid
  z.N = T.ABC.ca.mid
  PA.path = T.ABC:path(z.M, z.N, 4)     % 2) Lua 中计算路径
}

\begin{tikzpicture}[gridded]
  \tkzGetNodes                          % 3) Lua 点 → TikZ 节点
  \tkzDrawPolygon(A,B,C)
  \tkzDrawCoordinates[orange,thick](PA.path)      % 4) 绘制 Lua 路径
  \tkzDrawPointsFromPath[red,size=2](PA.path)     % 5) 绘制路径点
  \tkzDrawPoints(A,B,C,M,N)
  \tkzLabelPoints(A,B)
  \tkzLabelPoints[above](C)
\end{tikzpicture}
\end{document}
```

---

## 七、注意事项与排错

1. **必须用 LuaLaTeX 编译**；`pdflatex` / `xelatex` 会直接中止。
2. **务必先加载 `tkz-euclide`（≥ 5.10c / 2024-04-19）**，否则本文件中除 `\tkzGetNodesMP`、`\percentchar` 外的宏都不存在，且**不会收到警告**。
3. `xcolor` 要在 `tkz-euclide` **之前**加载（README 明确提示）。
4. `\tkzGetNodes` 应放在 `tikzpicture` 内的开头；若点坐标异常巨大，会被替换为 `(0,0)` 并产生坐标警告，应检查 Lua 计算。
5. `\tkzGetPointsFromPath` 的官方手册语法含 `[<options>]` 属笔误，源码中**没有**可选参数。
6. 在 `\foreach` 中用 `\tkzGetPointFromPath` 且索引是宏时，需要 `\expandafter`（见 4.6 示例）。
7. `\tkzDrawSegmentsFromPaths` / `\tkzDrawCirclesFromPaths` 要求两条路径**点数一致**，否则会出错或漏画。
8. `\tkzEraseLuaObj` 的参数是 Lua 表达式（如 `z.A`），不是 TeX 宏名。
9. `\tkzGetNodesMP` 为实验功能，MetaPost 不在官方支持范围内。
10. 官方手册 PDF：`doc/tkz-elements5.03EN.pdf`；本文档对应的接口宏章节源码为 `doc/latex1/TKZdoc-elements-macros-transfert.tex`。

---

## 附录：源码位置对照

| 命令 | `tkz-elements.sty` 行号 | 官方文档章节 |
|---|---|---|
| 加载与初始化 | 6–22 | — |
| `\percentchar` | 25–26 | — |
| `\tkzGetNodes`（重定义） | 27–32 | beginning §（"Testing"前） |
| `\tkzDrawLuaEllipse` | 34–39 | — |
| `\tkzDrawCoordinates` / `\tkzDrawPath` | 42–48 | macros-transfert §34.7 |
| `\tkzPrintNumber` / `\tkzPN` | 51–58 | macros-transfert §34.4 |
| `\tkzDrawSegmentsFromPaths` | 60–73 | macros-transfert §34.9 |
| `\tkzUseLua` | 75 | macros-transfert §34.1 |
| `\tkzDrawPointsFromPath` | 77–84 | macros-transfert §34.8 |
| `\tkzDrawCirclesFromPaths` | 87–99 | macros-transfert §34.10 |
| `\tkzGetPointsFromPath` | 101–109 | macros-transfert（"Macro tkzGetPointsFromPath"） |
| `\tkzDrawFromPointToPath` | 112–127 | macros-transfert（"Macro tkzDrawFromPointToPath"） |
| `\tkzPathCount` | 132–138 | macros-transfert §34.6 |
| `\tkzGetPointFromPath` | 140–149 | macros-transfert（"Macro tkzGetPointFromPath"） |
| `\tkzEraseLuaObj` | 151 | macros-transfert §34.5 |
| `\tkzGetNodesMP` | 162–180 | metapost § |
