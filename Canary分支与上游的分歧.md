### 有关http/2的修改：  
[db7d1419](https://github.com/PikuZheng/smartdns/commit/db7d1419b29c22b139c1e4fe1367b9449339b331) 限制收到的settings报文处理以减小受攻击面  
[d4b97e31](https://github.com/PikuZheng/smartdns/commit/d4b97e31917bc5af2befbda5a04eef940292e18f) 对于已经进入清理路线的连接，避免其不必要的线程操作  
[1fface03](https://github.com/PikuZheng/smartdns/commit/1fface03a24d01122db7ccc79ab8fd5802fcd4ad) 超过发送限时（30秒）的流从哈希表/链表移除  
[b3f4952f](https://github.com/PikuZheng/smartdns/commit/b3f4952fdbb0bba464b0733908e559aa440823f0) 纠正http/2连接复用时可能重复发送数据的问题  
[c224843b](https://github.com/PikuZheng/smartdns/commit/c224843b89425aadbc59dcdb5b862d8f3384e7f6) 修正一些http/2的RFC合规问题  
[5731a772](https://github.com/PikuZheng/smartdns/commit/5731a772b87480e63153d7ec0aff4c5186fccbc6) 修正http/2流计数和错误处理使其符合RFC，修改测试使其符合新的预期  
[8b90aee9](https://github.com/PikuZheng/smartdns/commit/8b90aee9fcee32f0a0a257e7cb087998a29206d8) 限制http/2缓冲区大小以减小受攻击面；提前拒绝超出大小的报文；修复RFC合规问题  
  
### 有关 UI 的修改：  
[fc9ec3db](https://github.com/PikuZheng/smartdns/commit/fc9ec3db6f8b40666ae3284a56cc3ed2fa1e5868) 数据库读写优化；仅在 UI 打开时更新“最多查询客户端”和“最多查询域名”  
[740dff9a](https://github.com/PikuZheng/smartdns/commit/740dff9a43cb1eaa3d9a7b76af0a7e254d5c2707) 对ui数据库进行强制收缩以释放空间  
[4bcb4e85](https://github.com/PikuZheng/smartdns/commit/4bcb4e8502c664f99d82175bb4e35c6b488f4468) 增大ui并发池以避免高并发时排队  
[d05db218](https://github.com/PikuZheng/smartdns/commit/d05db218ca04c1d05847f35ad8963fcf5da3928b) 限制单次查询使用的最小内存;只读查询优化  
[2b326a18](https://github.com/PikuZheng/smartdns/commit/2b326a1892765068dd8a83ef212b7c7e30f19f06) 消除每次启动时的cpu和内存使用突发  
  
### 其他  
[03bb4a82](https://github.com/PikuZheng/smartdns/commit/03bb4a82106ec05f64dcfe4d8731eed6dd47f69f)和[a0b2ce67](https://github.com/PikuZheng/smartdns/commit/a0b2ce67d5a188d9ca29e91a3eecdb9cecf3838b) 将server组计入上游查询的应答匹配机制中，避免在收到外部精心构造的虚假应答包污染查询结果  
[550fa22c](https://github.com/PikuZheng/smartdns/commit/550fa22c1bf886e7ae2897a4247b97b78ec8668f) 纠正当http协议恰好收到长度为4096大小的报文数据（不含http头）时溢出问题  
[0fa6bca3](https://github.com/PikuZheng/smartdns/commit/0fa6bca35b31b3504137df2c4cfd47b596196bd0) 避免短期大量tls握手阻塞正常查询  
[aecc1cf3](https://github.com/PikuZheng/smartdns/commit/aecc1cf3d8a5e6ccc11e0ad7c54e2431e174467d) 修改超出 max-query-limit 的处理路线，避免不必要的线程操作  
[9a5b3800](https://github.com/PikuZheng/smartdns/commit/9a5b3800edeb3dab693ef0d9c8574add3db6c560) 44ab15ce574e183a0e6665a942b2beeb61c8d46b 44ab15ce574e183a0e6665a942b2beeb61c8d46b 解决一些fast_ping的生命周期问题；ping查询合并，避免短期反复ping同一个ip  
[309f6808](https://github.com/PikuZheng/smartdns/commit/309f6808a12fe3b8daf547a737ab1d7f4df3723a) 纠正透传应答可能生成失败问题  
[26e8728e](https://github.com/PikuZheng/smartdns/commit/26e8728efcee94d818d9fabcbf653077e367bfdb) 调整关闭fd和 EPOLL_CTL_DEL 的顺序，不允许复用fd（避免误删除正在使用的fd）  
[e3a438c8](https://github.com/PikuZheng/smartdns/commit/e3a438c86e4a2bcfee6f2e92a7d289b3e3d91d0f) 兼容openssl 1.0 - 4.0  
[87d1ebf1](https://github.com/PikuZheng/smartdns/commit/87d1ebf1e53eff7812206ceb9648bd9f974a3af6) 修正SVCB/HTTPS记录解码问题  
[2f570a95](https://github.com/PikuZheng/smartdns/commit/2f570a9572e332a36e80fc3cc58abe68c9022d1d) 检查系统内核上报的连接状态，避免tcp连接关闭的消息没有传播到应用程序  
[985f02f6](https://github.com/PikuZheng/smartdns/commit/985f02f674df24f28d1673684ab268f628bf75a8) 修正 tls-client/https-client/tcp-client/http-client（http/1.1）连接超时关闭后资源不释放问题  
[2077111c](https://github.com/PikuZheng/smartdns/commit/2077111c3c3e7643f91ba8c6141420af825156bf) 纠正 http3/quic 的qpack_huffman_decode 的结尾校验问题  
[cbdee34c](https://github.com/PikuZheng/smartdns/commit/cbdee34c7b6121c643cd1be9c1c06d8eabd3a5b3) 在cname规则产生互指（环路）时迅速返回并计入日志  