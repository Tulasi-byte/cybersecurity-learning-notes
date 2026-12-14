# cybersecurity-learning-notes
Daily cybersecurity labs,networking notes,and tryHackMe write-ups
Types of Attackers:
1.black hat:unethical hackers
2.white hat:they want find the velnarabilitys in the system
3.grey hat:inbetween they just want to find something

> amateur or inexperienced hackers who use existing tools or instructions found on the Internet to launch attacks.
> internal and external attacks
> internal:one who belongs to organization and insider knowledge
> external:one who belong to outside
>computer virus called ----> sign of the times(STUXNET)
1.non trival:spread through usb port
2.shopasticated:worms targeting windows computer
3.modular coding :peer to peer
4.unique target:in nuclear power plant
>motive:its not like stuxnet
>  
RUNNING OGF NETSTAT AN COMMAND
tulasihr26@TULASIs-MacBook-Air ~ % netstat -an
Active Internet connections (including servers)
Proto Recv-Q Send-Q  Local Address                                 Foreign Address                               (state)    
tcp6       0      0  fe80::c865:e623:.1029  fe80::47b7:a9d4:.1025  ESTABLISHED
tcp6       0      0  2401:4900:c976:8.49161 2401:4900:c976:8.60422 ESTABLISHED
tcp6       0      0  *.49161                *.*                    LISTEN     
tcp4       0      0  *.49161                *.*                    LISTEN     
tcp6       0      0  fe80::c865:e623:.1024  fe80::47b7:a9d4:.1024  ESTABLISHED
tcp6       0      0  *.5000                 *.*                    LISTEN     
tcp4       0      0  *.5000                 *.*                    LISTEN     
tcp6       0      0  *.7000                 *.*                    LISTEN     
tcp4       0      0  *.7000                 *.*                    LISTEN     
tcp4       0      0  172.20.10.4.65101      17.171.47.23.443       ESTABLISHED
tcp6       0      0  2401:4900:c976:8.59693 2600:140f:1a01::.443   ESTABLISHED
tcp6       0      0  2401:4900:c976:8.59691 2600:140f:1a01::.443   ESTABLISHED
tcp6       0      0  2401:4900:c976:8.59688 2403:300:a26:f00.443   TIME_WAIT  
tcp6       0      0  2401:4900:c976:8.59687 2600:140f:1a01::.443   ESTABLISHED
tcp6       0      0  2401:4900:c976:8.59686 2403:300:a26:f00.443   ESTABLISHED
tcp6       0      0  2401:4900:c976:8.59684 2600:140f:1a01::.443   ESTABLISHED
tcp4       0      0  172.20.10.4.65100      15.252.30.218.443      ESTABLISHED
tcp6       0      0  2401:4900:c976:8.59683 2600:140f:1a01::.443   ESTABLISHED
tcp4       0      0  172.20.10.4.65098      17.242.13.5.5223       ESTABLISHED
tcp4       0      0  172.20.10.4.65074      170.72.250.157.443     ESTABLISHED
tcp4       0      0  172.20.10.4.65065      54.175.161.73.443      ESTABLISHED
tcp6       0      0  2401:4900:c976:8.59644 2600:9000:2179:9.443   ESTABLISHED
udp6       0      0  *.3722                 *.*                               
udp46      0      0  *.55714                *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp46      0      0  *.60860                *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp46      0      0  *.*                    *.*                               
udp4       0      0  *.*                    *.*                               
udp6       0      0  *.5353                 *.*                               
udp4       0      0  *.5353                 *.*                               
udp4       0      0  *.137                  *.*                               
udp4       0      0  *.138                  *.*                               
Active Multipath Internet connections
Proto/ID  Flags      Local Address          Foreign Address        (state)    
icm6       0      0  *.*                    *.*                               
Active LOCAL (UNIX) domain sockets
Address          Type   Recv-Q Send-Q            Inode             Conn             Refs          Nextref Addr
becdb41a3dd30abd stream      0      0                0 7deff8c1fb771265                0                0 /var/run/mDNSResponder
7deff8c1fb771265 stream      0      0                0 becdb41a3dd30abd                0                0
72119db43693972e stream      0      0                0 790f1ecc5a5adb5f                0                0 /var/run/mDNSResponder
790f1ecc5a5adb5f stream      0      0                0 72119db43693972e                0                0
bccbcb1533bb5242 stream      0      0                0 c3ca371964692f80                0                0 /var/run/mDNSResponder
c3ca371964692f80 stream      0      0                0 bccbcb1533bb5242                0                0
48f1730f16ff18a4 stream      0      0                0 293df6e47762d0b2                0                0 /var/run/mDNSResponder
293df6e47762d0b2 stream      0      0                0 48f1730f16ff18a4                0                0
ff277451e487e536 stream      0      0                0 393f17c13965dfce                0                0 /var/run/mDNSResponder
ada6e1b66cc4d64b stream      0      0                0 8abc9cc885491200                0                0 /var/run/mDNSResponder
393f17c13965dfce stream      0      0                0 ff277451e487e536                0                0
8abc9cc885491200 stream      0      0                0 ada6e1b66cc4d64b                0                0
bea8e000923f2051 stream      0      0                0 78297739b1c604b2                0                0 /var/run/mDNSResponder
78297739b1c604b2 stream      0      0                0 bea8e000923f2051                0                0
ab104a748481a030 stream      0      0                0  894515f8a2b3787                0                0 /var/run/mDNSResponder
 894515f8a2b3787 stream      0      0                0 ab104a748481a030                0                0
