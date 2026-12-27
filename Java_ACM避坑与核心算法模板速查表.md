# Java 华为 OD 机试：ACM 输入输出避坑与核心算法模板速查表

> **配合使用**：与《[华为OD_10天算法复习计划.md](./华为OD_10天算法复习计划.md)》配套。建议 Day 1 先通读第一部分第 4~5 节（Java 常用集合/字符串 API 与高频踩坑），Day 8 切换 ACM 模式前精读第一部分第 1~3 节（快读与输入拆分），每天刷完对应模块后对照第二部分核对骨架，Day 10 考前闭眼默写。

---

## 一、Java ACM 模式输入输出与高频避坑指南

华为 OD 机试采用 **ACM 模式**（自己写 `public class Main` 和 `main` 方法读入 `System.in`、打印 `System.out`）。**每年大量熟悉业务逻辑的 Java 开发者都在 I/O 细节、集合 API 写法和低级语法坑上丢分，以下 5 节务必记牢！**

### 1. 通用 ACM 模板 A：快读快写（推荐！数据量 $10^5$ 级绝不超时）

```java
import java.io.*;
import java.util.*;

public class Main {
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        PrintWriter out = new PrintWriter(new BufferedOutputStream(System.out));

        // 读取一行并按任意空白符（空格/Tab）分割
        String firstLine = br.readLine();
        if (firstLine == null || firstLine.trim().isEmpty()) return;
        StringTokenizer st = new StringTokenizer(firstLine);
        int n = Integer.parseInt(st.nextToken());
        int m = Integer.parseInt(st.nextToken());

        // 示例：读取下一行的 n 个整数
        int[] nums = new int[n];
        st = new StringTokenizer(br.readLine());
        for (int i = 0; i < n; i++) {
            // 如果一行没读完自动续读下一行（极稳写法）
            while (!st.hasMoreTokens()) {
                String nextLine = br.readLine();
                if (nextLine == null) break;
                st = new StringTokenizer(nextLine);
            }
            if (!st.hasMoreTokens()) break;
            nums[i] = Integer.parseInt(st.nextToken());
        }

        // TODO: 调用解题逻辑
        StringBuilder sb = new StringBuilder();
        sb.append(n + m).append('\n');

        out.print(sb.toString());
        out.flush(); // 千万别忘 flush！
    }
}
```

### 2. 通用 ACM 模板 B：轻量 `Scanner`（数据量 $\le 10^4$、格式简单时可用）

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        // 【头号大坑】读完 int 后如果下一行要读整行字符串，必须先吃掉残留的换行符！
        int n = sc.nextInt();
        sc.nextLine(); // <--- 关键！吃掉行尾 '\n'，否则下一句直接读成空串 ""
        String line = sc.nextLine();

        // 【未知行数输入】OD 经常不给行数，直接读到 EOF 为止
        while (sc.hasNextLine()) {
            String s = sc.nextLine().trim();
            if (s.isEmpty()) continue;
            // 处理每一行
        }
    }
}
```

### 3. 华为 OD 奇葩字符串输入速拆技巧

```java
// 1. 逗号分隔数字："1,2,3,4"
String[] parts = line.trim().split(",");
int[] arr = new int[parts.length];
for (int i = 0; i < parts.length; i++) {
    arr[i] = Integer.parseInt(parts[i].trim());
}

// 2. 多个连续空格分隔："  hello   world  "
String trimmed = line.trim();
String[] words = trimmed.isEmpty() ? new String[0] : trimmed.split("\\s+"); // 必须先判空并 trim()，否则会产生空串 ""

// 3. 带中括号的数组输入："[1, 2, 3]"
String cleaned = line.trim().replaceAll("[\\[\\]\\s]", "");
String[] items = cleaned.isEmpty() ? new String[0] : cleaned.split(",");

