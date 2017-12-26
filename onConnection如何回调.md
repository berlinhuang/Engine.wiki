## 注册过程
- 应用层注册到新连接回调
> TcpServer.setConnectionCallback( boost::bind(SudokuServer::onConnection,this,_1) )
> > TcpServer.connectionCallback_保存了SudokuServer::onConnection

> TcpServer::newConnection()
> > TcpConnection conn = new TcpConnection()

> TcpConnection.**setConnectionCallback**(TcpServer.connectionCallback_);
> > TcpConnection.connectionCallback_保存了TcpServer.connectionCallback_

- 网络层注册可读事件
> Acceptor.**setNewConnectionCallback**( boost::bind(&TcpServer::newConnection,this,_1,_2) ) 在TcpServer构造函数中调用
> > Acceptor.newConnectionCallback_保存了 TcpServer::newConnection

> Channel.**setReadCallback**( boost::bind(&Acceptor::handleRead,this) ) Acceptor构造函数中注册
> > Channel.readCallback_ 保存Acceptor::handleRead 

## 回调过程

- 应用层回调 
> TcpServer::newConnection()
> TcpConnection::connectEstablished() 调用TcpConnection.connectionCallback_ 也就是TcpServer.connectionCallback_
> SudokuServer::onConnection()

- 网络层回调
> EventLoop.Loop()
> Channel.handleEvent() 可读事件到来
> Acceptor.handleRead() 继而调用 Acceptor.newConnectionCallback_
> TcpServer::newConnection()
