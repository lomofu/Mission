**English** · [简体中文](README.zh-CN.md)

# Mission

Create a story with a cover image, open a room and invite readers to discuss it. People in the room can draw on the same picture while they chat.

![Story room](img/Room_Chat.png)

## Local setup

1. Install the Node.js dependencies with `npm install`.
2. Start MongoDB and check the connection at `mongodb://localhost:27017/mission`.
3. Run `npm start`. Open the [app](http://localhost:3000/) or the [Swagger API](http://localhost:3000/swagger/).

## Inside a room

Express and Mongoose store stories and rooms. Socket.IO handles live messages and presence. The browser uses Canvas for annotations, IndexedDB for local history and a service worker for offline access. The original app also supports local uploads and Google Knowledge Graph lookups.

## Screenshots and architecture

![Index](img/Index.png)

![Story_List](img/Story_List.png)

![Create_Story](img/Create_Story.png)

![Preview_Create_Story](img/Preview_Create_Story.png)

![Story_Detail](img/Story_Detail.png)

![Create_Room](img/Create_Room.png)



![Leave_Room](img/Leave_Room.png)

![Offline](img/Offline.png)

![Offline_To_Online](img/Offline_To_Online.png)

<img src="img/image-20220428205739980.png" alt="image-20220428205739980" style="zoom:50%;" />

## Development logs


- **Version**: `Beta 3.0` (Current)

>1. File uploaded from local 
>2. Display the online users of the room in real time
>3. Support offline mode 
>4. Render room information
>5. Support service worker
>6. Provide the javascript document in terms of javadoc
>7. Export the swagger document offline



- **Version**: `Beta 2.0`

> 1. Swagger Document integration.
> 2. Complete the interaction of frontend page of room.
> 3. APIs updated
> 4. IndexDB enhancement
> 5. Optimise the project structure using ES6 Module
> 6. Socket function enhancement including server and client
> 7. Canvas implementation.



- **Version**: `Beta`

> 1. Infrastructure set-up including MongoDB, Project Structure
> 2. Initial frontend implementation
> 3. Google Knowledge Graph integration
> 4. Socket function implementation including server and client
> 5. Basical indexDB implementation
> 6. APIs implementation