// 4. 数组按空格拼接输出（避免末尾多一个空格！）
StringBuilder sb = new StringBuilder();
for (int i = 0; i < arr.length; i++) {
    if (i > 0) sb.append(' ');
    sb.append(arr[i]);
}
System.out.println(sb.toString());
```

### 4. Java 常用集合与字符串 API 速览

> **Day 1 热身必读**：下面这些是 10 天刷题和华为 OD 机试里出现频率最高的 Java 标准库写法，务必做到随手敲不错。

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

// 2. String & StringBuilder（字符串模拟、回溯拼串、结果拼接）
char[] chars = s.toCharArray();              // 转字符数组（方便排序做字母异位词 key）
Arrays.sort(chars);
String sortedKey = new String(chars);

String sub = s.substring(l, r);              // 左闭右开 [l, r)
String[] tokens = s.trim().split("\\s+");    // 按任意空白切分（空串需先判 isEmpty）
String joined = String.join(" ", list);      // 用分隔符拼接 List<String>

StringBuilder sb = new StringBuilder();
sb.append("abc").append('d');                // 追加（比 '+' 循环拼串快得多）
sb.deleteCharAt(sb.length() - 1);            // 删除末尾字符（回溯撤销选择必用！）
sb.reverse();                                // 原地反转

// 3. Arrays & ArrayList（数组排序、填充、区间转二维数组）
Arrays.sort(nums);                                           // 基本类型升序
Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0])); // 二维数组按第 0 列升序
Arrays.fill(dp, Integer.MAX_VALUE);                          // 批量初始化 DP/距离数组
int[][] ans = list.toArray(new int[0][]);                    // List<int[]> 转 int[][]（LC 56 常用）
Collections.reverse(list);                                   // 反转 List

// 4. Deque（统一用 ArrayDeque 当栈和队列，性能好且不报错）
Deque<Integer> stack = new ArrayDeque<>();   // 【当栈用】
stack.push(x);                               // 入栈
int top = stack.peek();                      // 看栈顶
int popped = stack.pop();                    // 出栈

Queue<Integer> queue = new ArrayDeque<>();   // 【当队列用（BFS/层序遍历）】
queue.offer(x);                              // 入队尾
int head = queue.peek();                     // 看队头
int polled = queue.poll();                   // 出队头

// 5. PriorityQueue（堆 / TopK / Dijkstra）
PriorityQueue<Integer> minHeap = new PriorityQueue<>(); // 默认小根堆
PriorityQueue<Integer> maxHeap = new PriorityQueue<>((a, b) -> Integer.compare(b, a)); // 大根堆
// 二维数组按第 1 列（如距离/频次）升序出队：
PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[1], b[1]));
pq.offer(new int[]{node, dist});
int[] minItem = pq.poll();
```

### 5. Java 机试高频低级踩坑 Checklist

| 易踩坑点 | 错误写法 | 正确写法 |
| :--- | :--- | :--- |
| **整数溢出** | 累加和/乘积/距离用 `int`（上限约 $2.1 \times 10^9$） | 只要题目元素达 $10^5$ 或累加/相乘，直接开 `long`！ |
| **比较器相减溢出** | `(a, b) -> a[0] - b[0]`（负数相减可能溢出） | `(a, b) -> Integer.compare(a[0], b[0])` |
| **`Integer` / `String` 判等** | `map.get(k1) == map.get(k2)`（超过 127 会错！） | `Objects.equals(a, b)` 或 `.equals()` |
| **用过时的 `Stack`** | `Stack<Integer> st = new Stack<>();` | `Deque<Integer> st = new ArrayDeque<>();`（`push/pop/peek`） |
| **`int[]` 降序排序** | `Arrays.sort(nums, (a, b) -> b - a)`（编译报错） | 先 `Arrays.sort(nums)` 再双指针反转，或改用 `Integer[]` |
| **二维排序与多条件排序** | 手写复杂 `Comparator` 匿名内部类 | `Arrays.sort(a, (x, y) -> x[0] != y[0] ? Integer.compare(x[0], y[0]) : Integer.compare(y[1], x[1]))` |
| **Map 计数与分组** | 先 `containsKey` 再 `get/put`（啰嗦易错） | 计数：`map.put(k, map.getOrDefault(k, 0) + 1)`<br>分组：`map.computeIfAbsent(k, x -> new ArrayList<>()).add(v)` |
| **PriorityQueue 默认方向** | 误以为默认是大根堆 | **默认小根堆**；大根堆写 `new PriorityQueue<>((a, b) -> Integer.compare(b, a))` |

---

## 二、10 大华为 OD 高频 Java 核心算法模板

### 模板 1：前缀和（配 HashMap）& 差分数组

