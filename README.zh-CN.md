[English](README.md) · **简体中文**

# Mission

创建图文故事，开一个讨论房间，邀请读者一边聊天一边在同一张图上标注。房间会显示在线成员，也支持上传本地图片和查询 Google 知识图谱。

## 本地运行

1. 执行 `npm install` 安装 Node.js 依赖。
2. 启动 MongoDB，检查连接地址 `mongodb://localhost:27017/mission`。
3. 执行 `npm start`，打开[应用首页](http://localhost:3000/)或 [Swagger 接口文档](http://localhost:3000/swagger/)。

## 房间与离线功能

Express 与 Mongoose 负责故事和房间数据，Socket.IO 同步聊天和在线状态。浏览器通过 Canvas 实现图片标注，使用 IndexedDB 保存本地消息和标注，通过 Service Worker 提供离线访问。

## 截图与架构

![Index](img/Index.png)

![Story_List](img/Story_List.png)

![Create_Story](img/Create_Story.png)

![Preview_Create_Story](img/Preview_Create_Story.png)

![Story_Detail](img/Story_Detail.png)

![Create_Room](img/Create_Room.png)

![Room_Chat](img/Room_Chat.png)

![Leave_Room](img/Leave_Room.png)

![Offline](img/Offline.png)

![Offline_To_Online](img/Offline_To_Online.png)

<img src="img/image-20220428205739980.png" alt="image-20220428205739980" style="zoom:50%;" />

## 开发记录

初版搭建了数据库、知识图谱查询和实时通信。Beta 2 加入 Swagger 和 Canvas，改进房间交互与本地存储。Beta 3 增加本地上传、在线名单、离线访问和接口文档导出。
