<p align="center"><a href="https://zj57.github.io/warehouse-q-learning/"><img src="assets/mark.svg" width="72" height="72" alt="寻径"></a></p>

<h1 align="center">寻径 · 仓储路径规划</h1>

<p align="center">摆放货架，标出拥堵区，训练搬运机器人从 S 走到 G。</p>
<p align="center">
  <strong><a href="https://zj57.github.io/warehouse-q-learning/">在线体验 · 规划路线 ↗</a></strong>
  &nbsp; · &nbsp; <a href="src/model.js">路径算法源码</a>
  &nbsp; · &nbsp; <a href="#本地运行">本地运行</a>
</p>

[![平行货架上的训练结果。橙色实线与蓝色虚线重合，机器人成本与最低成本都是 18。](docs/overview.png)](https://zj57.github.io/warehouse-q-learning/)

## 每次都能到达，还能走得更省吗？

把仓库切到「交错通道」，保持拥堵区每步成本为 5。先用默认的 22% 最低探索率训练 500 回合，然后点「重置策略」，将最低探索率调到 80%，再训练 500 回合。勾选「显示访问热度」就能看见两次探索的差别。

| 最低探索率 22% | 最低探索率 80% |
| :---: | :---: |
| ![机器人在地图上方穿过斜纹拥堵区](docs/explore-22.png) | ![机器人沿右下侧通道绕开了上方拥堵区](docs/explore-80.png) |
| 近期到达率 100% · 成本 **40** | 近期到达率 99% · 成本 **32** |

橙色实线是机器人按当前策略走出的路线，蓝色虚线是 Dijkstra 独立算出的最低成本路线。左图中机器人抵达了终点，却多花了 8 点成本。右图找到了成本为 32 的路线。这组结果使用固定地图和随机种子，换一张地图，最合适的探索率也可能改变。

## 可以动手试什么

- **改造仓库。** 在 13 × 9 的网格里移动起终点，放置货架，调整拥堵成本。地图被堵死时会收到提示，撤销编辑即可恢复。
- **训练与回放。** 每次训练 500 回合，可以中途暂停。打开访问热度，点击「回放」观察机器人选了哪条通道。
- **保存策略。** 以 JSON 导出布局、Q 表、访问次数和训练记录。载入后能继续训练或回放，随机序列从种子重新开始。

[Q-learning 与 Dijkstra](src/model.js) 分开计算。近期到达率统计最近最多 100 个带探索动作的训练回合。[回放](src/app.js) 每一步都选当前估值最高的方向，遇到循环会停止。实验只在模拟地图中运行。

## 本地运行

所有计算都在浏览器里完成，无需 API 密钥或第三方依赖。用 Python 3 在本机启动静态服务器。

```sh
git clone https://github.com/zj57/warehouse-q-learning.git
cd warehouse-q-learning
python3 -m http.server 8000 --bind 127.0.0.1
```

打开 <http://127.0.0.1:8000/>。刷新前请导出需要保留的数据。用 Node.js 22 或更高版本在仓库根目录执行 `npm test`，可验证[地图编辑、路线成本、不可达终点、探索率对照和策略恢复](test/model.test.mjs)。

<details>
<summary>算法来源与改动</summary>

网格转移、探索与 Q 值更新从 Maze-Q-agent 的 `tester.py` 移植到 JavaScript，版本 `d1175c23a71c15876284345fb26214cb7a69730a`，适用 [Unlicense](licenses/upstream.txt)。本版另行设计三张仓库地图，新增加权成本、不可达检查、最短路径比对、回放和策略存取。

</details>

---

[在线体验 ↗](https://zj57.github.io/warehouse-q-learning/)　·　[更多 AI 实验](https://zj57.github.io/#projects)　·　[ZJ57](https://github.com/zj57)