```java
// 1A. 一维前缀和：快速求闭区间 [left, right] 的和
int[] preSum = new int[n + 1]; // preSum[i] = nums[0..i-1] 之和
for (int i = 0; i < n; i++) {
    preSum[i + 1] = preSum[i] + nums[i];
}
// 区间 [left, right] 和 = preSum[right + 1] - preSum[left]

// 1B. 前缀和 + HashMap（如 LC 560 和为 K 的子数组）
Map<Integer, Integer> countMap = new HashMap<>();
countMap.put(0, 1); // 关键 base case：前缀和为 0 出现 1 次
int sum = 0, ans = 0;
for (int x : nums) {
    sum += x;
    ans += countMap.getOrDefault(sum - k, 0);
    countMap.put(sum, countMap.getOrDefault(sum, 0) + 1);
}

// 1C. 差分数组：对闭区间 [i, j] 统一加上 val，最后还原数组
int[] diff = new int[n];
// 对 [i, j] 加 val：
diff[i] += val;
if (j + 1 < n) diff[j + 1] -= val;
// 还原原数组（做一次前缀和）：
int[] res = new int[n];
res[0] = diff[0];
for (int i = 1; i < n; i++) {
    res[i] = res[i - 1] + diff[i];
}
```

---

### 模板 2：滑动窗口万能框架（OD 第一提分王）

```java
// 适用于：连续子数组 / 连续子串求「最长」或「最短」
int left = 0, right = 0;
// 定义窗口内维护的状态（如 windowSum、zeroCount、Map<Character, Integer> window）
int windowState = 0;
int maxLen = 0;                  // 求最长初始化为 0
int minLen = Integer.MAX_VALUE;  // 求最短初始化为 MAX_VALUE

while (right < n) {
    // 1. 右边界元素进窗，更新窗口状态
    int c = nums[right];
    right++;
    windowState += c; // 示例：累加

    // 2. 判断左侧窗口是否需要收缩（注意 while 条件）
    // 【求最短模板，如 LC 209】：窗口已满足条件时，尝试收缩以寻找更短解
    while (windowState >= target) {
        minLen = Math.min(minLen, right - left); // 求最短在收缩内更新答案！
        int d = nums[left];
        left++;
        windowState -= d;
    }

    // 【求最长模板，如 LC 1004】：窗口违规（如 0 的个数 > k）时，收缩直到合法
    // while (zeroCount > k) {
    //     if (nums[left] == 0) zeroCount--;
    //     left++;
    // }
    // maxLen = Math.max(maxLen, right - left); // 求最长在收缩后更新答案！
}
```

---

### 模板 3：单调栈（找下一个更大 / 更小元素）

```java
// 经典模板：找每个元素右边第一个严格大于它的元素（存下标更通用，既能取值也能算距离）
int[] nextGreater = new int[n];
Arrays.fill(nextGreater, -1); // 找不到默认为 -1
Deque<Integer> stack = new ArrayDeque<>(); // 维护栈底到栈顶严格单调递减的下标

for (int i = 0; i < n; i++) {
    // 只要当前元素比栈顶大，就说明当前元素是栈顶右边第一个更大值！
    while (!stack.isEmpty() && nums[i] > nums[stack.peek()]) {
        int idx = stack.pop();
        nextGreater[idx] = nums[i]; // 若求距离则填 i - idx
    }
    stack.push(i);
}
```

---

### 模板 4：贪心区间排序（合并区间 & 最多无重叠区间）

```java
// 4A. 合并所有重叠区间（LC 56）—— 按左端点升序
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

// 4B. 最多无重叠区间个数（LC 435）—— 按右端点升序！
if (intervals.length == 0) return 0;
Arrays.sort(intervals, (a, b) -> Integer.compare(a[1], b[1]));
int count = 1;
int end = intervals[0][1];
for (int i = 1; i < intervals.length; i++) {
    if (intervals[i][0] >= end) { // 不重叠就选上（若端点接触算重叠则改 >）
        count++;
        end = intervals[i][1];
    }
}
// 需要移除的最少区间数 = intervals.length - count
```

---

### 模板 5：二分搜索（左/右边界）& 华为 OD 超高频「二分答案」

