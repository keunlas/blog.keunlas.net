---
title: 简明 find 命令讲解
date: 2026-12-13 01:31:11
tags:
  - linux
  - find
categories:
  - Development
  - Generic
---

`find` 是 Linux 和 macOS 中非常强大的文件搜索命令。它可以根据文件名、类型、大小、修改时间、权限等条件实时遍历目录树，并对找到的文件直接执行操作。

---

### 一、基本语法

```bash
find [搜索路径] [匹配条件] [执行动作]
```

*   **搜索路径**：默认为当前目录（`.`）。可以指定多个路径，例如 `/var/log /tmp`。
*   **匹配条件**：按名称、大小、时间等过滤，支持逻辑组合。
*   **执行动作**：默认为打印路径（`-print`），也可以是删除、修改权限或调用其他命令。

---

### 二、常用匹配条件

#### 1. 按文件名查找
> **注意**：使用通配符（如 `*`、`?`）时，**必须用引号括起来**，防止被当前的 Shell 提前解析。

*   `-name`：区分大小写。
    ```bash
    find . -name "*.log"          # 查找当前目录下所有 .log 文件
    ```
*   `-iname`：不区分大小写。
    ```bash
    find /home -iname "readme*"   # 查找 readme、README 等开头的文件
    ```

#### 2. 按文件类型查找（`-type`）
*   `f`：普通文件
*   `d`：目录
*   `l`：符号链接（软链接）

```bash
find /etc -type d -name "*conf*"  # 查找 /etc 下名字包含 conf 的目录
```

#### 3. 按文件大小查找（`-size`）
常用单位：`c`（字节）、`k`（KB）、`M`（MB）、`G`（GB）。
符号含义：`+` 表示大于，`-` 表示小于，不加符号表示精确匹配。

```bash
find / -size +100M                # 查找大于 100MB 的文件
find . -size -10k                 # 查找小于 10KB 的文件
find . -size 0                    # 查找空文件（也可以直接用 -empty）
```

#### 4. 按时间查找
*   `-mtime`：按文件内容最后**修改时间**（单位：天）
*   `-mmin`：按文件内容最后**修改时间**（单位：分钟）
*   `-atime`：最后访问时间（天）；`-ctime`：状态/权限最后改变时间（天）

```bash
find /var/log -mtime +7           # 查找 7 天前修改的文件
find . -mtime -1                  # 查找最近 24 小时内修改的文件
find . -mmin -30                  # 查找最近 30 分钟内修改的文件
```

#### 5. 按权限或所有者查找
```bash
find . -user alice                # 查找属于用户 alice 的文件
find . -perm 644                  # 查找权限恰好为 644 的文件
find . -perm -u+x                 # 查找文件所有者具有执行权限的文件
```

#### 6. 限制搜索深度
*   `-maxdepth`：最大搜索目录层级（建议放在其他条件之前）。
*   `-mindepth`：最小搜索目录层级。

```bash
find . -maxdepth 2 -name "*.txt"  # 最多只搜到第 2 层子目录
```

---

### 三、逻辑组合条件

*   **与（AND）**：直接空格隔开即可（默认就是 AND），也可以显式写 `-a`。
*   **或（OR）**：使用 `-o`。
*   **非（NOT）**：使用 `!` 或 `-not`。

find 会按运算符优先级解析整个表达式（从高到低）：

1.  `( expr )`：转义括号分组
2.  `!` / `-not`
3.  隐式 AND / `-a`
4.  `-o`

同级别从左往右结合。也就是说，**AND 比 OR 结合得更紧**；括号的作用是改变这个默认分组：只有当 OR 组需要作为一个整体参与 AND 时，才必须用 `\( ... \)` 括起来（括号前后需有空格，以作为独立参数传给 `find`）。如果整个表达式顶层就是一个 OR，则不需要外层括号。

