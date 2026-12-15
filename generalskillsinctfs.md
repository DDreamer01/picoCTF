# General Skills in CTF's

## I

### Let's Warm Up

**If I told you a word started with 0x70 in hexadecimal, what would it start with in ASCII?**

0x70 equals 112 in decimal, which represents the lowercase letter p in ASCII (0b01110000)

**ans:** `academy{p}`

### convertme.py

**Run the Python script and convert the given number from decimal to binary to get the flag.**

```console
python3 convertme.py
If 50 is in decimal base, what is it in binary base?
Answer: 110010
That is correct! Here's your flag: academy{4ll_y0ur_b4535_5dbc7d96}
```

**ans:** `academy{4ll_y0ur_b4535_5dbc7d96}`

## II

### Nice Netcat

**There is a nice program that you can talk to by using this command in a shell:**
**$ nc chatelaine.cylabacademy.net 22252, but it doesn't speak English...**

```console
nc chatelaine.cylabacademy.net 22252
97
99
97
100
101
109
121
123
103
48
48
100
95
107
49
116
116
121
33
95
110
49
99
51
95
107
49
116
116
121
33
95
55
99
50
55
56
125
10
```

Convert the numbers to ASCII

**ans:** `academy{g00d_k1tty!_n1c3_k1tty!_7c278}`

### Magikarp Ground Mission

**Do you know how to move between directories and read files in the shell? Start the container, ssh to it, and then ls once connected to begin.**
**Login via ssh as ctf-player with the password, 466664da on the host xebec.cylabacademy.net and port 45361.**

```console
ssh ctf-player@xebec.cylabacademy.net -p 45361
The authenticity of host '[xebec.cylabacademy.net]:45361 ([77.113.98.131]:45361)' can't be established.
ED25519 key fingerprint is: SHA256:nalfXhowfu1stSyT0M4F6ZC1kzwfaCJibpzyUyiqt/U
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '[xebec.cylabacademy.net]:45361' (ED25519) to the list of known hosts.
ctf-player@xebec.cylabacademy.net's password:

ctf-player@academy-chall$ ls
1of3.flag.txt  instructions-to-2of3.txt
ctf-player@academy-chall$ cat 1of3.flag.txt
academy{xxsh_
ctf-player@academy-chall$ cat instructions-to-2of3.txt
Next, go to the root of all things, more succinctly `/`
ctf-player@academy-chall$ cd / && ls
2of3.flag.txt  challenge  home			   lib.usr-is-merged  mnt   root  srv	usr
bin	      dev	 instructions-to-3of3.txt  lib64	      opt   run   sys	var
boot	      etc	 lib			   media	      proc  sbin  tmp
ctf-player@academy-chall$ cat 2of3.flag.txt
0ut_0f_//4t3r_
ctf-player@academy-chall$ cat instructions-to-3of3.txt
Lastly, ctf-player, go home... more succinctly `~`
ctf-player@academy-chall$ cd ~ && ls
3of3.flag.txt  drop-in
ctf-player@academy-chall$ cat 3of3.flag.txt
27ab9c0f}ctf-player@academy-chall$
```

**ans:** `academy{xxsh_0ut_0f_//4t3r_27ab9c0f}`

### First Find

**Unzip this archive and find the file named 'uber-secret.txt'**