```java
// 5A. 闭区间左边界二分：找第一个 >= target 的位置（插入位置 / 最小可行答案）
int leftBound(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] >= target) {
            right = mid - 1; // 满足条件，继续往左压缩找更小的
        } else {
            left = mid + 1;
        }
    }
    return left; // 若要判存在：check (left < nums.length && nums[left] == target)
}

// 5B. 【OD 王牌】二分答案模板：
// 适用信号：「最大值最小」「最小值最大」「最小速度」「最小载重」「最大间距」
long binarySearchAnswer(long minAns, long maxAns, int[] data, long limit) {
    long left = minAns, right = maxAns;
    long ans = -1;
    while (left <= right) {
        long mid = left + (right - left) / 2;
        if (check(mid, data, limit)) {
            ans = mid;
            // 求「最小可行值」往左缩：right = mid - 1;
            // 求「最大可行值」往右扩：left = mid + 1;
            right = mid - 1;
        } else {
            left = mid + 1; // 若求最大可行值则改 right = mid - 1
        }
    }
    return ans;
}

// 示例 check(speed)：以速度 speed 吃香蕉，能否在 H 小时内吃完？
boolean check(long speed, int[] piles, long H) {
    long hours = 0;
    for (int p : piles) {
        hours += (p + speed - 1) / speed; // 向上取整绝招，避免浮点精度误差！
    }
    return hours <= H;
}
```

---

### 模板 6：网格 DFS（连通块/面积）& 网格 BFS（最短步数 / 多源扩散）

```java
static final int[][] DIRS4 = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
// 若支持 8 方向（如 LC 1091）再加 {{1, 1}, {1, -1}, {-1, 1}, {-1, -1}}

// 6A. 网格 DFS：计算连通块面积（LC 200 / LC 695）
int dfs(int[][] grid, int r, int c) {
    int m = grid.length, n = grid[0].length;
    if (r < 0 || r >= m || c < 0 || c >= n || grid[r][c] == 0) {
        return 0;
    }
    grid[r][c] = 0; // 淹没标记为已访问（避免回头死循环）
    int area = 1;
    for (int[] d : DIRS4) {
        area += dfs(grid, r + d[0], c + d[1]);
    }
    return area;
}

// 6B. 网格 BFS：单源/多源最短步数（LC 994 腐烂橘子 / LC 1091 迷宫最短路）
int bfs(int[][] grid, List<int[]> starts, int targetR, int targetC) {
    int m = grid.length, n = grid[0].length;
    boolean[][] visited = new boolean[m][n];
    Queue<int[]> queue = new ArrayDeque<>();

    // 多源 BFS 秘诀：所有起点一次性全部入队，并立刻标记 visited！
    for (int[] s : starts) {
        queue.offer(s);
        visited[s[0]][s[1]] = true;
    }

    int step = 0;
    while (!queue.isEmpty()) {
        int sz = queue.size(); // 必须先锁死本层节点数！
        for (int i = 0; i < sz; i++) {
            int[] cur = queue.poll();
            int r = cur[0], c = cur[1];
            if (r == targetR && c == targetC) return step;

            for (int[] d : DIRS4) {
                int nr = r + d[0], nc = c + d[1];
                if (nr < 0 || nr >= m || nc < 0 || nc >= n) continue;
                if (visited[nr][nc] || grid[nr][nc] == 1) continue; // 假设 1 是障碍物
                visited[nr][nc] = true; // 铁律：入队时立刻标记，切勿出队才标记！
                queue.offer(new int[]{nr, nc});
            }
        }
        step++;
    }
    return -1; // 无法到达
}
```

---

### 模板 7：回溯算法 3 合 1 万能框（200 分主力 + 暴力捞分神器）

