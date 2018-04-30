Hello All:

Thank you for your work. It is appreciated.

uname -ar yields: Linux routerplus4 4.9.65-1-hardened #2-Alpine SMP Mon Nov 27 15:36:15 GMT 2017 i686 Linux

>cd /etc/dnscrypt-proxy
>sudo /usr/bin/dnscrypt-proxy

Server runs and gives expected startup information.

In another xterm I do:

>sudo /usr/bin/dnscrypt-proxy -resolve cbc.ca

This yielded:

unexpected fault address 0x30a4a000
fatal error: fault
[signal SIGSEGV: segmentation violation code=0x2 addr=0x30a4a000 pc=0x1304d9de]

goroutine 76 [running]:
runtime.throw(0x13274a5e, 0x5)
	/usr/lib/go/src/runtime/panic.go:616 +0x77 fp=0x307fac08 sp=0x307fabfc pc=0x12f03bd7
runtime.sigpanic()
	/usr/lib/go/src/runtime/signal_unix.go:395 +0x1e4 fp=0x307fac2c sp=0x307fac08 pc=0x12f195a4
github.com/aead/chacha20/chacha.xorKeyStreamSSE2(0x307fad2c, 0x40, 0x40, 0x307fad2c, 0x40, 0x40, 0x304640d0, 0x30464090, 0x14, 0x1304c965)
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/src/github.com/aead/chacha20/chacha/chacha_386.s:157 +0x16e fp=0x307fac30 sp=0x307fac2c pc=0x1304d9de
github.com/aead/chacha20/chacha.xorKeyStream(0x307fad2c, 0x40, 0x40, 0x307fad2c, 0x40, 0x40, 0x304640d0, 0x30464090, 0x14, 0x20)
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/src/github.com/aead/chacha20/chacha/chacha_386.go:65 +0x8e fp=0x307fac5c sp=0x307fac30 pc=0x1304c9ee
github.com/aead/chacha20/chacha.(*Cipher).XORKeyStream(0x30464090, 0x307fad2c, 0x40, 0x40, 0x307fad2c, 0x40, 0x40)
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/src/github.com/aead/chacha20/chacha/chacha.go:165 +0x1b3 fp=0x307fac98 sp=0x307fac5c pc=0x1304c643
runtime: unexpected return pc for github.com/jedisct1/xsecretbox.Seal called from 0xa2b43a61
stack: frame={sp:0x307fac98, fp:0x307fad88} stack=[0x307fa000,0x307fb000)
307fac18:  30a4a000  303af260  12f2d661 <runtime.morestack+65>  12f193c5 <runtime.sigpanic+5> 
307fac28:  1304d9de <github.com/aead/chacha20/chacha.xorKeyStreamSSE2+366>  1304c9ee <github.com/aead/chacha20/chacha.xorKeyStream+142>  307fad2c  00000040 
307fac38:  00000040  307fad2c  00000040  00000040 
307fac48:  304640d0  30464090  00000014  1304c965 <github.com/aead/chacha20/chacha.xorKeyStream+5> 
307fac58:  1304c643 <github.com/aead/chacha20/chacha.(*Cipher).XORKeyStream+435>  307fad2c  00000040  00000040 
307fac68:  307fad2c  00000040  00000040  304640d0 
307fac78:  30464090  00000014  00000020  00000020 
307fac88:  00000000  00000000  1304c495 <github.com/aead/chacha20/chacha.(*Cipher).XORKeyStream+5>  13055af8 <github.com/jedisct1/xsecretbox.Seal+216> 
307fac98: <30464090  307fad2c  00000040  00000040 
307faca8:  307fad2c  00000040  00000040  30464090 
307facb8:  00000000  00000000  7fffffff  0000001f 
307facc8:  ffffffe1  12ee89b2 <runtime.mallocgc+802>  1ff1b744  30690280 
307facd8:  00000003  00000020  00000021  01003707 
307face8:  00000000  00000280  12ee89b2 <runtime.mallocgc+802>  30690280 
307facf8:  1ff1b744  00000000  000005da  30378500 
307fad08:  2010a364  00000000  00000060  303cf150 
307fad18:  30736c00  12f2f8f1 <runtime.memclrNoHeapPointers+65>  12f1a9d7 <runtime.growslice+519>  306903c1 
307fad28:  0000013f  ad9042e3  d4b4ad3a  565b31a7 
307fad38:  9f9d9a22  dc909df9  bd8d653f  3b057476 
307fad48:  837ae396  88bc3d8b  c3ed4742  63153ae3 
307fad58:  ce1803d3  545e1d94  fa962eaa  e85bceb9 
307fad68:  452b7f89  08318c58  5158b802  69774859 
307fad78:  31bc28e9  2b067609  6ce2b4cf !a2b43a61 
307fad88: >fdb455b0  160cd65b  44150453  cfef50ad 
307fad98:  ad84c698  a68120df  aaca7000  c3dfbcd9 
307fada8:  6f52b78e  4c0cfd48  28ebe23d  04c5bb36 
307fadb8:  13c01452  ae2d004f  5f21ed52  cf35243b 
307fadc8:  db54e0e1  c34c61b0  00116fd6  3e152e65 
307fadd8:  9aee6064  034c22d9  17ee607f  11d9c456 
307fade8:  e8278f04  842b4654  faf01d00  bd8cd236 
307fadf8:  36de6257  dfd54aba  8f9e18a4  041d41f7 
github.com/jedisct1/xsecretbox.Seal(0xfdb455b0, 0x160cd65b, 0x44150453, 0xcfef50ad, 0xad84c698, 0xa68120df, 0xaaca7000, 0xc3dfbcd9, 0x6f52b78e, 0x4c0cfd48, ...)
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/src/github.com/jedisct1/xsecretbox/xsecretbox.go:31 +0xd8 fp=0x307fad88 sp=0x307fac98 pc=0x13055af8
created by main.(*Proxy).udpListener
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/dnscrypt-proxy/proxy.go:143 +0x88

