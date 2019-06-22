# Samsung NX2000 Kernel Boot Log

Turning on, entering Wi-Fi mode and connecting to AP.

```
Booting Linux on physical CPU 0
Linux version 3.5.0+ (spandhare@sachinLaptop) (gcc version 4.4.1 (Sourcery G++ Lite 2010q1-202) ) #14 PREEMPT Tue Jul 8 12:35:03 KST 2014
CPU: ARMv7 Processor [412fc098] revision 8 (ARMv7), cr=10c53c7d
CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache
Machine: Samsung-DRIMeIV-NX2000
cma: dma_declare_contiguous(size 19000000, base c6800000, limit 00000000)
cma: CMA: reserved 400 MiB at c6800000
cma: dma_contiguous_reserve(limit e0000000)
cma: dma_contiguous_reserve: reserving 8 MiB for global area
cma: dma_declare_contiguous(size 800000, base 00000000, limit e0000000)
cma: CMA: reserved 8 MiB at df800000
Memory policy: ECC disabled, Data cache writeback
On node 0 totalpages: 131072
free_area_init_node: node 0, pgdat c0697550, node_mem_map c06c9000
  Normal zone: 1024 pages used for memmap
  Normal zone: 0 pages reserved
  Normal zone: 130048 pages, LIFO batch:31
L310 cache controller enabled
l2x0: 8 ways, CACHE_ID 0x4100fcc7, AUX_CTRL 0x40000001, Cache size: 65536 B
pcpu-alloc: s0 r0 d32768 u32768 alloc=1*32768
pcpu-alloc: [0] 0 
Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 130048
Kernel command line: root=ubi0!rootdir rootfstype=ubifs rootflags=bulk_read,no_chk_data_crc ubi.mtd=4 console=ttyAMA0,115200n8 mem=512M mtdparts=drime4-nand:128k(ipl),128k(pnlbl),128k(reserved0),10m(kernel),409600k(platform_img),20480k(reserved1),5m(rw_volume),10m(adj_volume),128k(reserved2),40m(snapshot_img),-(reserved3)
PID hash table entries: 2048 (order: 1, 8192 bytes)
Dentry cache hash table entries: 65536 (order: 6, 262144 bytes)
Inode-cache hash table entries: 32768 (order: 5, 131072 bytes)
Memory: 512MB = 512MB total
Memory: 94184k/94184k available, 430104k reserved, 0K highmem
Virtual kernel memory layout:
    vector  : 0xffff0000 - 0xffff1000   (   4 kB)
    fixmap  : 0xfff00000 - 0xfffe0000   ( 896 kB)
    vmalloc : 0xe0800000 - 0xff000000   ( 488 MB)
    lowmem  : 0xc0000000 - 0xe0000000   ( 512 MB)
    modules : 0xbf000000 - 0xc0000000   (  16 MB)
      .text : 0xc0008000 - 0xc06344e4   (6322 kB)
      .init : 0xc0635000 - 0xc0650488   ( 110 kB)
      .data : 0xc0652000 - 0xc0698660   ( 282 kB)
       .bss : 0xc0698684 - 0xc06c85ec   ( 192 kB)
SLUB: Genslabs=11, HWalign=64, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
NR_IRQS:320
VIC @f8250000: id 0x00041192, vendor 0x41
VIC @f8251000: id 0x00041192, vendor 0x41
VIC @f8252000: id 0x00041192, vendor 0x41
sched_clock: 16 bits at 1002kHz, resolution 997ns, wraps every 65ms
Console: colour dummy device 80x30
Calibrating delay loop... 1395.91 BogoMIPS (lpj=3489792)
pid_max: default: 4096 minimum: 301
Mount-cache hash table entries: 512
CPU: Testing write buffer coherency: ok
Setting up static identity map for 0xc03946f8 - 0xc0394750
devtmpfs: initialized
pinctrl core: initialized pinctrl subsystem
cma: cma_init_reserved_areas()
cma: cma_create_area(base 000c6800, count 19000)
cma: cma_create_area: returned c60320c0
cma: cma_create_area(base 000df800, count 800)
cma: cma_create_area: returned c6032100
NET: Registered protocol family 16
DMA: preallocated 256 KiB pool for atomic coherent allocations


>>>>>>>>>>>>>>>>>>>>>> NX2000 Board Version is PR1!

pinctrl core: add 48 pinmux maps
DRIMeIV Power Management


>>>>>>>>>>>>>>>>>>>>>> NX2000 Board Version is PR1!

drime4-pinmux drime4-pinmux: try to register 284 pins ...
drime4-pinmux drime4-pinmux: failed to lookup the default state
drime4-pinmux drime4-pinmux: initialized DRIME4 pinmux driver
Serial: AMBA PL011 UART driver
uart-pl011 uart0: could not get default pinstate
uart0: ttyAMA0 at MMIO 0x30040000 (irq = 48) is a PL011 rev3
console [ttyAMA0] enabled
bio: create slab <bio-0> at 0
input: d4-keys as /devices/virtual/input/input0
input: d4keys-polled as /devices/platform/d4keys-polled/input/input1
d4-i2c drime4-i2c.0: slave address 0x10
d4-i2c drime4-i2c.0: bus frequency set to 86 KHz
d4-i2c drime4-i2c.0: i2c-0: DRIME4 I2C adapter
d4-i2c drime4-i2c.1: slave address 0x10
d4-i2c drime4-i2c.1: bus frequency set to 86 KHz
d4-i2c drime4-i2c.1: i2c-1: DRIME4 I2C adapter
d4-i2c drime4-i2c.2: slave address 0x10
d4-i2c drime4-i2c.2: bus frequency set to 86 KHz
d4-i2c drime4-i2c.2: i2c-2: DRIME4 I2C adapter
d4-i2c drime4-i2c.3: slave address 0x10
d4-i2c drime4-i2c.3: bus frequency set to 86 KHz
d4-i2c drime4-i2c.3: i2c-3: DRIME4 I2C adapter
d4-i2c drime4-i2c.4: slave address 0x10
d4-i2c drime4-i2c.4: bus frequency set to 86 KHz
d4-i2c drime4-i2c.4: i2c-4: DRIME4 I2C adapter
d4-i2c drime4-i2c.6: slave address 0x10
d4-i2c drime4-i2c.6: bus frequency set to 86 KHz
d4-i2c drime4-i2c.6: i2c-6: DRIME4 I2C adapter
Linux video capture interface: v2.00
io scheduler cfq registered (default)
misc allegro: device registered as /dev/allegro
misc copal: device registered as /dev/copal
DRIME4 NAND Driver, (c) 2011 Samsung Electronics
drime4-nand drime4-nand: Tacls=1, 7ns Twrph0=4 30ns, Twrph1=2 15ns
drime4-nand drime4-nand: System booted from NAND
drime4-nand drime4-nand: NAND hardware ECC
ONFI param page 0 valid
ONFI flash detected
NAND device: Manufacturer ID: 0x2c, Chip ID: 0xdc (Micron MT29F4G08ABADAH4), page size: 2048, OOB size: 64
Scanning device for bad blocks
11 cmdlinepart partitions found on MTD device drime4-nand
Creating 11 MTD partitions on "drime4-nand":
0x000000000000-0x000000020000 : "ipl"
0x000000020000-0x000000040000 : "pnlbl"
0x000000040000-0x000000060000 : "reserved0"
0x000000060000-0x000000a60000 : "kernel"
0x000000a60000-0x000019a60000 : "platform_img"
0x000019a60000-0x00001ae60000 : "reserved1"
0x00001ae60000-0x00001b360000 : "rw_volume"
0x00001b360000-0x00001bd60000 : "adj_volume"
0x00001bd60000-0x00001bd80000 : "reserved2"
0x00001bd80000-0x00001e580000 : "snapshot_img"
0x00001e580000-0x000020000000 : "reserved3"
UBI: attaching mtd4 to ubi0
UBI DBG (pid 1): ubi_attach_mtd_dev: sizeof(struct ubi_ainf_peb) 48
UBI DBG (pid 1): ubi_attach_mtd_dev: sizeof(struct ubi_wl_entry) 20
UBI DBG (pid 1): io_init: min_io_size      2048
UBI DBG (pid 1): io_init: max_write_size   2048
UBI DBG (pid 1): io_init: hdrs_min_io_size 2048
UBI DBG (pid 1): io_init: ec_hdr_alsize    2048
UBI DBG (pid 1): io_init: vid_hdr_alsize   2048
UBI DBG (pid 1): io_init: vid_hdr_offset   2048
UBI DBG (pid 1): io_init: vid_hdr_aloffset 2048
UBI DBG (pid 1): io_init: vid_hdr_shift    0
UBI DBG (pid 1): io_init: leb_start        4096
UBI DBG (pid 1): io_init: max_erroneous    320
UBI: physical eraseblock size:   131072 bytes (128 KiB)
UBI: logical eraseblock size:    126976 bytes
UBI: smallest flash I/O unit:    2048
UBI: VID header offset:          2048 (aligned 2048)
UBI: data offset:                4096
UBI DBG (pid 1): scan_all: scanning is finished
UBI: max. sequence number:       0
UBI: volume 0 ("rootdir") re-sized from 2891 to 3164 LEBs
UBI: attached mtd4 to ubi0
UBI: MTD device name:            "platform_img"
UBI: MTD device size:            400 MiB
UBI: number of good PEBs:        3200
UBI: number of bad PEBs:         0
UBI: number of corrupted PEBs:   0
UBI: max. allowed volumes:       128
UBI: wear-leveling threshold:    4096
UBI: number of internal volumes: 1
UBI: number of user volumes:     1
UBI: available PEBs:             0
UBI: total number of reserved PEBs: 3200
UBI: number of PEBs reserved for bad PEB handling: 32
UBI: max/mean erase counter: 0/0
UBI: image sequence number:  2132578434
drime4-dwc3 drime4-dwc3:  drime4_ss_udc_probe 
 
UBI: background thread "ubi_bgt0d" started, PID 22
[drime4_ss_udc_probe]
 
drime4-dwc3 drime4-dwc3:  drime4_ss_udc_probe ENDDDD 
 
android init
[android_probe] pdata:c0668c88 
[android_probe] 1 
vid=0x4e8,pid=0x6877,ver=0x0,product_name=NX2000,manufacturer_name=SAMSUNG,serial=0123456789ABCDEF
usb_composite_probe
 composite_bind:  gadget->name NAME = drime4-dwc3+++  
android_bind
 gadget: bind pid=0x6877,vid=0x4e8,bcdDevice=0x400,serial=0123456789ABCDEF
 gadget: composite_bind: composite->name = android_usb ready
tsp: HW Revision:     0x02 
tsp: CORE Revision:   0x44 
tsp: CONFIG Revision: 0x03 
input: melfas-ts as /devices/virtual/input/input2
i2c-core: driver [melfas-ts] using legacy suspend method
i2c-core: driver [melfas-ts] using legacy resume method
d4_ipcm d4_ipcm: [DRIMe4 IPCM] device registered as /dev/d4_ipcm
d4_ipcm d4_ipcm: [DRIMe4 IPCM] probe/resume success.
[D4/BAYER]..PROBE SUCCESS..Registered as /dev/drime4_be
Registered led device: af
Registered led device: card
VFP support v0.3: implementor 41 architecture 3 part 30 variant 9 rev 4
[drm] Initialized drm 1.1.0 20060810
drime4_tv drime4_tv.0: probe start
i2c i2c-1: attached d4_ddc into i2c adapter successfully
[drm] Supports vblank timestamp caching Rev 1 (10.10.2010).
[drm] No driver support for vblank timestamp query.
fb0:  frame buffer device
drm: registered panic notifier
[drm] Initialized drime4 1.0.0 20110530 on minor 0
drime4-pinmux drime4-pinmux: pin MLCD_RESET_CON already requested by DRIME4*:7; cannot claim for DRIME4*:7
drime4-pinmux drime4-pinmux: pin-8 (DRIME4*:7) status -22
pinmux request gpio fail: 7
mlcd_1_ctrl_display_on
mlcd_1_ctrl_display_on
Register CMA nosave region
PM: Registered nosave memory: 00000000c6800000 - 00000000df300000
Register text nosave region
Advanced Linux Sound Architecture Driver Version 1.0.25.
Switching to clocksource drime4_clocksource_timer
NET: Registered protocol family 2
IP route cache hash table entries: 4096 (order: 2, 16384 bytes)
TCP established hash table entries: 16384 (order: 5, 131072 bytes)
TCP bind hash table entries: 16384 (order: 4, 65536 bytes)
TCP: Hash tables configured (established 16384 bind 16384)
TCP: reno registered
UDP hash table entries: 256 (order: 0, 4096 bytes)
UDP-Lite hash table entries: 256 (order: 0, 4096 bytes)
NET: Registered protocol family 1
adcdev adcdev.0: success register
msgmni has been set to 999
io scheduler noop registered
pwmdev: pwm_dev_probe() : id=2
pwmdev: pwm_dev_probe() : id=3
pwmdev: pwm_dev_probe() : id=4
pwmdev: pwm_dev_probe() : id=5
pwmdev: pwm_dev_probe() : id=7
pwmdev: pwm_dev_probe() : id=9
dma-pl330 dma-pl330.0: Loaded driver for PL330 DMAC-267056
dma-pl330 dma-pl330.0: 	DBUFF-32x4bytes Num_Chans-8 Num_Peri-32 Num_Events-32
dma-pl330 mdma-pl330.1: Loaded driver for PL330 DMAC-267056
dma-pl330 mdma-pl330.1: 	DBUFF-64x8bytes Num_Chans-8 Num_Peri-1 Num_Events-32
uart-pl011 uart0: no DMA platform data
brd: module loaded
loop: module loaded
i2c-core: driver [tsu6111a] using legacy suspend method
i2c-core: driver [tsu6111a] using legacy resume method
wm8994 3-001a: WM8994 revision D CUST_ID 00
hs_spidev hs_spidev.1
hs_spidev hs_spidev.2
hs_spidev hs_spidev.4
hs_spidev hs_spidev.5
f_mass_storage init
android_register_function usb_mass_storage
f_mtp samsung init
android_register_function mtp
SSSSSSSS 
android_usb gadget: func->name=usb_mass_storage
android_usb gadget: func->name=mtp
[mtp_function_bind_upper_config] 	line = [1391] 
Now re-config for PID : 0x1399
1st config:get_function->name=usb_mass_storage num_f(1)=1
mass_storage_bind_config
mass_storage_bind_config: f_common->nluns = 2
 fsg_bind 
mousedev: PS/2 mouse device common for all mice
r2051k02 add [15] data [0xa0]
r2051k02 0-0032: rtc core: registered r2051k02 as rtc0
i2c-core: driver [r2051k02] using legacy suspend method
i2c-core: driver [r2051k02] using legacy resume method
i2c /dev entries driver
jack jack: jack event CHGDET=usb_discont
allocator_init: started, device_name: allocator
d4-adc-battery d4-adc-battery: successfully loaded
Synopsys Designware Multimedia Card Interface Driver
dw_mmc_sdio dw_mmc_sdio.0: DW MMC controller at irq 40, 32 bit host data width, 128 deep fifo
dw_mmc_sdio dw_mmc_sdio.0: Version ID is 240a
dw_mmc_sdcard dw_mmc_sdcard.0: DW MMC controller at irq 39, 32 bit host data width, 128 deep fifo
jack jack: jack event CHGDET=mmc
jack jack: jack event CHGDET=mmc
dw_mmc_sdcard dw_mmc_sdcard.0: Version ID is 240a
zram: num_devices not specified. Using default: 1
zram: Creating 1 devices ...
jack jack: jack event CHGDET=mmc
logger: created 256K log 'log_main'
logger: created 256K log 'log_events'
logger: created 256K log 'log_radio'
logger: created 256K log 'log_system'
asoc: wm8994-aif1 <-> drime4-i2s.0 mapping ok
asoc: wm8994-aif2 <-> drime4-i2s-dummy mapping ok
asoc: wm8994-aif3 <-> drime4-i2s-dummy mapping ok
soc-audio soc-audio.2: Failed to register card
platform soc-audio.2: Driver soc-audio requests probe deferral
[Enter] drime4_alsa_hdmi_register
[Enter] drime4_alsa_hdmi_probe
[Leave] drime4_alsa_hdmi_probe
[Leave] drime4_alsa_hdmi_register
TCP: cubic registered
NET: Registered protocol family 17
d4_alsa_hdmi d4_alsa_hdmi: DRIMe4 ES HDMI Audio
[Enter] d4es_hdmi_snd_probe
asoc: lsi-hdmi-hifi <-> drime4-i2s.2 mapping ok
r2051k02 0-0032: setting system clock to 2014-07-15 11:20:50 UTC (1405423250)
ALSA device list:
  #0: wm8994
  #1: d4es-hdmi
UBIFS DBG (pid 39): ubifs_bg_thread: background thread "ubifs_bgt0_0" started, PID 39
UBIFS: mounted UBI device 0, volume 0, name "rootdir"
UBIFS: file system size:   400355328 bytes (390972 KiB, 381 MiB, 3153 LEBs)
UBIFS: journal size:       9023488 bytes (8812 KiB, 8 MiB, 72 LEBs)
UBIFS: media format:       w4/r0 (latest is w4/r0)
UBIFS: default compressor: lzo
UBIFS: reserved for root:  0 bytes (0 KiB)
UBIFS DBG (pid 1): mount_ubifs: compiled on:         Jul  8 2014 at 11:59:17
UBIFS DBG (pid 1): mount_ubifs: min. I/O unit size:  2048 bytes
UBIFS DBG (pid 1): mount_ubifs: max. write size:     2048 bytes
UBIFS DBG (pid 1): mount_ubifs: LEB size:            126976 bytes (124 KiB)
UBIFS DBG (pid 1): mount_ubifs: data journal heads:  1
UBIFS DBG (pid 1): mount_ubifs: UUID:                2F0C0D81-B89C-4FF5-913D-72302A726702
UBIFS DBG (pid 1): mount_ubifs: big_lpt              0
UBIFS DBG (pid 1): mount_ubifs: log LEBs:            5 (3 - 7)
UBIFS DBG (pid 1): mount_ubifs: LPT area LEBs:       2 (8 - 9)
UBIFS DBG (pid 1): mount_ubifs: orphan area LEBs:    1 (10 - 10)
UBIFS DBG (pid 1): mount_ubifs: main area LEBs:      3153 (11 - 3163)
UBIFS DBG (pid 1): mount_ubifs: index LEBs:          38
UBIFS DBG (pid 1): mount_ubifs: total index bytes:   4707352 (4597 KiB, 4 MiB)
UBIFS DBG (pid 1): mount_ubifs: key hash type:       0
UBIFS DBG (pid 1): mount_ubifs: tree fanout:         8
UBIFS DBG (pid 1): mount_ubifs: reserved GC LEB:     2532
UBIFS DBG (pid 1): mount_ubifs: first main LEB:      11
UBIFS DBG (pid 1): mount_ubifs: max. znode size      240
UBIFS DBG (pid 1): mount_ubifs: max. index node size 192
UBIFS DBG (pid 1): mount_ubifs: node sizes:          data 48, inode 160, dentry 56
UBIFS DBG (pid 1): mount_ubifs: node sizes:          trun 56, sb 4096, master 512
UBIFS DBG (pid 1): mount_ubifs: node sizes:          ref 64, cmt. start 32, orph 32
UBIFS DBG (pid 1): mount_ubifs: max. node sizes:     data 4144, inode 4256 dentry 312, idx 188
UBIFS DBG (pid 1): mount_ubifs: dead watermark:      2048
UBIFS DBG (pid 1): mount_ubifs: dark watermark:      6144
UBIFS DBG (pid 1): mount_ubifs: LEB overhead:        2656
UBIFS DBG (pid 1): mount_ubifs: max. dark space:     19372032 (18918 KiB, 18 MiB)
UBIFS DBG (pid 1): mount_ubifs: maximum bud bytes:   8388608 (8192 KiB, 8 MiB)
UBIFS DBG (pid 1): mount_ubifs: BG commit bud bytes: 6815744 (6656 KiB, 6 MiB)
UBIFS DBG (pid 1): mount_ubifs: current bud bytes    0 (0 KiB, 0 MiB)
UBIFS DBG (pid 1): mount_ubifs: max. seq. number:    214995
UBIFS DBG (pid 1): mount_ubifs: commit number:       0
VFS: Mounted root (ubifs filesystem) on device 0:11.
devtmpfs: mounted
Freeing init memory: 108K
jack jack: jack event CHGDET=mmc
jack jack: jack event CHGDET=mmc
UBI: attaching mtd6 to ubi1
UBI DBG (pid 46): ubi_attach_mtd_dev: sizeof(struct ubi_ainf_peb) 48
UBI DBG (pid 46): ubi_attach_mtd_dev: sizeof(struct ubi_wl_entry) 20
UBI DBG (pid 46): io_init: min_io_size      2048
UBI DBG (pid 46): io_init: max_write_size   2048
UBI DBG (pid 46): io_init: hdrs_min_io_size 2048
UBI DBG (pid 46): io_init: ec_hdr_alsize    2048
UBI DBG (pid 46): io_init: vid_hdr_alsize   2048
UBI DBG (pid 46): io_init: vid_hdr_offset   2048
UBI DBG (pid 46): io_init: vid_hdr_aloffset 2048
UBI DBG (pid 46): io_init: vid_hdr_shift    0
UBI DBG (pid 46): io_init: leb_start        4096
UBI DBG (pid 46): io_init: max_erroneous    16
UBI: physical eraseblock size:   131072 bytes (128 KiB)
UBI: logical eraseblock size:    126976 bytes
UBI: smallest flash I/O unit:    2048
UBI: VID header offset:          2048 (aligned 2048)
UBI: data offset:                4096
mmc_host mmc1: Bus speed (slot 0) = 13500000Hz (slot req 400000Hz, actual 397058HZ div = 17)
UBI DBG (pid 46): scan_all: scanning is finished
UBI: max. sequence number:       13
mmc_host mmc1: [1174:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v
UBI: attached mtd6 to ubi1
UBI: MTD device name:            "rw_volume"
UBI: MTD device size:            5 MiB
UBI: number of good PEBs:        40
UBI: number of bad PEBs:         0
UBI: number of corrupted PEBs:   0
UBI: max. allowed volumes:       128
UBI: wear-leveling threshold:    4096
UBI: number of internal volumes: 1
UBI: number of user volumes:     1
UBI: available PEBs:             0
UBI: total number of reserved PEBs: 40
UBI: number of PEBs reserved for bad PEB handling: 2
UBI: max/mean erase counter: 1/0
UBI: image sequence number:  1482783872
UBI: background thread "ubi_bgt1d" started, PID 47
normal card 0x3, 0x5344, SU08G, 0xe624
mmc_host mmc1: Bus speed (slot 0) = 50000000Hz (slot req 50000000Hz, actual 50000000HZ div = 0)
mmc1: new high speed SDHC card at address e624
mmcblk0: mmc1:e624 SU08G 7.40 GiB 
 mmcblk0: p1
UBIFS DBG (pid 52): ubifs_bg_thread: background thread "ubifs_bgt1_0" started, PID 52
UBIFS: mounted UBI device 1, volume 0, name "rw_volume"
UBIFS: file system size:   3047424 bytes (2976 KiB, 2 MiB, 24 LEBs)
UBIFS: journal size:       1015809 bytes (992 KiB, 0 MiB, 6 LEBs)
UBIFS: media format:       w4/r0 (latest is w4/r0)
UBIFS: default compressor: lzo
UBIFS: reserved for root:  143937 bytes (140 KiB)
UBIFS DBG (pid 51): mount_ubifs: compiled on:         Jul  8 2014 at 11:59:17
UBIFS DBG (pid 51): mount_ubifs: min. I/O unit size:  2048 bytes
UBIFS DBG (pid 51): mount_ubifs: max. write size:     2048 bytes
UBIFS DBG (pid 51): mount_ubifs: LEB size:            126976 bytes (124 KiB)
UBIFS DBG (pid 51): mount_ubifs: data journal heads:  1
UBIFS DBG (pid 51): mount_ubifs: UUID:                54458F25-FE9A-427A-AFE3-DEC8BB7FB4C6
UBIFS DBG (pid 51): mount_ubifs: big_lpt              0
UBIFS DBG (pid 51): mount_ubifs: log LEBs:            3 (3 - 5)
UBIFS DBG (pid 51): mount_ubifs: LPT area LEBs:       2 (6 - 7)
UBIFS DBG (pid 51): mount_ubifs: orphan area LEBs:    2 (8 - 9)
UBIFS DBG (pid 51): mount_ubifs: main area LEBs:      24 (10 - 33)
UBIFS DBG (pid 51): mount_ubifs: index LEBs:          1
UBIFS DBG (pid 51): mount_ubifs: total index bytes:   496 (0 KiB, 0 MiB)
UBIFS DBG (pid 51): mount_ubifs: key hash type:       0
UBIFS DBG (pid 51): mount_ubifs: tree fanout:         8
UBIFS DBG (pid 51): mount_ubifs: reserved GC LEB:     12
UBIFS DBG (pid 51): mount_ubifs: first main LEB:      10
UBIFS DBG (pid 51): mount_ubifs: max. znode size      240
UBIFS DBG (pid 51): mount_ubifs: max. index node size 192
UBIFS DBG (pid 51): mount_ubifs: node sizes:          data 48, inode 160, dentry 56
UBIFS DBG (pid 51): mount_ubifs: node sizes:          trun 56, sb 4096, master 512
UBIFS DBG (pid 51): mount_ubifs: node sizes:          ref 64, cmt. start 32, orph 32
UBIFS DBG (pid 51): mount_ubifs: max. node sizes:     data 4144, inode 4256 dentry 312, idx 188
UBIFS DBG (pid 51): mount_ubifs: dead watermark:      2048
UBIFS DBG (pid 51): mount_ubifs: dark watermark:      6144
UBIFS DBG (pid 51): mount_ubifs: LEB overhead:        2656
UBIFS DBG (pid 51): mount_ubifs: max. dark space:     147456 (144 KiB, 0 MiB)
UBIFS DBG (pid 51): mount_ubifs: maximum bud bytes:   634881 (620 KiB, 0 MiB)
UBIFS DBG (pid 51): mount_ubifs: BG commit bud bytes: 507905 (496 KiB, 0 MiB)
UBIFS DBG (pid 51): mount_ubifs: current bud bytes    110592 (108 KiB, 0 MiB)
UBIFS DBG (pid 51): mount_ubifs: max. seq. number:    132
UBIFS DBG (pid 51): mount_ubifs: commit number:       3
mlcd_1_ctrl_display_on
UBI: attaching mtd7 to ubi2
UBI DBG (pid 54): ubi_attach_mtd_dev: sizeof(struct ubi_ainf_peb) 48
UBI DBG (pid 54): ubi_attach_mtd_dev: sizeof(struct ubi_wl_entry) 20
UBI DBG (pid 54): io_init: min_io_size      2048
UBI DBG (pid 54): io_init: max_write_size   2048
UBI DBG (pid 54): io_init: hdrs_min_io_size 2048
UBI DBG (pid 54): io_init: ec_hdr_alsize    2048
UBI DBG (pid 54): io_init: vid_hdr_alsize   2048
UBI DBG (pid 54): io_init: vid_hdr_offset   2048
UBI DBG (pid 54): io_init: vid_hdr_aloffset 2048
UBI DBG (pid 54): io_init: vid_hdr_shift    0
UBI DBG (pid 54): io_init: leb_start        4096
UBI DBG (pid 54): io_init: max_erroneous    16
UBI: physical eraseblock size:   131072 bytes (128 KiB)
UBI: logical eraseblock size:    126976 bytes
UBI: smallest flash I/O unit:    2048
UBI: VID header offset:          2048 (aligned 2048)
UBI: data offset:                4096
UBI DBG (pid 54): scan_all: scanning is finished
UBI: max. sequence number:       568
UBI: attached mtd7 to ubi2
UBI: MTD device name:            "adj_volume"
UBI: MTD device size:            10 MiB
UBI: number of good PEBs:        80
UBI: number of bad PEBs:         0
UBI: number of corrupted PEBs:   0
UBI: max. allowed volumes:       128
UBI: wear-leveling threshold:    4096
UBI: number of internal volumes: 1
UBI: number of user volumes:     1
UBI: available PEBs:             0
UBI: total number of reserved PEBs: 80
UBI: number of PEBs reserved for bad PEB handling: 2
UBI: max/mean erase counter: 12/6
UBI: image sequence number:  1815398370
UBI: background thread "ubi_bgt2d" started, PID 55
UBIFS DBG (pid 59): ubifs_bg_thread: background thread "ubifs_bgt2_0" started, PID 59
UBIFS: mounted UBI device 2, volume 0, name "adj_volume"
UBIFS: file system size:   8126464 bytes (7936 KiB, 7 MiB, 64 LEBs)
UBIFS: journal size:       1015809 bytes (992 KiB, 0 MiB, 6 LEBs)
UBIFS: media format:       w4/r0 (latest is w4/r0)
UBIFS: default compressor: lzo
UBIFS: reserved for root:  383832 bytes (374 KiB)
UBIFS DBG (pid 58): mount_ubifs: compiled on:         Jul  8 2014 at 11:59:17
UBIFS DBG (pid 58): mount_ubifs: min. I/O unit size:  2048 bytes
UBIFS DBG (pid 58): mount_ubifs: max. write size:     2048 bytes
UBIFS DBG (pid 58): mount_ubifs: LEB size:            126976 bytes (124 KiB)
UBIFS DBG (pid 58): mount_ubifs: data journal heads:  1
UBIFS DBG (pid 58): mount_ubifs: UUID:                4E9A724E-C1AA-4BBE-8728-52A84971EFFE
UBIFS DBG (pid 58): mount_ubifs: big_lpt              0
UBIFS DBG (pid 58): mount_ubifs: log LEBs:            3 (3 - 5)
UBIFS DBG (pid 58): mount_ubifs: LPT area LEBs:       2 (6 - 7)
UBIFS DBG (pid 58): mount_ubifs: orphan area LEBs:    2 (8 - 9)
UBIFS DBG (pid 58): mount_ubifs: main area LEBs:      64 (10 - 73)
UBIFS DBG (pid 58): mount_ubifs: index LEBs:          2
UBIFS DBG (pid 58): mount_ubifs: total index bytes:   35944 (35 KiB, 0 MiB)
UBIFS DBG (pid 58): mount_ubifs: key hash type:       0
UBIFS DBG (pid 58): mount_ubifs: tree fanout:         8
UBIFS DBG (pid 58): mount_ubifs: reserved GC LEB:     36
UBIFS DBG (pid 58): mount_ubifs: first main LEB:      10
UBIFS DBG (pid 58): mount_ubifs: max. znode size      240
UBIFS DBG (pid 58): mount_ubifs: max. index node size 192
UBIFS DBG (pid 58): mount_ubifs: node sizes:          data 48, inode 160, dentry 56
UBIFS DBG (pid 58): mount_ubifs: node sizes:          trun 56, sb 4096, master 512
UBIFS DBG (pid 58): mount_ubifs: node sizes:          ref 64, cmt. start 32, orph 32
UBIFS DBG (pid 58): mount_ubifs: max. node sizes:     data 4144, inode 4256 dentry 312, idx 188
UBIFS DBG (pid 58): mount_ubifs: dead watermark:      2048
UBIFS DBG (pid 58): mount_ubifs: dark watermark:      6144
UBIFS DBG (pid 58): mount_ubifs: LEB overhead:        2656
UBIFS DBG (pid 58): mount_ubifs: max. dark space:     393216 (384 KiB, 0 MiB)
UBIFS DBG (pid 58): mount_ubifs: maximum bud bytes:   634881 (620 KiB, 0 MiB)
UBIFS DBG (pid 58): mount_ubifs: BG commit bud bytes: 507905 (496 KiB, 0 MiB)
UBIFS DBG (pid 58): mount_ubifs: current bud bytes    47104 (46 KiB, 0 MiB)
UBIFS DBG (pid 58): mount_ubifs: max. seq. number:    118604
UBIFS DBG (pid 58): mount_ubifs: commit number:       120
Adding 30716k swap on /dev/zram0.  Priority:-1 extents:1 across:30716k SS
Adding 40956k swap on /dev/mtdblock9.  Priority:-2 extents:1 across:40956k SS
UBIFS DBG (pid 59): ubifs_bg_thread: background thread "ubifs_bgt2_0" stops
UBIFS DBG (pid 39): ubifs_bg_thread: background thread "ubifs_bgt0_0" stops
[dp lcd] stride value = 0
d4_uservirt_to_phys: invalid userspace address.
UBIFS: un-mount UBI device 1, volume 0
UBIFS DBG (pid 52): ubifs_bg_thread: background thread "ubifs_bgt1_0" stops
UBI DBG (pid 321): ubi_detach_mtd_dev: detaching mtd6 from ubi1
UBI: mtd6 is detached from ubi1
PM: Syncing filesystems ... done.
Freezing user space processes ... (elapsed 0.01 seconds) done.
PM: Shrinking memory...  
...(6497 pages freed)
...(4177 pages freed)
...(1500 pages freed)
...(575 pages freed)
...(193 pages freed)
...(85 pages freed)
...(32 pages freed)
...(0 pages freed)
PM: Shrinking memory is done...  
PM: Total 13059 pages freed
PM: Freed 52236 kbytes in 0.58 seconds (90.06 MB/s)
total = 7679, inuse = 2818
total = 10239, inuse = 0
PM: Preallocating image memory... done (allocated 15506 pages)
PM: Allocated 62024 kbytes in 0.06 seconds (1033.73 MB/s)
Freezing remaining freezable tasks ... (elapsed 0.01 seconds) done.
Suspending console(s) (use no_console_suspend to debug)
time 11:21
alarm 11:20
android_suspend
drime4-dwc3 drime4-dwc3: udc suspend 0 
PMU not responding (!ack)
#####[D4/BE] drime4_bayer_suspend
Trying to free nonexistent resource <0000000050080000-0000000050080fff>
Trying to free nonexistent resource <0000000050081000-0000000050081fff>
Trying to free nonexistent resource <0000000050082000-0000000050082fff>
Trying to free nonexistent resource <0000000050083000-0000000050083fff>
Trying to free nonexistent resource <0000000050084000-0000000050084fff>
Trying to free nonexistent resource <0000000050085000-0000000050085fff>
Trying to free nonexistent resource <0000000050086000-0000000050086fff>
Trying to free nonexistent resource <0000000050087000-0000000050087fff>
d4_ipcm d4_ipcm: [DRIMe4 IPCM] remove/suspend success.


 [ mipi suspend start ]

d4_mipi d4_mipi: mipi_release_iomap ret : 0


 [ mipi suspend end ]

mmc1: card e624 removed
PM: freeze of devices complete after 53.238 msecs
PM: late freeze of devices complete after 0.401 msecs
PM: noirq freeze of devices complete after 0.489 msecs
suspend_one_vic: suspending vic at f8250000
suspend_one_vic: suspending vic at f8251000
suspend_one_vic: suspending vic at f8252000
start save_processor_state
start __save_processor_state
end __save_processor_state
end save_processor_state
PM: Creating hibernation image:
PM: Need to copy 15449 pages
PM: Error 1 creating hibernation image
start restore_processor_state
start __restore_processor_state
end __restore_processor_state
end restore_processor_state
resume_one_vic: resuming vic at f8252000
resume_one_vic: resuming vic at f8251000
resume_one_vic: resuming vic at f8250000
PM: noirq recover of devices complete after 0.492 msecs
d4-i2c drime4-i2c.3: i2c_drime4_irq_nextbyte: called in STATE_STOP
d4-i2c drime4-i2c.3: i2c_drime4_irq_nextbyte: called in STATE_STOP
tsp: melfas_ts_get_data,641: i2c read fail[-5] 
PM: early recover of devices complete after 0.326 msecs
d4-i2c drime4-i2c.0: slave address 0x10
d4-i2c drime4-i2c.0: bus frequency set to 86 KHz
d4-i2c drime4-i2c.1: slave address 0x10
d4-i2c drime4-i2c.1: bus frequency set to 86 KHz
d4-i2c drime4-i2c.2: slave address 0x10
d4-i2c drime4-i2c.2: bus frequency set to 86 KHz
d4-i2c drime4-i2c.3: slave address 0x10
d4-i2c drime4-i2c.3: bus frequency set to 86 KHz
d4-i2c drime4-i2c.4: slave address 0x10
d4-i2c drime4-i2c.4: bus frequency set to 86 KHz
d4-i2c drime4-i2c.6: slave address 0x10
d4-i2c drime4-i2c.6: bus frequency set to 86 KHz
pwm resueme:0
pwm resueme:1
pwm resueme:2
pwm resueme:3
pwm resueme:4
pwm resueme:5
pwm resueme:6
pwm resueme:7
pwm resueme:9
pwm resueme:13
jack jack: jack event CHGDET=mmc
drime4-nand drime4-nand: Tacls=1, 7ns Twrph0=4 30ns, Twrph1=2 15ns


 [ mipi resume start ]



 [ mipi resume end ]

d4_ipcm d4_ipcm: [DRIMe4 IPCM] device registered as /dev/d4_ipcm
d4_ipcm d4_ipcm: [DRIMe4 IPCM] probe/resume success.


 [ jpeg resume start ]

d4_jpeg d4_jpeg: probe success.


 [ jpeg resume end ]

[D4/BAYER]..PROBE SUCCESS..Registered as /dev/drime4_be
d4_srp d4_srp: device registered as /dev/d4_srp 
drime4-pinmux drime4-pinmux: pin MLCD_RESET_CON already requested by DRIME4*:7; cannot claim for DRIME4*:7
drime4-pinmux drime4-pinmux: pin-8 (DRIME4*:7) status -22
pinmux request gpio fail: 7
drime4-dwc3 drime4-dwc3: udc resume -973033336 
drime4_ss_udc_clk_ctrl() 00 dev->clk->state = 1, dev->clk->refcnt = 1, clk_ctrl = 1
drime4_ss_udc_clk_ctrl() 00 dev->clk->state = 1, dev->clk->refcnt = 1, clk_ctrl = 2
drime4_ss_udc_clk_ctrl() 99 dev->clk->state = 2, dev->clk->refcnt = 0, clk_ctrl = 2
android_resume
android_usb gadget: Same usb mode. Usb mode is not changed
r2051k02 add [15] data [0xa0]
not surport
PM: recover of devices complete after 15.051 msecs
Restarting tasks ... done.
jack jack: jack event CHGDET=mmc
UBI: attaching mtd6 to ubi1
UBI DBG (pid 267): ubi_attach_mtd_dev: sizeof(struct ubi_ainf_peb) 48
UBI DBG (pid 267): ubi_attach_mtd_dev: sizeof(struct ubi_wl_entry) 20
UBI DBG (pid 267): io_init: min_io_size      2048
UBI DBG (pid 267): io_init: max_write_size   2048
UBI DBG (pid 267): io_init: hdrs_min_io_size 2048
UBI DBG (pid 267): io_init: ec_hdr_alsize    2048
UBI DBG (pid 267): io_init: vid_hdr_alsize   2048
UBI DBG (pid 267): io_init: vid_hdr_offset   2048
UBI DBG (pid 267): io_init: vid_hdr_aloffset 2048
UBI DBG (pid 267): io_init: vid_hdr_shift    0
UBI DBG (pid 267): io_init: leb_start        4096
UBI DBG (pid 267): io_init: max_erroneous    16
UBI: physical eraseblock size:   131072 bytes (128 KiB)
UBI: logical eraseblock size:    126976 bytes
UBI: smallest flash I/O unit:    2048
UBI: VID header offset:          2048 (aligned 2048)
UBI: data offset:                4096
mmc_host mmc0: [1174:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v
UBI DBG (pid 267): scan_all: scanning is finished
UBI: max. sequence number:       6048
UBI: attached mtd6 to ubi1
UBI: MTD device name:            "rw_volume"
UBI: MTD device size:            5 MiB
UBI: number of good PEBs:        40
UBI: number of bad PEBs:         0
UBI: number of corrupted PEBs:   0
UBI: max. allowed volumes:       128
UBI: wear-leveling threshold:    4096
UBI: number of internal volumes: 1
UBI: number of user volumes:     1
UBI: available PEBs:             0
UBI: total number of reserved PEBs: 40
UBI: number of PEBs reserved for bad PEB handling: 2
UBI: max/mean erase counter: 328/150
UBI: image sequence number:  1482783872
UBI: background thread "ubi_bgt1d" started, PID 324
mmc_host mmc0: Bus speed (slot 0) = 50000000Hz (slot req 400000Hz, actual 396825HZ div = 63)
UBIFS DBG (pid 325): ubifs_bg_thread: background thread "ubifs_bgt1_0" started, PID 325
UBIFS: recovery needed
mmc_host mmc0: [1174:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v
mmc_host mmc0: Bus speed (slot 0) = 50000000Hz (slot req 300000Hz, actual 297619HZ div = 84)
UBIFS: recovery completed
UBIFS: mounted UBI device 1, volume 0, name "rw_volume"
UBIFS: file system size:   3047424 bytes (2976 KiB, 2 MiB, 24 LEBs)
UBIFS: journal size:       1015809 bytes (992 KiB, 0 MiB, 6 LEBs)
UBIFS: media format:       w4/r0 (latest is w4/r0)
UBIFS: default compressor: lzo
UBIFS: reserved for root:  143937 bytes (140 KiB)
UBIFS DBG (pid 267): mount_ubifs: compiled on:         Jul  8 2014 at 11:59:17
UBIFS DBG (pid 267): mount_ubifs: min. I/O unit size:  2048 bytes
UBIFS DBG (pid 267): mount_ubifs: max. write size:     2048 bytes
UBIFS DBG (pid 267): mount_ubifs: LEB size:            126976 bytes (124 KiB)
UBIFS DBG (pid 267): mount_ubifs: data journal heads:  1
UBIFS DBG (pid 267): mount_ubifs: UUID:                54458F25-FE9A-427A-AFE3-DEC8BB7FB4C6
UBIFS DBG (pid 267): mount_ubifs: big_lpt              0
UBIFS DBG (pid 267): mount_ubifs: log LEBs:            3 (3 - 5)
UBIFS DBG (pid 267): mount_ubifs: LPT area LEBs:       2 (6 - 7)
UBIFS DBG (pid 267): mount_ubifs: orphan area LEBs:    2 (8 - 9)
UBIFS DBG (pid 267): mount_ubifs: main area LEBs:      24 (10 - 33)
UBIFS DBG (pid 267): mount_ubifs: index LEBs:          4
UBIFS DBG (pid 267): mount_ubifs: total index bytes:   42536 (41 KiB, 0 MiB)
UBIFS DBG (pid 267): mount_ubifs: key hash type:       0
UBIFS DBG (pid 267): mount_ubifs: tree fanout:         8
UBIFS DBG (pid 267): mount_ubifs: reserved GC LEB:     33
UBIFS DBG (pid 267): mount_ubifs: first main LEB:      10
UBIFS DBG (pid 267): mount_ubifs: max. znode size      240
UBIFS DBG (pid 267): mount_ubifs: max. index node size 192
UBIFS DBG (pid 267): mount_ubifs: node sizes:          data 48, inode 160, dentry 56
UBIFS DBG (pid 267): mount_ubifs: node sizes:          trun 56, sb 4096, master 512
UBIFS DBG (pid 267): mount_ubifs: node sizes:          ref 64, cmt. start 32, orph 32
UBIFS DBG (pid 267): mount_ubifs: max. node sizes:     data 4144, inode 4256 dentry 312, idx 188
UBIFS DBG (pid 267): mount_ubifs: dead watermark:      2048
UBIFS DBG (pid 267): mount_ubifs: dark watermark:      6144
UBIFS DBG (pid 267): mount_ubifs: LEB overhead:        2656
UBIFS DBG (pid 267): mount_ubifs: max. dark space:     147456 (144 KiB, 0 MiB)
UBIFS DBG (pid 267): mount_ubifs: maximum bud bytes:   634881 (620 KiB, 0 MiB)
UBIFS DBG (pid 267): mount_ubifs: BG commit bud bytes: 507905 (496 KiB, 0 MiB)
UBIFS DBG (pid 267): mount_ubifs: current bud bytes    129024 (126 KiB, 0 MiB)
UBIFS DBG (pid 267): mount_ubifs: max. seq. number:    92165
UBIFS DBG (pid 267): mount_ubifs: commit number:       3954
disable watchdog
mmc_host mmc0: [1174:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v
mlcd_1_ctrl_display_on
get r2051k02_rtc reset 0
mmc_host mmc0: Bus speed (slot 0) = 50000000Hz (slot req 200000Hz, actual 200000HZ div = 125)
mmc_host mmc0: [1174:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v
mmc_host mmc0: Bus speed (slot 0) = 50000000Hz (slot req 100000Hz, actual 100000HZ div = 250)
keymask_status [0] 
jack jack: jack event CHGDET=mmc
jack jack: jack event CHGDET=mmc
mmc_host mmc1: [1174:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v
mmc_host mmc1: Bus speed (slot 0) = 13500000Hz (slot req 400000Hz, actual 397058HZ div = 17)
mmc_host mmc1: [1174:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v
pos x = 422, y = 226, w = 32, h = 32 
mmc_host mmc1: [1198:dw_mci_start_signal_voltage_switch()] current voltage : 1.8v
normal card 0x1b, 0x534d, EB1QT, 0x1
mmc1: new ultra high speed SDR104 SDHC card at address 0001
mmcblk0: mmc1:0001 EB1QT 29.8 GiB 
mmc_host mmc1: Bus speed (slot 0) = 162000000Hz (slot req 162000000Hz, actual 162000000HZ div = 0)
 mmcblk0: p1
 mmcblk0: p1
FAT_cache_get: buf_bh is null 
buf_cache_get: buf_bh is null 
buf_cache_get: buf_bh is null 
buf_cache_get: buf_bh is null 
buf_cache_get: buf_bh is null 
buf_cache_get: buf_bh is null 
buf_cache_get: buf_bh is null 
FAT_cache_get: buf_bh is null 
buf_cache_get: buf_bh is null 
FAT_cache_get: buf_bh is null 
buf_cache_get: buf_bh is null 
FAT_cache_get: buf_bh is null 
buf_cache_get: buf_bh is null 
buf_cache_get: buf_bh is null 
buf_cache_get: buf_bh is null 
buf_cache_get: buf_bh is null 
buf_cache_get: buf_bh is null 
buf_cache_get: buf_bh is null 
buf_cache_get: buf_bh is null 
buf_cache_get: buf_bh is null 
FAT_cache_get: buf_bh is null 
FAT_cache_get: buf_bh is null 
FAT_cache_get: buf_bh is null 
FAT_cache_get: buf_bh is null 
FAT_cache_get: buf_bh is null 
keyboard: can't emulate rawmode for keycode 177
keyboard: can't emulate rawmode for keycode 177
keyboard: can't emulate rawmode for keycode 177
keyboard: can't emulate rawmode for keycode 177
pos x = 422, y = 226, w = 32, h = 32 
FAT_cache_get: buf_bh is null 
FAT_cache_get: buf_bh is null 
FAT_cache_get: buf_bh is null 
launchpad_prelo (373): /proc/373/oom_adj is deprecated, please use /proc/373/oom_score_adj instead.
cfg80211: Calling CRDA to update world regulatory domain
cfg80211: World regulatory domain updated:
cfg80211:     (start_freq - end_freq @ bandwidth), (max_antenna_gain, max_eirp)
cfg80211:     (2402000 KHz - 2472000 KHz @ 40000 KHz), (300 mBi, 2000 mBm)
cfg80211:     (2457000 KHz - 2482000 KHz @ 20000 KHz), (300 mBi, 2000 mBm)
cfg80211:     (2474000 KHz - 2494000 KHz @ 20000 KHz), (300 mBi, 2000 mBm)
cfg80211:     (5140000 KHz - 5360000 KHz @ 40000 KHz), (N/A, 3000 mBm)
cfg80211:     (5460000 KHz - 5860000 KHz @ 40000 KHz), (N/A, 3000 mBm)
cfg80211: Calling CRDA for country: RU
cfg80211: Regulatory domain changed to country: RU
cfg80211:     (start_freq - end_freq @ bandwidth), (max_antenna_gain, max_eirp)
cfg80211:     (2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A, 2000 mBm)
cfg80211:     (5170000 KHz - 5250000 KHz @ 20000 KHz), (N/A, 2000 mBm)
cfg80211:     (5250000 KHz - 5330000 KHz @ 20000 KHz), (N/A, 2000 mBm)
cfg80211:     (5650000 KHz - 5710000 KHz @ 20000 KHz), (N/A, 2000 mBm)
cfg80211:     (5735000 KHz - 5815000 KHz @ 20000 KHz), (N/A, 2000 mBm)
ath6kl: [1751:ath6kl_sdio_init_drime4()] Enter
ath6kl: [1701:ath6kl_pm_probe()] 
ath6kl: [1657:wlan_setup_power()] on
sdhci_s3c_force_presence_change : Enter
ath6kl: [1687:wlan_setup_power()] exit
mmc_host mmc0: [1174:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v
mmc_host mmc0: Bus speed (slot 0) = 50000000Hz (slot req 400000Hz, actual 396825HZ div = 63)
mmc0: queuing unknown CIS tuple 0x01 (3 bytes)
mmc0: queuing unknown CIS tuple 0x1a (5 bytes)
mmc0: queuing unknown CIS tuple 0x1b (8 bytes)
mmc0: queuing unknown CIS tuple 0x14 (0 bytes)
mmc_host mmc0: Bus speed (slot 0) = 50000000Hz (slot req 50000000Hz, actual 50000000HZ div = 0)
mmc0: queuing unknown CIS tuple 0x80 (1 bytes)
mmc0: queuing unknown CIS tuple 0x81 (1 bytes)
mmc0: queuing unknown CIS tuple 0x82 (1 bytes)
mmc0: new high speed SDIO card at address 0001
ath6kl: [1483:ath6kl_sdio_probe()] sdio probe
ath6kl: [833:ath6kl_sdio_config()] sdio config
ath6kl: [1901:ath6kl_core_init()] core init
ath6kl: ath6kl_readwrite_file: file /mnt/mmc/bdata.bin filp_open error (file might not be existed)
ath6kl: [786:ath6kl_fetch_board_file()] boarddata filename is ath6k/AR6003/hw2.1.1/bdata-nx2000.bin
ath6kl: ath6kl_mangle_mac_address: Read Mac Address on /data/misc/wifi/mac.info - 18
cfg80211: Updating information on frequency 2412 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 2417 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 2422 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 2427 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 2432 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 2437 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 2442 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 2447 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 2452 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 2457 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 2462 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 2467 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 2472 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Disabling freq 2484 MHz
cfg80211: Disabling freq 5170 MHz
cfg80211: Updating information on frequency 5180 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5170000 KHz - 5250000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 5190 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5170000 KHz - 5250000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 5200 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5170000 KHz - 5250000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 5210 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5170000 KHz - 5250000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 5220 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5170000 KHz - 5250000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 5230 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5170000 KHz - 5250000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 5240 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5170000 KHz - 5250000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 5260 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5250000 KHz - 5330000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 5280 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5250000 KHz - 5330000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 5300 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5250000 KHz - 5330000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 5320 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5250000 KHz - 5330000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Disabling freq 5500 MHz
cfg80211: Disabling freq 5520 MHz
cfg80211: Disabling freq 5540 MHz
cfg80211: Disabling freq 5560 MHz
cfg80211: Disabling freq 5580 MHz
cfg80211: Disabling freq 5600 MHz
cfg80211: Disabling freq 5620 MHz
cfg80211: Disabling freq 5640 MHz
cfg80211: Updating information on frequency 5660 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5650000 KHz - 5710000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 5680 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5650000 KHz - 5710000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 5700 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5650000 KHz - 5710000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 5745 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5735000 KHz - 5815000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 5765 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5735000 KHz - 5815000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 5785 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5735000 KHz - 5815000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Updating information on frequency 5805 MHz for a 20 MHz width channel with regulatory rule:
cfg80211: 5735000 KHz - 5815000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
cfg80211: Disabling freq 5825 MHz
cfg80211: Disabling freq 5920 MHz
cfg80211: Disabling freq 5940 MHz
cfg80211: Disabling freq 5960 MHz
cfg80211: Disabling freq 5980 MHz
cfg80211: Disabling freq 6000 MHz
cfg80211: Disabling freq 6020 MHz
cfg80211: Disabling freq 6040 MHz
cfg80211: Disabling freq 6060 MHz
cfg80211: Disabling freq 6080 MHz
ath6kl: [1379:init_netdev()] ETH_HLEN-{14} + sizeof(struct ath6kl_llc_snap_hdr)-{8} + sizeof(struct wmi_data_hdr)-{6} + HTC_HDR_LENGTH-{6} + WMI_MAX_TX_META_SZ-{12} + ATH6KL_HTC_ALIGN_BYTES-{4} = 52
ath6kl: temporary war to avoid sdio crc error
ath6kl: [48:ath6kl_set_reg_dmn()] reg domain: 0x8283
ath6kl: [3758:ath6kl_wmi_control_rx()] WMI_READY_EVENTID
ath6kl: [596:ath6kl_ready_event()] mac addr = aa:bb:cc:dd:ee:ff
ath6kl: ar6003 hw 2.1.1 sdio fw 3.2.0.30021 api 3
ath6kl: [1564:ath6kl_sdio_probe()] wmi is ready
ath6kl: [3790:ath6kl_wmi_control_rx()] WMI_REGDOMAIN_EVENTID
ath6kl: [959:ath6kl_wmi_regdomain_event()] Country alpha2 being used: RU
cfg80211: Calling CRDA for country: RU
ath6kl: [1128:ath6kl_open()] Enter
ath6kl: [1134:ath6kl_open()] wmi is ready
keymask_status [0] 
keymask_status [0] 
keymask_status [0] 
keymask_status [0] 
keymask_status [0] 
keymask_status [0] 
keymask_status [0] 
buf_cache_get: buf_bh is null 
buf_cache_get: buf_bh is null  
```