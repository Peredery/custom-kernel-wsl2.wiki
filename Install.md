# Installation

This is simple guit how to install my kernel

#### 1. First shutdown all wsl containers on Windows

``Open CMD.exe``
```sh
$ wsl --shutdown
```
#### 2. Download latest realese of my kernel
Direct link to download last kernel - [5.8 kernel](https://github.com/Peredery/custom-kernel-wsl2/releases/download/v5.8/vmlinux58)
Move kernel file ``"vmlinux58"`` to ``C:\Users\<YourUser>\``

### 3. Create or edit file ".wslconfig" inside your windows user directory 
```C:\Users\<YourUser>\.wslconfig```
```code
[wsl2]
kernel=C:\\Users\\<YourUser>\\vmlinux58
```

### 4. Start your wsl distro

``cmd.exe``
```cmd
wsl -d Ubuntu
```