goroutine 1 [chan receive, 1 minutes]:
github.com/kardianos/service.(*sysv).Run.func1()
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/src/github.com/kardianos/service/service_sysv_linux.go:133 +0xc7
github.com/kardianos/service.(*sysv).Run(0x3045e170, 0x11, 0x304dddf4)
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/src/github.com/kardianos/service/service_sysv_linux.go:134 +0xaf
main.main()
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/dnscrypt-proxy/main.go:73 +0x534

goroutine 20 [syscall, 1 minutes]:
os/signal.signal_recv(0x0)
	/usr/lib/go/src/runtime/sigqueue.go:139 +0x157
os/signal.loop()
	/usr/lib/go/src/os/signal/signal_unix.go:22 +0x1b
created by os/signal.init.0
	/usr/lib/go/src/os/signal/signal_unix.go:28 +0x3d

goroutine 7 [IO wait]:
internal/poll.runtime_pollWait(0x20052ec0, 0x72, 0x0)
	/usr/lib/go/src/runtime/netpoll.go:173 +0x4c
internal/poll.(*pollDesc).wait(0x3083e0b4, 0x72, 0x3083e000, 0x0, 0x12f84855)
	/usr/lib/go/src/internal/poll/fd_poll_runtime.go:85 +0xa8
internal/poll.(*pollDesc).waitRead(0x3083e0b4, 0xffffff00, 0x0, 0x0)
	/usr/lib/go/src/internal/poll/fd_poll_runtime.go:90 +0x33
internal/poll.(*FD).Accept(0x3083e0a0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0)
	/usr/lib/go/src/internal/poll/fd_unix.go:372 +0x187
net.(*netFD).accept(0x3083e0a0, 0x304808e8, 0x0, 0x12fd2365)
	/usr/lib/go/src/net/fd_unix.go:238 +0x28
net.(*TCPListener).accept(0x30848028, 0x303727d8, 0x12f2c810, 0x303727d4)
	/usr/lib/go/src/net/tcpsock_posix.go:136 +0x24
net.(*TCPListener).Accept(0x30848028, 0x133ec7e8, 0x133f2780, 0x304808e8, 0x30460014)
	/usr/lib/go/src/net/tcpsock.go:259 +0x3d
main.(*Proxy).tcpListener(0x30460014, 0x30848028)
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/dnscrypt-proxy/proxy.go:167 +0x49
created by main.(*Proxy).tcpListenerFromAddr
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/dnscrypt-proxy/proxy.go:195 +0xe2

