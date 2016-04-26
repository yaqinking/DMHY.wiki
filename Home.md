## DMHY 使用手册

版本：1.5.2

主界面区域说明：

- 左：搜索关键字存储区域
    - 自动下载功能默认获取 3 天内和其它分类下的关键字   
- 中上：主内容显示区域
- 中下：自动下载种子信息存储区域
    - 有需要可删除
- 右：本地文件查看区域
    - 双击打开文件
    - 空格预览内容（使用 Preview.app 预览）
    - 右击可选在 Finder 中查看文件

主界面所有功能：

![Imgur](http://i.imgur.com/bOg5w1t.png)

打开默认显示：

![Imgur](http://i.imgur.com/YxNY2ou.png)

仅搜索时可选：

![Imgur](http://i.imgur.com/8O0Y5aP.png)

只观看本地 7 天内的文件时可选：

![Imgur](http://i.imgur.com/zVslYdv.png)

设置：

![Imgur](http://i.imgur.com/x1ofBnX.jpg)

![Imgur](http://i.imgur.com/NyqV81y.jpg)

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
    -  自动检查是否有最近 3 天订阅的新番的新种子间隔时间。<br/> ![Imgur](http://i.imgur.com/x1ofBnX.jpg) <br/> ~~目前多站点支持还在开发中~~
3. 添加订阅，等番组更新
    1. 在左侧 `添加` `关键字` 到 `已订阅的关键字里`
        1. 关键字设定以 `番组搜索关键字` + `字幕组` + `字幕类型` 为好。如：`传颂 幻樱 BIG5`（中间有空格）
        2. 选择该番组更新时在一周中的第几天。如：`周日` <br/>  ![Imgur](http://i.imgur.com/28q8WEo.png)
        3. 点击添加之后，可以在左侧的 `已保存的关键字里` 展开 `周日` 看到已成功添加。<br/> ![Imgur](http://i.imgur.com/0NCL0ji.png)
    2. **这个步骤是自动完成的** 每隔你在 `设定` 里设置的 `间隔时间` 周期，它（这个工具）会检查是否有当天订阅的番组的新种子，有的话下载到指定文件夹（设置成磁力链的话会用系统指定的应用打开磁力链。）
4. 调整 uTorrent 设置，让新番自动下载（选择下面任意一个搭配）
    - `默认下载种子` `设置` 时让 `uTorrent` 自动载入指定文件夹的 Torrent <br/> ![Imgur](http://i.imgur.com/tEOKfII.jpg) <br/> 并保证打开 `自动开始下载` <br/>  ![Imgur](http://i.imgur.com/5mQ22Fd.png)
    - `默认打开磁力链` `设置` 时在 `uTorrent` 的设置中保证打开 `自动开始下载` 取消 `显示任务详情窗口` <br/>  ![Imgur](http://i.imgur.com/X0HGFBL.png)
