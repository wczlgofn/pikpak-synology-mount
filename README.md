# PikPak群晖挂载教程：WebDAV、rclone、Alist 三种方案实测对比，PikPak 怎么挂到群晖 NAS？文件能不能直接在 File Station 打开？（附 PikPak 全套餐价格与邀请码福利）

## 为什么群晖用户都盯上了 PikPak

折腾 NAS 的人，大概都有过这样的瞬间：硬盘满了。

你看着 4 块盘位里塞得满满当当的电影、剧集、备份镜像，心里那种"再买一块 WD Red"的冲动一冒头，钱包就先一步打了个寒颤。这时候 PikPak 这种"云上硬盘"就开始变得有吸引力了——10TB 的存储空间，比一块 14TB 的企业盘便宜得多，还能离线 BT、秒存 Telegram 文件、链接转存，等于把 NAS 的"硬盘"这一层挪到了云端。

但问题来了：PikPak 毕竟是个独立 App，东西存在云上，群晖里的 Plex、Emby、Video Station 这些媒体中心怎么读？File Station 能不能直接打开？想把它当一块"网络硬盘"挂到 DSM 里用，到底该怎么做？

这其实是很多人搜"PikPak 群晖挂载"时真正想问的事。下面就把目前社区里跑得通的三条路子，连同我自己踩过的坑，一次性写清楚。

## 三种挂载方案，先看个总览

群晖挂载 PikPak，目前主流的就三种思路，各有各的脾气：

| 方案 | 实现方式 | 是否需要 Premium | 上手难度 | 适合谁 |
| --- | --- | --- | --- | --- |
| **WebDAV + Cloud Sync** | 用 PikPak 官方 WebDAV 接口，走群晖自带的 Cloud Sync 同步 | 需要（WebDAV 是 Premium 功能） | ★☆☆ 最简单 | 只想双向同步、不想折腾命令行的人 |
| **rclone + Docker/SSH** | 在群晖里跑 rclone，把 PikPak 当本地 WebDAV 服务暴露出来 | 不强制（Premium 更快） | ★★★ 中等偏难 | 想 File Station、Emby 直接当本地盘访问的人 |
| **Alist / CloudsLinker** | 用第三方聚合工具，Docker 部署 Alist，再让群晖挂 Alist 的 WebDAV | 不强制 | ★★★★ 偏复杂 | 已经在玩 Alist、想要一个工具管多家网盘的人 |

简单说：怕麻烦选第一条，要当本地盘用选第二条，手里已经有 Alist 的选第三条。下面分别展开。

## 方案一：WebDAV + Cloud Sync——最省心的官方路线

这是 PikPak 官方支持的玩法，也是我第一次挂的时候用的方法。核心思路很简单：PikPak 给 Premium 用户开放了一个 WebDAV 服务端，群晖自带的 Cloud Sync 应用恰好支持 WebDAV 协议，两边一对，就成了。

PikPak 的 WebDAV 服务地址是 `http://dav.mypikpak.com`，账号就是你 PikPak 的登录账号，密码需要在 PikPak 客户端里单独生成一个 WebDAV 专用密码（在 App 的设置里能找到）。

**操作步骤：**

1. 打开群晖 DSM，进「套件中心」，搜索并安装 **Cloud Sync**。
2. 启动 Cloud Sync，点左下角「+」新增同步任务。
3. 在云服务列表里选 **WebDAV**。
4. 按提示填写：
   - 服务器地址：`http://dav.mypikpak.com`
   - 用户名：PikPak 账号
   - 密码：PikPak 客户端生成的 WebDAV 密码
5. 连接成功后，选择要同步的 PikPak 远程文件夹和群晖本地目标文件夹，设置同步方向（双向、仅下载、仅上传都行）。
6. 点「下一步」完成。

这一步做完，PikPak 里的文件就会按你设定的方向往群晖本地硬盘同步了。同步完成后，File Station、Video Station 这些应用就能像访问本地文件一样用了。

**这条路的坑：**