21dc587c65722c49 stream      0      0                0 1795466d8eecc392                0                0 /var/run/mDNSResponder
1795466d8eecc392 stream      0      0                0 21dc587c65722c49                0                0
f4ea60d3bddb609e stream      0      0                0 a335ab743aef58a2                0                0 /var/run/mDNSResponder
a335ab743aef58a2 stream      0      0                0 f4ea60d3bddb609e                0                0
a78c727db7da9aac stream      0      0                0 2cc659ab94b4415d                0                0 /var/run/mDNSResponder
2cc659ab94b4415d stream      0      0                0 a78c727db7da9aac                0                0
ad4e3a92c3959a3c stream      0      0                0 8b80d424c7f6fc8a                0                0 /var/run/mDNSResponder
8b80d424c7f6fc8a stream      0      0                0 ad4e3a92c3959a3c                0                0
2dd707c88f950207 stream      0      0                0 1360508d0b1ac675                0                0 /var/run/mDNSResponder
1360508d0b1ac675 stream      0      0                0 2dd707c88f950207                0                0
355bb2d67e6c5739 stream      0      0                0 4b64b33f1a6a079a                0                0 /var/run/mDNSResponder
4b64b33f1a6a079a stream      0      0                0 355bb2d67e6c5739                0                0
20150be5fda73ff0 stream      0      0                0 6e82e67a24201bbc                0                0 /var/run/mDNSResponder
6e82e67a24201bbc stream      0      0                0 20150be5fda73ff0                0                0
b83be92257efe2bf stream      0      0                0 8372a7ef59b3b4f6                0                0 /var/run/mDNSResponder
8372a7ef59b3b4f6 stream      0      0                0 b83be92257efe2bf                0                0
9e9334bf2aa7e201 stream      0      0                0 a0aaf9637986aa8f                0                0 /var/run/mDNSResponder
a0aaf9637986aa8f stream      0      0                0 9e9334bf2aa7e201                0                0
f975e85a54219798 stream      0      0                0 e27d89a520d89469                0                0 /var/run/mDNSResponder
e27d89a520d89469 stream      0      0                0 f975e85a54219798                0                0
485279928797d561 stream      0      0                0 fe12ea7b82f3ea06                0                0 /var/run/mDNSResponder
c350aca71d23e207 stream      0      0                0  cf8ffddc266a256                0                0 /var/run/mDNSResponder
fe12ea7b82f3ea06 stream      0      0                0 485279928797d561                0                0
 cf8ffddc266a256 stream      0      0                0 c350aca71d23e207                0                0
