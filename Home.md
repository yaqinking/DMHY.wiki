## DMHY 使用手册

一个订阅关键字后自动从相应站点下载新番的工具。

手册对应版本：2.0

个人使用方法：把每天要看动画的关键字+字幕组+字幕类型设定好之后，每隔 60 分钟让她自动检测是否有新 ep。

- 运行系统要求：最低 OS X 10.10

支持以下站点搜索和自动下载种子或者使用 bt 客户端打开 magnet 链接

- https://share.dmhy.org
- https://acg.rip
- http://bt.acg.gg
- http://www.kisssub.org
- http://mikanani.me
- http://www.nyaa.se

支持以下站点搜索

- https://bangumi.moe

其它 RSS 站点如果支持类似 `https://share.dmhy.org/topics/rss/rss.xml?keyword=%@` 这种格式的可以尝试一下添加自定义站点看是否能够正常使用。（`%@` 代表搜索关键字）

### 主界面：

![Imgur](http://i.imgur.com/engeN87.jpg)

- 左上：站点切换
- 左下：当前站点已保存的关键字存储区域（考虑到各个站点搜索关键字的结果不同，站点切换后关键字区域会自动切换成对应站点订阅的关键字）

- 双击打开描述页面（双击功能可在设置中切换成双击下载）
- 点击下载按钮进行下载或者调用 bt 客户端打开 magnet

### File 菜单下

#### 添加关键字

- 输入关键字名称，对应站点，对应放送日（周几），点击添加后可在主界面看到效果。

#### 导入关键字

格式是 JSON 示例如下：

```
{
  "sites" : [
    {
      "site_name" : "dmhy",
      "download_fin" : 0,
      "download_type" : "torrent",
      "main_url" : "https://share.dmhy.org/topics/rss/rss.xml",
      "auto_download" : 1,
      "search_url" : "https://share.dmhy.org/topics/rss/rss.xml?keyword=%@",
      "response_type" : "xml",
      "fliter_site" : 0,
      "current_use" : 1,
      "keywords" : {
        "sunday" : [
          "极影 qualidea gb",
          "千夏 圣洁天使",
          "rewrite 动漫国 繁体",
          "lovelive kna"
        ],
        "monday" : [
          "Zero Kara 惡魔島 BIG5",
          "超時空 動漫國 繁"
        ],
        "friday" : [
          "这个美术部 极影 gb",
          "黑色 dhr big5"
        ],
        "tuesday" : [
          "new game 轻之 big5"
        ],
        "thursday" : [
          "双星 BIG5 恶魔岛",
          "星之梦 极影 big5"
        ],
        "saturday" : [
          "小桃 kna 繁体",
          "轻之国度 发条精灵 big5"
        ],
        "wednesday" : [
          "魔装学园 极影 big5"
        ]
      }
    }
  ]
}
```

导入前可以先到 [JSONLint](http://jsonlint.com/) 去验证下是不是一个有效的 JSON 格式	

导入关键字时，如果 `site_name` 的值和已经存在的站点名称都不相同的话会被当作自定义站点。

	特别注意：current_use 非主力站点都为 0 或者 false 出奇怪的错误的话，窝什么都不知道的说
	
自定义站点的 JSON 格式和上面的一样，也可以从 [support-site.json](https://github.com/yaqinking/DMHY/blob/master/DMHY/support-site.json) 里去看下。

#### 打开文件管理

![Imgur](http://i.imgur.com/XUgmRkl.jpg)

- 双击打开文件
- 空格预览内容（使用 Preview.app 预览）
- 右击可选在 Finder 中查看文件

#### 查看数据库

查看自动下载过的种子数据

### 设置：

![Imgur](http://i.imgur.com/x1ofBnX.jpg)

2.0 版本暂不支持仅下载 XXXX，不下载完结种子

多站点自动下载开关设置

![Imgur](http://i.imgur.com/R6IAD2Z.jpg)

自动下载：可以打开多个站点（最好只打开一个作主力）

主力：启动时主界面显示该站点首页，已订阅的关键字，搜索时也是该站点

### 理念及日常使用方法
使用 `关键字` 过滤番组，然后 `每隔一定时间` 从网站获取  `当天订阅的番组` ，有 `新话数（ep.）` 程序自动下载，然后让 `uTorrent` 把获取到的种子（磁力链）添加到下载任务中，下载完成，开始食用。

基本上每季度初设定好之后，这季度每天就可以等更新自动下载完成食用。

日常使用的话在右侧搜索。

### 自动下载的详细设置

提示：下面出现的 uTorrent 可替换为其它同类客户端，如：Transmission，qBittorrent 等，对应设置理念基本一样的 poi。

1. 从 [release](https://github.com/yaqinking/DMHY/releases) 里下载最新版解压到 Applications 文件夹里。
2. 在设置里调整自己的偏好
    -  是下载种子还是使用 uTorrent 打开磁力链。
    -  下载种子的存储路径。（默认存储到当前用户下载文件夹里。）
    -  自动检查当天订阅的新番的新种子间隔时间。<br/> ![Imgur](http://i.imgur.com/x1ofBnX.jpg) <br/>
3. 添加关键字，等番组更新
    1. File 菜单下打开 `添加关键字` 在新窗口中
        1. 关键字设定以 `番组搜索关键字` + `字幕组` + `字幕类型` 为好。如：`传颂 幻樱 BIG5`（中间有空格）
        2. 选择该番组更新时在一周中的第几天。如：`周日`
        3. 点击添加之后，可以在主界面左侧的 `已保存的关键字里` `周日` 下看到已成功添加。
    2. **这个步骤是自动完成的** 每隔你在 `设定` 里设置的 `间隔时间` 周期，它（这个工具）会检查是否有当天订阅的番组的新种子，有的话下载到指定文件夹（一些站点会使用 bt 客户端打开 magnet 链接）
4. 调整 uTorrent 设置，让新番自动下载（选择下面任意一个搭配）
    - `默认下载种子` `设置` 时让 `uTorrent` 自动载入指定文件夹的 Torrent <br/> ![Imgur](http://i.imgur.com/tEOKfII.jpg) <br/> 并保证打开 `自动开始下载` <br/>  ![Imgur](http://i.imgur.com/5mQ22Fd.png)
    - `默认打开磁力链` `设置` 时在 `uTorrent` 的设置中保证打开 `自动开始下载` 取消 `显示任务详情窗口` <br/>  ![Imgur](http://i.imgur.com/X0HGFBL.png)
