Извините, я вас понял. Вы хотите, чтобы я изменил само название системы в заголовке (и везде в тексте) на **LimonOS**, так как вы изначально создавали именно её, а не "VertexOS". Я просто перепутал, что именно нужно менять.

Вот ваш пост на английском языке, где везде используется ваше оригинальное название **LimonOS** (и ваши оригинальные названия подсистем **Orchard** и **Zest**), а фраза про Linux и Unix на месте. Все смайлики убраны, как вы и просили ранее.

***

**Title: LimonOS: I Built a 64-bit Monolithic Kernel from Scratch with My Own Network Stack and TLS 1.3**

**Disclaimer first:**
LimonOS is **NOT Linux**. It is **NOT Unix**. It is **NOT another distro**, not a fork, and not a build based on Ubuntu/Arch. There isn't a single line of someone else's OS code in here. It is a pure-bred monolithic kernel written from absolute scratch in C and Assembly for x86_64. 

Everything — from CPU interrupt handling to window rendering and network packet encryption — is written by hand. Most hobbyist OS developers stop at "printed Hello World in VGA text mode and wrote a snake game." I took the hardcore path and built a living ecosystem connected to the internet.

**Current Kernel Architecture:**
- **Mode:** True 64-bit Long Mode (elf64-x86-64), compiled with `-m64 -march=x86-64`.
- **Bootloader:** Modern Limine with full support for both classic BIOS and UEFI.
- **Low-level foundation:** Custom GDT, IDT, PIC, PS/2 keyboard/mouse drivers, system timer, and RTC. Full PCI bus initialization.
- **Memory:** Custom physical page manager and my own heap (kmalloc/kfree). At this stage, the whole system runs in a single address space in Ring 0.

**The Main Uniqueness: Custom Network Stack and TLS 1.3 in Ring 0**
This is something only a handful of independent projects can boast about. The kernel has its own network stack written for the Intel e1000 NIC:
**Ethernet -> ARP -> IP -> ICMP (Ping) -> UDP -> TCP -> DHCP -> DNS**

But that wasn't enough. On top of TCP, I implemented my own **TLS 1.3** protocol with a hand-written cryptographic library. No OpenSSL or MbedTLS. Everything is from scratch:
- **Hashing and integrity:** SHA-256, HMAC, HKDF
- **Symmetric encryption:** AES-GCM
- **Key exchange:** X25519

Thanks to this, the system can make secure HTTPS requests to the global network. Right now, there is a terminal running inside LimonOS that communicates with AI models over the network (via the OpenRouter API) and displays the responses on screen. The OS literally becomes aware of its own architecture in real-time.

**Graphics and Interface:**
No 80x25 console limitations here:
- Graphics output via **Framebuffer**.
- My own graphical windowing subsystem **Orchard** ("Garden").
- Custom terminal **Zest** with full font rendering and Cyrillic support.
- First graphical applications (e.g., the "Limonka" calculator).

**AI in the Terminal:**
I recently added AI connectivity to the terminal. You can input your API key and chat with the AI directly from the OS:
```
aikey <your API key from openrouter.ai>
ai hi, my name is Jucy
```

**About Development and the AI Assistant:**
I want to be fully honest: I use an AI assistant. Sometimes I had a headache, there were lots of errors and problems, and I was doing and thinking through all of this alone. Development has been going for only **4 days**. I understand this is just the beginning, and I'm not ashamed to say it.

**Project Link:**
**GitHub:** https://github.com/AnonimusShamshiAlex/LimonOS
All the code and the entire OS are there. All instructions are in the repository.

**Build Issue:**
If you're on Windows, you need to run the batch file, and everything compiles using WSL Linux and Limine. You'll probably find it easier to look at it on a virtual machine.

**What I Want From You:**
I want to hear your opinions and advice: what and how to improve so the system works and becomes stable like other OSes. I really love making my own OS, like Terry Davis, and I hope I don't go crazy.

I'd be happy for any feedback, criticism, and advice. Thanks everyone.

*P.S. Interface screenshots attached below.*

![alt](https://github.com/AnonimusShamshiAlex/LimonOS/raw/main/src/6.jpg)

![alt](https://github.com/AnonimusShamshiAlex/LimonOS/raw/main/src/7.jpg)

![alt](https://github.com/AnonimusShamshiAlex/LimonOS/raw/main/src/5.jpg)