```bash
# 查找大于 10M 且是 .zip 结尾的文件（纯 AND 链，不需要括号）
find . -type f -size +10M -name "*.zip"

# 查找不是 .txt 结尾的文件
find . -type f ! -name "*.txt"

# 错误：实际解析为 (-type f -a -name "*.jpg") -o (-name "*.png")
# -type f 只约束 jpg 分支，png 可以是任意类型（目录、链接等都会命中）
find . -type f -name "*.jpg" -o -name "*.png"

# 正确：括号让 OR 组先结合，再整体与 -type f 做 AND
find . -type f \( -name "*.jpg" -o -name "*.png" \)
```

同理，如果想让某个动作（如 `-print`）作用于整个 OR 的结果，也必须加括号：

```bash
# 错误：实际解析为 -name "*.jpg" -o \( -name "*.png" -a -print \)
# jpg 分支为真时 -o 短路，右侧的 -print 根本不会执行，结果只打印 png
find . -name "*.jpg" -o -name "*.png" -print

# 正确
find . \( -name "*.jpg" -o -name "*.png" \) -print
```

---

### 四、对查找到的文件执行操作

#### 1. 直接删除（`-delete`）
> **危险操作**：建议先不加 `-delete` 运行一遍确认结果，再执行删除。

```bash
find /tmp -type f -name "*.tmp" -delete
```

#### 2. 使用 `-exec` 执行任意命令
语法中有两个固定占位符：
*   `{}`：代表查找到的每一个文件路径。
*   `\;` 或 `+`：命令结束标志。`\;` 表示每找到一个文件就执行一次命令；`+` 表示把多个文件拼成一行一次性传给命令（效率更高）。

```bash
# 批量修改所有目录权限为 755
find . -type d -exec chmod 755 {} \;

# 批量统计所有 .py 文件的行数（使用 + 号效率更高）
find . -name "*.py" -exec wc -l {} +

# 在所有 .js 文件中搜索特定字符串
find . -name "*.js" -exec grep -Hn "API_KEY" {} +
```

#### 3. 配合 `xargs`（处理含空格文件名更安全）
结合 `-print0` 和 `xargs -0`，可以安全处理文件名中带有空格或特殊字符的文件：
```bash
find . -name "*.log" -print0 | xargs -0 rm -f
```

---

### 五、高频实用技巧

1.  **排除特定目录（如 `.git` 或 `node_modules`）**
    使用 `-prune` 可以直接跳过整个目录而不进入遍历，速度极快：
    ```bash
    find . \( -path "*/node_modules" -o -path "*/.git" \) -prune -o -name "*.js" -print
    ```
    这行里括号和 `-print` 都有讲究：

    *   左边的 `\( ... \)` 不能省。`-prune` 要和整个 OR 组做 AND；去掉括号后会先算 `-path "*/.git" -a -prune`，结果只有 `.git` 被跳过，`node_modules` 仍会被遍历——而且 `-path "*/node_modules"` 只匹配目录本身，不匹配其中的文件，里面的 `.js` 依然会命中。
    *   末尾的 `-print` 也不能省。如果省略，表达式中唯一的动作是 `-prune`，find 的默认 `-print` 会作用于“整个表达式为真”的文件，被 prune 的目录自身也会被打印；显式写 `-print` 并放在右分支，配合 `-o` 的短路，才能只输出真正的 `.js` 文件。
    *   最外层的 `-o` 两侧不需要再包一层括号，因为整个表达式顶层就是一个 OR，没有更高优先级的运算符与之结合。

    *简单写法（仍会遍历但过滤掉结果，且只排除了 `node_modules`）*：
    ```bash
    find . -name "*.js" -not -path "*/node_modules/*"
    ```

2.  **清理空文件或空目录**
    ```bash
    find . -empty -type f -delete   # 删除当前目录下所有空文件
    find . -empty -type d -delete   # 删除所有空目录
    ```

3.  **屏蔽权限不足的报错（`Permission denied`）**
    在根目录 `/` 搜索时常见大量无权限目录报错，可以把错误输出重定向到 `/dev/null`：
    ```bash
    find / -name "nginx.conf" 2>/dev/null
    ```



