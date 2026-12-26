# tls1.3_aead_256_gcm_384
detail in tls1.3_aead_256_gcm_384

本产品主要介绍tls1.3的cypher suite里面的aead_256_gcm_384，里面详细介绍了该套件里各个相关报文的使用及如何生成。

最后会有2个实验，作用是通过实际操作进一步剖析 tls1.3_aead_256_gcm_384：

实验1：使用自制的客户端程序连接支持 tls1.3_aead_256_gcm_384 的web服务器

实验2：使用openssl作为客户端程序连接 自制支持 tls1.3_aead_256_gcm_384 的服务器程序

郑重声明，本产品的内容仅作学习用途。

目录：

1.tls_1_3_概要

2.tls1.3_的example

3.tls_1_3_aead_256_gcm_384_简单流程

4.tls_1_3_aead_256_gcm_384_复杂流程

5.tls_1_3_aead_256_gcm_384_释疑_1_certificate_verify报文的生成

6.tls_1_3_aead_256_gcm_384_释疑_2_hello_retry流程里面client_hello报文的生成

7.tls_1_3_aead_256_gcm_384_释疑_3_key_iv_seqnum的使用说明

8.tls_1_3_aead_256_gcm_384_释疑_4_加密前原文的设置

9.tls_1_3_aead_256_gcm_384_释疑_5_certificate报文的生成

10.tls_1_3_aead_256_gcm_384_释疑_6_与tls1_2的区别

11.tls_1_3_aead_256_gcm_384_释疑_6_与tls_1_3_gcm_aad的设置

12.实验_tls1_3_client端_aead_256_gcm_384

13.实验_tls1_3_server端_aead_256_gcm_384

详细请参考  ：https://vallenmartin.gumroad.com/l/gprux23