goroutine 8 [IO wait, 1 minutes]:
internal/poll.runtime_pollWait(0x20052e40, 0x72, 0x0)
	/usr/lib/go/src/runtime/netpoll.go:173 +0x4c
internal/poll.(*pollDesc).wait(0x3083e104, 0x72, 0x0, 0x0, 0x12f84855)
	/usr/lib/go/src/internal/poll/fd_poll_runtime.go:85 +0xa8
internal/poll.(*pollDesc).waitRead(0x3083e104, 0x3070f000, 0xfff, 0xfff)
	/usr/lib/go/src/internal/poll/fd_poll_runtime.go:90 +0x33
internal/poll.(*FD).ReadFrom(0x3083e0f0, 0x3070f000, 0xfff, 0xfff, 0x0, 0x0, 0x0, 0x0, 0x0)
	/usr/lib/go/src/internal/poll/fd_unix.go:207 +0x150
net.(*netFD).readFrom(0x3083e0f0, 0x3070f000, 0xfff, 0xfff, 0x3ff, 0x1f, 0x12eeb2d5, 0x12ee89b2, 0x308480b0)
	/usr/lib/go/src/net/fd_unix.go:208 +0x40
net.(*UDPConn).readFrom(0x30848050, 0x3070f000, 0xfff, 0xfff, 0x0, 0x0, 0x0, 0x12ee8695)
	/usr/lib/go/src/net/udpsock_posix.go:47 +0x40
net.(*UDPConn).ReadFrom(0x30848050, 0x3070f000, 0xfff, 0xfff, 0xfff, 0xfff, 0x0, 0x0, 0x13265dc5)
	/usr/lib/go/src/net/udpsock.go:118 +0x57
main.(*Proxy).udpListener(0x30460014, 0x30848050)
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/dnscrypt-proxy/proxy.go:138 +0x108
created by main.(*Proxy).udpListenerFromAddr
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/dnscrypt-proxy/proxy.go:160 +0xe2

goroutine 9 [IO wait, 1 minutes]:
internal/poll.runtime_pollWait(0x20052dc0, 0x72, 0x0)
	/usr/lib/go/src/runtime/netpoll.go:173 +0x4c
internal/poll.(*pollDesc).wait(0x3083e154, 0x72, 0x3083e100, 0x0, 0x12f84855)
	/usr/lib/go/src/internal/poll/fd_poll_runtime.go:85 +0xa8
internal/poll.(*pollDesc).waitRead(0x3083e154, 0xffffff00, 0x0, 0x0)
	/usr/lib/go/src/internal/poll/fd_poll_runtime.go:90 +0x33
internal/poll.(*FD).Accept(0x3083e140, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0)
	/usr/lib/go/src/internal/poll/fd_unix.go:372 +0x187
net.(*netFD).accept(0x3083e140, 0x0, 0x0, 0x12fd2365)
	/usr/lib/go/src/net/fd_unix.go:238 +0x28
net.(*TCPListener).accept(0x30848068, 0x12f026f8, 0x3073c07c, 0x30399fd8)
	/usr/lib/go/src/net/tcpsock_posix.go:136 +0x24
net.(*TCPListener).Accept(0x30848068, 0x133ec818, 0x30848068, 0x0, 0x13266505)
	/usr/lib/go/src/net/tcpsock.go:259 +0x3d
main.(*Proxy).tcpListener(0x30460014, 0x30848068)
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/dnscrypt-proxy/proxy.go:167 +0x49
created by main.(*Proxy).tcpListenerFromAddr
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/dnscrypt-proxy/proxy.go:195 +0xe2

goroutine 6 [IO wait]:
internal/poll.runtime_pollWait(0x20052fc0, 0x72, 0x0)
	/usr/lib/go/src/runtime/netpoll.go:173 +0x4c
internal/poll.(*pollDesc).wait(0x3083e064, 0x72, 0x0, 0x0, 0x12f84855)
	/usr/lib/go/src/internal/poll/fd_poll_runtime.go:85 +0xa8
internal/poll.(*pollDesc).waitRead(0x3083e064, 0x306dc000, 0xfff, 0xfff)
	/usr/lib/go/src/internal/poll/fd_poll_runtime.go:90 +0x33
