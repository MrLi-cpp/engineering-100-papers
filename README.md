# 工科生的第一座思想书架：从自动控制到具身智能的 100 篇原典精读

> **把教科书里被抹去的“问题现场”还给工科生。**  
> 目前已上线精读小书 **75 / 100 篇**（累计约 **81.4 万字**，每篇约一万余字并内嵌可交互物理／算法推演图表，持续更新中）。

### 📖 在线阅读总入口（点开即读，无需下载）
- **在线交互总书架**：[**https://MrLi-cpp.github.io/engineering-100-papers/**](https://MrLi-cpp.github.io/engineering-100-papers/)
- 下方目录中所有标有 **`[在线精读 ↗]`** 的篇章，点击后均直接打开渲染好的独立网页版小书（支持电脑、平板与手机浏览器直接阅读和拨动参数推演，不会跳转到枯燥的 HTML 源码页）。

---

## 为什么要给刚进大学的工科生摆这样一座书架？

很多工科生在大一、大二时都会经历一种说不出的割裂感：

课堂上，微积分、线性代数、自动控制原理、信号与系统、概率统计被拆成一门门彼此绝缘的考试课。我们熟练地背诵拉普拉斯变换表、奈奎斯特判据、卡尔曼增益矩阵和贝尔曼最优性方程，却很少有机会知道——**当年第一个写下这行公式的工程师，究竟被什么真实的物理麻烦逼到了墙角？**

等你到了高年级走进实验室，又会撞上另一种焦虑：技术名词每半年翻新一轮，今天流行扩散策略，明天流行流匹配与具身大模型。如果只盯着最表层的代码框架追热点，永远觉得自己学得太慢；可一旦往深处追问一步，你会发现今天最前沿的难题，其实早在几十年前就已经被各领域的奠基者用极其清澈的语言解剖过了：

- 蒸汽机调速器“纠偏越使劲、转速越震荡”的失稳悖论（麦克斯韦，1868），和今天强化学习与大模型反馈回路里的震荡同出一源；
- 模仿人类录像学开车“离线准确率九成九、一上路却越开越歪”的复合误差（DAgger，2011），早在控制论闭环纠偏里就埋下了伏笔；
- 多机器人系统删掉中央调度器后如何靠局部信号自组织协同，一边连着布鲁克斯的行为分层机器人（1986），另一边竟连着哈耶克对市场价格传递分散知识的洞察（1945）；
- 宣称“新算法显著优于基线”时如何排除了电量衰减、操作员熟练度与挑随机种子的假象，答案早已写在费希尔的田间随机化区组设计（1926）与梅塞尔森—斯塔尔的 DNA 复制判别实验（1958）里。

**软件框架三年一换，但“把含糊的现实麻烦提炼成干净问题”的工程心智可以用四十年。**

这就是这座书架想替刚进大学的工科生做的事：不堆砌吓人的英文文献清单，也不做干瘪的摘要速读，而是把这一百篇横跨控制、机器人、机器学习、视觉、语言、复杂系统、因果推断、经济学与计算机系统的原典，**一篇一篇写成供人安静阅读和欣赏的中文小书**。每一篇都从作者当年撞上的真实困境讲起，拆开他最核心的那一刀假设改动，配上可以直接在网页里拨动参数观察响应的推演图，最后还要诚实地追问一句：*这个漂亮解法在什么边界条件下会失效？*

---

## 怎么读最有效？（给大一到大四同学的三条建议）

1. **不要按编号从头硬啃，先读“跨卷对读”**：下面十一个分卷是按工程母题划分的十一个房间。初来乍到时，最推荐从在线书架顶部的 **六组跨卷问题对读** 切入（例如把《被动行走》和《最小干预》放在一起看身体结构如何替大脑省算力，把《卡尔曼滤波》和《V-JEPA 2》放在一起看隐状态该怎么表示）。
2. **先自己猜解法，再看作者怎么破局**：每篇条目底下都附了一道“想一想”。点开文章前先在纸上画两笔你的直觉方案，再进正文对照作者当年的选择，收获会比被动抄十页笔记大得多。
3. **亲手把文中的推演图“调坏”**：每篇已上线的解读里都嵌有两到四组可交互物理或算法推演。别只看默认参数下的漂亮曲线——试着把延迟拉大、把回放池缩窄、把梦境温度调低，亲眼看看系统是在哪一刻崩溃的。真正成熟的工程直觉，往往来自看清系统怎么坏掉。

---

## 十一卷完整目录与在线阅读（100 篇）

### 0 · 阅读起点（已上线 2 / 2）

从现代序列建模与生成式视觉两块路标出发，建立“表征—预测—行动”的第一幅全景坐标。

- **`0-1` 自注意力与序列建模**（Vaswani 等，2017）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/0%20%E9%98%85%E8%AF%BB%E8%B5%B7%E7%82%B9/0-1%20Attention%20Is%20All%20You%20Need.html) · [原刊链接](https://arxiv.org/abs/1706.03762)  
  *河边的 crane，到底是一台起重机还是一只鹤？* —— 完全抛弃循环与卷积，仅靠多头自注意力捕捉任意距离的全局依赖，奠定当代大模型与跨模态序列决策的共同底座。
- **`0-2` 生成式通用视觉学习**（Gabeur 等，2026）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/0%20%E9%98%85%E8%AF%BB%E8%B5%B7%E7%82%B9/0-2%20Vision%20Banana.html) · [原刊链接](https://arxiv.org/abs/2604.20329)  
  *会画画的模型，真能替机械臂看懂远近与朝向吗？* —— 把深度估计、语义分割等视觉理解任务统一改写为图像条件生成问题，考察重绘画布与抽象表征两条路线的分野。

### 1 · 反馈、估计与控制（已上线 10 / 10）

从麦克斯韦调速器到控制障碍函数：当世界充满延迟、噪声与扰动，工程系统如何保持稳定、估计隐状态并守住安全边界。

- **`1-1` 调速器**（Maxwell，1868）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/1%20%E5%8F%8D%E9%A6%88%E3%80%81%E4%BC%B0%E8%AE%A1%E4%B8%8E%E6%8E%A7%E5%88%B6/1-1%20On%20Governors.html) · [原刊链接](https://doi.org/10.1098/rspl.1867.0055)  
  *纠偏越用力，怎么反而越晃？* —— 把蒸汽机反复摆动的故障写成特征根问题。
- **`1-2` 频域稳定性**（Nyquist，1932）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/1%20%E5%8F%8D%E9%A6%88%E3%80%81%E4%BC%B0%E8%AE%A1%E4%B8%8E%E6%8E%A7%E5%88%B6/1-2%20Regeneration%20Theory.html) · [原刊链接](https://doi.org/10.1002/j.1538-7305.1932.tb02344.x)  
  *人都闭嘴了，音箱为什么还在叫？* —— 通过开环频率响应的绕行判断闭环稳定性。
- **`1-3` 信息论**（Shannon，1948）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/1%20%E5%8F%8D%E9%A6%88%E3%80%81%E4%BC%B0%E8%AE%A1%E4%B8%8E%E6%8E%A7%E5%88%B6/1-3%20A%20Mathematical%20Theory%20of%20Communication.html) · [原刊链接](https://doi.org/10.1002/j.1538-7305.1948.tb01338.x)  
  *夹爪说“滑了”，要花几比特？* —— 先搁置语义，用可能消息的概率刻画信息量。
- **`1-4` 动态规划**（Bellman，1954）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/1%20%E5%8F%8D%E9%A6%88%E3%80%81%E4%BC%B0%E8%AE%A1%E4%B8%8E%E6%8E%A7%E5%88%B6/1-4%20The%20Theory%20of%20Dynamic%20Programming.html) · [原刊链接](https://doi.org/10.1090/S0002-9904-1954-09848-8)  
  *第一趟，先去哪座矿？* —— 用最优性原理把长程决策递归地拆开。
- **`1-5` 状态估计**（Kalman，1960）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/1%20%E5%8F%8D%E9%A6%88%E3%80%81%E4%BC%B0%E8%AE%A1%E4%B8%8E%E6%8E%A7%E5%88%B6/1-5%20A%20New%20Approach%20to%20Linear%20Filtering%20and%20Prediction%20Problems.html) · [原刊链接](https://doi.org/10.1115/1.3662552)  
  *车轮说一百米，定位说一百一十米* —— 让预测误差的协方差决定新观测有多大话语权。
- **`1-6` 自适应控制**（Åström & Wittenmark，1973）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/1%20%E5%8F%8D%E9%A6%88%E3%80%81%E4%BC%B0%E8%AE%A1%E4%B8%8E%E6%8E%A7%E5%88%B6/1-6%20On%20Self%20Tuning%20Regulators.html) · [原刊链接](https://doi.org/10.1016/0005-1098%2873%2990073-3)  
  *机器认错了，怎么还能调对？* —— 让估计器和调节器在同一个闭环中工作。
- **`1-7` 模型预测控制**（Richalet 等，1978）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/1%20%E5%8F%8D%E9%A6%88%E3%80%81%E4%BC%B0%E8%AE%A1%E4%B8%8E%E6%8E%A7%E5%88%B6/1-7%20Model%20Predictive%20Heuristic%20Control.html) · [原刊链接](https://doi.org/10.1016/0005-1098%2878%2990001-8)  
  *火还没烧到，为什么先收手？* —— 向前规划一段，再用新测量修正后续计划。
- **`1-8` 鲁棒控制**（Zames，1981）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/1%20%E5%8F%8D%E9%A6%88%E3%80%81%E4%BC%B0%E8%AE%A1%E4%B8%8E%E6%8E%A7%E5%88%B6/1-8%20Feedback%20and%20Optimal%20Sensitivity.html) · [原刊链接](https://doi.org/10.1109/TAC.1981.1102603)  
  *云台最怕哪一种振动？* —— 在一组可能的扰动中追问最坏情形下的表现。
- **`1-9` 数据驱动控制**（Willems 等，2005）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/1%20%E5%8F%8D%E9%A6%88%E3%80%81%E4%BC%B0%E8%AE%A1%E4%B8%8E%E6%8E%A7%E5%88%B6/1-9%20A%20Note%20on%20Persistency%20of%20Excitation.html) · [原刊链接](https://doi.org/10.1016/j.sysconle.2004.09.003)  
  *只动一次，能学会多少？* —— 在可控线性时不变系统等条件下，用一条足够丰富的轨迹张成其他有限长轨迹。
- **`1-10` 控制障碍函数**（Ames 等，2017）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/1%20%E5%8F%8D%E9%A6%88%E3%80%81%E4%BC%B0%E8%AE%A1%E4%B8%8E%E6%8E%A7%E5%88%B6/1-10%20Control%20Barrier%20Functions.html) · [原刊链接](https://doi.org/10.1109/TAC.2016.2638961)  
  *还有四米余量，为什么现在就得刹车？* —— 把维持安全集合的条件写进实时优化。

### 2 · 身体如何参与计算（已上线 10 / 10）

控制并不只发生在大脑芯片里。几何结构、材料柔顺性、光学流与感觉运动闭环，能替算法卸下大半计算重担。

- **`2-1` 生物视觉**（Lettvin 等，1959）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/2%20%E8%BA%AB%E4%BD%93%E5%A6%82%E4%BD%95%E5%8F%82%E4%B8%8E%E8%AE%A1%E7%AE%97/2-1%20Frog%20Vision.html) · [原刊链接](https://doi.org/10.1109/JRPROC.1959.287207)  
  *青蛙眼里，什么算一只虫？* —— 从视网膜输出反推感知已经做了哪些选择。
- **`2-2` 生态知觉**（Gibson，1958）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/2%20%E8%BA%AB%E4%BD%93%E5%A6%82%E4%BD%95%E5%8F%82%E4%B8%8E%E8%AE%A1%E7%AE%97/2-2%20Visual%20Locomotion.html) · [原刊链接](https://doi.org/10.1111/j.2044-8295.1958.tb00656.x)  
  *眼睛怎么知道你往哪儿走？* —— 从观察者运动带来的光学变化中寻找导航线索。
- **`2-3` 行为分层**（Brooks，1986）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/2%20%E8%BA%AB%E4%BD%93%E5%A6%82%E4%BD%95%E5%8F%82%E4%B8%8E%E8%AE%A1%E7%AE%97/2-3%20Layered%20Robot%20Control.html) · [原刊链接](https://doi.org/10.1109/JRA.1986.1087032)  
  *车想去门口，人却挡在半道上* —— 按可独立运行的行为逐层搭建机器人控制系统，让高层调制低层。
- **`2-4` 被动行走**（McGeer，1990）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/2%20%E8%BA%AB%E4%BD%93%E5%A6%82%E4%BD%95%E5%8F%82%E4%B8%8E%E8%AE%A1%E7%AE%97/2-4%20Passive%20Dynamic%20Walking.html) · [原刊链接](https://doi.org/10.1177/027836499000900206)  
  *一颗电机也不装的两条腿，凭什么自己走下斜坡？* —— 用缓坡、重力与腿的几何结构产生稳定步态。
- **`2-5` 阻抗控制**（Hogan，1985）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/2%20%E8%BA%AB%E4%BD%93%E5%A6%82%E4%BD%95%E5%8F%82%E4%B8%8E%E8%AE%A1%E7%AE%97/2-5%20Impedance%20Control.html) · [原刊链接](https://doi.org/10.1115/1.3140702)  
  *擦桌子，手腕到底要多硬？* —— 把目标写成接触时力与运动之间的动态关系。
- **`2-6` 单腿跳跃**（Raibert & Brown，1984）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/2%20%E8%BA%AB%E4%BD%93%E5%A6%82%E4%BD%95%E5%8F%82%E4%B8%8E%E8%AE%A1%E7%AE%97/2-6%20One-Legged%20Hopping.html) · [原刊链接](https://doi.org/10.1115/1.3149668)  
  *连站都站不住的一条腿，怎么反而跑稳了？* —— 用一条腿隔离平衡难题，拆分跳高、前进与姿态控制。
- **`2-7` 最小干预**（Todorov & Jordan，2002）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/2%20%E8%BA%AB%E4%BD%93%E5%A6%82%E4%BD%95%E5%8F%82%E4%B8%8E%E8%AE%A1%E7%AE%97/2-7%20Optimal%20Feedback%20Control.html) · [原刊链接](https://doi.org/10.1038/nn963)  
  *动作次次不同，结果为什么这么稳？* —— 用任务代价解释人为什么会容忍某些动作偏差。
- **`2-8` 内部模型**（Wolpert、Ghahramani & Jordan，1995）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/2%20%E8%BA%AB%E4%BD%93%E5%A6%82%E4%BD%95%E5%8F%82%E4%B8%8E%E8%AE%A1%E7%AE%97/2-8%20Sensorimotor%20Internal%20Model.html) · [原刊链接](https://doi.org/10.1126/science.7569931)  
  *关掉灯伸手，大脑凭什么猜大拇指在哪儿？* —— 用人对手部位置的估计偏差检验内部预测。
- **`2-9` 感觉运动理论**（O’Regan & Noë，2001）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/2%20%E8%BA%AB%E4%BD%93%E5%A6%82%E4%BD%95%E5%8F%82%E4%B8%8E%E8%AE%A1%E7%AE%97/2-9%20Sensorimotor%20Vision.html) · [原刊链接](https://doi.org/10.1017/S0140525X01000115)  
  *视网膜破了两个洞，你眼前的世界为什么没黑一块？* —— 提出一种可争论的观点，把看见与掌握动作引发的感觉变化联系起来。
- **`2-10` 形态计算**（Pfeifer、Lungarella & Iida，2007）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/2%20%E8%BA%AB%E4%BD%93%E5%A6%82%E4%BD%95%E5%8F%82%E4%B8%8E%E8%AE%A1%E7%AE%97/2-10%20Morphological%20Computation.html) · [原刊链接](https://doi.org/10.1126/science.1145803)  
  *一块硅胶，能替芯片省掉多少方程？* —— 从材料、形状和环境的相互作用理解控制负担。

### 3 · 从经验学习与想象未来（已上线 10 / 10）

从时序差分、离策略学习一路走到 AlphaGo Zero 与潜空间世界模型：智能体如何从试错中提炼价值，又如何在脑海里预演未来。

- **`3-1` 时序差分**（Sutton，1988）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/3%20%E4%BB%8E%E7%BB%8F%E9%AA%8C%E5%AD%A6%E4%B9%A0%E4%B8%8E%E6%83%B3%E8%B1%A1%E6%9C%AA%E6%9D%A5/3-1%20Temporal%20Difference%20Learning.html) · [原刊链接](https://doi.org/10.1007/BF00115009)  
  *还没开到家门口，哪条线索已经够你改口重猜？* —— 用相邻两次预测的差来更新更早的判断。
- **`3-2` 离策略学习**（Watkins & Dayan，1992）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/3%20%E4%BB%8E%E7%BB%8F%E9%AA%8C%E5%AD%A6%E4%B9%A0%E4%B8%8E%E6%83%B3%E8%B1%A1%E6%9C%AA%E6%9D%A5/3-2%20Q-learning.html) · [原刊链接](https://doi.org/10.1007/BF00992698)  
  *自己还在胡乱探路，怎么就已经把最优捷径算准了？* —— 把收集数据时的行为与想学到的贪心策略分离。
- **`3-3` REINFORCE**（Williams，1992）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/3%20%E4%BB%8E%E7%BB%8F%E9%AA%8C%E5%AD%A6%E4%B9%A0%E4%B8%8E%E6%83%B3%E8%B1%A1%E6%9C%AA%E6%9D%A5/3-3%20REINFORCE.html) · [原刊链接](https://doi.org/10.1007/BF00992696)  
  *物理环境根本求不了导，神经网络怎么顺着梯度往上爬？* —— 通过动作的对数概率求梯度，绕开对环境求导。
- **`3-4` 学习与规划**（Sutton，1991）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/3%20%E4%BB%8E%E7%BB%8F%E9%AA%8C%E5%AD%A6%E4%B9%A0%E4%B8%8E%E6%83%B3%E8%B1%A1%E6%9C%AA%E6%9D%A5/3-4%20Dyna%20Architecture.html) · [原刊链接](https://doi.org/10.1145/122344.122377)  
  *什么时候在脑子里多演练一遍，反而比出去真摔一跤更糟？* —— 让真实经验和模拟经验更新同一套价值估计。
- **`3-5` DAgger**（Ross、Gordon & Bagnell，2011）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/3%20%E4%BB%8E%E7%BB%8F%E9%AA%8C%E5%AD%A6%E4%B9%A0%E4%B8%8E%E6%83%B3%E8%B1%A1%E6%9C%AA%E6%9D%A5/3-5%20DAgger.html) · [原刊链接](https://proceedings.mlr.press/v15/ross11a.html)  
  *为什么跟着高手学，偏偏学不会救车？* —— 让专家对学习者实际走到的状态给出示范。
- **`3-6` 深度强化学习**（Mnih 等，2013）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/3%20%E4%BB%8E%E7%BB%8F%E9%AA%8C%E5%AD%A6%E4%B9%A0%E4%B8%8E%E6%83%B3%E8%B1%A1%E6%9C%AA%E6%9D%A5/3-6%20Playing%20Atari%20with%20Deep%20RL.html) · [原刊链接](https://arxiv.org/abs/1312.5602)  
  *只看电视屏幕上的原始像素，怎样不发散地学会打砖块？* —— 用经验回放让卷积网络从游戏像素学习动作价值。
- **`3-7` AlphaGo Zero**（Silver 等，2017）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/3%20%E4%BB%8E%E7%BB%8F%E9%AA%8C%E5%AD%A6%E4%B9%A0%E4%B8%8E%E6%83%B3%E8%B1%A1%E6%9C%AA%E6%9D%A5/3-7%20AlphaGo%20Zero.html) · [原刊链接](https://doi.org/10.1038/nature24270)  
  *不读一局人类古谱，搜索与直觉如何互为师徒？* —— 搜索改进策略，策略再引导下一轮自我对弈。
- **`3-8` 世界模型**（Ha & Schmidhuber，2018）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/3%20%E4%BB%8E%E7%BB%8F%E9%AA%8C%E5%AD%A6%E4%B9%A0%E4%B8%8E%E6%83%B3%E8%B1%A1%E6%9C%AA%E6%9D%A5/3-8%20World%20Models.html) · [原刊链接](https://arxiv.org/abs/1803.10122)  
  *先在脑海里建一座虚拟世界，策略怎样学会在梦里偷懒作弊？* —— 把感知压缩、动态预测和控制器分开，尝试在学到的模拟环境中训练策略。
- **`3-9` V-JEPA 2**（Assran 等，2025）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/3%20%E4%BB%8E%E7%BB%8F%E9%AA%8C%E5%AD%A6%E4%B9%A0%E4%B8%8E%E6%83%B3%E8%B1%A1%E6%9C%AA%E6%9D%A5/3-9%20V-JEPA%202.html) · [原刊链接](https://arxiv.org/abs/2506.09985)  
  *看了百万小时视频，手就知道怎么动了吗？* —— 先从视频学表征，再用带动作的轨迹训练可用于规划的预测模型。
- **`3-10` DreamerV3**（Hafner 等，2023）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/3%20%E4%BB%8E%E7%BB%8F%E9%AA%8C%E5%AD%A6%E4%B9%A0%E4%B8%8E%E6%83%B3%E8%B1%A1%E6%9C%AA%E6%9D%A5/3-10%20DreamerV3.html) · [原刊链接](https://arxiv.org/abs/2301.04104)  
  *不改一行超参数横扫百余世界，模型算不准的地方恰是胜负手吗？* —— 在潜在空间中想象轨迹，追求跨任务复用相同的学习设置。

### 4 · 机器人如何把知识变成动作（已上线 10 / 10）

从仿真迁移、扩散策略到视觉—语言—动作基座模型：如何把抽象语义与人类演示转化为毫秒级连续物理接触动作。

- **`4-1` 域随机化**（Tobin 等，2017）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/4%20%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%A6%82%E4%BD%95%E6%8A%8A%E7%9F%A5%E8%AF%86%E5%8F%98%E6%88%90%E5%8A%A8%E4%BD%9C/4-1%20Domain%20Randomization.html) · [原刊链接](https://arxiv.org/abs/1703.06907)  
  *把虚拟世界涂成五颜六色的迷幻万花筒，真机反而认得更准？* —— 主动改变仿真中的外观，让现实有机会落在训练分布内。
- **`4-2` DreamZero**（Ye 等，2026）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/4%20%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%A6%82%E4%BD%95%E6%8A%8A%E7%9F%A5%E8%AF%86%E5%8F%98%E6%88%90%E5%8A%A8%E4%BD%9C/4-2%20DreamZero.html) · [原刊链接](https://arxiv.org/abs/2602.15922)  
  *它认得画笔，为什么不会画一条线？* —— 联合预测未来视频与动作，把物理运动的泛化单独拿出来测。
- **`4-3` SayCan**（Ahn 等，2022）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/4%20%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%A6%82%E4%BD%95%E6%8A%8A%E7%9F%A5%E8%AF%86%E5%8F%98%E6%88%90%E5%8A%A8%E4%BD%9C/4-3%20SayCan.html) · [原刊链接](https://arxiv.org/abs/2204.01691)  
  *语言大模型满腹经纶却四体不勤，机器人怎样否决做不到的空话？* —— 把语言模型建议的步骤与机器人执行技能的可行性结合。
- **`4-4` 扩散策略**（Chi 等，2023）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/4%20%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%A6%82%E4%BD%95%E6%8A%8A%E7%9F%A5%E8%AF%86%E5%8F%98%E6%88%90%E5%8A%A8%E4%BD%9C/4-4%20Diffusion%20Policy.html) · [原刊链接](https://arxiv.org/abs/2303.04137)  
  *两条路都走得通，平均一下却撞了杯子* —— 把一段动作当作条件生成对象，并在执行中滚动重规划。
- **`4-5` ACT 与 ALOHA**（Zhao 等，2023）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/4%20%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%A6%82%E4%BD%95%E6%8A%8A%E7%9F%A5%E8%AF%86%E5%8F%98%E6%88%90%E5%8A%A8%E4%BD%9C/4-5%20ACT%20and%20ALOHA.html) · [原刊链接](https://arxiv.org/abs/2304.13705)  
  *两万美金的塑料双臂穿扎带撕杯盖，一次算一百步会反应迟钝吗？* —— 把低成本双臂遥操作、动作分块和时间集成放到同一系统检验。
- **`4-6` RT-2**（Brohan 等，2023）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/4%20%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%A6%82%E4%BD%95%E6%8A%8A%E7%9F%A5%E8%AF%86%E5%8F%98%E6%88%90%E5%8A%A8%E4%BD%9C/4-6%20RT-2.html) · [原刊链接](https://arxiv.org/abs/2307.15818)  
  *把机械臂位移翻译成英文数字词，五百五十亿参数能把百科常识变成手劲吗？* —— 把机器人动作编码成符号，与网页视觉语言任务联合训练。
- **`4-7` 跨机器人数据**（Open X-Embodiment Collaboration，2023）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/4%20%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%A6%82%E4%BD%95%E6%8A%8A%E7%9F%A5%E8%AF%86%E5%8F%98%E6%88%90%E5%8A%A8%E4%BD%9C/4-7%20Open%20X-Embodiment.html) · [原刊链接](https://arxiv.org/abs/2310.08864)  
  *把二十二种长相各异的机械臂倒进同一口大锅，别人的七轴工业手能教小桌面臂抓苹果吗？* —— 把不同实验室和不同机器人的数据放在一起检验迁移。
- **`4-8` π₀**（Black 等，2024）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/4%20%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%A6%82%E4%BD%95%E6%8A%8A%E7%9F%A5%E8%AF%86%E5%8F%98%E6%88%90%E5%8A%A8%E4%BD%9C/4-8%20Pi%200.html) · [原刊链接](https://arxiv.org/abs/2410.24164)  
  *三十亿视觉语言大脑外挂三亿流匹配巧手，机器人凭什么学会叠皱衣服与收脏碗？* —— 用流匹配生成连续动作序列，把视觉语言知识接到控制上。
- **`4-9` 人在回路的强化学习**（Luo 等，2024）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/4%20%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%A6%82%E4%BD%95%E6%8A%8A%E7%9F%A5%E8%AF%86%E5%8F%98%E6%88%90%E5%8A%A8%E4%BD%9C/4-9%20Human-in-the-Loop%20RL.html) · [原刊链接](https://arxiv.org/abs/2410.21845)  
  *一小时真机练出百分百插内存条与颠锅翻蛋，十分钟人工该录全程还是留着救火？* —— 让人接管危险或困难片段，配合真机强化学习改进操作。
- **`4-10` π₀.₇**（Physical Intelligence，2026）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/4%20%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%A6%82%E4%BD%95%E6%8A%8A%E7%9F%A5%E8%AF%86%E5%8F%98%E6%88%90%E5%8A%A8%E4%BD%9C/4-10%20Pi%200.7.html) · [原刊链接](https://arxiv.org/abs/2604.15483)  
  *叠坏的那几条毛巾，值得留下来教机器人吗？* —— 把子目标图像、表现信息等作为条件，让策略可按不同方式完成任务。

### 5 · 视觉表征与生成（已上线 10 / 10）

从猫视觉皮层感受野到 ResNet、NeRF、扩散模型与掩码自编码：机器如何从像素洪流中提炼几何结构与通用语义。

- **`5-1` 感受野**（Hubel & Wiesel，1962）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/5%20%E8%A7%86%E8%A7%89%E8%A1%A8%E5%BE%81%E4%B8%8E%E7%94%9F%E6%88%90/5-1%20Visual%20Cortex%20Receptive%20Fields.html) · [原刊链接](https://doi.org/10.1113/jphysiol.1962.sp006837)  
  *照亮整面屏幕却一声不吭，猫的视觉皮层到底在等什么？* —— 用可控制的简单刺激探查神经元对方向和位置的选择性。
- **`5-2` 双目视觉**（Marr & Poggio，1976）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/5%20%E8%A7%86%E8%A7%89%E8%A1%A8%E5%BE%81%E4%B8%8E%E7%94%9F%E6%88%90/5-2%20Cooperative%20Stereo%20Disparity.html) · [原刊链接](https://doi.org/10.1126/science.968482)  
  *两张满眼雪花噪点的白纸，大脑没认出任何物体怎么浮出了立体方块？* —— 用唯一性和连续性约束让局部匹配彼此支持或抑制。
- **`5-3` 数据集设计**（Deng 等，2009）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/5%20%E8%A7%86%E8%A7%89%E8%A1%A8%E5%BE%81%E4%B8%8E%E7%94%9F%E6%88%90/5-3%20ImageNet.html) · [原刊链接](https://doi.org/10.1109/CVPR.2009.5206848)  
  *全行业都在打磨精巧分类器，为什么他们偏要替世界编一部一千四百万页的视觉词典？* —— 用词义层级组织图像，把大规模标注本身做成研究贡献。
- **`5-4` AlexNet**（Krizhevsky、Sutskever & Hinton，2012）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/5%20%E8%A7%86%E8%A7%89%E8%A1%A8%E5%BE%81%E4%B8%8E%E7%94%9F%E6%88%90/5-4%20AlexNet.html) · [原刊链接](https://proceedings.neurips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c-Abstract.html)  
  *卧室里两张游戏显卡轰鸣六昼夜，六千万参数凭什么把视觉错误率腰斩十个百分点？* —— 读懂数据、GPU、网络结构和训练技巧如何共同促成跃迁。
- **`5-5` ResNet**（He 等，2015）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/5%20%E8%A7%86%E8%A7%89%E8%A1%A8%E5%BE%81%E4%B8%8E%E7%94%9F%E6%88%90/5-5%20ResNet.html) · [原刊链接](https://arxiv.org/abs/1512.03385)  
  *五十六层网络连训练集都考不过二十层，一根不花半个参数的短路跳线凭什么打通上千层深度？* —— 让深层网络有一条容易表达恒等映射的路径。
- **`5-6` NeRF**（Mildenhall 等，2020）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/5%20%E8%A7%86%E8%A7%89%E8%A1%A8%E5%BE%81%E4%B8%8E%E7%94%9F%E6%88%90/5-6%20NeRF.html) · [原刊链接](https://arxiv.org/abs/2003.08934)  
  *把整座三维现场装进五兆字节的连续函数里，新视角照片逼真就等于表面算准了吗？* —— 把场景写成连续函数，通过可微渲染让多视角图像提供监督。
- **`5-7` 扩散模型**（Ho、Jain & Abbeel，2020）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/5%20%E8%A7%86%E8%A7%89%E8%A1%A8%E5%BE%81%E4%B8%8E%E7%94%9F%E6%88%90/5-7%20Denoising%20Diffusion%20Probabilistic%20Models.html) · [原刊链接](https://arxiv.org/abs/2006.11239)  
  *把一步登天的无中生有拆成一千小步扫雪，迁入闭环控制时这串延迟账怎么算？* —— 把复杂生成任务拆成一系列带噪水平不同的去噪任务。
- **`5-8` CLIP**（Radford 等，2021）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/5%20%E8%A7%86%E8%A7%89%E8%A1%A8%E5%BE%81%E4%B8%8E%E7%94%9F%E6%88%90/5-8%20CLIP.html) · [原刊链接](https://arxiv.org/abs/2103.00020)  
  *让四亿对野生图文在大矩阵里认领原配，改写半句提示就翻盘测出的究竟是什么？* —— 用自然语言和图像的配对关系扩大视觉监督来源。
- **`5-9` MAE**（He 等，2021）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/5%20%E8%A7%86%E8%A7%89%E8%A1%A8%E5%BE%81%E4%B8%8E%E7%94%9F%E6%88%90/5-9%20Masked%20Autoencoders.html) · [原刊链接](https://arxiv.org/abs/2111.06377)  
  *一口气遮掉整幅图四分之三的像素块，把画面补得越逼真就一定越懂语义吗？* —— 遮住大部分图像，让模型从有限线索重建缺失内容。
- **`5-10` SAM**（Kirillov 等，2023）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/5%20%E8%A7%86%E8%A7%89%E8%A1%A8%E5%BE%81%E4%B8%8E%E7%94%9F%E6%88%90/5-10%20Segment%20Anything.html) · [原刊链接](https://arxiv.org/abs/2304.02643)  
  *用提示统一分割接口并滚出十亿掩码飞轮，落下一枚坐标点究竟替模型解开了多少歧义？* —— 用提示统一分割接口，让模型参与下一轮数据采集。

### 6 · 语言、推理与验证（已上线 10 / 10）

从图灵测试与反向传播到缩放定律、人类反馈对齐、过程监督与程序搜索：符号与神经网络如何学会推理并接受检验。

- **`6-1` 操作化定义**（Turing，1950）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/6%20%E8%AF%AD%E8%A8%80%E3%80%81%E6%8E%A8%E7%90%86%E4%B8%8E%E9%AA%8C%E8%AF%81/6-1%20Computing%20Machinery%20and%20Intelligence.html) · [原刊链接](https://doi.org/10.1093/mind/LIX.236.433)  
  *机器故意算错一道加法题，为什么反而更像在思考？* —— 把关于智能的抽象争论改写成有规则的模仿游戏。
- **`6-2` 反向传播**（Rumelhart、Hinton & Williams，1986）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/6%20%E8%AF%AD%E8%A8%80%E3%80%81%E6%8E%A8%E7%90%86%E4%B8%8E%E9%AA%8C%E8%AF%81/6-2%20Back-Propagating%20Errors.html) · [原刊链接](https://doi.org/10.1038/323533a0)  
  *中间隐藏层连半个标准答案都没有，顺着误差倒查责任凭什么能长出知识结构？* —— 从输出误差逐层分配责任，让隐藏层学出中间表示。
- **`6-3` 词向量**（Mikolov 等，2013）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/6%20%E8%AF%AD%E8%A8%80%E3%80%81%E6%8E%A8%E7%90%86%E4%B8%8E%E9%AA%8C%E8%AF%81/6-3%20Word2Vec.html) · [原刊链接](https://arxiv.org/abs/1301.3781)  
  *狠心砍掉隐藏非线性层换十亿语料狂飙，若把单词换成机器人动作什么叫上下文相似？* —— 用简单的上下文预测任务换取更大规模的训练。
- **`6-4` GPT-3**（Brown 等，2020）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/6%20%E8%AF%AD%E8%A8%80%E3%80%81%E6%8E%A8%E7%90%86%E4%B8%8E%E9%AA%8C%E8%AF%81/6-4%20GPT-3%20Few-Shot%20Learners.html) · [原刊链接](https://arxiv.org/abs/2005.14165)  
  *冻死一千七百五十亿颗参数仅靠几行例题临场应变，怎知它是真悟出新规矩还是认出了老题型？* —— 保持参数固定，通过输入示例临时指定任务。
- **`6-5` Chinchilla**（Hoffmann 等，2022）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/6%20%E8%AF%AD%E8%A8%80%E3%80%81%E6%8E%A8%E7%90%86%E4%B8%8E%E9%AA%8C%E8%AF%81/6-5%20Chinchilla%20Scaling%20Laws.html) · [原刊链接](https://arxiv.org/abs/2203.15556)  
  *七百亿龙猫凭多读四倍书掀翻两千八百亿巨兽，若把上线推理电费也算进总账最优配比会变吗？* —— 固定训练计算预算，联合考察参数量和数据量。
- **`6-6` InstructGPT**（Ouyang 等，2022）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/6%20%E8%AF%AD%E8%A8%80%E3%80%81%E6%8E%A8%E7%90%86%E4%B8%8E%E9%AA%8C%E8%AF%81/6-6%20InstructGPT.html) · [原刊链接](https://arxiv.org/abs/2203.02155)  
  *十三亿小助手凭三步对齐反赢一千七百五十亿巨兽，当人类评审偏爱流畅回答时奖励模型会把什么误当正确？* —— 把示范、偏好比较与策略优化拆成几个可检查的环节。
- **`6-7` ReAct**（Yao 等，2022）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/6%20%E8%AF%AD%E8%A8%80%E3%80%81%E6%8E%A8%E7%90%86%E4%B8%8E%E9%AA%8C%E8%AF%81/6-7%20ReAct.html) · [原刊链接](https://arxiv.org/abs/2210.03629)  
  *让内心独白与推门查证像左右脚交替迈步，当新证据当场推翻旧计划时智能体真会改辙吗？* —— 让推理和行动交替进行，借助外部观测修订后续步骤。
- **`6-8` DeepSeek-R1**（DeepSeek-AI，2025）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/6%20%E8%AF%AD%E8%A8%80%E3%80%81%E6%8E%A8%E7%90%86%E4%B8%8E%E9%AA%8C%E8%AF%81/6-8%20DeepSeek-R1.html) · [原刊链接](https://arxiv.org/abs/2501.12948)  
  *不喂半条人工思维链，纯强化学习凭什么悟出反思？答案易验的奖励又如何迁向开放操作？* —— 对照 R1-Zero 与 R1，观察强化学习和冷启动数据分别改变了什么。
- **`6-9` 过程监督**（Lightman 等，2023）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/6%20%E8%AF%AD%E8%A8%80%E3%80%81%E6%8E%A8%E7%90%86%E4%B8%8E%E9%AA%8C%E8%AF%81/6-9%20Let%27s%20Verify%20Step%20by%20Step.html) · [原刊链接](https://arxiv.org/abs/2305.20050)  
  *只盯最后一行答案还是逐行批改草稿？哪个实验能区分更好的错误定位与更多的标注投入？* —— 比较只评价最终答案与逐步评价推理过程。
- **`6-10` FunSearch**（Romera-Paredes 等，2024）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/6%20%E8%AF%AD%E8%A8%80%E3%80%81%E6%8E%A8%E7%90%86%E4%B8%8E%E9%AA%8C%E8%AF%81/6-10%20FunSearch.html) · [原刊链接](https://doi.org/10.1038/s41586-023-06924-6)  
  *让大模型进化程序而非盲猜答案，在控制工程里哪些目标能写成难以钻空子的评估器？* —— 让语言模型生成候选程序，让独立评估器筛选并推动下一轮搜索。

### 7 · 生命、复杂性与科学发现（已上线 10 / 10）

从图灵斑图、神经脉冲、DNA 半保留复制判别实验到混沌、涌现与 AlphaFold 2：简单局部规则如何长出宏观秩序，实验又如何一锤定音。

- **`7-1` 反应扩散**（Turing，1952）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/7%20%E7%94%9F%E5%91%BD%E3%80%81%E5%A4%8D%E6%9D%82%E6%80%A7%E4%B8%8E%E7%A7%91%E5%AD%A6%E5%8F%91%E7%8E%B0/7-1%20The%20Chemical%20Basis%20of%20Morphogenesis.html) · [原刊链接](https://doi.org/10.1098/rstb.1952.0012)  
  *扩散明明是抹平浓度的搅拌勺，为什么加入原本稳定的系统反而能放大扰动长出豹纹？* —— 让扩散与局部反应耦合，解释均匀系统如何自发形成花纹。
- **`7-2` 神经动力学**（Hodgkin & Huxley，1952）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/7%20%E7%94%9F%E5%91%BD%E3%80%81%E5%A4%8D%E6%9D%82%E6%80%A7%E4%B8%8E%E7%A7%91%E5%AD%A6%E5%8F%91%E7%8E%B0/7-2%20Hodgkin-Huxley%20Membrane%20Current.html) · [原刊链接](https://doi.org/10.1113/jphysiol.1952.sp004764)  
  *用电压钳拆开一毫秒的神经电雪崩，当方程重现脉冲波形后怎样进一步检验内部机制？* —— 用电压钳实验分离电流，再把动力学方程合起来预测神经脉冲。
- **`7-3` 判别性实验**（Meselson & Stahl，1958）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/7%20%E7%94%9F%E5%91%BD%E3%80%81%E5%A4%8D%E6%9D%82%E6%80%A7%E4%B8%8E%E7%A7%91%E5%AD%A6%E5%8F%91%E7%8E%B0/7-3%20DNA%20Replication.html) · [原刊链接](https://doi.org/10.1073/pnas.44.7.671)  
  *第一代只剩一道带，为什么还得再等一代？* —— 让几种复制假说对连续两代的密度分布作出不同预测。
- **`7-4` 基因调控**（Jacob & Monod，1961）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/7%20%E7%94%9F%E5%91%BD%E3%80%81%E5%A4%8D%E6%9D%82%E6%80%A7%E4%B8%8E%E7%A7%91%E5%AD%A6%E5%8F%91%E7%8E%B0/7-4%20Genetic%20Regulatory%20Mechanisms.html) · [原刊链接](https://doi.org/10.1016/S0022-2836%2861%2980072-7)  
  *把造蛋白质的车间与管何时开工的电闸分开，只看输入输出时哪些内部调控结构会表现得一样？* —— 用突变与调控现象区分制造产物的部分和决定何时制造的部分。
- **`7-5` 随机网络**（May，1972）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/7%20%E7%94%9F%E5%91%BD%E3%80%81%E5%A4%8D%E6%9D%82%E6%80%A7%E4%B8%8E%E7%A7%91%E5%AD%A6%E5%8F%91%E7%8E%B0/7-5%20Will%20a%20Large%20Complex%20System%20Be%20Stable.html) · [原刊链接](https://doi.org/10.1038/238413a0)  
  *节点越多连线越密反而一触即溃？把真实生态网络随机打乱会丢掉哪些稳定机制？* —— 用随机矩阵建立复杂性与局部稳定性之间的基准关系。
- **`7-6` 混沌**（Lorenz，1963）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/7%20%E7%94%9F%E5%91%BD%E3%80%81%E5%A4%8D%E6%9D%82%E6%80%A7%E4%B8%8E%E7%A7%91%E5%AD%A6%E5%8F%91%E7%8E%B0/7-6%20Deterministic%20Nonperiodic%20Flow.html) · [原刊链接](https://doi.org/10.1175/1520-0469%281963%29020%3C0130%3ADNF%3E2.0.CO%3B2)  
  *仅三条不含半点噪声的确定性方程为何粉碎长期预报？逐点预测失效时哪些统计量仍值得预测？* —— 用低维确定性方程展示长期轨迹对微小初值差异的敏感性。
- **`7-7` 涌现**（Anderson，1972）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/7%20%E7%94%9F%E5%91%BD%E3%80%81%E5%A4%8D%E6%9D%82%E6%80%A7%E4%B8%8E%E7%A7%91%E5%AD%A6%E5%8F%91%E7%8E%B0/7-7%20More%20Is%20Different.html) · [原刊链接](https://doi.org/10.1126/science.177.4047.393)  
  *多了，究竟哪里不一样？* —— 从对称性破缺讨论不同层次为什么需要新的描述变量。
- **`7-8` 联想记忆**（Hopfield，1982）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/7%20%E7%94%9F%E5%91%BD%E3%80%81%E5%A4%8D%E6%9D%82%E6%80%A7%E4%B8%8E%E7%A7%91%E5%AD%A6%E5%8F%91%E7%8E%B0/7-8%20Hopfield%20Networks.html) · [原刊链接](https://doi.org/10.1073/pnas.79.8.2554)  
  *用能量山谷的重力滚落把残缺线索补成完整往事，网络收敛到稳态后为何仍可能回忆出错误对象？* —— 用动力系统吸引子解释残缺输入如何恢复为完整记忆。
- **`7-9` AlphaFold 2**（Jumper 等，2021）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/7%20%E7%94%9F%E5%91%BD%E3%80%81%E5%A4%8D%E6%9D%82%E6%80%A7%E4%B8%8E%E7%A7%91%E5%AD%A6%E5%8F%91%E7%8E%B0/7-9%20AlphaFold%202.html) · [原刊链接](https://doi.org/10.1038/s41586-021-03819-2)  
  *把亿年共进化线索与三维三角不等式织进反复精修网络，为何预测终局结构的成功不能直接解释折叠过程？* —— 把进化线索、几何约束和反复修正结合到结构预测中。
- **`7-10` 材料发现**（Merchant 等，2023）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/7%20%E7%94%9F%E5%91%BD%E3%80%81%E5%A4%8D%E6%9D%82%E6%80%A7%E4%B8%8E%E7%A7%91%E5%AD%A6%E5%8F%91%E7%8E%B0/7-10%20Deep%20Learning%20for%20Materials%20Discovery.html) · [原刊链接](https://doi.org/10.1038/s41586-023-06735-9)  
  *把图神经网络快筛与量子力学计算接成主动学习飞轮，从预测稳定到实验可合成，中间还差哪些证据？* —— 把图网络筛选和更昂贵的计算验证接成主动学习循环。

### 8 · 实验、因果与证据（已上线 1 / 10）

从费希尔田间随机化到珀尔因果图与阳性发现可信度：在充满混杂因素与研究者自由度的现实里，怎样才算站得住脚的工程证据。

- **`8-1` 随机化与区组**（Fisher，1926）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/8%20%E5%AE%9E%E9%AA%8C%E3%80%81%E5%9B%A0%E6%9E%9C%E4%B8%8E%E8%AF%81%E6%8D%AE/8-1%20The%20Arrangement%20of%20Field%20Experiments.html) · [原刊链接](https://digital.library.adelaide.edu.au/items/218bf1e2-9ed8-418e-a2b8-f8c41aadda46)  
  *土地肥瘦不均，怎样证明多收的一成麦子真是化肥的功劳？* —— 在土地肥力不均时，用实验布局隔离处理效果。
- `8-2` **潜在结果**（Rubin，1974）— *撰稿中* · [原刊: *Estimating Causal Effects of Treatments in Randomized and Nonrandomized Studies*](https://doi.org/10.1037/h0037350)  
  把因果效应写成同一对象在不同处理下的结果之差。（*想一想：同一台机器人无法同时经历两种训练，如何构造可信的对照？*）
- `8-3` **因果图**（Pearl，1995）— *撰稿中* · [原刊: *Causal Diagrams for Empirical Research*](https://doi.org/10.1093/biomet/82.4.669)  
  把关于数据生成过程的假设画成图，再判断调整哪些变量。（*想一想：只分析成功抓取的记录，会凭空引入哪些关联？*）
- `8-4` **工具变量**（Angrist & Krueger，1991）— *撰稿中* · [原刊: *Does Compulsory School Attendance Affect Schooling and Earnings?*](https://doi.org/10.2307/2937954)  
  利用出生季度和入学规则产生的受教育年限差异。（*想一想：出生季节若还通过其他途径影响收入，结论会怎样变化？*）
- `8-5` **双重差分**（Card & Krueger，1994）— *撰稿中* · [原刊: *Minimum Wages and Employment: A Case Study of the Fast-Food Industry in New Jersey and Pennsylvania*](https://www.jstor.org/stable/2118030)  
  借邻州的同期变化估计政策未发生时的可能趋势。（*想一想：哪些政策前数据能增加你对平行趋势假设的信心？*）
- `8-6` **测量效度**（Campbell & Fiske，1959）— *撰稿中* · [原刊: *Convergent and Discriminant Validation by the Multitrait-Multimethod Matrix*](https://doi.org/10.1037/h0046016)  
  用多种方法测多种特质，分开能力相似与测量方法相似。（*想一想：三个机器人基准若共用同一模拟器，能算三份独立证据吗？*）
- `8-7` **多重检验**（Benjamini & Hochberg，1995）— *撰稿中* · [原刊: *Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing*](https://doi.org/10.1111/j.2517-6161.1995.tb02031.x)  
  把控制目标改为发现集合中错误比例的期望。（*想一想：同时筛一百个改动时，这和限制出现任意一次误报有何区别？*）
- `8-8` **先验与可信度**（Ioannidis，2005）— *撰稿中* · [原刊: *Why Most Published Research Findings Are False*](https://doi.org/10.1371/journal.pmed.0020124)  
  用简化模型推演先验概率、统计功效和偏差如何影响阳性发现的可信度。（*想一想：标题中的判断需要哪些数值假设？换一组参数还成立吗？*）
- `8-9` **研究者自由度**（Simmons、Nelson & Simonsohn，2011）— *撰稿中* · [原刊: *False-Positive Psychology: Undisclosed Flexibility in Data Collection and Analysis Allows Presenting Anything as Significant*](https://doi.org/10.1177/0956797611417632)  
  用反常结论揭示灵活停止、筛选样本和挑指标的风险。（*想一想：如果论文只报告最好的种子和任务，你要哪些原始记录？*）
- `8-10` **预测与解释**（Breiman，2001）— *撰稿中* · [原刊: *Statistical Modeling: The Two Cultures*](https://doi.org/10.1214/ss/1009213726)  
  并置从机制建模和从预测性能出发的研究传统。（*想一想：如果一个黑箱预测更准，一个物理模型更容易外推，你会用什么实验选？*）

### 9 · 市场、制度与集体行为（已上线 1 / 10）

从哈耶克分散知识、科斯企业边界、西蒙有限理性到谢林分隔与奥斯特罗姆公共治理：当无数有限理性的个体互动时，制度与价格如何传递信息。

- **`9-1` 分散知识**（Hayek，1945）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/9%20%E5%B8%82%E5%9C%BA%E3%80%81%E5%88%B6%E5%BA%A6%E4%B8%8E%E9%9B%86%E4%BD%93%E8%A1%8C%E4%B8%BA/9-1%20The%20Use%20of%20Knowledge%20in%20Society.html) · [原刊链接](https://www.econlib.org/library/Essays/hykKnw.html)  
  *电脑一秒就算完了，为什么还排不出今晚的班？* —— 从知识散落在不同人手中出发，理解价格如何传递局部变化。
- `9-2` **交易成本**（Coase，1937）— *撰稿中* · [原刊: *The Nature of the Firm*](https://doi.org/10.1111/j.1468-0335.1937.tb00002.x)  
  把寻找交易对象、议价和协调的成本纳入组织边界。（*想一想：为什么有的机器人公司自己做硬件，有的选择外购？*）
- `9-3` **有限理性**（Simon，1955）— *撰稿中* · [原刊: *A Behavioral Model of Rational Choice*](https://doi.org/10.2307/1884852)  
  把算力、时间与搜索能力的限制放进决策模型。（*想一想：在固定控制周期内，达到怎样的解就应该停止搜索？*）
- `9-4` **逆向选择**（Akerlof，1970）— *撰稿中* · [原刊: *The Market for “Lemons”: Quality Uncertainty and the Market Mechanism*](https://doi.org/10.2307/1879431)  
  追踪买卖双方信息不对称如何改变留在市场中的产品质量。（*想一想：买方只能看到剪辑过的成功视频时，什么验证机制能让好产品脱颖而出？*）
- `9-5` **局部规则**（Schelling，1971）— *撰稿中* · [原刊: *Dynamic Models of Segregation*](https://doi.org/10.1080/0022250X.1971.9989794)  
  用个体迁移模拟温和偏好怎样累积成强烈的群体分隔。（*想一想：只看到宏观分布，能否反推出每个人都有强烈偏好？*）
- `9-6` **前景理论**（Kahneman & Tversky，1979）— *撰稿中* · [原刊: *Prospect Theory: An Analysis of Decision under Risk*](https://doi.org/10.2307/1914185)  
  用参照点与决策权重解释人面对风险时的选择。（*想一想：如果反馈者的参照点在变化，学到的奖励函数还能稳定吗？*）
- `9-7` **网络桥梁**（Granovetter，1973）— *撰稿中* · [原刊: *The Strength of Weak Ties*](https://doi.org/10.1086/225469)  
  把关系强度与跨群体的信息传播联系起来。（*想一想：如果目标是获取新研究想法，社交网络中哪条边最值得新增？*）
- `9-8` **稳定匹配**（Gale & Shapley，1962）— *撰稿中* · [原刊: *College Admissions and the Stability of Marriage*](https://doi.org/10.1080/00029890.1962.11989827)  
  通过延迟接受算法构造稳定匹配，避免出现双方都想抛下现有分配、彼此配对的情况。（*想一想：交换提议方，稳定性和双方福利会分别发生什么变化？*）
- `9-9` **公共资源治理**（Ostrom，2000）— *撰稿中* · [原刊: *Collective Action and the Evolution of Social Norms*](https://doi.org/10.1257/jep.14.3.137)  
  用实验与实地证据讨论互惠、监督和规范如何维持合作。（*想一想：共享实验设备时，哪些规则能让成员自愿承担维护成本？*）
- `9-10` **探索与利用**（March，1991）— *撰稿中* · [原刊: *Exploration and Exploitation in Organizational Learning*](https://doi.org/10.1287/orsc.2.1.71)  
  用组织学习模型展示快速趋同怎样消耗未来可用的知识差异。（*想一想：如果课题组只奖励短期涨分，哪类研究会最先消失？*）

### 10 · 人机协作与计算系统（已上线 1 / 8）

从汉明纠错码、利克莱德人机共生、兰波特逻辑时钟、端到端原则到工作现场的生成式 AI：如何设计真正放大人类智力的可靠系统。

- **`10-1` AI 与生产率**（Brynjolfsson、Li & Raymond，2025）— [**在线精读 ↗**](https://MrLi-cpp.github.io/engineering-100-papers/10%20%E4%BA%BA%E6%9C%BA%E5%8D%8F%E4%BD%9C%E4%B8%8E%E8%AE%A1%E7%AE%97%E7%B3%BB%E7%BB%9F/10-1%20Generative%20AI%20at%20Work.html) · [原刊链接](https://doi.org/10.1093/qje/qjae044)  
  *给五千名员工配大语言模型，为什么受益最多的是新手？* —— 利用客服助手分阶段上线，比较经验不同的员工如何受益。
- `10-2` **人机共生**（Licklider，1960）— *撰稿中* · [原刊: *Man-Computer Symbiosis*](https://doi.org/10.1109/THFE2.1960.4503259)  
  从研究者一天的时间分配出发，重新安排人与计算机的工作。（*想一想：读论文时，哪些费力步骤恰恰是你想保留的训练？*）
- `10-3` **交互设计**（Sutherland，1963）— *撰稿中* · [原刊: *Sketchpad: A Man-Machine Graphical Communication System*](https://doi.org/10.1145/1461551.1461591)  
  让用户表达几何约束，再由计算机维护这些关系。（*想一想：教机器人装配时，能否只示范必须保持的约束？*）
- `10-4` **集体智力**（Engelbart & English，1968）— *撰稿中* · [原刊: *A Research Center for Augmenting Human Intellect*](https://dougengelbart.org/pubs/papers/scanned-original/1968-augment-3954-A-Research-Center-for-Augmenting-Human-Intellect.pdf)  
  研究团队用自己开发的工具改进协作，再用协作经验改造工具。（*想一想：如何证明笔记系统改善了团队推理，而不只是加快资料检索？*）
- `10-5` **端到端原则**（Saltzer、Reed & Clark，1984）— *撰稿中* · [原刊: *End-to-End Arguments in System Design*](https://doi.org/10.1145/357401.357402)  
  追问哪个层级掌握了验证任务正确性所需的全部信息。（*想一想：夹爪报告闭合成功，系统还要怎样确认杯子真的到了桌上？*）
- `10-6` **逻辑时钟**（Lamport，1978）— *撰稿中* · [原刊: *Time, Clocks, and the Ordering of Events in a Distributed System*](https://doi.org/10.1145/359545.359563)  
  从消息与局部次序定义事件的先后关系。（*想一想：两台不同步的机器人各有一份日志，哪些事件先后可以确定？*）
- `10-7` **搜索引擎**（Brin & Page，1998）— *撰稿中* · [原刊: *The Anatomy of a Large-Scale Hypertextual Web Search Engine*](https://doi.org/10.1016/S0169-7552%2898%2900110-X)  
  利用网页内容之外的链接结构衡量重要性。（*想一想：当排名本身改变未来的链接分布时，会形成什么反馈？*）
- `10-8` **纠错码**（Hamming，1950）— *撰稿中* · [原刊: *Error Detecting and Error Correcting Codes*](https://doi.org/10.1002/j.1538-7305.1950.tb00463.x)  
  通过设计合法码字之间的距离，让接收者定位并纠正错误。（*想一想：如果要同时实现单错纠正、双错检测，合法码字间至少要相隔多远？*）

---

## 仓库结构与本地离线阅读

仓库内每一篇精读均为**零外部依赖的单文件 HTML**（内联 SVG 矢量图与原生脚本，不依赖任何外部 CDN 或后端服务）：

- **在线阅读**：直接点击上方 **`在线精读 ↗`** 链接或访问 GitHub Pages 书架主页。
- **本地离线阅读**：`git clone` 本仓库后，用任意浏览器双击打开根目录下的 `index.html`，或直接打开各分卷文件夹下的 `.html` 文件即可完整体验。
