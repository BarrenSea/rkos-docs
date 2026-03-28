启动流程
=========

x86_64 启动流程
-----------------------

传统BIOS
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

当x86_64 处理器加电后, 会进入实模式(16位模式)。 在这个过程中 BIOS会检查硬件 并在磁盘的第一个扇区(512字节)加载bootloader。

在QEMU中 qemu接管了BIOS, 并加载了bootloader。


UEFI
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


.. toctree::
   :maxdepth: 1

   linker
   long_mode



相关源代码: 

- 链接脚本: :ref:`link <https://github.com/barrensea/rkos/blob/master/crates/rkos-arch/src/x86/link.ld>`
- 汇编代码: :ref:`head_64 <https://github.com/barrensea/rkos/blob/master/crates/rkos-arch/src/x86/head_64.S>`

相关文档: 

- Long Mode: https://wiki.osdev.org/Entering_Long_Mode
- Set Long Mode: https://wiki.osdev.org/Setting_up_Long_Mode
- Real Mode: https://wiki.osdev.org/Real_Mode
- Protected Mode: https://wiki.osdev.org/Protected_Mode
- Linker Scripts: https://wiki.osdev.org/Linker_Scripts
- bootloader: https://wiki.osdev.org/Bootloader
- GDT: https://wiki.osdev.org/Global_Descriptor_Table