internal/poll.(*FD).ReadFrom(0x3083e050, 0x306dc000, 0xfff, 0xfff, 0x0, 0x0, 0x0, 0x0, 0x0)
	/usr/lib/go/src/internal/poll/fd_unix.go:207 +0x150
net.(*netFD).readFrom(0x3083e050, 0x306dc000, 0xfff, 0xfff, 0xf, 0x1f, 0x12eeb2d5, 0x12ee89b2, 0x303beae0)
	/usr/lib/go/src/net/fd_unix.go:208 +0x40
net.(*UDPConn).readFrom(0x30848010, 0x306dc000, 0xfff, 0xfff, 0x12f2d5e3, 0x12f0ced4, 0x30375790, 0x12ee8695)
	/usr/lib/go/src/net/udpsock_posix.go:47 +0x40
net.(*UDPConn).ReadFrom(0x30848010, 0x306dc000, 0xfff, 0xfff, 0xfff, 0xfff, 0x304809b8, 0x30848010, 0x0)
	/usr/lib/go/src/net/udpsock.go:118 +0x57
main.(*Proxy).udpListener(0x30460014, 0x30848010)
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/dnscrypt-proxy/proxy.go:138 +0x108
created by main.(*Proxy).udpListenerFromAddr
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/dnscrypt-proxy/proxy.go:160 +0xe2

goroutine 34 [chan receive]:
main.(*App).AppMain(0x30460000, 0x30460014)
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/dnscrypt-proxy/main.go:104 +0x3e
main.(*App).Start.func1(0x30460000, 0x30460014)
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/dnscrypt-proxy/main.go:93 +0x2a
created by main.(*App).Start
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/dnscrypt-proxy/main.go:92 +0xe8

goroutine 35 [select, 1 minutes, locked to thread]:
runtime.gopark(0x133ecb90, 0x0, 0x13274ec5, 0x6, 0x18, 0x1)
	/usr/lib/go/src/runtime/proc.go:291 +0x11b
runtime.selectgo(0x303767a0, 0x307b1bc0)
	/usr/lib/go/src/runtime/select.go:392 +0xf3b
runtime.ensureSigM.func1()
	/usr/lib/go/src/runtime/signal_unix.go:549 +0x1e8
runtime.goexit()
	/usr/lib/go/src/runtime/asm_386.s:1665 +0x1

goroutine 44 [sleep]:
time.Sleep(0x2a05f200, 0x1)
	/usr/lib/go/src/runtime/time.go:102 +0x17c
github.com/jedisct1/go-clocksmith.SleepWithGranularity(0xf8475800, 0xd, 0x2a05f200, 0x1)
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/src/github.com/jedisct1/go-clocksmith/clocksmith.go:19 +0xcf
github.com/jedisct1/go-clocksmith.Sleep(0xf8475800, 0xd)
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/src/github.com/jedisct1/go-clocksmith/clocksmith.go:33 +0x3a
main.(*Proxy).prefetcher.func1(0x304601ac, 0x30460014)
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/dnscrypt-proxy/proxy.go:129 +0x29d
created by main.(*Proxy).prefetcher
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/dnscrypt-proxy/proxy.go:115 +0x41

goroutine 45 [sleep]:
time.Sleep(0x2a05f200, 0x1)
	/usr/lib/go/src/runtime/time.go:102 +0x17c
github.com/jedisct1/go-clocksmith.SleepWithGranularity(0xc2e28000, 0xd18, 0x2a05f200, 0x1)
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/src/github.com/jedisct1/go-clocksmith/clocksmith.go:19 +0xcf
github.com/jedisct1/go-clocksmith.Sleep(0xc2e28000, 0xd18)
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/src/github.com/jedisct1/go-clocksmith/clocksmith.go:33 +0x3a
main.(*Proxy).StartProxy.func1(0x30460014)
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/dnscrypt-proxy/proxy.go:108 +0x24
created by main.(*Proxy).StartProxy
	/home/buildozer/aports/community/dnscrypt-proxy/src/dnscrypt-proxy-2.0.11/dnscrypt-proxy/proxy.go:102 +0x37b


I started up the dnscrypt-proxy server again and issued the following command:

>sudo /usr/bin/dnscrypt-proxy -resolve yahoo.com

This time the server failed with the message: Segmentation fault

thank you,

west suhanic 



