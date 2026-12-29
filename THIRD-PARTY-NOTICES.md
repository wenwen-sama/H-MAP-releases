# 第三方组件、数据来源与许可声明

氢地图 H Map（以下简称「本应用」）在实现过程中使用了以下第三方组件、SDK 与数据源。各组件的版权与许可归其各自权利人所有，本应用不改变这些许可。

本应用**源码暂不公开**，本文件仅用于说明所使用的第三方组件及其署名要求。

## 1. 高德地图开放平台 Android SDK（定位 / 搜索 / 路线规划）

- 组件：高德定位 SDK、高德搜索 SDK（Android 平台）
- 版权与许可：高德软件有限公司（AutoNavi / AMap），适用高德开放平台服务条款与相关 SDK 使用协议
- 相关条款与隐私政策：
  - <https://lbs.amap.com/pages/terms/>
  - <https://lbs.amap.com/pages/privacy/>
- 使用说明：本应用未使用高德账号登录，未接入高德广告；仅在用户同意隐私说明后初始化定位、搜索、路线与导航服务。
- **再分发提示**：本安装包内含高德 SDK 的二进制组件。若你要二次分发、修改后再发布或用于商业用途，请自行确认高德开放平台的授权、配额与再分发条款。

## 2. MapLibre Native Android

- 用途：开源矢量地图渲染引擎
- 许可：BSD 2-Clause License
- 版权：Copyright (c) MapLibre contributors
- 上游地址：<https://github.com/maplibre/maplibre-native>
- 许可要点：允许以源码或二进制形式再分发，须保留版权声明、许可文本与免责声明；不得以作者名义为衍生产品背书。

## 3. Miuix（Compose 风格组件与玻璃材质）

- 用途：界面组件与玻璃材质效果
- 许可：Apache License 2.0
- 版权：Copyright (c) Miuix Contributors
- 上游地址：<https://github.com/compose-miuix-ui/miuix>

## 4. AndroidX / Jetpack Compose / Kotlin / Koin / Coroutines

- 组件：AndroidX Core、Activity Compose、Lifecycle、Jetpack Compose、Kotlin 标准库、Koin、kotlinx.coroutines 等
- 许可：Apache License 2.0
- 版权归各自贡献者所有。

## 5. 底图样式与数据（OpenFreeMap / OpenMapTiles / OpenStreetMap / CARTO）

- **底图数据**：© OpenStreetMap contributors，采用 Open Database License (ODbL) 1.0，使用与再分发须保留署名。
  - <https://www.openstreetmap.org/copyright>
  - <https://opendatacommons.org/licenses/odbl/>
- **OpenFreeMap**：`tiles.openfreemap.org` 公共瓦片服务与 liberty 样式。© OpenFreeMap。
  - <https://openfreemap.org/>
- **OpenMapTiles**：Liberty 样式与矢量瓦片 schema，数据来自 OpenStreetMap。© OpenMapTiles。
  - <https://openmaptiles.org/>
- **CARTO / Dark Matter**：深色底图基于 CARTO Dark Matter 样式改色，瓦片来自 CARTO 服务（数据源 OpenStreetMap）。© CARTO，须保留 CARTO 与 OpenStreetMap 署名。
  - <https://carto.com/attributions>
  - <https://github.com/CartoDB/basemap-styles>

本应用在界面、本文件与发布页中保留上述地图来源的署名。若你再次发布或商业使用，请自行确认各服务的条款、配额与署名方式。

## 6. 关于本应用

- 本应用当前以免费、闭源方式分发，未授予复制、修改、再分发安装包的权利。
- 计划将来以 Apache License 2.0 开源，届时另行说明。
- 第三方组件适用其各自许可，本应用不对其作出任何额外授权。

## 7. 问题反馈

如认为本应用侵犯了你的权利，请通过 Issues 联系：
https://github.com/wenwen-sama/H-MAP-releases/issues