d493beeadfaa37a1 stream      0      0                0 7c9865efdc44dfad                0                0 /var/run/mDNSResponder
f939496311dcce93 stream      0      0                0 c0216c49d39f0fa5                0                0 /var/run/mDNSResponder
2e89f75a9a96fdc0 stream      0      0                0 b6674ae115b05542                0                0 /var/run/mDNSResponder
7c9865efdc44dfad stream      0      0                0 d493beeadfaa37a1                0                0
c0216c49d39f0fa5 stream      0      0                0 f939496311dcce93                0                0
b6674ae115b05542 stream      0      0                0 2e89f75a9a96fdc0                0                0
5add639bbcc22d28 stream      0      0                0 d1c247841c5a9717                0                0 /var/run/mDNSResponder
d1c247841c5a9717 stream      0      0                0 5add639bbcc22d28                0                0
851f8929c25bdc42 stream      0      0                0 95387a1d616fbb60                0                0 /var/run/usbmuxd
95387a1d616fbb60 stream      0      0                0 851f8929c25bdc42                0                0
bf00b30e6f0812a0 stream      0      0                0 992bf9fd422b32df                0                0 /var/run/mDNSResponder
992bf9fd422b32df stream      0      0                0 bf00b30e6f0812a0                0                0
fe7ddcf2002af544 stream      0      0                0 3b38e2e9f3f5ab8a                0                0 /var/run/mDNSResponder
3b38e2e9f3f5ab8a stream      0      0                0 fe7ddcf2002af544                0                0
fdac0adfb67f8c57 stream      0      0                0 5844bb9aab7d583a                0                0 /var/run/mDNSResponder
5844bb9aab7d583a stream      0      0                0 fdac0adfb67f8c57                0                0
fbbc783f2a934f4d stream      0      0                0 1d6f9a511df9cf4e                0                0 /var/run/mDNSResponder
1d6f9a511df9cf4e stream      0      0                0 fbbc783f2a934f4d                0                0
c3f0e106abe66035 stream      0      0                0 e0ae4419481a5436                0                0 /var/run/usbmuxd
e0ae4419481a5436 stream      0      0                0 c3f0e106abe66035                0                0
dfe423931c23ca3e stream      0      0                0 f7eda107f16aac78                0                0 /var/run/mDNSResponder
f7eda107f16aac78 stream      0      0                0 dfe423931c23ca3e                0                0
ffc76800dbeea89e stream      0      0                0 e2b695ea870ba33d                0                0 /var/run/mDNSResponder
e2b695ea870ba33d stream      0      0                0 ffc76800dbeea89e                0                0
a12eb9356de5a2c6 stream      0      0 f6cad0576e15c9a3                0                0                0 /var/run/filesystemui.socket
d0073a400c26f5d1 stream      0      0 16190262ad6796e8                0                0                0 /var/run/com.apple.launchd.U15PiV7Yn7/Listeners
 ecba466d83e0aaa stream      0      0                0 e2f3fdd7a1299b96                0                0 /var/run/mDNSResponder
e2f3fdd7a1299b96 stream      0      0                0  ecba466d83e0aaa                0                0
863dd5178741c2ca stream      0      0                0 1934438658ae5526                0                0
1934438658ae5526 stream      0      0                0 863dd5178741c2ca                0                0
25c524f73aad93e4 stream      0      0 bc5dfec38a987723                0                0                0 /var/run/pppconfd
 c1836dbd0c6c50b stream      0      0 fd29cba26696ed3e                0                0                0 /var/run/usbmuxd
7ddb5477700ac48e stream      0      0 48e7049a7351df3b                0                0                0 /var/rpc/ncalrpc/srvsvc
bfe41dcf8c913cb4 stream      0      0 e3a02f2b4c6bfe73                0                0                0 /var/rpc/ncacn_np/srvsvc
5aef185dd60fef41 stream      0      0 abff8ae3d405a30e                0                0                0 /var/rpc/ncalrpc/wkssvc
2d6978e36e017803 stream      0      0 f3dcfbffeccd0f43                0                0                0 /var/rpc/ncacn_np/wkssvc
a0caccb8804f9133 stream      0      0 7153a83e7cb4790d                0                0                0 /var/rpc/ncacn_np/mdssvc
4d26d27583e98abb stream      0      0 6ada59b6e4f17090                0                0                0 /var/rpc/ncalrpc/lsarpc
476b9265a1b83c8d stream      0      0 d3f062c164712fc0                0                0                0 /var/rpc/ncacn_np/lsarpc
db854a2c4a8f3402 stream      0      0 368f6ffa1d409a84                0                0                0 /var/run/mDNSResponder
f8f18566033f7e41 stream      0      0 14a74fab1e3235b9                0                0                0 /var/run/systemkeychaincheck.socket
27f8898e37bf39cb stream      0      0 56a288df356b4f2d                0                0                0 /private/var/run/.sim_diagnosticd_socket
d23f3da4a24d620a stream      0      0 8a8b21ecdf5dfe93                0                0                0 /var/run/portmap.socket
206129fbde2aeec1 stream      0      0 fc35a5b348d8bf41                0                0                0 /var/run/vpncontrol.sock
  4b990e119c5e00 stream      0      0 2f11857325cc260f                0                0                0 /var/rpc/ncalrpc/NETLOGON
