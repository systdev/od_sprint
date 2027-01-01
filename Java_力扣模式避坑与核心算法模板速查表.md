# Java 华为 OD 机试（2026 新系统·力扣模式）：高频 API 避坑与核心算法模板速查表

> **配合使用**：与《[华为OD_10天算法复习计划.md](./华为OD_10天算法复习计划.md)》配套。华为 OD 自 2026 年 4 月起全面切换为 **核心代码模式（力扣模式）**，系统直接给出 `class Solution` 方法签名，**无需编写 `Main` 类与 `Scanner` / `BufferedReader` 输入输出**。本手册聚焦力扣模式下最高频的 Java API、2026 新卷排序/位运算技巧、隐蔽丢分坑以及 10 大“保 200 冲 300”核心代码模板。

---

## 一、Java 力扣模式高频 API、2026 新卷技巧与避坑指南

### 1. Java 常用集合与字符串 API 速览

> **Day 1 热身必读**：下面这些是 10 天刷题和华为 OD 新系统 100 分/200 分题中出现频率最高的标准库写法，务必做到随手敲不错。

```java
// 1. HashMap & HashSet（哈希计数、分组、O(1) 判重）
Map<Integer, Integer> freq = new HashMap<>();
freq.put(x, freq.getOrDefault(x, 0) + 1); // 计数标准一行写法

Map<String, List<String>> groups = new HashMap<>();
groups.computeIfAbsent(key, k -> new ArrayList<>()).add(val); // 分组标准一行写法（LC 49）

for (Map.Entry<Integer, Integer> entry : freq.entrySet()) { // 同时遍历 key 和 value
    int k = entry.getKey(), v = entry.getValue();
}

Set<Integer> set = new HashSet<>();
set.add(x);
boolean exists = set.contains(x);

// 2. String、Character & StringBuilder（100 分字符串解析与模拟主力！）
char[] chars = s.toCharArray();              // 转字符数组
Arrays.sort(chars);
String sortedKey = new String(chars);

boolean isAlnum = Character.isLetterOrDigit(ch); // 判字母或数字
boolean isDigit = Character.isDigit(ch);         // 判数字
char lower = Character.toLowerCase(ch);          // 转小写

String sub = s.substring(l, r);              // 左闭右开 [l, r)
String trimmed = s.trim();
String[] tokens = trimmed.isEmpty() ? new String[0] : trimmed.split("\\s+"); // 按任意空白切分
String[] ipParts = s.split("\\.", -1);       // 【IP 解析必记】点号需转义 "\\."，传 -1 保留末尾空串防 "1.1.1." 漏判！
String joined = String.join("/", list);      // 用分隔符拼接 List<String>（LC 71）

StringBuilder sb = new StringBuilder();
sb.append("abc").append('d');                // 高效追加
sb.deleteCharAt(sb.length() - 1);            // 删除末尾字符（退格模拟 / 回溯撤销选择必用！）
sb.reverse();                                // 原地反转

// 3. Arrays & ArrayList（排序、填充、List 与数组互转）
Arrays.sort(nums);                                           // 基本类型升序
Arrays.fill(dp, Integer.MAX_VALUE);                          // 批量初始化 DP 数组
int[][] ans2D = list2D.toArray(new int[0][]);                // List<int[]> 转 int[][]（LC 56 力扣返回值必用！）
int[] ans1D = list1D.stream().mapToInt(i -> i).toArray();    // List<Integer> 转 int[]（力扣返回值必用！）
Collections.reverse(list);                                   // 反转 List

// 4. Deque（统一用 ArrayDeque 当栈和队列）
Deque<Integer> stack = new ArrayDeque<>();   // 【当栈用】
stack.push(x);                               // 入栈
int top = stack.peek();                      // 看栈顶
int popped = stack.pop();                    // 出栈

Queue<Integer> queue = new ArrayDeque<>();   // 【当队列用（BFS/层序遍历）】
queue.offer(x);                              // 入队尾
int head = queue.peek();                     // 看队头
int polled = queue.poll();                   // 出队头

// 5. PriorityQueue（堆 / TopK / 生产线排期调度）
PriorityQueue<Integer> minHeap = new PriorityQueue<>(); // 默认小根堆
PriorityQueue<Integer> maxHeap = new PriorityQueue<>((a, b) -> Integer.compare(b, a)); // 大根堆
```

