Welcome to the nodejs-upload-image-demo wiki!

代码说明：
    index.js          --- 统一入口，包括请求处理器注册
    server.js         --- 服务器模块，包括服务器创建，监听请求，执行路由策略
    router.js         --- 路由策略，根据请求URL路由到相应的处理器进行请求处理
    requestHandler.js --- 请求处理器

启动运行： npm start