28d8037ac1ca537e stream      0      0 9e7913c059f62f8d                0                0                0 /private/var/run/cupsd
c342bdbe03568305 dgram       0      0                0 e7cd790a82a1432d                0 b4f2806f84c76b45
b4f2806f84c76b45 dgram       0      0                0 e7cd790a82a1432d                0 dc30d776aa845b3e
c44ded8c7c28be77 dgram       0      0                0 26ec8d8e6aa5c2fd 26ec8d8e6aa5c2fd                0
26ec8d8e6aa5c2fd dgram       0      0                0 c44ded8c7c28be77 c44ded8c7c28be77                0
dc30d776aa845b3e dgram       0      0                0 e7cd790a82a1432d                0 666caf92815c3794
666caf92815c3794 dgram       0      0                0 e7cd790a82a1432d                0 c967710c34dd567b
c967710c34dd567b dgram       0      0                0 e7cd790a82a1432d                0 f7a9728eac28fae1
f7a9728eac28fae1 dgram       0      0                0 e7cd790a82a1432d                0 ff0d1a07817f0fda
ff0d1a07817f0fda dgram       0      0                0 e7cd790a82a1432d                0 2e5508af81b5229c
2e5508af81b5229c dgram       0      0                0 e7cd790a82a1432d                0 a39e6dfe66f61c79
a39e6dfe66f61c79 dgram       0      0                0 e7cd790a82a1432d                0 6142b15ea1d3f1e0
6142b15ea1d3f1e0 dgram       0      0                0 e7cd790a82a1432d                0 2e82a9478b26907d
681dd129c9766484 dgram       0      0                0 73434d1173f9998b 73434d1173f9998b                0
73434d1173f9998b dgram       0      0                0 681dd129c9766484 681dd129c9766484                0
db6bcdc489436bf7 dgram       0      0                0 94a324cef558de16 94a324cef558de16                0
94a324cef558de16 dgram       0      0                0 db6bcdc489436bf7 db6bcdc489436bf7                0
2e82a9478b26907d dgram       0      0                0 e7cd790a82a1432d                0 ca06096e0e956143
ca06096e0e956143 dgram       0      0                0 e7cd790a82a1432d                0 2ef6efda28b449fa
2ef6efda28b449fa dgram       0      0                0 e7cd790a82a1432d                0 762dbe07fffc2581
762dbe07fffc2581 dgram       0      0                0 e7cd790a82a1432d                0 57b45fac672cbd00
57b45fac672cbd00 dgram       0      0                0 e7cd790a82a1432d                0 c088ed2663375f79
c088ed2663375f79 dgram       0      0                0 e7cd790a82a1432d                0 897de5fad95cd608
897de5fad95cd608 dgram       0      0                0 e7cd790a82a1432d                0 be53b8f0af016cc8
be53b8f0af016cc8 dgram       0      0                0 e7cd790a82a1432d                0 4d08a1d250661a10
4d08a1d250661a10 dgram       0      0                0 e7cd790a82a1432d                0 1037b8fb17c2e9d5
1037b8fb17c2e9d5 dgram       0      0                0 e7cd790a82a1432d                0 753c436ab4cffdba
753c436ab4cffdba dgram       0      0                0 e7cd790a82a1432d                0 35b58fda4b0134ca
35b58fda4b0134ca dgram       0      0                0 e7cd790a82a1432d                0 3b798bbc967afe5b
3b798bbc967afe5b dgram       0      0                0 e7cd790a82a1432d                0 997799bc1d40a901
997799bc1d40a901 dgram       0      0                0 e7cd790a82a1432d                0 f83cbfaeef999d53
f83cbfaeef999d53 dgram       0      0                0 e7cd790a82a1432d                0 847cb037db6b70a9
847cb037db6b70a9 dgram       0      0                0 e7cd790a82a1432d                0 b644661218665659
437dfcaf4c9e3074 dgram       0      0                0 99d65f77b1806172 99d65f77b1806172                0
99d65f77b1806172 dgram       0      0                0 437dfcaf4c9e3074 437dfcaf4c9e3074                0
b644661218665659 dgram       0      0                0 e7cd790a82a1432d                0 eae1284f2146fe7b
eae1284f2146fe7b dgram       0      0                0 e7cd790a82a1432d                0 733d3d1caddad4c0
733d3d1caddad4c0 dgram       0      0                0 e7cd790a82a1432d                0 7e5efa2af0bbf12c
7e5efa2af0bbf12c dgram       0      0                0 e7cd790a82a1432d                0 3a8f308896cb52ec
3a8f308896cb52ec dgram       0      0                0 e7cd790a82a1432d                0 a1c8509ab4c4882a
a1c8509ab4c4882a dgram       0      0                0 e7cd790a82a1432d                0 49f6961774f54618
49f6961774f54618 dgram       0      0                0 e7cd790a82a1432d                0 2713405f13495f50
2713405f13495f50 dgram       0      0                0 e7cd790a82a1432d                0 2f2816fc0d54be41
2f2816fc0d54be41 dgram       0      0                0 e7cd790a82a1432d                0 4d4dff963c9a7952
4d4dff963c9a7952 dgram       0      0                0 e7cd790a82a1432d                0 451eab4ab00a1623
451eab4ab00a1623 dgram       0      0                0 e7cd790a82a1432d                0  b932a9232797420
 b932a9232797420 dgram       0      0                0 e7cd790a82a1432d                0 2ca5b4ae9bff7225
