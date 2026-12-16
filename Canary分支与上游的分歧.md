### 有关http/2的修改：

[61078ac2](https://github.com/PikuZheng/smartdns/commit/61078ac2b905b8fd53b8452ae2053848b0976c83) 纠正hpack表编解码不正确问题 *

[bc7028d0](https://github.com/PikuZheng/smartdns/commit/bc7028d099b4746e1daa83d4f7f2d05c57ec26a5) 修改hpack表编解码可能溢出问题 *

[952845a8](https://github.com/PikuZheng/smartdns/commit/952845a86f73c3e53f72e83c06e6b7eb055b8643) 收到Hpack表大小变更指令时，拒绝超出规范的值 *

[2b0c1fe0](https://github.com/PikuZheng/smartdns/commit/2b0c1fe0336ee718bc36492651e27516e86dc4f6) 正确处理hpack表大小变更和hpack错误 **

[e91fe8f5](https://github.com/PikuZheng/smartdns/commit/e91fe8f53ab543efe8311043ea980e2a8dd5311d) 连接安全防护和错误处理 **

[beb49814](https://github.com/PikuZheng/smartdns/commit/beb498142d131501e2d4ecd6a0318c4ccf846d34) 修正作为客户端可能重复关闭连接的问题 ***  

[5051d2f6](https://github.com/PikuZheng/smartdns/commit/5051d2f6417ecdc4a55d9e42bec7aee8858a1b66) 修正http2-client连接握手失败或对端主动关闭后资源不释放问题 ***

[438a854f](https://github.com/PikuZheng/smartdns/commit/438a854f11ba808c92a5c1c8d727f4a639e581c5)  减小收发缓冲区大小以减小遭受攻击时的内存放大影响  

[bd612443](https://github.com/PikuZheng/smartdns/commit/bd6124431fd6ab06ccb6762f802de284117fef5b) 增加数据发送缓冲区超时检查，避免待发送数据积压  

[8b730b80](https://github.com/PikuZheng/smartdns/commit/8b730b80cde548726d9564160b615b0e10145438) 提升hpack表查询性能

[dae94e03](https://github.com/PikuZheng/smartdns/commit/dae94e03f2d5ea69981607a8575de925197f9cde) 对于已经进入清理路线的连接，避免其不必要的线程操作  

[314937c1](https://github.com/PikuZheng/smartdns/commit/314937c174a217e70cf48608b3f84d09d99dfcaa) 纠正上游代码对于http头大小限制的混淆，现在分别限制报文头大小和报文头解压后大小  

[7f25d301](https://github.com/PikuZheng/smartdns/commit/7f25d301a53b32766992bbf4e94bf40eeea9143a) 限制收到的settings报文处理以减小受攻击面

[208e3df6](https://github.com/PikuZheng/smartdns/commit/208e3df630606555b58449df18cff66a3480ad65) 限制tls握手频率以避免过于频繁握手包影响其他事件处理 ***

*注：hpack问题上游已修复，但本分支与上游的修复略有不同（主要是变量类型不同，以及显式转换数据类型以避免计算误差）。  
**注：本修改参考上游PR#2490、#2505。日常使用中不会遇到hpack表大小变更的情况和对端构造恶意指令的情况，本修改未经验证。  
***注：修复包含但不限于http/2连接

### 有关 UI 的修改

[7c0ccbab](https://github.com/PikuZheng/smartdns/commit/7c0ccbabbbd9af20a9e7cafc34bfbb037fce44d2) 增大ui并发池以避免高并发时排队

[0b1b3e70](https://github.com/PikuZheng/smartdns/commit/0b1b3e70a6880ce0cc177f3347eda3da733554e6) UI 的“查询日志”的“组”可以使用“default”作为默认组筛选条件

[4d4260fe](https://github.com/PikuZheng/smartdns/commit/4d4260fe1a21c623565ece34ee6099eefe7e8c61) 对ui数据库进行强制收缩以释放空间（首次可能需要2-4小时完成）  

[b70a90dd](https://github.com/PikuZheng/smartdns/commit/b70a90dd275b920224c0dd9d1fcae416a8764f8f) 限制单次查询使用的最小内存  

[76e6bc54](https://github.com/PikuZheng/smartdns/commit/76e6bc54e721833f6596b62bbef6f7a0bc886ed2) 仅在 UI 打开时更新“最多查询客户端”和“最多查询域名”  

[ea8e02f9](https://github.com/PikuZheng/smartdns/commit/ea8e02f9e184fe3892a8f265a2d9007194c5a2f5) 只读查询优化  

### 其他  
包含上游PR #2488、~#2489、#2490~、#2491、#2493、#2495、~#2506~  
包含上游PR #2503  

[633e571e](https://github.com/PikuZheng/smartdns/commit/633e571e40dee7e67fbe839b966cb061eed5e1aa#diff-ff9a96b5823e26327ef93594dc8094869e2aa0003c7340fad033ed374ab5786fR372-R382) 以及 [633e571e](https://github.com/PikuZheng/smartdns/commit/633e571e40dee7e67fbe839b966cb061eed5e1aa#diff-9189f08fa44bd92ffc0551f9f60c694c6c16feef259f114532dffe46f9c2b3a7R517-R525)  [633e571e](https://github.com/PikuZheng/smartdns/commit/633e571e40dee7e67fbe839b966cb061eed5e1aa#diff-9189f08fa44bd92ffc0551f9f60c694c6c16feef259f114532dffe46f9c2b3a7R517-R518) [633e571e](https://github.com/PikuZheng/smartdns/commit/633e571e40dee7e67fbe839b966cb061eed5e1aa#diff-9189f08fa44bd92ffc0551f9f60c694c6c16feef259f114532dffe46f9c2b3a7R524-R525) 兼容openssl 1.0 - 4.0

[6e99ff70](https://github.com/PikuZheng/smartdns/commit/6e99ff706f246dc1af3fec34955db49139ce714b) 修正 tcp（tls-client/https-client/tcp-client/http-client）在连接超时后不关闭问题（如果一个连接反复收到EPOLLHUP或EPOLLERR且没有EPOLLIN，它将反复刷新空闲计时器使连接一直保持，而不进入清理环节）  

[44610c2c](https://github.com/PikuZheng/smartdns/commit/44610c2c61490e9317ad79119351f94068924937) 调整关闭fd和 EPOLL_CTL_DEL 的顺序，不允许复用fd（避免误删除正在使用的fd）  

[d44f20a1](https://github.com/PikuZheng/smartdns/commit/d44f20a1866193a39a88c1f3cfccf5e1baaf50eb) 检查系统内核上报的连接状态，避免tcp连接关闭的消息没有传播到应用程序（6e99ff70的补充）  

[6a9c17d9](https://github.com/PikuZheng/smartdns/commit/6a9c17d95ed670fd1f7144426ab8455b10bea5d9) 和 [fcfaf0a7](https://github.com/PikuZheng/smartdns/commit/fcfaf0a79b9718951f74ebaf254b6fc16678a323)  和 [2b7e62ef](https://github.com/PikuZheng/smartdns/commit/2b7e62ef49abe13ef9536e623348b1e9b58df1ed)重构fast_ping，避免释放后引用；避免短期反复ping同一个ip  

[4f88bc25](https://github.com/PikuZheng/smartdns/commit/4f88bc25328b4f7e52b3d8ac7585e775d9bfc49a) 将server组计入上游查询的应答匹配机制中，避免在收到外部精心构造的虚假应答包污染查询结果  

[5aa7f6c15](https://github.com/PikuZheng/smartdns/commit/5aa7f6c150bea2e19a5e8159f4d60884463d70c8) 和 [b0606f86](https://github.com/PikuZheng/smartdns/commit/b0606f868d471e1907be3279c87b8e31aea7baaf) 和 [c34ffc17](https://github.com/PikuZheng/smartdns/commit/c34ffc17d3e4a9d7d6f54c475c9b77e660a498eb) 纠正一些http/1.1处理路径上的长度计算问题    

[7cd57853](https://github.com/PikuZheng/smartdns/commit/7cd578538b93b2e36ebca4b2b7e25da84a442df8) 加强 max-query-limit 对并发连接数量的限制  

[fa38d2e5](https://github.com/PikuZheng/smartdns/commit/fa38d2e54cfd79aa880f52003071454982f253ec) 加强 tcp-idle-time 对客户端连接超时的限制    

[e78ef524](https://github.com/PikuZheng/smartdns/commit/e78ef524730d66a6396f6c09c39d2523e3e63cc8) 纠正对https记录解码的内存泄漏  

[ff06dd23](https://github.com/PikuZheng/smartdns/commit/ff06dd232b07f4f4a03d950125729676d5ce09e1) 拒绝客户端发起的包含0x00字符的查询，以及ptr查询内容必须符合规范  