```console
cd ~/Downloads
❯ unzip files.zip
Archive:  files.zip
   creating: files/
   creating: files/satisfactory_books/
   creating: files/satisfactory_books/more_books/
  inflating: files/satisfactory_books/more_books/37121.txt.utf-8
  inflating: files/satisfactory_books/23765.txt.utf-8
  inflating: files/satisfactory_books/16021.txt.utf-8
  inflating: files/13771.txt.utf-8
   creating: files/adequate_books/
   creating: files/adequate_books/more_books/
   creating: files/adequate_books/more_books/.secret/
   creating: files/adequate_books/more_books/.secret/deeper_secrets/
   creating: files/adequate_books/more_books/.secret/deeper_secrets/deepest_secrets/
 extracting: files/adequate_books/more_books/.secret/deeper_secrets/deepest_secrets/uber-secret.txt
  inflating: files/adequate_books/more_books/1023.txt.utf-8
  inflating: files/adequate_books/46804-0.txt
  inflating: files/adequate_books/44578.txt.utf-8
   creating: files/acceptable_books/
   creating: files/acceptable_books/more_books/
  inflating: files/acceptable_books/more_books/40723.txt.utf-8
  inflating: files/acceptable_books/17880.txt.utf-8
  inflating: files/acceptable_books/17879.txt.utf-8
  inflating: files/14789.txt.utf-8
❯ cd files
❯ ls
13771.txt.utf-8  14789.txt.utf-8  acceptable_books  adequate_books  satisfactory_books
❯ tree
.
├── 13771.txt.utf-8
├── 14789.txt.utf-8
├── acceptable_books
│   ├── 17879.txt.utf-8
│   ├── 17880.txt.utf-8
│   └── more_books
│       └── 40723.txt.utf-8
├── adequate_books
│   ├── 44578.txt.utf-8
│   ├── 46804-0.txt
│   └── more_books
│       └── 1023.txt.utf-8
└── satisfactory_books
    ├── 16021.txt.utf-8
    ├── 23765.txt.utf-8
    └── more_books
        └── 37121.txt.utf-8

7 directories, 11 files
❯ find . -name uber-secret.txt -type f
./adequate_books/more_books/.secret/deeper_secrets/deepest_secrets/uber-secret.txt
❯ cat ./adequate_books/more_books/.secret/deeper_secrets/deepest_secrets/uber-secret.txt
academy{f1nd_15_f457_ab443fd1}
```

## Problem Set 3

### Static ain't always noise

**Can you look at the data in this binary? The bash script might help!**
**static, ltdis.sh**