2ca5b4ae9bff7225 dgram       0      0                0 e7cd790a82a1432d                0 8ed9aef7a3f4cb83
8ed9aef7a3f4cb83 dgram       0      0                0 e7cd790a82a1432d                0 d3514d87d3f6d238
d3514d87d3f6d238 dgram       0      0                0 e7cd790a82a1432d                0 e3f181425896f24a
e3f181425896f24a dgram       0      0                0 e7cd790a82a1432d                0 2f3412f4b0381447
2f3412f4b0381447 dgram       0      0                0 e7cd790a82a1432d                0 d570e4edfb7429df
d570e4edfb7429df dgram       0      0                0 e7cd790a82a1432d                0 3f20ecad57c4cadf
3f20ecad57c4cadf dgram       0      0                0 e7cd790a82a1432d                0 7025672c9966a4fe
7025672c9966a4fe dgram       0      0                0 e7cd790a82a1432d                0  5dccb03ae3482e0
 5dccb03ae3482e0 dgram       0      0                0 e7cd790a82a1432d                0 71c0e5b70fb5b439
71c0e5b70fb5b439 dgram       0      0                0 e7cd790a82a1432d                0 56de5f0324cd1ec0
56de5f0324cd1ec0 dgram       0      0                0 e7cd790a82a1432d                0 d926d7577ea0c2eb
d926d7577ea0c2eb dgram       0      0                0 e7cd790a82a1432d                0 46b7639f6c1be766
46b7639f6c1be766 dgram       0      0                0 e7cd790a82a1432d                0 2a75345c435aadf8
2a75345c435aadf8 dgram       0      0                0 e7cd790a82a1432d                0 3aff8a98b6fb1494
cd82a84de226f5a3 dgram       0      0                0 f148ba8ca9470c95 f148ba8ca9470c95                0
f148ba8ca9470c95 dgram       0      0                0 cd82a84de226f5a3 cd82a84de226f5a3                0
3aff8a98b6fb1494 dgram       0      0                0 e7cd790a82a1432d                0 d28250f861ed408f
d28250f861ed408f dgram       0      0                0 e7cd790a82a1432d                0 2e4b10acb18384a4
2e4b10acb18384a4 dgram       0      0                0 e7cd790a82a1432d                0  1903f498bde8de6
 1903f498bde8de6 dgram       0      0                0 e7cd790a82a1432d                0 f06f60bf6854079e
f06f60bf6854079e dgram       0      0                0 e7cd790a82a1432d                0 163663e2a8633bbd
4152fef3fcdeae66 dgram       0      0                0 5529926f4256c367 5529926f4256c367                0
5529926f4256c367 dgram       0      0                0 4152fef3fcdeae66 4152fef3fcdeae66                0
5ec7a495db700b1e dgram       0      0                0 ae2b169f21eeb9fa ae2b169f21eeb9fa                0
ae2b169f21eeb9fa dgram       0      0                0 5ec7a495db700b1e 5ec7a495db700b1e                0
163663e2a8633bbd dgram       0      0                0 e7cd790a82a1432d                0 5e9c60cb76143364
7bf0c1e8f90285cb dgram       0      0                0 e05e09dc4e98b7bc e05e09dc4e98b7bc                0
e05e09dc4e98b7bc dgram       0      0  
@Apollo has the following security appliances in place:

Cisco Integrated Services Router (ISR) 4000. These routers have many capabilities, including traffic filtering, the ability to run an intrusion prevention system (IPS), encryption and VPN capabilities for secure encrypted tunneling.

Cisco’s Firepower 4100 Series is a next generation firewall that has all the capabilities of an ISR router, as well as advanced network management and analytics. It can help you to see what’s happening on the network so that you can detect attacks earlier.

Cisco’s AnyConnect Secure Mobility Client is a VPN system that lets remote workers use a secure encrypted tunnel from their mobile computer to securely connect back to the organization’s network. All Cisco security appliances are equipped with a VPN server and client technology, designed for secure encrypted tunneling.

Cisco’s Advanced Malware Protection (AMP) is installed in next generation Cisco routers, firewalls, IPS devices and web and email security appliances. It can also be installed as software in host computers.

Go back, reset and try again. Remember, there are valuable defender points up for grabs!


DNS:
TLD (Top-Level Domain)

A TLD is the most righthand part of a domain name. So, for example, the tryhackme.com TLD is .com. There are two types of TLD, gTLD (Generic Top Level) and ccTLD (Country Code Top Level Domain). Historically a gTLD was meant to tell the user the domain name's purpose; for example, a .com would be for commercial purposes, .org for an organisation, .edu for education and .gov for government. And a ccTLD was used for geographical purposes, for example, .ca for sites based in Canada, .co.uk for sites based in the United Kingdom and so on. Due to such demand, there is an influx of new gTLDs ranging from .online , .club , .website , .biz and so many more. For a full list of over 2000 TLDs click here.

Second-Level Domain

Taking tryhackme.com as an example, the .com part is the TLD, and tryhackme is the Second Level Domain. When registering a domain name, the second-level domain is limited to 63 characters + the TLD and can only use a-z 0-9 and hyphens (cannot start or end with hyphens or have consecutive hyphens).

Subdomain

A subdomain sits on the left-hand side of the Second-Level Domain using a period to separate it; for example, in the name admin.tryhackme.com the admin part is the subdomain. A subdomain name has the same creation restrictions as a Second-Level Domain, being limited to 63 characters and can only use a-z 0-9 and hyphens (cannot start or end with hyphens or have consecutive hyphens). You can use multiple subdomains split with periods to create longer names, such as jupiter.servers.tryhackme.com. But the length must be kept to 253 characters or less. There is no limit to the number of subdomains you can create for your domain name.

TYPES OF DNS:

 DNS isn't just for websites though, and multiple types of DNS record exist. We'll go over some of the most common ones that you're likely to come across.

A Record

These records resolve to IPv4 addresses, for example 104.26.10.229

AAAA Record

These records resolve to IPv6 addresses, for example 2606:4700:20::681a:be5

CNAME Record

These records resolve to another domain name, for example, TryHackMe's online shop has the subdomain name store.tryhackme.com which returns a CNAME record shops.shopify.com. Another DNS request would then be made to shops.shopify.com to work out the IP address.

MX Record

These records resolve to the address of the servers that handle the email for the domain you are querying, for example an MX record response for tryhackme.com would look something like alt1.aspmx.l.google.com. These records also come with a priority flag. This tells the client in which order to try the servers, this is perfect for if the main server goes down and email needs to be sent to a backup server.

TXT Record

TXT records are free text fields where any text-based data can be stored. TXT records have multiple uses, but some common ones can be to list servers that have the authority to send an email on behalf of the domain (this can help in the battle against spam and spoofed email). They can also be used to verify ownership of the domain name when signing up for third party services. Here are a few examples:

_acme-challenge.example.com TXT "token_value_here"
@ TXT "v=spf1 ip4:192.0.2.0/24 include:_spf.google.com include:amazonses.com ~all"
_dmarc.example.com TXT "v=DMARC1; p=reject; rua=mailto:dmarc-reports@example.com; adkim=s; aspf=s; pct=100"
@ TXT "MS=ms12345678"
As you can see, as the name implies, TXT records are strings of text.