---

### 2. 2026 新卷高频：多条件自定义排序与进制/位运算速查

> **直接命中 2026 年 5~11 月多道 100 分真题**：《数组按二进制比特排序》《进制转换后自定义排序》《整理学生编号》《信道掩码运算》《等距二进制判断》。

```java
// 1. 多条件自定义排序（注意：对 int[] 自定义排序需先转为 Integer[] 或操作对象/二维数组！）
Integer[] boxed = Arrays.stream(nums).boxed().toArray(Integer[]::new);
Arrays.sort(boxed, (a, b) -> {
    int bitA = Integer.bitCount(a); // 统计二进制中 1 的个数（神级内置 API！）
    int bitB = Integer.bitCount(b);
    if (bitA != bitB) {
        return Integer.compare(bitA, bitB); // 第一优先级：按 1 的个数升序
    }
    return Integer.compare(a, b);           // 第二优先级：按数值本身升序（若降序则写 compare(b, a)）
});
// 排完转回 int[]（如果方法返回类型是 int[]）：
int[] sorted = Arrays.stream(boxed).mapToInt(Integer::intValue).toArray();

// 2. 任意进制转换（2 ~ 36 进制直接一行搞定，无需手写短除法！）
String baseK = Integer.toString(num, k);     // 十进制 int 转 k 进制字符串（如 k=2 二进制, k=16 十六进制）
int val = Integer.parseInt(str, k);          // k 进制字符串转回十进制 int（大数用 Long.parseLong(str, k)）

// 3. 高频位运算小抄
int ones = Integer.bitCount(x);              // x 二进制中 1 的个数
int bit = (x >> i) & 1;                      // 取出 x 的第 i 位（0 或 1）
int setOne = x | (1 << i);                   // 将 x 的第 i 位置为 1
int setZero = x & ~(1 << i);                 // 将 x 的第 i 位置为 0
int xor = a ^ b;                             // 异或：相同为 0，不同为 1（性质：x ^ x = 0, x ^ 0 = x）
```

---

### 3. 力扣核心代码模式高频避坑 Checklist

| 易踩坑点 | 错误写法 | 正确写法 |
| :--- | :--- | :--- |
| **【头号大坑】`static` 变量残留** | `static List<String> res = new ArrayList<>();`（多组用例共享导致第 2 个用例起全错！） | 去掉 `static`！用普通成员变量并在入口方法首行 `res.clear()`，或作为局部变量传参 |
| **整数累加/相乘溢出** | `int sum = a + b; int prod = a * b;`（超 $2.1 \times 10^9$ 溢出变负数） | 中间累加/乘法一律用 `long`：`long sum = 0L; long prod = 1L * a * b;` |
| **比较器相减溢出** | `(a, b) -> a[0] - b[0]`（含极端负数时溢出） | `(a, b) -> Integer.compare(a[0], b[0])` |
| **IP / 特殊分隔符 `split` 陷阱** | `s.split(".")`（`.` 在正则代表任意字符，结果全空！）或漏掉末尾空段 | `s.split("\\.", -1)`（转义点号 + `-1` 保留尾部空串以便检出非法 IP `"1.2.3."`） |
| **`Integer` / `String` 判等** | `map.get(k1) == map.get(k2)` 或 `s1 == s2` | `Objects.equals(a, b)` 或 `.equals()` |
| **力扣返回值类型转换** | 方法要求返回 `int[]` 或 `int[][]`，手里却是 `List` 不会转 | `List<Integer>` → `list.stream().mapToInt(i -> i).toArray()`<br>`List<int[]>` → `list.toArray(new int[0][])` |
| **整除精度丢失（如车队时间）** | `int time = (target - pos) / speed;`（直接截断小数！） | `(double) (target - pos) / speed` |

