# 星点 · Starlight Classroom & Lottery

**V1.0.1** · 离线可用的课堂点名与抽奖工具，只有一个 HTML 文件，无需安装和登录。

*An offline, single-file tool with two independent modules: a classroom roll-call system (3D name planet, groups, scoring) and a lottery system for company events (multiple prizes, batch draws, Excel import/export). The interface is in Chinese.*

![首页](preview-home.png)

打开页面后先显示首页，点击按钮进入相应系统：

| 系统 | 适合 | 主要功能 |
| --- | --- | --- |
| **课堂点名系统** | 学校课堂、培训 | 随机点名、分组、加分、积分导出 |
| **抽奖系统**（V1.0.1 新增） | 公司年会、单位活动 | 多奖项、多人同时抽取、作废补抽、中奖名单导出 |

两个系统相互独立：名单、规则和记录分别保存，互不影响。

## 开始使用

下载 `index.html`，用 Chrome、Edge、Firefox 或 360、QQ、搜狗等浏览器的极速模式打开。首次打开显示虚构的演示名单。

**课堂点名：** 点击右上角“导入名单”载入自己的班级，支持 `.xlsx`、`.xls`、`.csv`。格式参考 [roster-template.xlsx](roster-template.xlsx)：

| 学号 | 姓名 | 分组 |
| --- | --- | --- |
| 001 | 示例学生一 | 1 |

姓名必填，学号和分组可省略。

**抽奖：** 在“名单与奖项”页点击“导入 Excel 名单”，格式参考 [lottery-template.xlsx](lottery-template.xlsx)：

| 工号 | 姓名 | 部门 |
| --- | --- | --- |
| 001 | 示例员工一 | 部门A |

姓名必填，工号和部门可省略。没有名单时，可以按号码抽奖。

详细用法见 [使用说明](GUIDE.md)。

## 课堂点名系统

![点名界面](preview.png)

- 旋转星球与翻转卡牌两种点名画面，按空格键开始和停止
- 全班、指定小组或随机抽组点名，可设置本轮不重复
- 舞台模式（适合投影）、音效、揭晓动画
- 答对加分、个人与小组排名、导出 Excel
- 1～20 组随机均分或手动调整
- 备份与恢复

## 抽奖系统

![抽奖界面](preview-lottery.png)

- 自定义活动名称、奖项、奖品和名额，最多 50 个奖项
- 导入最多 5000 人的 Excel 名单，或直接按号码抽奖
- 按奖项抽取，或从**全部奖项**中混合抽取：不分奖项，中奖者随机获得一份剩余奖品
- 一次抽取 1～200 人，按空格键开始和停止
- 默认每人最多中奖一次；可将某个奖项设为“全员参与”
- 中奖者不在现场时，可以作废并补抽，作废记录保留
- 现场加奖、舞台模式（适合投影）、音效和彩带
- 中奖结果在揭晓前已保存，刷新或意外关闭后仍在
- 导出中奖名单、全部抽奖记录和奖项汇总

## 关于公平性：请先阅读

**抽奖系统没有内定功能。** 按下“停！”的瞬间，从全部符合条件的人员中等概率抽取，随机数来自浏览器的安全随机数接口。下面的“点名规则”只存在于课堂点名系统，不会影响抽奖。

**课堂点名默认也是等概率随机抽取。** 点名系统另有一项可选功能“点名规则”（在“学生与分组”页），**默认关闭**。老师指定一名学生后，部分点名不再随机：

| 阶段 | 对指定学生的效果 |
| --- | --- |
| 初始轮 | 第 1～3 次不抽中，第 4 次抽中，之后等概率 |
| 第 1～3 个新轮 | 不抽中 |
| 第 4 个新轮 | 第 1 次抽中，之后等概率 |
| 第 5 个新轮起 | 等概率 |

使用方法：打开“学生与分组”→“点名规则”，在“指定学生”中选择姓名。换成其他人时重新选择即可，规则从初始轮重新计算；选择“不指定”则关闭。逐次说明见 [使用说明](GUIDE.md#指定学生点名规则)。

启用后，页面不再显示“每人等概率”。请勿将它用于考核等要求公平的场合；抽奖请使用抽奖系统。

## 隐私

名单、积分、点名和中奖记录只保存在当前浏览器中，不会上传。清理浏览器数据会丢失记录，请定期点击“备份”。

**在 Issue 或 Discussion 中反馈问题时，请不要上传真实的学生或员工名单、备份文件或含真实姓名的截图。**

## 兼容性

| 系统 | 可用浏览器 |
| --- | --- |
| Windows 7 | Chrome 109、Edge 109、Firefox 115，以及 360、QQ、搜狗等浏览器的极速模式 |
| Windows 10 / 11 | Edge、Chrome、Firefox，以及上述浏览器的极速模式 |
| 任何系统 | 不支持 Internet Explorer 和“兼容模式”，打开时会显示更换浏览器的提示 |

设计最低要求：Chromium 57 或 Firefox 98。

实测情况（均在 Windows 11 上，2026-12-25，V1.0.1）：**真实的 Firefox 115 和 Chromium 57** 通过了两个系统的完整流程测试，包括名单导入、点名与抽奖、舞台模式与全屏、Excel 导出、刷新保存；Edge 159 通过了抽奖系统的流程测试（未验证全屏）。Chromium 57 的点名揭晓没有旋转金光，其他功能正常。IE11 内核会显示更换浏览器的提示。**尚未在真实的 Windows 7、Windows 10、360、QQ 或搜狗浏览器上测试**，声音也未经人工试听。欢迎反馈结果。

## 参与交流

欢迎通过 Issues 报告问题，通过 Pull requests 提交改进。`index.html` 中的脚本是转换语法后的版本，部分写法会比手写代码冗长。

## 参考的开源项目

设计抽奖系统前，查阅了 GitHub 上星标较多的同类项目（星标数查询于 2026-12-25）。**只参考了功能思路，抽奖系统的代码为重新编写，没有复制这些项目的代码、图片或音乐。**

| 项目 | 星标 | 许可 | 参考的思路 |
| --- | --- | --- | --- |
| [buuing/lucky-canvas](https://github.com/buuing/lucky-canvas) | 8769 | Apache-2.0 | 了解大转盘、九宫格等形式，本版未采用 |
| [moshang-ax/lottery](https://github.com/moshang-ax/lottery) | 4601 | MIT | 名单球体、缺席重抽、刷新不丢数据、追加奖项 |
| [LOG1997/log-lottery](https://github.com/LOG1997/log-lottery) | 3458 | MIT | 奖项配置、全员参与、本地保存、不支持内定 |
| [vitozyf/lucky-draw](https://github.com/vitozyf/lucky-draw) | 2165 | MIT | 按号码抽奖、自选每次抽取人数 |
| [fouber/lottery](https://github.com/fouber/lottery) | 1624 | 未声明 | 仅阅读说明，未使用任何内容 |
| [geekeren/Magpie-LuckyDraw](https://github.com/geekeren/Magpie-LuckyDraw) | 254 | BSD-3-Clause | 奖项出场顺序、意外退出后恢复 |

感谢以上项目的作者。

## 许可

本项目代码采用 [MIT 许可](LICENSE)。内嵌的 Three.js 0.160.1（MIT）和 SheetJS CE 0.20.3（Apache-2.0）适用各自的许可，见 [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt)。