```console
cat static
@@@@�((uu   $$�-�=�=���-�=�=�8880hhhDDS�td8880P�tdD D D 44Q�tdR�td�-�=�=HH/lib64/ld-linux-x86-64.so.2 GNU���GNUc=���%Zȕ��S�!�S�}eGNU��e�mH d s "puts__libc_start_main__cxa_finalizelibc.so.6GLIBC_2.2.5GLIBC_2.34_ITM_deregisterTMCloneTable__gmon_start___ITM_registerTMCloneTable'ui	1���=�@�?�?�?�?�?�?��H�H��/H��t��H���5�/�%�/@��h�����f����%�/fD���%v/fD��1�I��^H��H���PTE1�1�H�=��S/�f.�H�=�/H��/H9�tH�6/H��t	�����H�=y/H�5r/H)�H��H��?H��H�H��tH�/H����fD�����=5/u+UH�=�.H��t
/]������w�����UH��H��H��������]���H�H��Oh hai! Wait what? A flag? Yes, it's around here somewhere!;0����d�����
         �������L����zR�����&D$4p��� FJ
U                                      �?9*3$"\h���t`����A���E�C
@'
h�����o���
�
 �?�	������o ���o���o���o�=@academy{d15a5m_t34s3r_165a669b}GCC: (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13 I @):@@AhG@T @p H@M`&�@@�I�@@� � @ �"�=�D ��?�
                                       Scrt1.o__abi_tagcrtstuff.cderegister_tm_clones__do_global_dtors_auxcompleted.0__do_global_dtors_aux_fini_array_entryframe_dummy__frame_dummy_init_array_entrystatic.c__FRAME_END___DYNAMIC__GNU_EH_FRAME_HDR_GLOBAL_OFFSET_TABLE___libc_start_main@GLIBC_2.34_ITM_deregisterTMCloneTableputs@GLIBC_2.2.5_edata_fini__data_start__gmon_start____dso_handle_IO_stdin_used_end__bss_startmain__TMC_END___ITM_registerTMCloneTableflag__cxa_finalize@GLIBC_2.2.5_init.symtab.strtab.shstrtab.interp.note.gnu.property.note.gnu.build-id.note.ABI-tag.gnu.hash.dynsym.dynstr.gnu.version.gnu.version_r.rela.dyn.rela.plt.init.plt.got.plt.sec.text.fini.rodata.eh_frame_hdr.eh_frame.init_array.fini_array.dynamic.data.bss.comment#886hh$I�� W���o��a
�  �D D 4�x x ������=�-��?�@0@                       ��i���q���o~���o  �PP���   �@@�PP�``�hh
                              @@@0@0-p0x�3��5%                                                       ❯ cat ltdis.sh
#!/bin/bash



echo "Attempting disassembly of $1 ..."


#This usage of "objdump" disassembles all (-D) of the first file given by
#invoker, but only prints out the ".text" section (-j .text) (only section
#that matters in almost any compiled program...

objdump -Dj .text $1 > $1.ltdis.x86_64.txt


#Check that $1.ltdis.x86_64.txt is non-empty
#Continue if it is, otherwise print error and eject

if [ -s "$1.ltdis.x86_64.txt" ]
then
	echo "Disassembly successful! Available at: $1.ltdis.x86_64.txt"

	echo "Ripping strings from binary with file offsets..."
	strings -a -t x $1 > $1.ltdis.strings.txt
	echo "Any strings found in $1 have been written to $1.ltdis.strings.txt with file offset"



else
	echo "Disassembly failed!"
	echo "Usage: ltdis.sh <program-file>"
	echo "Bye!"
fi

chmod +x ltdis.sh
❯ ./ltdis.sh static
Attempting disassembly of static ...
Disassembly successful! Available at: static.ltdis.x86_64.txt
Ripping strings from binary with file offsets...
Any strings found in static have been written to static.ltdis.strings.txt with file offset
❯ cat static.ltdis.x86_64.txt

static:     file format elf64-x86-64


Disassembly of section .text:

0000000000001060 <_start>:
    1060:	f3 0f 1e fa          	endbr64
    1064:	31 ed                	xor    %ebp,%ebp
    1066:	49 89 d1             	mov    %rdx,%r9
    1069:	5e                   	pop    %rsi
    106a:	48 89 e2             	mov    %rsp,%rdx
    106d:	48 83 e4 f0          	and    $0xfffffffffffffff0,%rsp
    1071:	50                   	push   %rax
    1072:	54                   	push   %rsp
    1073:	45 31 c0             	xor    %r8d,%r8d
    1076:	31 c9                	xor    %ecx,%ecx
    1078:	48 8d 3d ca 00 00 00 	lea    0xca(%rip),%rdi        # 1149 <main>
    107f:	ff 15 53 2f 00 00    	call   *0x2f53(%rip)        # 3fd8 <__libc_start_main@GLIBC_2.34>
    1085:	f4                   	hlt
    1086:	66 2e 0f 1f 84 00 00 	cs nopw 0x0(%rax,%rax,1)
    108d:	00 00 00

0000000000001090 <deregister_tm_clones>:
    1090:	48 8d 3d a9 2f 00 00 	lea    0x2fa9(%rip),%rdi        # 4040 <__TMC_END__>
    1097:	48 8d 05 a2 2f 00 00 	lea    0x2fa2(%rip),%rax        # 4040 <__TMC_END__>
    109e:	48 39 f8             	cmp    %rdi,%rax
    10a1:	74 15                	je     10b8 <deregister_tm_clones+0x28>
    10a3:	48 8b 05 36 2f 00 00 	mov    0x2f36(%rip),%rax        # 3fe0 <_ITM_deregisterTMCloneTable@Base>
    10aa:	48 85 c0             	test   %rax,%rax
    10ad:	74 09                	je     10b8 <deregister_tm_clones+0x28>
    10af:	ff e0                	jmp    *%rax
    10b1:	0f 1f 80 00 00 00 00 	nopl   0x0(%rax)
    10b8:	c3                   	ret
    10b9:	0f 1f 80 00 00 00 00 	nopl   0x0(%rax)

00000000000010c0 <register_tm_clones>:
    10c0:	48 8d 3d 79 2f 00 00 	lea    0x2f79(%rip),%rdi        # 4040 <__TMC_END__>
    10c7:	48 8d 35 72 2f 00 00 	lea    0x2f72(%rip),%rsi        # 4040 <__TMC_END__>
    10ce:	48 29 fe             	sub    %rdi,%rsi
    10d1:	48 89 f0             	mov    %rsi,%rax
    10d4:	48 c1 ee 3f          	shr    $0x3f,%rsi
    10d8:	48 c1 f8 03          	sar    $0x3,%rax
    10dc:	48 01 c6             	add    %rax,%rsi
    10df:	48 d1 fe             	sar    $1,%rsi
    10e2:	74 14                	je     10f8 <register_tm_clones+0x38>
    10e4:	48 8b 05 05 2f 00 00 	mov    0x2f05(%rip),%rax        # 3ff0 <_ITM_registerTMCloneTable@Base>
    10eb:	48 85 c0             	test   %rax,%rax
    10ee:	74 08                	je     10f8 <register_tm_clones+0x38>
    10f0:	ff e0                	jmp    *%rax
    10f2:	66 0f 1f 44 00 00    	nopw   0x0(%rax,%rax,1)
    10f8:	c3                   	ret
    10f9:	0f 1f 80 00 00 00 00 	nopl   0x0(%rax)

0000000000001100 <__do_global_dtors_aux>:
    1100:	f3 0f 1e fa          	endbr64
    1104:	80 3d 35 2f 00 00 00 	cmpb   $0x0,0x2f35(%rip)        # 4040 <__TMC_END__>
    110b:	75 2b                	jne    1138 <__do_global_dtors_aux+0x38>
    110d:	55                   	push   %rbp
    110e:	48 83 3d e2 2e 00 00 	cmpq   $0x0,0x2ee2(%rip)        # 3ff8 <__cxa_finalize@GLIBC_2.2.5>
    1115:	00
    1116:	48 89 e5             	mov    %rsp,%rbp
    1119:	74 0c                	je     1127 <__do_global_dtors_aux+0x27>
    111b:	48 8b 3d e6 2e 00 00 	mov    0x2ee6(%rip),%rdi        # 4008 <__dso_handle>
    1122:	e8 19 ff ff ff       	call   1040 <__cxa_finalize@plt>
    1127:	e8 64 ff ff ff       	call   1090 <deregister_tm_clones>
    112c:	c6 05 0d 2f 00 00 01 	movb   $0x1,0x2f0d(%rip)        # 4040 <__TMC_END__>
    1133:	5d                   	pop    %rbp
    1134:	c3                   	ret
    1135:	0f 1f 00             	nopl   (%rax)
    1138:	c3                   	ret
    1139:	0f 1f 80 00 00 00 00 	nopl   0x0(%rax)

0000000000001140 <frame_dummy>:
    1140:	f3 0f 1e fa          	endbr64
    1144:	e9 77 ff ff ff       	jmp    10c0 <register_tm_clones>

0000000000001149 <main>:
    1149:	f3 0f 1e fa          	endbr64
    114d:	55                   	push   %rbp
    114e:	48 89 e5             	mov    %rsp,%rbp
    1151:	48 8d 05 b0 0e 00 00 	lea    0xeb0(%rip),%rax        # 2008 <_IO_stdin_used+0x8>
    1158:	48 89 c7             	mov    %rax,%rdi
    115b:	e8 f0 fe ff ff       	call   1050 <puts@plt>
    1160:	b8 00 00 00 00       	mov    $0x0,%eax
    1165:	5d                   	pop    %rbp
    1166:	c3                   	ret
❯ cat static | strings
/lib64/ld-linux-x86-64.so.2
puts
__libc_start_main
__cxa_finalize
libc.so.6
GLIBC_2.2.5
GLIBC_2.34
_ITM_deregisterTMCloneTable
__gmon_start__
_ITM_registerTMCloneTable
PTE1
u+UH
Oh hai! Wait what? A flag? Yes, it's around here somewhere!
9*3$"
academy{d15a5m_t34s3r_165a669b}
GCC: (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0
```

**ans:** `academy{d15a5m_t34s3r_165a669b}`

### Plumbing

**Sometimes you need to handle process data outside of a file. Can you find a way to keep the output from this program and search for the flag?**
**Connect to xebec.cylabacademy.net 37570.**

```console
nc xebec.cylabacademy.net 37570 | grep academy
academy{digital_plumb3r_e4bf72ba}
```

**ans:** `academy{digital_plumb3r_e4bf72ba}`