---

## 二、10 大华为 OD 高频 Java 核心算法模板（力扣核心代码模式）

### 模板 1：前缀和（配 HashMap）& 差分数组

```java
// 1A. 前缀和 + HashMap（LC 560 和为 K 的子数组）
public int subarraySum(int[] nums, int k) {
    Map<Long, Integer> countMap = new HashMap<>();
    countMap.put(0L, 1); // base case：前缀和 0 出现 1 次
    long sum = 0L;
    int ans = 0;
    for (int x : nums) {
        sum += x;
        ans += countMap.getOrDefault(sum - k, 0);
        countMap.put(sum, countMap.getOrDefault(sum, 0) + 1);
    }
    return ans;
}

// 1B. 差分数组：对若干闭区间 [l, r] 批量加上 val，最后还原数组
public int[] applyRangeUpdates(int n, int[][] updates) {
    int[] diff = new int[n];
    for (int[] u : updates) {
        int l = u[0], r = u[1], val = u[2];
        diff[l] += val;
        if (r + 1 < n) diff[r + 1] -= val;
    }
    int[] res = new int[n];
    res[0] = diff[0];
    for (int i = 1; i < n; i++) {
        res[i] = res[i - 1] + diff[i];
    }
    return res;
}
```

---

### 模板 2：滑动窗口万能框架（100 分 & 200 分双向提分王）

```java
// 2A. 求「最短」满足条件子数组（如 LC 209 长度最小的子数组）
public int minSubArrayLen(int target, int[] nums) {
    int left = 0, right = 0;
    long windowSum = 0L;
    int minLen = Integer.MAX_VALUE;

    while (right < nums.length) {
        windowSum += nums[right];
        right++;
        // 窗口已满足条件时持续收缩左边界，在收缩【内部】更新最短答案
        while (windowSum >= target) {
            minLen = Math.min(minLen, right - left);
            windowSum -= nums[left];
            left++;
        }
    }
    return minLen == Integer.MAX_VALUE ? 0 : minLen;
}

// 2B. 求「最长」合法子数组（如 LC 1004 最大连续 1 的个数 III：最多允许 k 个 0）
public int longestOnes(int[] nums, int k) {
    int left = 0, right = 0;
    int zeroCount = 0, maxLen = 0;

    while (right < nums.length) {
        if (nums[right] == 0) zeroCount++;
        right++;
        // 窗口不合法（违规）时收缩左边界直到重新合法
        while (zeroCount > k) {
            if (nums[left] == 0) zeroCount--;
            left++;
        }
        // 窗口保证合法后，在收缩【外部】更新最长答案
        maxLen = Math.max(maxLen, right - left);
    }
    return maxLen;
}
```

---

### 模板 3：单调栈（含环形数组「转盘寿司」变体）

```java
// 3A. 标准单调栈：找每个元素右边第一个严格大于它的元素（存下标）
public int[] nextGreaterElements(int[] nums) {
    int n = nums.length;
    int[] res = new int[n];
    Arrays.fill(res, -1);
    Deque<Integer> stack = new ArrayDeque<>(); // 栈底到栈顶下标对应元素单调递减

    for (int i = 0; i < n; i++) {
        while (!stack.isEmpty() && nums[i] > nums[stack.peek()]) {
            int idx = stack.pop();
            res[idx] = nums[i];
        }
        stack.push(i);
    }
    return res;
}

// 3B. 【OD 真题：转盘寿司】若数组是环形的，只需把循环改为 i < 2 * n，取下标用 i % n，且只在 i < n 时 push(i)！
```

---

### 模板 4：贪心区间排序（合并区间 & 最多无重叠区间）