```java
List<List<Integer>> res = new ArrayList<>();
List<Integer> track = new ArrayList<>();

// 7A. 组合 / 子集（元素可重、不可复选）—— 必须先 Arrays.sort(nums)！
void backtrackCombine(int[] nums, int start, int target) {
    if (target == 0) {
        res.add(new ArrayList<>(track)); // 必须 new 一份快照拷贝！
        return;
    }
    for (int i = start; i < nums.length; i++) {
        if (nums[i] > target) break; // 排序后剪枝提速
        // 【核心同层去重】相同元素在同一层只选第一个
        if (i > start && nums[i] == nums[i - 1]) continue;

        track.add(nums[i]);                       // 1. 做选择
        backtrackCombine(nums, i + 1, target - nums[i]); // 2. 递归（若可复选则传 i 而非 i + 1）
        track.remove(track.size() - 1);           // 3. 撤销选择
    }
}

// 7B. 全排列（元素无重/可重）—— 用 used[] 标记已选下标
void backtrackPermute(int[] nums, boolean[] used) {
    if (track.size() == nums.length) {
        res.add(new ArrayList<>(track));
        return;
    }
    for (int i = 0; i < nums.length; i++) {
        if (used[i]) continue;
        // 若元素可重，先排序并加去重：if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;
        used[i] = true;
        track.add(nums[i]);
        backtrackPermute(nums, used);
        track.remove(track.size() - 1);
        used[i] = false;
    }
}

// 7C. 网格路径回溯（如 LC 79 单词搜索）—— 退出前务必撤销 visited[r][c] = false！
```

---

### 模板 8：动态规划核心模板（0-1 背包 vs 完全背包 vs 网格 DP）

```java
// 8A. 0-1 背包（每件物品最多选 1 次，求容量 W 内最大价值）
int knapsack01(int W, int[] wt, int[] val) {
    int[] dp = new int[W + 1]; // dp[j] 表示容量为 j 时的最大价值
    for (int i = 0; i < wt.length; i++) {        // 外层：物品
        for (int j = W; j >= wt[i]; j--) {       // 内层：容量【倒序遍历】！
            dp[j] = Math.max(dp[j], dp[j - wt[i]] + val[i]);
        }
    }
    return dp[W];
}

// 8B. 完全背包求最值（如 LC 322 零钱兑换：每种硬币无限个，凑出 amount 的最少硬币数）
int coinChange(int[] coins, int amount) {
    int INF = amount + 1; // 避免 Integer.MAX_VALUE + 1 溢出！
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, INF);
    dp[0] = 0;
    for (int coin : coins) {                     // 外层：物品
        for (int j = coin; j <= amount; j++) {   // 内层：容量【正序遍历】！
            dp[j] = Math.min(dp[j], dp[j - coin] + 1);
        }
    }
    return dp[amount] == INF ? -1 : dp[amount];
}

// 8C. 二维网格最小路径和（LC 64）
int minPathSum(int[][] grid) {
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

### 模板 9：图论双神器（并查集 `UF` & BFS 拓扑排序）

```java
// 9A. 路径压缩并查集 UF（背下这 25 行，考场直接复写秒杀连通块/朋友圈/服务器群组）
static class UF {
    private int count;    // 连通分量个数
    private int[] parent; // 父节点数组

    public UF(int n) {
        this.count = n;
        parent = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;
    }

    public int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]); // 路径压缩，查询均摊 O(1)
        }
        return parent[x];
    }

    public void union(int p, int q) {
        int rootP = find(p), rootQ = find(q);
        if (rootP == rootQ) return;
        parent[rootQ] = rootP;
        count--;
    }

    public boolean connected(int p, int q) {
        return find(p) == find(q);
    }

    public int count() {
        return count;
    }
}

