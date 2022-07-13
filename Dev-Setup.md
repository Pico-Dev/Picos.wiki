In order to develop for the OS you will need the following

OS:  
- A windows computer with WSL  
- or an Ubuntu based distro  

-----------------------------------------------------------------------------------------------------------------------------------

Windows native Software:
- build-essential (most recent version | install in WSL)
- mtools (4.0.18 found here: http://archive.ubuntu.com/ubuntu/pool/main/m/mtools/mtools_4.0.18-2ubuntu1_amd64.deb | install in WSL)
- QEMU (4.2.0 found here: https://qemu.weilnetz.de/w64/2020/qemu-w64-setup-20200201.exe)

-----------------------------------------------------------------------------------------------------------------------------------

Linux native Software:  
- build-essential (most recent version)
- mtools (4.0.18 found here: http://archive.ubuntu.com/ubuntu/pool/main/m/mtools/mtools_4.0.18-2ubuntu1_amd64.deb)
- QEMU (3.1 found here: http://ftp.de.debian.org/debian/pool/main/q/qemu/qemu_3.1+dfsg-8+deb10u8_amd64.deb)

-----------------------------------------------------------------------------------------------------------------------------------

Windows extra steps:
- Add QEMU to the system environment variables

-----------------------------------------------------------------------------------------------------------------------------------

Set up workspace:
- git clone https://github.com/Pico-Dev/picos
