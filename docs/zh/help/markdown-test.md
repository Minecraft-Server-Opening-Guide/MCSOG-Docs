---
title: Markdown测试
slug: markdown-test
updated: 2026-11-30
---

# Markdown 完整测试文档

> 本文档用于测试 Markdown 渲染器的各项功能支持情况。
> 包含：标题、段落、强调、列表、表格、代码、数学公式、Mermaid 图表、思维导图、脚注、引用、任务列表等。

---

## 目录

1. [标题与段落](#1-标题与段落)
2. [文本强调](#2-文本强调)
3. [列表](#3-列表)
4. [引用块](#4-引用块)
5. [代码块](#5-代码块)
6. [表格](#6-表格)
7. [链接与图片](#7-链接与图片)
8. [数学公式](#8-数学公式)
9. [Mermaid 图表](#9-mermaid-图表)
10. [思维导图](#10-思维导图)
11. [任务列表](#11-任务列表)
12. [脚注](#12-脚注)
13. [分隔线与其它](#13-分隔线与其它)

---

## 1. 标题与段落

# 一级标题 H1
## 二级标题 H2
### 三级标题 H3
#### 四级标题 H4
##### 五级标题 H5
###### 六级标题 H6

这是一个普通段落。Markdown 支持自动换行与段落分隔。  
这是同一段落内的强制换行（行尾两个空格）。

这是第二个段落，用于观察段落之间的间距效果。

---

## 2. 文本强调

- **粗体文本**
- *斜体文本*
- ***粗斜体文本***
- ~~删除线文本~~
- `行内代码`
- ==高亮文本==（部分渲染器支持）
- H~2~O（下标，部分支持）
- X^2^（上标，部分支持）
- <u>下划线</u>（HTML 标签）
- <mark>标记文本</mark>（HTML 标签）

---

## 3. 列表

### 无序列表

- 项目一
- 项目二
  - 子项目 2.1
  - 子项目 2.2
    - 子子项目 2.2.1
- 项目三

### 有序列表

1. 第一步
2. 第二步
   1. 子步骤 2.1
   2. 子步骤 2.2
3. 第三步

### 混合列表

1. 安装依赖
   - Node.js
   - Python
2. 配置环境
   - 修改配置文件
   - 设置环境变量
3. 启动服务

### 定义列表（部分渲染器支持）

术语 1
: 定义 1

术语 2
: 定义 2

---

## 4. 引用块

> 这是一段引用文本。
> 引用可以跨多行。

> 嵌套引用：
> > 这是第二层引用。
> > > 这是第三层引用。

> **注意**：引用中也可以包含 **粗体**、*斜体*、`代码` 等格式。

---

## 5. 代码块

### 行内代码

使用 `console.log("Hello, World!")` 输出日志。

### Python 代码

```python
def fibonacci(n: int) -> int:
    """计算斐波那契数列第 n 项"""
    if n <= 1:
        return n
    a, b = 0, 1
    for _ in range(n - 1):
        a, b = b, a + b
    return b


if __name__ == "__main__":
    print([fibonacci(i) for i in range(10)])
```

### JavaScript 代码

```javascript
const debounce = (fn, delay = 300) => {
  let timer = null;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
};

const handler = debounce((e) => console.log(e.target.value), 500);
```

### Bash 代码

```bash
#!/bin/bash
set -euo pipefail

for file in *.md; do
    echo "Processing: $file"
    wc -l "$file"
done
```

### JSON 代码

```json
{
  "name": "markdown-test",
  "version": "1.0.0",
  "dependencies": {
    "marked": "^12.0.0",
    "katex": "^0.16.0"
  },
  "scripts": {
    "build": "node build.js"
  }
}
```

### 无语言标注的代码块

```
纯文本代码块
没有语法高亮
```

---

## 6. 表格

### 基础表格

| 姓名 | 年龄 | 城市 |
|------|------|------|
| 张三 | 25 | 北京 |
| 李四 | 30 | 上海 |
| 王五 | 28 | 广州 |

### 对齐表格

| 左对齐 | 居中对齐 | 右对齐 |
|:-------|:--------:|-------:|
| A | B | C |
| 100 | 200 | 300 |
| 长文本内容 | 中 | 短 |

### 复杂表格

| 功能 | 语法 | 支持度 | 备注 |
|------|------|:------:|------|
| 粗体 | **text** | ✅ | 通用支持 |
| 公式 | $...$ | ⚠️ | 需 MathJax/KaTeX |
| 图表 | ```mermaid | ⚠️ | 需 Mermaid 插件 |
| 脚注 | [^1] | ✅ | 部分支持 |

---

## 7. 链接与图片

- 行内链接：[OpenAI](https://openai.com)
- 带标题链接：[Markdown 指南](https://www.markdownguide.org "Markdown 官方指南")
- 自动链接：<https://github.com>
- 引用式链接：[Google][google-link]

[google-link]: https://www.google.com "Google 搜索"

图片示例（站内图片，带标题）：

![示例图片](/assets/img/icon-192.png "示例图片标题")

> 站点的 CSP 只允许白名单里的图片域名。站内图片、`data:` 和 GitHub / jsDelivr / Modrinth
> 等已列入白名单的域名可以直接用；其他外部图床会被拦截，需要先上传到站内。

---

## 8. 数学公式

### 行内公式

质能方程 $E = mc^2$，勾股定理 $a^2 + b^2 = c^2$。

### 块级公式

$$
\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}
$$

$$
\frac{\partial}{\partial t} \Psi(\mathbf{r}, t) = -\frac{i}{\hbar} \hat{H} \Psi(\mathbf{r}, t)
$$

### 矩阵

$$
\mathbf{A} = \begin{pmatrix}
a_{11} & a_{12} & a_{13} \\
a_{21} & a_{22} & a_{23} \\
a_{31} & a_{32} & a_{33}
\end{pmatrix}
$$

### 求和与极限

$$
\sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}
$$

$$
\lim_{x \to 0} \frac{\sin x}{x} = 1
$$

### 多行对齐公式

$$
\begin{aligned}
f(x) &= (x + 1)^2 \\
     &= x^2 + 2x + 1
\end{aligned}
$$

### 分段函数

$$
f(x) = \begin{cases}
x^2, & x \geq 0 \\
-x, & x < 0
\end{cases}
$$

### 麦克斯韦方程组

$$
\begin{aligned}
\nabla \cdot \mathbf{E} &= \frac{\rho}{\varepsilon_0} \\
\nabla \cdot \mathbf{B} &= 0 \\
\nabla \times \mathbf{E} &= -\frac{\partial \mathbf{B}}{\partial t} \\
\nabla \times \mathbf{B} &= \mu_0 \mathbf{J} + \mu_0 \varepsilon_0 \frac{\partial \mathbf{E}}{\partial t}
\end{aligned}
$$

---

## 9. Mermaid 图表

### 流程图

```mermaid
flowchart TD
    A[开始] --> B{是否登录?}
    B -- 是 --> C[加载主页]
    B -- 否 --> D[跳转登录页]
    D --> E[输入账号密码]
    E --> F{验证成功?}
    F -- 是 --> C
    F -- 否 --> G[提示错误]
    G --> E
    C --> H[结束]
```

### 时序图

```mermaid
sequenceDiagram
    participant U as 用户
    participant C as 客户端
    participant S as 服务器
    participant DB as 数据库

    U->>C: 点击登录
    C->>S: POST /login
    S->>DB: 查询用户
    DB-->>S: 返回用户信息
    S-->>C: 返回 Token
    C-->>U: 登录成功
```

### 甘特图

```mermaid
gantt
    title 项目开发计划
    dateFormat  YYYY-MM-DD
    section 设计
    需求分析       :a1, 2024-01-01, 7d
    原型设计       :a2, after a1, 5d
    section 开发
    前端开发       :b1, after a2, 14d
    后端开发       :b2, after a2, 16d
    section 测试
    集成测试       :c1, after b2, 7d
    上线部署       :c2, after c1, 3d
```

### 类图

```mermaid
classDiagram
    class Animal {
        +String name
        +int age
        +eat()
        +sleep()
    }
    class Dog {
        +bark()
    }
    class Cat {
        +meow()
    }
    Animal <|-- Dog
    Animal <|-- Cat
```

### 状态图

```mermaid
stateDiagram-v2
    [*] --> 待支付
    待支付 --> 已支付: 支付成功
    待支付 --> 已取消: 取消订单
    已支付 --> 已发货: 商家发货
    已发货 --> 已完成: 确认收货
    已发货 --> 退款中: 申请退款
    退款中 --> 已退款: 退款成功
    已完成 --> [*]
    已退款 --> [*]
```

---

## 10. 思维导图

### 使用 Mermaid mindmap

```mermaid
mindmap
  root((Markdown 测试))
    基础语法
      标题
      段落
      强调
      列表
    扩展语法
      表格
      代码块
      脚注
      任务列表
    数学公式
      行内公式
      块级公式
      矩阵
    图表
      Mermaid 流程图
      Mermaid 时序图
      Mermaid 甘特图
    文档结构
      目录
      引用
      分隔线
```

### 使用 Markmap 语法（HTML 列表形式）

```markmap
# Markdown 完整测试
## 基础语法
### 标题
### 强调
### 列表
## 扩展语法
### 表格
### 代码块
### 脚注
## 数学公式
### 行内公式
### 块级公式
## 图表
### Mermaid
### Markmap
```

### 基于 Markdown 列表的思维导图（Markmap 可渲染）

- Markdown 测试
  - 基础语法
    - 标题
    - 段落
    - 强调
  - 扩展语法
    - 表格
    - 代码块
    - 脚注
  - 数学公式
    - 行内公式
    - 块级公式
  - 图表
    - Mermaid
    - Markmap

---

## 11. 任务列表

- [x] 完成需求分析
- [x] 编写设计文档
- [ ] 实现前端页面
  - [x] 登录页
  - [ ] 主页
- [ ] 实现后端接口
- [ ] 集成测试
- [ ] 上线部署

---

## 12. 脚注

这是一个带脚注的句子。[^1]

这是另一个带脚注的句子。[^note]

[^1]: 这是第一个脚注的内容。
[^note]: 这是命名脚注的内容，支持 **Markdown** 格式。

---

## 13. 分隔线与其它

### 分隔线

---

***

___

### HTML 标签

<div style="padding: 10px; border: 1px solid #ccc; border-radius: 6px;">
  <strong>HTML 块级元素</strong>：部分 Markdown 渲染器支持内嵌 HTML。
</div>

### Emoji

:smile: :rocket: :heart: :star: :warning: :white_check_mark: :x:

### 转义字符

\*不是斜体\*，\`不是代码\`，\# 不是标题。

### 键盘按键

按 <kbd>Ctrl</kbd> + <kbd>C</kbd> 复制，按 <kbd>Ctrl</kbd> + <kbd>V</kbd> 粘贴。

### 折叠块（部分渲染器支持）

<details>
<summary>点击展开查看详情</summary>

这里是折叠内容，支持 **Markdown** 语法和代码块：

```python
print("Hello from details block!")
```

</details>

---

## 附录：综合示例

### 一个完整的算法说明

**问题**：给定数组 `nums` 和目标值 `target`，返回两数之和等于 `target` 的下标。

**解法**：使用哈希表，时间复杂度 $O(n)$，空间复杂度 $O(n)$。

```python
def two_sum(nums: list[int], target: int) -> list[int]:
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []
```

**流程图**：

```mermaid
flowchart LR
    A[遍历 nums] --> B[计算 complement]
    B --> C{complement 在哈希表中?}
    C -- 是 --> D[返回下标]
    C -- 否 --> E[存入哈希表]
    E --> A
```

**数学表达**：

$$
\text{result} = \begin{cases}
[\,i, j\,], & \text{若 } nums[i] + nums[j] = target \\
\varnothing, & \text{否则}
\end{cases}
$$

---

*文档结束。感谢测试！* 🎉