// 9B. BFS 拓扑排序（LC 207 课程表 / OD 任务依赖与环检测）
boolean canFinish(int numNodes, int[][] edges) {
    // edges[i] = {to, from} 表示 from 必须在 to 之前完成
    List<Integer>[] graph = new ArrayList[numNodes];
    for (int i = 0; i < numNodes; i++) graph[i] = new ArrayList<>();
    int[] indegree = new int[numNodes];

    for (int[] e : edges) {
        int to = e[0], from = e[1];
        graph[from].add(to);
        indegree[to]++;
    }

    Queue<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < numNodes; i++) {
        if (indegree[i] == 0) q.offer(i);
    }

    int visitedCount = 0;
    while (!q.isEmpty()) {
        int cur = q.poll();
        visitedCount++;
        for (int next : graph[cur]) {
            indegree[next]--;
            if (indegree[next] == 0) q.offer(next);
        }
    }
    return visitedCount == numNodes; // 若 < numNodes 说明存在环！
}
```

---

### 模板 10：Dijkstra 单源最短路径（非负权图）

```java
// 适用：边权非负的加权图最短路（如 LC 743 网络延迟时间 / 网格最小体力消耗）
// 注意节点编号：若题目是 1..n（如 LC 743），请将数组大小改为 n + 1（或读入时节点编号统一减 1）！
// graph[u] 存 int[]{v, weight}
int[] dijkstra(int n, List<int[]>[] graph, int start) {
    int[] distTo = new int[n];
    Arrays.fill(distTo, Integer.MAX_VALUE);
    distTo[start] = 0;

    // 优先队列存 int[]{节点id, start到该节点的当前距离}，按距离升序出队
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[1], b[1]));
    pq.offer(new int[]{start, 0});

    while (!pq.isEmpty()) {
        int[] cur = pq.poll();
        int u = cur[0], curDist = cur[1];

        // 已有更短路径到达 u，跳过过时状态（极重要剪枝！）
        if (curDist > distTo[u]) continue;

        for (int[] edge : graph[u]) {
            int v = edge[0], w = edge[1];
            int nextDist = curDist + w; // 大权值场景请把 distTo 和 pq 改为 long[]！
            if (nextDist < distTo[v]) {
                distTo[v] = nextDist;
                pq.offer(new int[]{v, nextDist});
            }
        }
    }
    return distTo;
}
```

---

## 三、华为 OD 机试 150 分钟考场作战卡

### 1. 题干信号词 → 秒选算法映射表

| 看到题目里出现这些信号 | 第一反应算法 |
| :--- | :--- |
| 连续子数组 / 连续子串、最长 / 最短、至多 K 个 | **滑动窗口**（或前缀和 + 哈希） |
| 区间批量增减、公交车上下客、会议室同时最大人数 | **差分数组 / 扫描线** |
| 括号、嵌套解码、表达式、找右边第一个更大/更小 | **栈 / 单调栈** |
| 区间合并、最少移除、活动安排、排序后局部最优 | **贪心 + `Arrays.sort` 自定义排序** |
| **最大值最小 / 最小值最大**、最小速度、最低预算 | **二分答案 (`check(mid)` + 左/右边界二分)** |
| 二维矩阵连片区域、岛屿数、最大连通面积 | **网格 DFS** |
| 二维矩阵/图求**最少步数、最短时间、同时扩散** | **网格 BFS（单源/多源）** |
| 加权图/不同通行代价求最小耗时/最小开销 | **Dijkstra**（若只能向右/向下走则是**网格 DP**） |
| 朋友圈、服务器连通、合并集合、判断是否同一组 | **并查集 `UF`** |
| 任务依赖、先修关系、编译顺序、判断循环依赖 | **BFS 拓扑排序** |
| 有限容量/预算装物品、凑金额、选或不选最大化收益 | **0-1 背包 / 完全背包 / 一维 DP** |
| 所有方案、切割字符串、数据规模极小（$N \le 20$） | **回溯算法** |

### 2. 150 分钟考场时间分配与“300+ 保底捞分法”

1. **0 ~ 5 分钟**：快速通读 3 道题，确认两道 100 分题的大致套路，决定做题顺序（先做最有把握的 100 分题）。
2. **5 ~ 70 分钟**：**全力拿下两道 100 分题！** 每题最多给 30~35 分钟。如果某道 100 分题卡住超过 20 分钟没有眉目，先写个能过基础用例的暴力保底提交，立刻转战另一道 100 分题，最后再回来补全。
3. **70 ~ 135 分钟**：**攻坚 200 分题！**
   - 前 10 分钟画图、看数据范围（$N \le 20$ 直接回溯；$N \le 10^5$ 优先想滑窗/二分答案/贪心/并查集/Dijkstra；有容量限制想背包）。
   - **暴力捞分铁律**：华为 OD 是按**通过用例比例给分**（例如过 60% 用例就给 120 分）！如果写到第 110 分钟依然推不出最优解或优化不掉超时，**千万不要交白卷或死磕半成品**——果断用 15 分钟写一个干净的**回溯枚举 / 多重循环暴力**提交，通常能稳捞 40%~70% 的分数（80~140 分），加上前面两道 100 分题，总分轻松突破 **300+**！
4. **135 ~ 150 分钟**：自测极端边界用例（空输入、`n = 1`、全相同元素、极大值测试是否 `int` 溢出、输出格式有无多余空格/换行），稳稳交卷！
