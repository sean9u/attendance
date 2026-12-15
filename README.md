# 个人考勤 Attendance Web

给「一个人用」的极简考勤打卡网页。仿钉钉打卡的交互：一个大圆按钮上下班打卡、本月统计、记录列表、补卡、导出 CSV。
纯前端单文件，零依赖、零后端，手机浏览器 / 微信内置浏览器可直接打开。

## 线上地址（已部署）

**https://attendance-5mo5.onrender.com**

- GitHub 仓库：https://github.com/sean9u/attendance
- Render 服务：Static Site / Free / 新加坡，名字 `attendance`，已开启 push 自动部署
- 微信扫码：`qrcode-wechat.png`（用微信扫一扫即可打开，也可以把链接发到「文件传输助手」收藏）

## 功能

| 功能 | 说明 |
| --- | --- |
| 上下班打卡 | 当天第一次点 = 上班，第二次点 = 下班，第三次提示已完成 |
| 上班/下班时间 | 每条记录都显示当天上班、下班的具体时间；顶部也显示今天的上下班和实时工时 |
| 标准工时 + 加班 | 设置里填「每日标准工时」（如 2 小时），当天实际工时超出部分自动算加班，记录行和统计栏都会显示 |
| 实时工时 | 打卡后顶部显示已工作多久、已加班多久，秒级刷新 |
| 迟到 / 早退 | 晚于「上班时间」算迟到，早于「下班时间」算早退，周末自动标「休」 |
| 本月统计 | 出勤天数 / 迟到次数 / 早退次数 / 平均工时 / **加班合计**，并显示应出勤天数 |
| 记录列表 | 本月全部记录，点任意一条可改时间或补卡、删除，面板里实时预览当天工时和加班 |
| 时间设置 | 自定义上下班时间（默认 09:00–18:00）、标准工时（默认 8 小时），可填名字 |
| 导出 CSV | 导出全部记录（含工时、标准工时、加班三列），Excel / WPS 可直接打开；微信内不支持下载时自动改为复制 |
| 演示数据 | 设置里一键生成本月模拟数据，方便先看效果 |

加班怎么算：`加班 = max(0, 当天工时 − 标准工时)`，只有上下班都打了卡的那天才会算。
例如标准工时设 2 小时，09:00 上班、11:30 下班，工时 2h30m，加班 0h30m。

## 目录结构

```
02-attendance-web/
├── index.html          # 全部页面 + 样式 + 逻辑（唯一必需文件）
├── README.md           # 本说明
├── preview.png         # 手机端效果预览图（演示数据：标准工时 2 小时）
└── qrcode-wechat.png   # 线上地址的二维码，微信扫一扫直接打开
```

## 本地预览

双击 `index.html` 用浏览器打开即可，或起个本地服务（手机同 WiFi 下也能访问）：

```powershell
cd F:\DouBao_Out\02-attendance-web
python -m http.server 8080
# 电脑访问 http://localhost:8080
# 手机访问 http://<电脑局域网IP>:8080
```

## 免费部署

### 方案 A：直接复用你现有的 Render + GitHub（已按此部署完成）

下面这套就是这次实际用的步骤（GitHub 账号 `sean9u`、Render 用 GitHub 登录、Free 计划、新加坡节点）：

1. 在 GitHub 新建仓库 `sean9u/attendance`，把 `index.html`、`README.md` 传到仓库根目录。
2. 打开 dashboard.render.com → New + → **Static Site** → 选这个仓库。
3. Build Command 留空，Publish Directory 填 `.`，点 Deploy Static Site。
4. 一两分钟后拿到 `https://attendance-5mo5.onrender.com`，微信里直接打开。

之后改页面只要把新的 `index.html` 传到 GitHub（Add file → Upload files → Commit），Render 会自动重新部署，不用再动 Render。

为什么选 Static Site 而不是 Web Service：Static Site 是纯静态托管，**免费且不休眠**，打开永远秒开；Web Service 免费实例 15 分钟没人访问就休眠，下次打开要等 30–60 秒唤醒。考勤页是纯前端，不需要后端进程。

### 方案 B：其他免费静态托管

Cloudflare Pages（国内访问相对稳）、GitHub Pages、Vercel、Netlify 都是把 `index.html` 拖进去就出 https 链接，步骤类似。

### 在微信里打开的注意点

- 必须是 **https** 地址，上面这些都自带证书。
- 微信对 `*.github.io`、`*.vercel.app` 等公共域名偶尔会提示「非微信官方网页」，点右上角「…」→ 在浏览器中打开即可；`onrender.com` 你的十三水已经实测能直接打开。
- 把链接发到「文件传输助手」收藏，或用 Safari / Chrome 的「添加到主屏幕」，下次一点就开，体验接近 App。
- 微信内置浏览器有时禁止下载文件，导出 CSV 会自动降级为复制到剪贴板。

## 数据说明

- 所有数据存在浏览器 `localStorage`，键名 `attendance.v1`，**不上传任何服务器**。服务器只负责把页面发给你，不存任何东西。
- 换手机、清理微信缓存、换域名后旧数据会看不到，所以建议每周点一次「导出 CSV」备份。
- 想让数据跟着账号走（多设备同步），才需要后端：Render 免费 Web Service + 一个小数据库即可，但免费实例会休眠、磁盘重启会清空，得自己接外部存储。这一步按需再做，现在这样够用。