```java
// 4A. 合并所有重叠区间（LC 56）—— 按左端点升序
public int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));
    List<int[]> merged = new ArrayList<>();
    for (int[] cur : intervals) {
        if (merged.isEmpty() || merged.get(merged.size() - 1)[1] < cur[0]) {
            merged.add(new int[]{cur[0], cur[1]});
        } else {
            int[] last = merged.get(merged.size() - 1);
            last[1] = Math.max(last[1], cur[1]);
        }
    }
    return merged.toArray(new int[0][]);
}

// 4B. 最多互不重叠区间个数（LC 435）—— 按右端点升序！
public int eraseOverlapIntervals(int[][] intervals) {
    if (intervals.length == 0) return 0;
    Arrays.sort(intervals, (a, b) -> Integer.compare(a[1], b[1]));
    int count = 1, end = intervals[0][1];
    for (int i = 1; i < intervals.length; i++) {
        if (intervals[i][0] >= end) {
            count++;
            end = intervals[i][1];
        }
    }
    return intervals.length - count;
}
```

---

### 模板 5：二分搜索（左边界）& 华为 OD 超高频「二分答案」

```java
// 5A. 闭区间左边界二分：找第一个 >= target 的下标（LC 35）
public int leftBound(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] >= target) {
            right = mid - 1;
        } else {
            left = mid + 1;
        }
    }
    return left;
}

// 5B. 【OD 王牌】二分答案通用骨架（装维任务调度 / 高效货运 / 最佳植树距离）
// 识别信号：「最小值最大」「最大值最小」「能在规定时间内完成的最小速度/最小算力」
public long minCapableSpeed(int[] tasks, long maxHours) {
    long left = 1;                  // 答案最小可能值（注意除数不能为 0）
    long right = 1_000_000_000L;    // 答案最大可能值（如 max(tasks) 或 sum(tasks)）
    long ans = right;

    while (left <= right) {
        long mid = left + (right - left) / 2;
        if (check(mid, tasks, maxHours)) {
            ans = mid;
            right = mid - 1; // 求「最小可行值」往左缩；（若求「最大可行值」则改 left = mid + 1）
        } else {
            left = mid + 1;  // 若求「最大可行值」则改 right = mid - 1
        }
    }
    return ans;
}

private boolean check(long speed, int[] tasks, long maxHours) {
    long hours = 0;
    for (int t : tasks) {
        hours += (t + speed - 1) / speed; // 整数向上取整，无精度误差
        if (hours > maxHours) return false;
    }
    return true;
}
```

---

### 模板 6：网格 DFS（连通块/面积）& 网格单/多源 BFS（最短步数/扩散）

```java
private static final int[][] DIRS4 = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

// 6A. 网格 DFS：计算单块岛屿面积（LC 200 / LC 695 / 单入口空闲区域）
private int dfsArea(int[][] grid, int r, int c) {
    int m = grid.length, n = grid[0].length;
    if (r < 0 || r >= m || c < 0 || c >= n || grid[r][c] == 0) return 0;
    grid[r][c] = 0; // 原地标记已访问
    int area = 1;
    for (int[] d : DIRS4) {
        area += dfsArea(grid, r + d[0], c + d[1]);
    }
    return area;
}

// 6B. 多源 BFS（LC 994 腐烂的橘子 / 2026年9月真题《宜居星球改造计划》原题骨架！）
public int orangesRotting(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    Queue<int[]> queue = new ArrayDeque<>();
    int fresh = 0;

    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (grid[r][c] == 2) queue.offer(new int[]{r, c}); // 所有初始源点一次性入队！
            else if (grid[r][c] == 1) fresh++;
        }
    }
    if (fresh == 0) return 0;

    int minutes = 0;
    while (!queue.isEmpty() && fresh > 0) {
        int sz = queue.size(); // 锁死当前层节点数
        for (int i = 0; i < sz; i++) {
            int[] cur = queue.poll();
            for (int[] d : DIRS4) {
                int nr = cur[0] + d[0], nc = cur[1] + d[1];
                if (nr < 0 || nr >= m || nc < 0 || nc >= n || grid[nr][nc] != 1) continue;
                grid[nr][nc] = 2; // 入队时立刻修改状态/标记 visited，绝不能等出队再标！
                fresh--;
                queue.offer(new int[]{nr, nc});
            }
        }
        minutes++;
    }
    return fresh == 0 ? minutes : -1;
}
```

