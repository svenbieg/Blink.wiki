<h2>Step by Step Guide</h2>

1.) <a href="https://github.com/svenbieg/Blink/archive/refs/heads/main.zip">Download</a> and build the project with Visual Studio<br />
<br />
<img src="https://github.com/user-attachments/assets/377e1879-1a82-40f0-b376-d5d0c7f7e2ed" width="500" /><br />
<br />
MSBuild installs the required tools.<br />

```
Build started at 5:31 PM...
1>------ Build started: Project: Blink, Configuration: Debug Rpi5 ------
1>
1>  Installing OpenOCD...
1>  Download von "https://github.com/raspberrypi/pico-setup-windows/releases/download/v1.5.1/openocd-x64-standalone.zip" (8.324.472 Byte).
1>  Installing Compiler...
1>  Downloading from "arm-gnu-toolchain-14.2.rel1-mingw-w64-i686-aarch64-none-elf.zip" (177,248,660 bytes).
1>  [1/51] aarch64-none-elf-gcc -o obj\Users.svenb.Desktop.Blink.Runtime.string.c.o C:\Users\svenb\Desktop\Blink\Runtime\string.c
1>  [2/51] aarch64-none-elf-gcc -o obj\Users.svenb.Desktop.Blink.Runtime.Rpi5.start.S.o C:\Users\svenb\Desktop\Blink\Runtime.Rpi5\start.S
...
1>  [49/51] aarch64-none-elf-ld -o Blink.elf --eh-frame-hdr --gc-sections -nostdlib --no-warn-rwx-segments
1>  [50/51] aarch64-none-elf-objcopy -O binary Blink.elf kernel_2712.img
1>  [51/51] cmd /c aarch64-none-elf-objdump -h Blink.elf > Blink.elf.txt
========== Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========
========== Build completed at 5:31 PM and took 26.357 seconds ==========
```
<br />

***

2.) On Raspberry Pi 5 You have to copy these <a href="https://github.com/user-attachments/files/20525254/SdCard.zip">files</a> to an empty SD-card<br />
<br />
<img src="https://github.com/user-attachments/assets/d6a96592-7131-46cd-b393-7d10fd25c553" width="400" /><br />
<br />

***

3.) Open the project-folder in Visual Studio Code and run the application<br />
<br />

<img src="https://github.com/user-attachments/assets/a77a59c5-1c2b-4f90-9372-4f6e1443d2e5" width="350" /><br />
<br />

***

4.) Send commands to the device in the serial monitor<br />
<br />

<img src="https://github.com/user-attachments/assets/845d91bd-35ac-44e8-ab78-bb5519945d99" width="600" /><br />
<br />