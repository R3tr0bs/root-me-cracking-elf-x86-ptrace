# 🕵️‍♂️ root-me-cracking-elf-x86-ptrace: A Totally Serious Research Log

## 🛠️ Essential Hacker Starter Pack

1. 🕵️‍♂️ **Ghidra & IDA**  
   _Because staring at hex dumps builds character. Also, who needs eyesight anyway?_

2. 🖥️ **Virtual Machine (Kali Linux)**  
   _Because running exploits on your main OS is for people who like living dangerously. Kali also makes me feel like a script kiddie, but in a cool way._

3. 🛰️ **MobaXterm**  
   _How else am I supposed to SSH into my VM and pretend I'm in a Hollywood hacking montage?_

4. 🎧 **Playlist**  
   _Working without music is a crime. Here’s my soundtrack for breaking stuff:_  
   [My Hacking Playlist](https://music.youtube.com/playlist?list=PLsaTaTh7fDWEq_JMpTKHqwNzmM3tDFQFy&si=RsgwNSH1G1gUVFfa)

5. ⚡ **XL / Blue / RedBull / Monster / [Insert Caffeinated Potion Here]**  
   _Because sleep is for the weak and segfaults are for the caffeinated._

---
> _“Give me caffeine, a disassembler, and a playlist, and I shall move the world.”_

---

# 📓 Research Log

## Day 1: The Ritual

Like any good reverse engineer, I started by running the binary. Because, you know, sometimes the flag just falls out if you shake it hard enough.

```
└─$ ./ch3.bin
############################################################
##        Bienvennue dans ce challenge de cracking        ##
############################################################

Password : 12345

Wrong password.
```

No luck. The binary is stubborn. Time to put on my detective hat (and dark terminal theme).

---

## Day 2: The Hex Stare

I found the password check code at `0x08048498` and the string at `0x080484E7`. There are four checks—one for each character. So, the password is probably four characters. Or maybe it’s just trolling me.

Plan: Set breakpoints, poke around, and hope for the best.

```bash
gdb ./ch3.bin
b *0x080484A3
commands
p (char)$al
p (char)$dl
c
end
b *0x0080484B2
commands
p (char)$al
p (char)$dl
c
end
b *0x0080484BF
commands
p (char)$al
p (char)$dl
c
end
b *0x080484CE
commands
p (char)$al
p (char)$dl
c
end
```

---

## Day 3: The Plot Twist

I ran the program in GDB and… plot twist! The binary detected my debugger and rage-quit.

```bash
(gdb) r
Starting program: /home/bash/Desktop/ptrace/ch3.bin
Debugger detecté ... Exit
[Inferior 1 (process 223771) exited with code 01]
```

Classic. The challenge is called "ptrace" for a reason.

---

## Day 4: The Bypass

Time to outsmart the anti-debugger. I found the ptrace call:

```
.text:08048410 call    ptrace
.text:08048418 test    eax, eax
.text:0804841A jns     short loc_8048436
```

Patch? Sure. But why patch when you can just judo-throw the control flow in GDB?

Add this to the GDB script:

```bash
b *0x0804841A
commands
j *0x08048436
c
end
```

Now, my GDB script is a masterpiece:

```bash
b *0x080484A3
commands
p (char)$al
p (char)$dl
c
end
b *0x0080484B2
commands
p (char)$al
p (char)$dl
c
end
b *0x0080484BF
commands
p (char)$al
p (char)$dl
c
end
b *0x080484CE
commands
p (char)$al
p (char)$dl
c
end
b *0x0804841A
commands
j *0x08048436
c
end
```

Save as `cracker.gdb` and run:

```bash
└─$ gdb -x cracker.gdb ch3.bin
```

---

## Day 5: The Victory Lap

Let’s brute-force our way to glory, one character at a time:
```bash
(gdb) r
Starting program: /home/bash/Desktop/ptrace/ch3.bin

Breakpoint 5, 0x0804841a in main ()
############################################################
##        Bienvennue dans ce challenge de cracking        ##
############################################################

Password : 1234

Breakpoint 1, 0x080484a3 in main ()
$1 = 101 'e'
$2 = 49 '1'

Wrong password.

[Inferior 1 (process 230013) exited normally]
(gdb) r
Starting program: /home/bash/Desktop/ptrace/ch3.bin

Breakpoint 5, 0x0804841a in main ()
############################################################
##        Bienvennue dans ce challenge de cracking        ##
############################################################

Password : e234

Breakpoint 1, 0x080484a3 in main ()
$3 = 101 'e'
$4 = 101 'e'

Breakpoint 2, 0x080484b2 in main ()
$5 = 97 'a'
$6 = 50 '2'

Wrong password.

[Inferior 1 (process 230025) exited normally]
(gdb) r
Starting program: /home/bash/Desktop/ptrace/ch3.bin

Breakpoint 5, 0x0804841a in main ()
############################################################
##        Bienvennue dans ce challenge de cracking        ##
############################################################

Password : ea34

Breakpoint 1, 0x080484a3 in main ()
$7 = 101 'e'
$8 = 101 'e'

Breakpoint 2, 0x080484b2 in main ()
$9 = 97 'a'
$10 = 97 'a'

Breakpoint 3, 0x080484bf in main ()
$11 = 115 's'
$12 = 51 '3'

Wrong password.

[Inferior 1 (process 230032) exited normally]
(gdb) r
Starting program: /home/bash/Desktop/ptrace/ch3.bin

Breakpoint 5, 0x0804841a in main ()
############################################################
##        Bienvennue dans ce challenge de cracking        ##
############################################################

Password : eas4

Breakpoint 1, 0x080484a3 in main ()
$13 = 101 'e'
$14 = 101 'e'

Breakpoint 2, 0x080484b2 in main ()
$15 = 97 'a'
$16 = 97 'a'

Breakpoint 3, 0x080484bf in main ()
$17 = 115 's'
$18 = 115 's'

Breakpoint 4, 0x080484ce in main ()
$19 = 121 'y'
$20 = 52 '4'

Wrong password.

[Inferior 1 (process 230042) exited normally]
(gdb) r
Starting program: /home/bash/Desktop/ptrace/ch3.bin

Breakpoint 5, 0x0804841a in main ()
############################################################
##        Bienvennue dans ce challenge de cracking        ##
############################################################

Password : easy

Breakpoint 1, 0x080484a3 in main ()
$21 = 101 'e'
$22 = 101 'e'

Breakpoint 2, 0x080484b2 in main ()
$23 = 97 'a'
$24 = 97 'a'

Breakpoint 3, 0x080484bf in main ()
$25 = 115 's'
$26 = 115 's'

Breakpoint 4, 0x080484ce in main ()
$27 = 121 'y'
$28 = 121 'y'

Good password !!!

[Inferior 1 (process 230055) exited normally]
(gdb)
```
---

## 🎉 Conclusion

yessss we got the password:  
**easy** 😎  
let's gooooooooo 🚀

---
_This research log was brought to you by too much caffeine, questionable life choices, and the letter 'e'._