---

### 模板 7：回溯算法万能框（组合去重 & 网格路径 & 200 分暴力捞分兜底）

```java
// 7A. 组合/子集（元素可重、不可复选）—— 记住：绝不用 static 存结果！
public List<List<Integer>> combinationSum2(int[] candidates, int target) {
    List<List<Integer>> res = new ArrayList<>();
    List<Integer> track = new ArrayList<>();
    Arrays.sort(candidates); // 先排序，既能同层去重也能提前 break 剪枝！
    backtrack(candidates, 0, target, track, res);
    return res;
}

private void backtrack(int[] nums, int start, int remain, List<Integer> track, List<List<Integer>> res) {
    if (remain == 0) {
        res.add(new ArrayList<>(track)); // 必须 new 拷贝一份快照！
        return;
    }
    for (int i = start; i < nums.length; i++) {
        if (nums[i] > remain) break; // 剪枝
        if (i > start && nums[i] == nums[i - 1]) continue; // 【核心】同层相同元素跳过，防重复解

        track.add(nums[i]);
        backtrack(nums, i + 1, remain - nums[i], track, res); // 若元素可重复选，把 i + 1 改为 i
        track.remove(track.size() - 1); // 撤销选择
    }
}
```

---

### 模板 8：动态规划核心模板（0-1 背包 vs 完全背包 vs 网格路径）

```java
// 8A. 0-1 背包（每件物品最多选 1 次，容量 W 内最大价值）
public int knapsack01(int W, int[] wt, int[] val) {
    int[] dp = new int[W + 1];
    for (int i = 0; i < wt.length; i++) {        // 外层：物品
        for (int j = W; j >= wt[i]; j--) {       // 内层：容量【倒序】！
            dp[j] = Math.max(dp[j], dp[j - wt[i]] + val[i]);
        }
    }
    return dp[W];
}

// 8B. 完全背包求最少个数（LC 322 零钱兑换：每种无限个，凑出 amount 的最少个数）
public int coinChange(int[] coins, int amount) {
    int INF = amount + 1; // 严禁用 Integer.MAX_VALUE，防止 +1 溢出变负数！
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, INF);
    dp[0] = 0;
    for (int coin : coins) {                     // 外层：物品
        for (int j = coin; j <= amount; j++) {   // 内层：容量【正序】！
            dp[j] = Math.min(dp[j], dp[j - coin] + 1);
        }
    }
    return dp[amount] == INF ? -1 : dp[amount];
}

// 8C. 二维网格最小路径和（LC 64）
public int minPathSum(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    int[][] dp = new int[m][n];
    dp[0][0] = grid[0][0];
    for (int i = 1; i < m; i++) dp[i][0] = dp[i - 1][0] + grid[i][0];
    for (int j = 1; j < n; j++) dp[0][j] = dp[0][j - 1] + grid[0][j];
    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            dp[i][j] = Math.min(dp[i - 1][j], dp[i][j - 1]) + grid[i][j];
        }
    }
    return dp[m - 1][n - 1];
}
```

---

### 模板 9：路径压缩并查集 `UF`（2026 下半年区域联通/省超比赛真题秒杀器）

```java
// 背下这 25 行内部类，遇到「联通群组、朋友圈、基站合并、等价关系」直接粘贴使用！
static class UF {
    private int count;
    private final int[] parent;

    public UF(int n) {
        this.count = n;
        this.parent = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;
    }

    public int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]); // 路径压缩
        }
        return parent[x];
    }

    public boolean union(int p, int q) {
        int rootP = find(p), rootQ = find(q);
        if (rootP == rootQ) return false;
        parent[rootQ] = rootP;
        count--;
        return true;
    }

    public boolean connected(int p, int q) {
        return find(p) == find(q);
    }

    public int count() {
        return count;
    }
}
```

---

