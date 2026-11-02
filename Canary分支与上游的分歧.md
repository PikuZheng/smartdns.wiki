[081478c5](https://github.com/PikuZheng/smartdns/commit/081478c5cec2f182ecba54260ce4b5beab24db3b) 移除上游服务器高级设置中 TLS SNI 名称的输入限制

[150a7ccb](https://github.com/PikuZheng/smartdns/commit/150a7ccb113037827a4b2aadff2368247e1f49a9) 当无法为cache分配内存时，显式记录错误

[e3455501](https://github.com/PikuZheng/smartdns/commit/e3455501ef349b7ccf9a2598f228411a5393d931) 连接到tcp上游后进行连接检查，避免虚假连接

~[ff68e236](https://github.com/PikuZheng/smartdns/commit/ff68e2361ad50cd42add7e6a57b49f92191d2f3a) 纠正全局配置`serve-expired no`不工作问题~

~[db7cc1ef](https://github.com/PikuZheng/smartdns/commit/db7cc1efe24d310b3cd25dac94f6a8e0c90f7559) 纠正`force-qtype-SOA`和`force-https-soa`在ui中错误记录为"未阻止"~

[7c0ccbab](https://github.com/PikuZheng/smartdns/commit/7c0ccbabbbd9af20a9e7cafc34bfbb037fce44d2) 增大ui并发池以避免高并发时排队

~[61078ac2](https://github.com/PikuZheng/smartdns/commit/61078ac2b905b8fd53b8452ae2053848b0976c83) 纠正hpack表编解码不正确问题~

~[bc7028d0](https://github.com/PikuZheng/smartdns/commit/bc7028d099b4746e1daa83d4f7f2d05c57ec26a5) 修改hpack表编解码可能溢出问题~

[8ef0b515](https://github.com/PikuZheng/smartdns/commit/8ef0b515d8cdfd1b123e15c2ae69517617e0c527) 纠正nfset表超时不正确问题

[7062355e](https://github.com/PikuZheng/smartdns/commit/7062355e07a0ab906519abc060d233e7f4a94a76) 纠正nfset表更新失败问题

[952845a8](https://github.com/PikuZheng/smartdns/commit/952845a86f73c3e53f72e83c06e6b7eb055b8643) 收到Hpack表大小变更指令时，拒绝超出规范的值

[633e571e](https://github.com/PikuZheng/smartdns/commit/633e571e40dee7e67fbe839b966cb061eed5e1aa) 纠正了一些openssl调用问题

~[5bc617d7](https://github.com/PikuZheng/smartdns/commit/5bc617d740a4952d78235e8a6776a7c2437361a3) 纠正domain-set更新时domain-rule配置覆盖会扩大到整个domain-set问题，防止domain-rule移除时发生越界~

[6a5f9b28](https://github.com/PikuZheng/smartdns/commit/6a5f9b28751226aa92591932b9f18e8eb5759f13) 纠正`fastest-response`时首个上游应答不参与缓存测速排序问题
