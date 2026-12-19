# 重庆山城之旅

2026 年 12 月 21–28 日的家庭旅行地图。当前行程共 26 站，按片区安排；第 3 天上午先看李子坝，再沿 2 号线前往人民大礼堂与三峡博物馆，傍晚去观音桥。第 4 天去重庆动物园和建川博物馆，第 5 天逛南岸。第 6 天（12 月 26 日）从重庆东乘早班高铁到武隆南，白天逛公园，傍晚上山住滑雪场附近。第 7 天从山上住宿出发玩雪，晚间从武隆南乘高铁回重庆东。磁器口与黄桷垭老街从主行程移到「附近」备选。

## 本地预览

在项目目录运行：

```sh
python -m http.server 8080
```

然后打开 <http://localhost:8080/>。页面采用纯 HTML、CSS 与 JavaScript，无需构建步骤。

## 使用

- 「行程」按日期显示站点；点开站点可看酒店距离、上一站距离、交通说明及打车地址。
- 「地图」显示当日站点的相对位置。连线只是站点间的直线示意，不代表道路或轨道路线。
- 「附近」先尝试浏览器定位；也可按选中站点或酒店显示 5 公里内已收录的景点和美食。这里只展示精选地点，**不是实时商家搜索**；距离均为直线距离。点「打开地图搜索」可进一步核对路线和营业情况。「火车站」分类按直线距离显示最近的已收录车站，标明本次用到的重庆东和武隆南。
- 浏览器定位需要用户许可和安全来源。电脑上的 `localhost` 可用；手机通过局域网 HTTP 地址访问时，定位通常不可用，建议使用 HTTPS 预览或选择站点作为中心。

## 出发前核对

武隆山上住宿、滑雪开放情况、餐厅营业与返程航班时间仍需按实际预订确认。李子坝站改造预计 2026 年 12 月 30 日完工，出入口以现场指示为准。[建川博物馆官网票务](https://www.jc-museum.cn/chongqing/ticket/)列出的常规开放时间为 09:00–17:30（17:00 停止入馆），标准门票 50 元；60–64 岁 30 元，65 岁及以上凭身份证免票。可现场或线上购票，优惠票须现场购买；临时安排请临行前向馆方核实。现有交通时间只是规划参考，出行当天以导航为准。

## 文件

- `itinerary-data.js`：酒店、26 个行程站点和附近备选地点
- `app.js`：日期切换、地图、详情与附近筛选
- `styles.css`：桌面和手机界面
- `sw.js`：本地资源缓存

界面参考 [unslop](https://github.com/heydamir/unslop)（Damir Sokolovsky，CC BY 4.0）。

## 新增照片来源

照片均为对应地点的历史实拍，页面显示时缩放或裁切；不代表 2026 年现场状况。每张照片的详情中也提供来源与许可链接。

- 观音桥：[Fxqf，观音桥](https://commons.wikimedia.org/wiki/File:%E8%A7%82%E9%9F%B3%E6%A1%A5.jpg)，[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。
- 重庆动物园熊猫：[Jpbowen，Giant panda, Chongqing Zoo, China](https://commons.wikimedia.org/wiki/File:Giant_panda,_Chongqing_Zoo,_China.JPG)，[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。
- 杨家坪：[山城崽儿，杨家坪步行街](https://commons.wikimedia.org/wiki/File:%E6%9D%A8%E5%AE%B6%E5%9D%AA%E6%AD%A5%E8%A1%8C%E8%A1%97_-_panoramio.jpg)，[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)。
- 重庆建川博物馆：[Xiumuzidiao，重庆建川博物馆](https://commons.wikimedia.org/wiki/File:%E9%87%8D%E5%BA%86%E5%BB%BA%E5%B7%9D%E5%8D%9A%E7%89%A9%E9%A6%86.jpg)，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。