### 模板 10：优先队列（最小堆）贪心排期调度（会议室 II / 2026年12月零件加工调度）

```java
// 场景：给定若干任务 [开始时间, 结束时间]，求最少需要多少台机器/会议室（或哪台机器最早空闲）
public int minMeetingRooms(int[][] intervals) {
    if (intervals == null || intervals.length == 0) return 0;
    // 1. 所有任务按开始时间升序排列
    Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));

    // 2. 小根堆维护当前正在运行的每台机器的「结束时间」（堆顶就是最早空闲出来的机器！）
    PriorityQueue<Integer> minHeap = new PriorityQueue<>();
    for (int[] task : intervals) {
        if (!minHeap.isEmpty() && minHeap.peek() <= task[0]) {
            minHeap.poll(); // 复用最早空闲的机器
        }
        minHeap.offer(task[1]); // 更新该机器的新结束时间（或新开一台机器）
    }
    return minHeap.size(); // 堆大小即为所需机器峰值数
}

// 【余力选看备查】若偶遇拓扑排序或带权最短路 Dijkstra，可直接查阅路线图「图」「最短路径」节点自带代码模板。
```

---

## 三、华为 OD 机试 150 分钟“保 200 冲 300”考场作战卡

### 1. 题干信号词 → 秒选模板映射表

| 看到题目里出现这些业务信号 | 第一反应算法模板 |
| :--- | :--- |
| 按某规则/比特数/频次/编号多级排序 | **`Arrays.sort` 多条件 Lambda + `bitCount`/哈希** |
| 连续子数组 / 连续时间窗、最长稳定区间 / 最短覆盖片段 | **滑动窗口（模板 2）** |
| 区间批量增减、带宽并发峰值、免打扰时段 | **差分数组（模板 1B）或 最小堆排期（模板 10）** |
| 括号、退格删除、嵌套报文解压缩、找右边第一个更大/环形寿司 | **栈 / 单调栈（模板 3）** |
| **最小值最大 / 最大值最小**、规定时间内最小速度/算力/载重 | **二分答案 `check(mid)`（模板 5B）** |
| 二维矩阵连片空闲区域、最大活动面积 | **网格 DFS（模板 6A）** |
| 二维矩阵**最少步数、最短扩散时间、多源同时感染/改造** | **网格单/多源 BFS（模板 6B）** |
| 区域联通、基站建网、队伍合并、相等/分组传递关系 | **并查集 `UF`（模板 9）** |
| 有限容量/预算选物品、凑金额最少次数、不相邻最大收益 | **0-1 背包 / 完全背包 / 打家劫舍（模板 8）** |
| 所有组合方案、IP 切割、或 $N \le 20$ 的任何难题暴力捞分 | **回溯算法（模板 7）** |

### 2. 150 分钟“保 200 冲 300”铁血时间分配

1. **0 ~ 5 分钟**：通读 3 题方法签名与题干，挑最顺手的 100 分题先开刀。
2. **5 ~ 85 分钟（核心保底期）**：**稳扎稳打拿下两道 100 分题（每题 35~40 分钟）！**
   - 核心代码模式省去了写输入输出的时间，**每道 100 分题写完必须花 5 分钟手测极端边界**（空输入、单元素、无解返回值、`int` 溢出、有没有误用 `static`），确保两题拿满 **180~200 分**！
3. **85 ~ 140 分钟（零压力冲 300 期）**：**攻坚 200 分题！**
   - 对上 BFS/DFS、并查集、堆调度、滑窗、二分答案、基础背包模板，直接冲 200 分满分（总分直奔 350~400）！
   - **20 分钟止损捞分线**：如果到第 105 分钟依然没推出最优解，**果断写回溯穷举 / 双重循环暴力 / 局部贪心提交**！拿到 50% 左右通过率即得 **100 分**，总分稳稳突破 **300 分**！
4. **140 ~ 150 分钟**：最终复查 3 题有无 `static` 残留、调试 `System.out.println` 记得删掉（避免大量打印拖慢评测超时），安心交卷！