- 必须是 Premium 会员，免费账号 WebDAV 接口连不上。
- 它是"同步"不是"挂载"——文件是会真的落到群晖本地硬盘上的，10TB 的 PikPak 内容想全同步下来，本地得有足够空间。想"按需读取、不占本地空间"的话，这条路不合适，得用方案二。
- Cloud Sync 偶尔会卡任务，尤其是文件特别多的时候，需要在任务设置里把"并发连接数"调小一点。

> 👉 [立即开通 PikPak Premium，解锁 WebDAV 接口](https://mypikpak.com/drive/payment?invitation-code=74098243)

## 方案二：rclone + Docker——把 PikPak 当本地硬盘用

如果你不想让文件真的占本地空间，又想让 File Station、Emby 这些应用能直接读 PikPak 里的文件，那 rclone 才是正解。

rclone 的玩法和方案一不太一样：它不是同步，而是在群晖本地起一个 WebDAV 服务端，把 PikPak 的内容"代理"出去。群晖的 File Station 连这个本地 WebDAV，文件实际还在云上，访问的时候按需拉取。这就实现了真正的"网络挂载"，而不是"复制一份"。

社区里 wknvl57 的那个 GitHub 项目把这套流程梳理得很清楚，大致分四步：

**第一步：在群晖上安装 rclone。**

通过 SSH 连上群晖（控制面板 → 终端机和 SNMP → 启用 SSH 功能），用 MobaXterm 之类的工具登进去，切到 root：

bash
sudo -i
curl https://rclone.org/install.sh | sudo bash


一行命令装完，`rclone version` 验证一下。

**第二步：配置 PikPak 远程源。**

bash
rclone config


按提示走：选 `n` 新建一个 remote，命名比如 `my-pikpak`，然后在存储类型列表里找到 **PikPak**（rclone 较新版本已经原生支持），输入 PikPak 账号密码完成授权。

**第三步：把 rclone 当 WebDAV 服务跑起来。**

bash
rclone serve webdav \
  --addr 0.0.0.0:8000 \
  --cache-dir /volume1/.cache/rclone \
  --vfs-cache-mode full \
  my-pikpak:'My Pack'


跑起来之后，群晖本地 `http://127.0.0.1:8000` 就是一个可用的 WebDAV 服务端了，背后代理的是 PikPak 的 My Pack 目录。

**第四步：在群晖 File Station 里挂载。**

打开 File Station → 工具 → 远程连接 → 连接设置 → 选 WebDAV，地址填 `http://127.0.0.1:8000`，账号密码用 rclone 启动时设的 `--user` 和 `--pass`（如果设了的话）。连上后，PikPak 的文件就出现在 File Station 左侧的"远程连接"里了，点开能直接预览、播放、拖拽。

**让 rclone 开机自启：**

rclone 这个进程会随 SSH 会话退出而死掉，得做成开机自启服务。把启动脚本放到 `/usr/local/etc/rc.d/` 下，赋可执行权限，群晖重启后会自动拉起。

**这条路的坑：**

- rclone 用的是 PikPak 的私有 API 协议，比 WebDAV 接口更底层、更稳，理论上免费账号也能跑，但下载速度会被限在 400KB/s 左右。要 4K 流畅播放，还是得上 Premium，区域会员 8MB/s 已经够看 1080p，全球会员 20MB/s 可以直接怼 4K。
- `--vfs-cache-mode full` 是关键参数，不加的话大文件播放会卡。它会缓存到本地，记得给 `/volume1/.cache/rclone` 留足空间，或者定期清。
- Plex 对 rclone WebDAV 的支持没有 Emby 那么顺，Emby 用户会舒服很多。

> 👉 [升级 PikPak Premium，让 rclone 挂载速度跑满 20MB/s](https://mypikpak.com/drive/payment?invitation-code=74098243)

## 方案三：Alist / CloudsLinker——已经在玩聚合工具的人顺路用

如果你已经装了 Alist 在管阿里云盘、夸克、115 这些，那 PikPak 也可以直接加进去。

Alist 的部署走 Docker：群晖的「Container Manager」（DSM 7 叫这个，老版本叫 Docker）里拉 `alist` 镜像，映射 5244 端口，访问 `http://群晖IP:5244` 进 Alist 后台，账号类型选 PikPak，填账号密码，挂载完成。之后群晖的 Cloud Sync 或者 File Station 都可以连 Alist 暴露的 WebDAV（默认是 `http://群晖IP:5244/dav`），等于 Alist 当了一个"中转网关"。

CloudsLinker 也是类似的思路，UI 比 Alist 友好一点，但功能更窄，主要就是做跨云盘文件迁移。

这条路的优势是统一管理，劣势是多了一层代理，速度会比 rclone 直连稍慢，而且 Alist 的 PikPak 驱动偶尔会因为 PikPak 接口变动失效，得等社区更新。

适合手里已经有 Alist 的人，纯粹为了 PikPak 去装一套 Alist，不太划算。

## PikPak 全套餐对比表：免费版够不够用？哪种会员值？

挂载方案选完，绕不开的问题就是：要不要花钱，花哪种。PikPak 的会员体系从 2023 年 7 月起分成了「区域会员」和「全球会员」两类，差别只在下载速度和适用地区，存储空间都是 10TB。

| 套餐 | 存储空间 | 下载速度 | 适用人群 | 价格（含计费周期） | 购买链接 |
| --- | --- | --- | --- | --- | --- |
| **免费版** | 6 GB | 400 KB/s | 所有人 | 免费 |  [注册领取](https://mypikpak.com/?invitation-code=74098243) |
| **区域会员（月付）** | 10 TB | 8 MB/s | 非发达国家/地区用户 | 约 $2.51–$4.99 / 月 |  [开通区域会员](https://mypikpak.com/drive/payment?invitation-code=74098243) |
| **区域会员（年付）** | 10 TB | 8 MB/s | 非发达国家/地区用户 | 约 $20–$30 / 年 |  [开通区域年付](https://mypikpak.com/drive/payment?invitation-code=74098243) |
| **全球会员（月付）** | 10 TB | 20 MB/s | 美、加、日、韩等 23 个发达国家用户 | 约 $5.79 / 月（原价约 $10） |  [开通全球会员](https://mypikpak.com/drive/payment?invitation-code=74098243) |
| **全球会员（年付）** | 10 TB | 20 MB/s | 美、加、日、韩等 23 个发达国家用户 | 约 $57.59 / 年（原价约 $110） |  [开通全球年付](https://mypikpak.com/drive/payment?invitation-code=74098243) |

**几个关键说明：**

- **区域会员 vs 全球会员**：服务内容完全一样，都是 10TB + WebDAV + 在线解压 + 离线下载，差别只在下载速度上限和适用地区。全球会员针对美、加、日、韩、德、法、英等 23 个发达国家，享受 20MB/s 顶速；区域会员针对其他国家，速度上限 8MB/s。如果你在发达国家却买了区域会员，速度会被强制限到 8MB/s 并提示升级。
- **判定方式**：PikPak 会综合 IP、设备语言、SIM 卡国家码自动判断你属于哪一类，App 内购买时直接给你对应的会员类型，不需要自己选。判定错了可以绑定当地手机号校正。
- **兑换码别买错**：兑换码分全球和区域两种，发达国家不能用区域会员兑换码，其他地区两种都能用。淘宝上的便宜兑换码基本都是区域会员，国内用户买这个最划算。
- **支付方式**：信用卡、PayPal、加密货币、支付宝、银联都支持，国内用户用支付宝最方便。

**给群晖挂载用户的建议：**

- 只是同步备份、不在线看片：免费版就能跑，方案一甚至都不用买会员——等等，方案一的 WebDAV 接口需要 Premium，所以同步也得付费。那就最低配区域会员月付，几块钱试试。
- 要在 Emby 里流畅看 1080p：区域会员 8MB/s 足够。
- 要在 Emby 里看 4K 原盘：全球会员 20MB/s，没有这个速度 rclone 的缓存会一直追不上播放进度。
- 长期用、量大：直接年付，区域年付折合每月不到 $2，全球年付折合每月约 $4.8，比月付省一大截。

## 邀请码 74098243：注册时填一下，白嫖几天 Premium

PikPak 有个邀请机制：新用户注册时填邀请码，双方都能拿到福利，通常是被邀请人获得几天 Premium 会员体验。我手里这个邀请码是 **74098243**，注册的时候在对应位置填进去就行。

填完之后，你就能在免费账号的基础上，临时体验到 Premium 的全部功能——包括 WebDAV 接口。也就是说，你可以**先用邀请码送的几天 Premium，把方案一和方案二都跑一遍**，亲自感受一下速度和体验，再决定要不要花钱续。这个白嫖窗口对拿不准要不要买的人来说挺有用的，至少不用先付钱再后悔。

> 👉 [用邀请码 74098243 注册，领取免费 Premium 体验](https://mypikpak.com/?invitation-code=74098243)

## 群晖挂载 PikPak，常见问题一次答清

**Q：rclone 挂的 PikPak，免费账号能用吗？**

能。rclone 走的是 PikPak 的 API 协议，不依赖 WebDAV 接口，免费账号也能连上、能列目录、能读文件。但免费账号下载速度被限在 400KB/s，看视频基本卡成 PPT，同步小文件还行。

**Q：Plex 能直接读 rclone 挂出来的 PikPak 吗？**

技术上能，体验上不如 Emby。Plex 对网络挂载的扫描机制比较"轴"，rclone 的按需加载会让 Plex 误以为文件损坏。Emby 这方面兼容性好很多，配合 `--vfs-cache-mode full` 用起来几乎和本地盘没区别。

**Q：Cloud Sync 和 rclone 我该选哪个？**

- 想让文件真的落到本地硬盘、做备份用 → Cloud Sync
- 想按需访问、不占本地空间、当网络盘用 → rclone
- 两者可以共存，各管一部分目录

**Q：PikPak WebDAV 经常断连怎么办？**

这是 PikPak 官方 WebDAV 的老毛病，没什么好办法。社区普遍的结论是：稳定性排序是 rclone API > Alist > 官方 WebDAV。要是 WebDAV 用着闹心，迁到 rclone 方案会清净很多。

**Q：rclone 在群晖上 4K 播放还是卡？**

八成是缓存盘空间不够，或者 `--vfs-cache-mode` 没设成 `full`。前者清一下 `/volume1/.cache/rclone`，后者检查启动参数。还有一个隐藏因素是 PikPak 账号速度上限，免费账号 400KB/s 怎么调都没用，得升会员。

**Q：区域会员和全球会员的服务内容有差别吗？**

没有。除了下载速度上限和适用地区，其他所有功能（10TB 空间、WebDAV、在线解压、离线下载、Telegram Bot）完全一样。区域会员不是阉割版，只是慢一点。

## 写在最后：先白嫖，再决定

PikPak 挂群晖这事，门槛其实没有想象中高。怕命令行的，开个 Premium 用 Cloud Sync 走 WebDAV，十分钟搞定；想折腾出"网络硬盘"质感的，rclone 那套流程跑顺了之后，PikPak 在 File Station 里跟本地文件夹几乎没区别。

唯一需要花钱的节点，就是 WebDAV 接口和下载速度——这两件事都被 Premium 卡着。但好在 PikPak 的会员价格在云盘圈里算相当良心的，区域会员年付折合每月不到 $2，全球会员年付折合每月不到 $5，比起 Google Drive、Dropbox 那些 2TB 就要 $10/月 的方案，性价比明显高出一截。

所以我的建议是：先用邀请码 **74098243** 注册，把送的几天 Premium 用满，方案一方案二都试一遍。试完觉得值，再根据自己所在地区选区域会员还是全球会员。觉得不值，免费版 6GB 当个备份盘也够用。

> 👉 [用邀请码 74098243 注册 PikPak，开始挂载](https://mypikpak.com/?invitation-code=74098243)
>
> 👉 [查看 PikPak 全部会员套餐与价格](https://mypikpak.com/drive/payment?invitation-code=74098243)

折腾 NAS 这件事，从来不是一锤子买卖。PikPak 这条路走得通不通，跑一遍才知道。
