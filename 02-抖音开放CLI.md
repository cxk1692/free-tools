# 抖音官方那个小工具：让 AI 替你发视频、拉数据（小白版）

> 配套视频：第 06 期《抖音官方开挂了：一句话，让 AI 替你发视频、拉数据》
> 官方文档：https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md
> 我用它做了什么：扫码登录自己的号，让 AI 代发作品、拉六项数据

---

## 一、先说清楚它不是什么（别搞混）

**❌ 不是「调用抖音接口直接发视频」。**

开放平台那个「代替用户发布」接口，**只给党政机关、事业单位**。个人走不了。凡是教你"个人调接口替你发"的教程，都是旧资料。

**✅ 你用的是：抖音官方给的一个小工具（CLI）+ 一个 Skill。**

它跑在**你自己的电脑上**，登的是**你自己的号**，你在授权范围内让它干活。

> 「CLI」= Command Line Interface，命令行工具。
> 说人话：一个没有窗口、靠打字对话的小程序。你不用背命令，让 AI 帮你打就行。

---

## 二、三盆冷水，凉透了再决定

### 冷水 1：个人发不了，只能走这个小工具

见上文。这不是限制，是两条不同的路。

### 冷水 2：数据只能看你自己授权的号

播放、点赞、评论、分享、转发、下载，**六个数全是你的**。
别人的号看不了，想看先让人家授权给你。

### 冷水 3：登录状态会过期

> ⚠️ **更正说明**：网上流传的说法是「扫码登录 1 天就过期」。
> 我核对官方安装指南原文，**没有找到 24 小时过期这个表述**。
> 原文只有：「已有有效且满足当前权限要求的登录状态时，直接复用。」
>
> 所以准确说法是：**登录有效期有限，过期了重新扫一次即可**，不用重装、不用换号。
> 具体有效期以官方当前文档为准。

---

## 三、三步跑通

### 第 1 步：装（一句话的事）

把这句话原样丢给你的 AI Agent：

> 参考这份指南安装抖音开放 CLI 和 Skill，并引导我登录：
> https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md

**Mac / Windows 都能装，不用懂代码，不用装 Node.js，不用管理员权限。**

装完它会自己告诉你装哪了，不用你记。

<details>
<summary>Windows 手动安装（可选，怕自动脚本的话）</summary>

```powershell
$installer = Join-Path $env:TEMP "douyin-open-cli-install.ps1"
Invoke-WebRequest -UseBasicParsing `
  "https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/install.ps1" `
  -OutFile $installer
# 确认脚本内容和来源后执行
powershell.exe -NoProfile -ExecutionPolicy Bypass -File $installer -AddToPath
```

默认安装位置：
- CLI：`%LOCALAPPDATA%\douyin-open-cli\bin\douyin-open-cli.exe`
- Skill：`%USERPROFILE%\.agents\skills\douyin-open-cli\`

</details>

### 第 2 步：登录（扫个码）

```sh
douyin-open-cli auth login
```

屏幕上会给你一张二维码（返回的 `qr_image_path`），用抖音 App 扫一下，点确认授权就行。

过期了重新扫，不用重装。

### 第 3 步：发第一条

先看它能干啥：

```sh
douyin-open-cli -h
douyin-open-cli video -h
```

**这里两条铁律，一定要记：**

1. **写操作必须你点头** —— 所有会真的改动账号的动作，都要加 `--yes` 才会执行。AI 想偷跑都跑不了。
2. **不放心就先预览** —— 加 `--dry-run` 只看不发，把标题、话题、视频都对一遍，确认没问题再真发。

> 第一条别想着爆款。目标只有一个：**发出去，先把圈跑通。**

---

## 四、拉数据：六个数，全是实时的

```sh
douyin-open-cli video list --count 10
```

每一条作品都有六个数：**播放、点赞、评论、分享、转发、下载**。

让 AI 每天晚上帮你拉一次，记成一张表：

| 日期 | 标题 | 播放 | 点赞 | 评论 | 分享 | 转发 | 下载 | 互动率 |
| :--- | :--- | --: | --: | --: | --: | --: | --: | --: |

---

## 五、最关键的一步：别只看播放量

**互动率公式，抄走：**

```
互动率 =（点赞 + 评论 + 分享）÷ 播放量
```

这是巨量星图的口径。**下载不算，转发你自己定，定了别换。**

怎么读这个数：

- **播放高、互动低** → 标题封面骗了点击，内容没留住人
- **播放低、互动高** → 内容对了，只是没被推开

---

## 六、每周 30 分钟复盘

把表按互动率排个序，问自己四个问题，各写一句话：

1. **最高那条好在哪？** 选题？开头 3 秒？还是标题？
2. **最低那条差在哪？** 选题没人关心，还是开头就划走了？
3. **下周多发哪种？** 把最高那条的路子再发两条，换个选题试试。
4. **哪种直接砍掉？** 连续两条垫底的方向，下周别发了。

不用写小作文，四句话贴表下面就够。

---

## 七、新手第一周怎么排

- **周一**：装 CLI、扫码、发第 1 条，晚上拉数
- **周二到周五**：每天做一条、发一条、晚上拉数
- **周六**：不发新视频。拉一周数据，按互动率排序，写四句复盘
- **周日**：休息，或者把复盘里"多发那种"做两条出来

**第一周的目标不是涨粉，是把「发—拉—改」这个圈完整转一轮。**
圈转起来了，涨粉才是后面的事。

---

## 八、避坑清单

- 登录过期别慌，重新扫码就行，不用重装、不用换号
- 发之前先 `--dry-run` 预览，标题、话题、视频文件确认没错再发
- 别拿接口看别人的号，官方接口只能读授权给你的那个账号
- 数据别拿去卖，「用户互动数据」写明了不可对外售卖
- `access_token` 别贴聊天记录、别贴公开页面，建议存服务端
- **别信「个人调接口替你发」的教程** —— 那条路个人走不通

---

## 九、命令速查

```sh
douyin-open-cli auth login              # 扫码登录
douyin-open-cli -h                      # 看所有命令
douyin-open-cli video -h                # 看视频相关命令
douyin-open-cli video list --count 10   # 最近 10 条作品
douyin-open-cli --version               # 看版本号
douyin-open-cli self update             # 升级（Mac/Linux）
```

---

## 参考

- 官方安装指南：https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md
- 抖音开放平台：https://open.douyin.com/
- 互动率口径：巨量星图

> 规则以官方当前文档为准。
