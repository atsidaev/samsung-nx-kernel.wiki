# Samsung NX300 Kernel Boot Log

Turning on, entering Wi-Fi mode and connecting to AP.

```
[    0.000000] Booting Linux on physical CPU 0
[    0.000000] Linux version 3.5.0+ (youngrae0.cho@SWDA7604) (gcc version 4.4.1 (Sourcery G++ Lite 2010q1-202) ) #1 PREEMPT Mon Dec 8 17:01:49 KST 2014
[    0.000000] CPU: ARMv7 Processor [412fc098] revision 8 (ARMv7), cr=10c53c7d
[    0.000000] CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache
[    0.000000] Machine: Samsung-DRIMeIV-NX300
[    0.000000] cma: dma_declare_contiguous(size 19000000, base c6800000, limit 00000000)
[    0.000000] cma: CMA: reserved 400 MiB at c6800000
[    0.000000] cma: dma_contiguous_reserve(limit e0000000)
[    0.000000] cma: dma_contiguous_reserve: reserving 8 MiB for global area
[    0.000000] cma: dma_declare_contiguous(size 800000, base 00000000, limit e0000000)
[    0.000000] cma: CMA: reserved 8 MiB at df800000
[    0.000000] Memory policy: ECC disabled, Data cache writeback
[    0.000000] On node 0 totalpages: 131072
[    0.000000] free_area_init_node: node 0, pgdat c0697140, node_mem_map c06c7000
[    0.000000]   Normal zone: 1024 pages used for memmap
[    0.000000]   Normal zone: 0 pages reserved
[    0.000000]   Normal zone: 130048 pages, LIFO batch:31
[    0.000000] L310 cache controller enabled
[    0.000000] l2x0: 8 ways, CACHE_ID 0x4100fcc7, AUX_CTRL 0x40000001, Cache size: 65536 B
[    0.000000] pcpu-alloc: s0 r0 d32768 u32768 alloc=1*32768
[    0.000000] pcpu-alloc: [0] 0
[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 130048
[    0.000000] Kernel command line: root=ubi0!rootdir rootfstype=ubifs rootflags=bulk_read,no_chk_data_crc ubi.mtd=4 console=ttyAMA0,115200n8 mem=512M no_console_suspend mtdparts=drime4-nand:128k(ipl),128k(pnlbl),128k(reserved0),10m(kernel),409600k(platform_img),20480k(reserved1),5m(rw_volume),10m(adj_volume),128k(reserved2),40m(snapshot_img),-(reserved3)
[    0.000000] PID hash table entries: 2048 (order: 1, 8192 bytes)
[    0.000000] Dentry cache hash table entries: 65536 (order: 6, 262144 bytes)
[    0.000000] Inode-cache hash table entries: 32768 (order: 5, 131072 bytes)
[    0.000000] Memory: 512MB = 512MB total
[    0.000000] Memory: 94192k/94192k available, 430096k reserved, 0K highmem
[    0.000000] Virtual kernel memory layout:
[    0.000000]     vector  : 0xffff0000 - 0xffff1000   (   4 kB)
[    0.000000]     fixmap  : 0xfff00000 - 0xfffe0000   ( 896 kB)
[    0.000000]     vmalloc : 0xe0800000 - 0xff000000   ( 488 MB)
[    0.000000]     lowmem  : 0xc0000000 - 0xe0000000   ( 512 MB)
[    0.000000]     modules : 0xbf000000 - 0xc0000000   (  16 MB)
[    0.000000]       .text : 0xc0008000 - 0xc0635680   (6326 kB)
[    0.000000]       .init : 0xc0636000 - 0xc065153c   ( 110 kB)
[    0.000000]       .data : 0xc0652000 - 0xc0698260   ( 281 kB)
[    0.000000]        .bss : 0xc0698284 - 0xc06c68ac   ( 186 kB)
[    0.000000] SLUB: Genslabs=11, HWalign=64, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
[    0.000000] NR_IRQS:320
[    0.000000] VIC @f8250000: id 0x00041192, vendor 0x41
[    0.000000] VIC @f8251000: id 0x00041192, vendor 0x41
[    0.000000] VIC @f8252000: id 0x00041192, vendor 0x41
[    0.000000] sched_clock: 16 bits at 1002kHz, resolution 997ns, wraps every 65ms
[    0.000000] Console: colour dummy device 80x30
[    0.000105] Calibrating delay loop... 1395.91 BogoMIPS (lpj=3489792)
[    0.025059] pid_max: default: 4096 minimum: 301
[    0.025219] Mount-cache hash table entries: 512
[    0.025677] CPU: Testing write buffer coherency: ok
[    0.025859] Setting up static identity map for 0xc0395910 - 0xc0395968
[    0.026485] devtmpfs: initialized
[    0.027457] pinctrl core: initialized pinctrl subsystem
[    0.027471] cma: cma_init_reserved_areas()
[    0.027479] cma: cma_create_area(base 000c6800, count 19000)
[    0.049251] cma: cma_create_area: returned c60320c0
[    0.049269] cma: cma_create_area(base 000df800, count 800)
[    0.049720] cma: cma_create_area: returned c6032100
[    0.049875] NET: Registered protocol family 16
[    0.051510] DMA: preallocated 256 KiB pool for atomic coherent allocations
[    0.051940]
[    0.051940]
[    0.051940] >>>>>>>>>>>>>>>>>>>>>> H/W Board Version is PR2!
[    0.051940]
[    0.051957] pinctrl core: add 48 pinmux maps
[    0.051971] DRIMeIV Power Management
[    0.051978]
[    0.051978]
[    0.051978] >>>>>>>>>>>>>>>>>>>>>> H/W Board Version is PR2!
[    0.051978]
[    0.055715] drime4-pinmux drime4-pinmux: try to register 284 pins ...
[    0.055890] drime4-pinmux drime4-pinmux: failed to lookup the default state
[    0.055905] drime4-pinmux drime4-pinmux: initialized DRIME4 pinmux driver
[    0.056726] Serial: AMBA PL011 UART driver
[    0.056823] uart-pl011 uart0: could not get default pinstate
[    0.056848] uart0: ttyAMA0 at MMIO 0x30040000 (irq = 48) is a PL011 rev3
[    0.057030] console [ttyAMA0] enabled
[    0.058841] bio: create slab <bio-0> at 0
[    0.063005] input: d4-keys as /devices/virtual/input/input0
[    0.063312] input: d4keys-polled as /devices/platform/d4keys-polled/input/input1
[    0.063541] d4-i2c drime4-i2c.0: slave address 0x10
[    0.063559] d4-i2c drime4-i2c.0: bus frequency set to 86 KHz
[    0.063712] d4-i2c drime4-i2c.0: i2c-0: DRIME4 I2C adapter
[    0.063800] d4-i2c drime4-i2c.1: slave address 0x10
[    0.063815] d4-i2c drime4-i2c.1: bus frequency set to 86 KHz
[    0.063965] d4-i2c drime4-i2c.1: i2c-1: DRIME4 I2C adapter
[    0.064049] d4-i2c drime4-i2c.2: slave address 0x10
[    0.064063] d4-i2c drime4-i2c.2: bus frequency set to 86 KHz
[    0.064205] d4-i2c drime4-i2c.2: i2c-2: DRIME4 I2C adapter
[    0.064289] d4-i2c drime4-i2c.3: slave address 0x10
[    0.064304] d4-i2c drime4-i2c.3: bus frequency set to 86 KHz
[    0.064436] d4-i2c drime4-i2c.3: i2c-3: DRIME4 I2C adapter
[    0.064526] d4-i2c drime4-i2c.4: slave address 0x10
[    0.064541] d4-i2c drime4-i2c.4: bus frequency set to 260 KHz
[    0.064675] d4-i2c drime4-i2c.4: i2c-4: DRIME4 I2C adapter
[    0.064758] d4-i2c drime4-i2c.6: slave address 0x10
[    0.064772] d4-i2c drime4-i2c.6: bus frequency set to 86 KHz
[    0.064917] d4-i2c drime4-i2c.6: i2c-6: DRIME4 I2C adapter
[    0.065016] Linux video capture interface: v2.00
[    0.006269] io scheduler cfq registered (default)
[    0.006522] misc allegro: device registered as /dev/allegro
[    0.006667] misc copal: device registered as /dev/copal
[    0.008158] DRIME4 NAND Driver, (c) 2011 Samsung Electronics
[    0.008340] drime4-nand drime4-nand: Tacls=1, 7ns Twrph0=4 30ns, Twrph1=2 15ns
[    0.008357] drime4-nand drime4-nand: System booted from NAND
[    0.008367] drime4-nand drime4-nand: NAND hardware ECC
[    0.008439] ONFI param page 0 valid
[    0.008446] ONFI flash detected
[    0.008457] NAND device: Manufacturer ID: 0x2c, Chip ID: 0xdc (Micron MT29F4G08ABADAH4), page size: 2048, OOB size: 64
[    0.008475] Scanning device for bad blocks
[    0.022583] 11 cmdlinepart partitions found on MTD device drime4-nand
[    0.022594] Creating 11 MTD partitions on "drime4-nand":
[    0.022612] 0x000000000000-0x000000020000 : "ipl"
[    0.023328] 0x000000020000-0x000000040000 : "pnlbl"
[    0.024042] 0x000000040000-0x000000060000 : "reserved0"
[    0.024729] 0x000000060000-0x000000a60000 : "kernel"
[    0.025401] 0x000000a60000-0x000019a60000 : "platform_img"
[    0.026373] 0x000019a60000-0x00001ae60000 : "reserved1"
[    0.027048] 0x00001ae60000-0x00001b360000 : "rw_volume"
[    0.027714] 0x00001b360000-0x00001bd60000 : "adj_volume"
[    0.028329] 0x00001bd60000-0x00001bd80000 : "reserved2"
[    0.028990] 0x00001bd80000-0x00001e580000 : "snapshot_img"
[    0.029677] 0x00001e580000-0x000020000000 : "reserved3"
[    0.030607] UBI: attaching mtd4 to ubi0
[    0.030620] UBI DBG (pid 1): ubi_attach_mtd_dev: sizeof(struct ubi_ainf_peb) 48
[    0.030628] UBI DBG (pid 1): ubi_attach_mtd_dev: sizeof(struct ubi_wl_entry) 20
[    0.030637] UBI DBG (pid 1): io_init: min_io_size      2048
[    0.030643] UBI DBG (pid 1): io_init: max_write_size   2048
[    0.030649] UBI DBG (pid 1): io_init: hdrs_min_io_size 2048
[    0.030655] UBI DBG (pid 1): io_init: ec_hdr_alsize    2048
[    0.030661] UBI DBG (pid 1): io_init: vid_hdr_alsize   2048
[    0.030667] UBI DBG (pid 1): io_init: vid_hdr_offset   2048
[    0.030672] UBI DBG (pid 1): io_init: vid_hdr_aloffset 2048
[    0.030678] UBI DBG (pid 1): io_init: vid_hdr_shift    0
[    0.030684] UBI DBG (pid 1): io_init: leb_start        4096
[    0.030690] UBI DBG (pid 1): io_init: max_erroneous    320
[    0.030696] UBI: physical eraseblock size:   131072 bytes (128 KiB)
[    0.030701] UBI: logical eraseblock size:    126976 bytes
[    0.030706] UBI: smallest flash I/O unit:    2048
[    0.030712] UBI: VID header offset:          2048 (aligned 2048)
[    0.030716] UBI: data offset:                4096
[    0.553436] UBI DBG (pid 1): scan_all: scanning is finished
[    0.554004] UBI: max. sequence number:       0
[    0.571999] UBI: volume 0 ("rootdir") re-sized from 2891 to 3164 LEBs
[    0.572449] UBI: attached mtd4 to ubi0
[    0.572461] UBI: MTD device name:            "platform_img"
[    0.572467] UBI: MTD device size:            400 MiB
[    0.572472] UBI: number of good PEBs:        3200
[    0.572477] UBI: number of bad PEBs:         0
[    0.572482] UBI: number of corrupted PEBs:   0
[    0.572487] UBI: max. allowed volumes:       128
[    0.572492] UBI: wear-leveling threshold:    4096
[    0.572496] UBI: number of internal volumes: 1
[    0.572501] UBI: number of user volumes:     1
[    0.572505] UBI: available PEBs:             0
[    0.572510] UBI: total number of reserved PEBs: 3200
[    0.572515] UBI: number of PEBs reserved for bad PEB handling: 32
[    0.572521] UBI: max/mean erase counter: 0/0
[    0.572526] UBI: image sequence number:  1805679989
[    0.572633] drime4-dwc3 drime4-dwc3:  drime4_ss_udc_probe
[    0.572633]
[    0.574684] UBI: background thread "ubi_bgt0d" started, PID 22
[    0.578414] drime4-dwc3 drime4-dwc3:  drime4_ss_udc_probe ENDDDD
[    0.578414]
[    0.578520] android init
[    0.578631] [android_probe] pdata:c0667f68
[    0.578639] [android_probe] 1
[    0.578651] vid=0x4e8,pid=0x6877,ver=0x0,product_name=NX300,manufacturer_name=SAMSUNG,serial=0123456789ABCDEF
[    0.578662] usb_composite_probe
[    0.578669]  composite_bind:  gadget->name NAME = drime4-dwc3+++
[    0.578679] android_bind
[    0.578694]  gadget: bind pid=0x6877,vid=0x4e8,bcdDevice=0x400,serial=0123456789ABCDEF
[    0.578708]  gadget: composite_bind: composite->name = android_usb ready
[    0.597444] tsp: HW Revision:     0x04
[    0.597658] tsp: CORE Revision:   0x44
[    0.597865] tsp: CONFIG Revision: 0x04
[    0.598448] input: melfas-ts as /devices/virtual/input/input2
[    0.598641] i2c-core: driver [melfas-ts] using legacy suspend method
[    0.598650] i2c-core: driver [melfas-ts] using legacy resume method
[    0.600150] d4_ipcm d4_ipcm: [DRIMe4 IPCM] device registered as /dev/d4_ipcm
[    0.600164] d4_ipcm d4_ipcm: [DRIMe4 IPCM] probe/resume success.
[    0.600806] [D4/BAYER]..PROBE SUCCESS..Registered as /dev/drime4_be
[    0.602023] Registered led device: af
[    0.602093] Registered led device: card
[    0.602383] VFP support v0.3: implementor 41 architecture 3 part 30 variant 9 rev 4
[    0.602484] [drm] Initialized drm 1.1.0 20060810
[    0.602770] drime4_tv drime4_tv.0: probe start
[    0.603150] i2c i2c-1: attached d4_ddc into i2c adapter successfully
[    0.604015] [drm] Supports vblank timestamp caching Rev 1 (10.10.2010).
[    0.604027] [drm] No driver support for vblank timestamp query.
[    0.604770] fb0:  frame buffer device
[    0.604780] drm: registered panic notifier
[    0.604797] [drm] Initialized drime4 1.0.0 20110530 on minor 0
[    0.605220] Main LCD 1 panel register
[    0.595851] Main LCD 1 panel register
[    0.647324] Main LCD 3 panel register
[    0.593323] Register CMA nosave region
[    0.593342] PM: Registered nosave memory: 00000000c6800000 - 00000000df300000
[    0.593348] Register text nosave region
[    0.596255] Advanced Linux Sound Architecture Driver Version 1.0.25.
[    0.596943] Switching to clocksource drime4_clocksource_timer
[    0.597161] NET: Registered protocol family 2
[    0.597325] IP route cache hash table entries: 4096 (order: 2, 16384 bytes)
[    0.597632] TCP established hash table entries: 16384 (order: 5, 131072 bytes)
[    0.597929] TCP bind hash table entries: 16384 (order: 4, 65536 bytes)
[    0.598085] TCP: Hash tables configured (established 16384 bind 16384)
[    0.598091] TCP: reno registered
[    0.598102] UDP hash table entries: 256 (order: 0, 4096 bytes)
[    0.598120] UDP-Lite hash table entries: 256 (order: 0, 4096 bytes)
[    0.598307] NET: Registered protocol family 1
[    0.598517] adcdev adcdev.0: success register
[    0.604991] msgmni has been set to 999
[    0.605754] io scheduler noop registered
[    0.609194] pwmdev: pwm_dev_probe() : id=0
[    0.609218] pwmdev: pwm_dev_probe() : id=1
[    0.609235] pwmdev: pwm_dev_probe() : id=2
[    0.609367] pwmdev: pwm_dev_probe() : id=3
[    0.609493] pwmdev: pwm_dev_probe() : id=4
[    0.609617] pwmdev: pwm_dev_probe() : id=5
[    0.609722] pwmdev: pwm_dev_probe() : id=7
[    0.612058] dma-pl330 dma-pl330.0: Loaded driver for PL330 DMAC-267056
[    0.612077] dma-pl330 dma-pl330.0:   DBUFF-32x4bytes Num_Chans-8 Num_Peri-32 Num_Events-32
[    0.613090] dma-pl330 mdma-pl330.1: Loaded driver for PL330 DMAC-267056
[    0.613108] dma-pl330 mdma-pl330.1:  DBUFF-64x8bytes Num_Chans-8 Num_Peri-1 Num_Events-32
[    0.614124] uart-pl011 uart0: no DMA platform data
[    0.618510] brd: module loaded
[    0.620741] loop: module loaded
[    0.620804] i2c-core: driver [tsu6712] using legacy suspend method
[    0.620811] i2c-core: driver [tsu6712] using legacy resume method
[    0.592141] i2c-core: driver [tsu6111a] using legacy suspend method
[    0.592151] i2c-core: driver [tsu6111a] using legacy resume method
[    0.594583] wm8994 3-001a: WM8994 revision D CUST_ID 00
[    0.602983] hs_spidev hs_spidev.1
[    0.603162] hs_spidev hs_spidev.2
[    0.603285] hs_spidev hs_spidev.4
[    0.603409] hs_spidev hs_spidev.5
[    0.603608] f_mass_storage init
[    0.603717] android_register_function usb_mass_storage
[    0.603725] f_mtp samsung init
[    0.603730] android_register_function mtp
[    0.603734] SSSSSSSS
[    0.603744] android_usb gadget: func->name=usb_mass_storage
[    0.607157] android_usb gadget: func->name=mtp
[    0.607169] [mtp_function_bind_upper_config]         line = [1391]
[    0.617122] Now re-config for PID : 0x1397
[    0.617134] 1st config:get_function->name=usb_mass_storage num_f(1)=1
[    0.617141] mass_storage_bind_config
[    0.617146] mass_storage_bind_config: f_common->nluns = 2
[    0.617152]  fsg_bind
[    0.617423] mousedev: PS/2 mouse device common for all mice
[    0.619691] r2051k02 add [15] data [0xa0]
[    0.629795] r2051k02 0-0032: rtc core: registered r2051k02 as rtc0
[    0.631654] i2c-core: driver [r2051k02] using legacy suspend method
[    0.631663] i2c-core: driver [r2051k02] using legacy resume method
[    0.631674] i2c /dev entries driver
[    0.591381] jack jack: jack event CHGDET=usb_discont
[    0.928132] allocator_init: started, device_name: allocator
[    0.928362] d4-adc-battery d4-adc-battery: successfully loaded
[    0.928472] Synopsys Designware Multimedia Card Interface Driver
[    0.929264] dw_mmc_sdio dw_mmc_sdio.0: DW MMC controller at irq 40, 32 bit host data width, 128 deep fifo
[    0.893964] dw_mmc_sdio dw_mmc_sdio.0: Version ID is 240a
[    0.894662] dw_mmc_sdcard dw_mmc_sdcard.0: DW MMC controller at irq 39, 32 bit host data width, 128 deep fifo
[    0.894694] jack jack: jack event CHGDET=mmc
[    0.919905] jack jack: jack event CHGDET=mmc
[    0.919944] dw_mmc_sdcard dw_mmc_sdcard.0: Version ID is 240a
[    0.920037] zram: num_devices not specified. Using default: 1
[    0.920045] zram: Creating 1 devices ...
[    0.920248] jack jack: jack event CHGDET=mmc
[    0.920697] logger: created 256K log 'log_main'
[    0.920890] logger: created 256K log 'log_events'
[    0.921063] logger: created 256K log 'log_radio'
[    0.921227] logger: created 256K log 'log_system'
[    0.922075] mmc_host mmc0: Bus speed (slot 0) = 50000000Hz (slot req 300000Hz, actual 297619HZ div = 84)
[    0.885450] mmc_host mmc0: [1205:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v [    0.893945] asoc: wm8994-aif1 <-> drime4-i2s.0 mapping ok
[    0.895505] asoc: wm8994-aif2 <-> drime4-i2s-dummy mapping ok
[    0.897151] asoc: wm8994-aif3 <-> drime4-i2s-dummy mapping ok
[    0.898471] soc-audio soc-audio.2: Failed to register card
[    0.898496] platform soc-audio.2: Driver soc-audio requests probe deferral
[    0.898515] [Enter] drime4_alsa_hdmi_register
[    0.898637] [Enter] drime4_alsa_hdmi_probe
[    0.898690] [Leave] drime4_alsa_hdmi_probe
[    0.898734] [Leave] drime4_alsa_hdmi_register
[    0.898974] TCP: cubic registered
[    0.898987] NET: Registered protocol family 17
[    0.900312] d4_alsa_hdmi d4_alsa_hdmi: DRIMe4 ES HDMI Audio
[    0.900323] [Enter] d4es_hdmi_snd_probe
[    0.901102] asoc: lsi-hdmi-hifi <-> drime4-i2s.2 mapping ok
[    0.903232] r2051k02 0-0032: setting system clock to 2015-04-03 01:13:49 UTC (1428023629)
[    0.903299] ALSA device list:
[    0.903307]   #0: wm8994
[    0.903312]   #1: d4es-hdmi
[    0.909563] UBIFS DBG (pid 40): ubifs_bg_thread: background thread "ubifs_bgt0_0" started, PID 40
[    0.914560] mmc_host mmc0: Bus speed (slot 0) = 50000000Hz (slot req 200000Hz, actual 200000HZ div = 125)
[    0.893219] mmc_host mmc0: [1205:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v [    0.917562] UBIFS: mounted UBI device 0, volume 0, name "rootdir"
[    0.917580] UBIFS: file system size:   400355328 bytes (390972 KiB, 381 MiB, 3153 LEBs)
[    0.917589] UBIFS: journal size:       9023488 bytes (8812 KiB, 8 MiB, 72 LEBs)
[    0.917596] UBIFS: media format:       w4/r0 (latest is w4/r0)
[    0.917602] UBIFS: default compressor: lzo
[    0.917608] UBIFS: reserved for root:  0 bytes (0 KiB)
[    0.917614] UBIFS DBG (pid 1): mount_ubifs: compiled on:         Dec  8 2014 at 17:01:40
[    0.917621] UBIFS DBG (pid 1): mount_ubifs: min. I/O unit size:  2048 bytes
[    0.917627] UBIFS DBG (pid 1): mount_ubifs: max. write size:     2048 bytes
[    0.917635] UBIFS DBG (pid 1): mount_ubifs: LEB size:            126976 bytes (124 KiB)
[    0.917641] UBIFS DBG (pid 1): mount_ubifs: data journal heads:  1
[    0.917650] UBIFS DBG (pid 1): mount_ubifs: UUID:                3A8C6449-8361-421E-8EA9-DDBA90A31F68
[    0.917656] UBIFS DBG (pid 1): mount_ubifs: big_lpt              0
[    0.917663] UBIFS DBG (pid 1): mount_ubifs: log LEBs:            5 (3 - 7)
[    0.917670] UBIFS DBG (pid 1): mount_ubifs: LPT area LEBs:       2 (8 - 9)
[    0.917677] UBIFS DBG (pid 1): mount_ubifs: orphan area LEBs:    1 (10 - 10)
[    0.917684] UBIFS DBG (pid 1): mount_ubifs: main area LEBs:      3153 (11 - 3163)
[    0.917690] UBIFS DBG (pid 1): mount_ubifs: index LEBs:          37
[    0.917698] UBIFS DBG (pid 1): mount_ubifs: total index bytes:   4618992 (4510 KiB, 4 MiB)
[    0.917704] UBIFS DBG (pid 1): mount_ubifs: key hash type:       0
[    0.917709] UBIFS DBG (pid 1): mount_ubifs: tree fanout:         8
[    0.917715] UBIFS DBG (pid 1): mount_ubifs: reserved GC LEB:     2495
[    0.917720] UBIFS DBG (pid 1): mount_ubifs: first main LEB:      11
[    0.917726] UBIFS DBG (pid 1): mount_ubifs: max. znode size      240
[    0.917732] UBIFS DBG (pid 1): mount_ubifs: max. index node size 192
[    0.917740] UBIFS DBG (pid 1): mount_ubifs: node sizes:          data 48, inode 160, dentry 56[    0.917749] UBIFS DBG (pid 1): mount_ubifs: node sizes:          trun 56, sb 4096, master 512 [    0.917757] UBIFS DBG (pid 1): mount_ubifs: node sizes:          ref 64, cmt. start 32, orph 32
[    0.917765] UBIFS DBG (pid 1): mount_ubifs: max. node sizes:     data 4144, inode 4256 dentry 312, idx 188
[    0.917772] UBIFS DBG (pid 1): mount_ubifs: dead watermark:      2048
[    0.917778] UBIFS DBG (pid 1): mount_ubifs: dark watermark:      6144
[    0.917784] UBIFS DBG (pid 1): mount_ubifs: LEB overhead:        2656
[    0.917792] UBIFS DBG (pid 1): mount_ubifs: max. dark space:     19372032 (18918 KiB, 18 MiB) [    0.917799] UBIFS DBG (pid 1): mount_ubifs: maximum bud bytes:   8388608 (8192 KiB, 8 MiB)
[    0.917807] UBIFS DBG (pid 1): mount_ubifs: BG commit bud bytes: 6815744 (6656 KiB, 6 MiB)
[    0.917814] UBIFS DBG (pid 1): mount_ubifs: current bud bytes    0 (0 KiB, 0 MiB)
[    0.917820] UBIFS DBG (pid 1): mount_ubifs: max. seq. number:    210268
[    0.917826] UBIFS DBG (pid 1): mount_ubifs: commit number:       0
[    0.919198] mmc_host mmc0: Bus speed (slot 0) = 50000000Hz (slot req 100000Hz, actual 100000HZ div = 250)
[    0.919433] VFS: Mounted root (ubifs filesystem) on device 0:11.
[    0.921145] devtmpfs: mounted
[    0.921279] Freeing init memory: 108K
[    1.015732] jack jack: jack event CHGDET=mmc
[    1.015773] jack jack: jack event CHGDET=mmc
[    1.016907] mmc_host mmc1: Bus speed (slot 0) = 13500000Hz (slot req 400000Hz, actual 397058HZ div = 17)
[    1.042409] mmc_host mmc1: [1205:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v [    1.048899] UBI: attaching mtd6 to ubi1
[    1.048913] UBI DBG (pid 47): ubi_attach_mtd_dev: sizeof(struct ubi_ainf_peb) 48
[    1.048921] UBI DBG (pid 47): ubi_attach_mtd_dev: sizeof(struct ubi_wl_entry) 20
[    1.048930] UBI DBG (pid 47): io_init: min_io_size      2048
[    1.048936] UBI DBG (pid 47): io_init: max_write_size   2048
[    1.048942] UBI DBG (pid 47): io_init: hdrs_min_io_size 2048
[    1.048948] UBI DBG (pid 47): io_init: ec_hdr_alsize    2048
[    1.048953] UBI DBG (pid 47): io_init: vid_hdr_alsize   2048
[    1.048959] UBI DBG (pid 47): io_init: vid_hdr_offset   2048
[    1.048965] UBI DBG (pid 47): io_init: vid_hdr_aloffset 2048
[    1.048971] UBI DBG (pid 47): io_init: vid_hdr_shift    0
[    1.048977] UBI DBG (pid 47): io_init: leb_start        4096
[    1.048983] UBI DBG (pid 47): io_init: max_erroneous    16
[    1.048989] UBI: physical eraseblock size:   131072 bytes (128 KiB)
[    1.048994] UBI: logical eraseblock size:    126976 bytes
[    1.048999] UBI: smallest flash I/O unit:    2048
[    1.049005] UBI: VID header offset:          2048 (aligned 2048)
[    1.049010] UBI: data offset:                4096
[    1.068987] UBI DBG (pid 47): scan_all: scanning is finished
[    1.069004] UBI: max. sequence number:       13
[    1.072448] mmc_host mmc1: Bus speed (slot 0) = 50000000Hz (slot req 50000000Hz, actual 50000000HZ div = 0)
[    1.073525] mmc1: new high speed SDHC card at address 59b4
[    1.076620] mmcblk0: mmc1:59b4 NCard 14.7 GiB
[    1.078164]  mmcblk0: p1
[    1.079229] UBI: attached mtd6 to ubi1
[    1.079241] UBI: MTD device name:            "rw_volume"
[    1.079246] UBI: MTD device size:            5 MiB
[    1.079252] UBI: number of good PEBs:        40
[    1.079257] UBI: number of bad PEBs:         0
[    1.079262] UBI: number of corrupted PEBs:   0
[    1.079268] UBI: max. allowed volumes:       128
[    1.079272] UBI: wear-leveling threshold:    4096
[    1.079277] UBI: number of internal volumes: 1
[    1.079282] UBI: number of user volumes:     1
[    1.079286] UBI: available PEBs:             0
[    1.079291] UBI: total number of reserved PEBs: 40
[    1.079296] UBI: number of PEBs reserved for bad PEB handling: 2
[    1.079301] UBI: max/mean erase counter: 1/0
[    1.079306] UBI: image sequence number:  1065175854
[    1.081605] UBI: background thread "ubi_bgt1d" started, PID 49
[    1.201208] UBIFS DBG (pid 53): ubifs_bg_thread: background thread "ubifs_bgt1_0" started, PID 53
[    1.186461] UBIFS: mounted UBI device 1, volume 0, name "rw_volume"
[    1.186479] UBIFS: file system size:   3047424 bytes (2976 KiB, 2 MiB, 24 LEBs)
[    1.186488] UBIFS: journal size:       1015809 bytes (992 KiB, 0 MiB, 6 LEBs)
[    1.186495] UBIFS: media format:       w4/r0 (latest is w4/r0)
[    1.186500] UBIFS: default compressor: lzo
[    1.186506] UBIFS: reserved for root:  143937 bytes (140 KiB)
[    1.186513] UBIFS DBG (pid 52): mount_ubifs: compiled on:         Dec  8 2014 at 17:01:40
[    1.186520] UBIFS DBG (pid 52): mount_ubifs: min. I/O unit size:  2048 bytes
[    1.186526] UBIFS DBG (pid 52): mount_ubifs: max. write size:     2048 bytes
[    1.186534] UBIFS DBG (pid 52): mount_ubifs: LEB size:            126976 bytes (124 KiB)
[    1.186540] UBIFS DBG (pid 52): mount_ubifs: data journal heads:  1
[    1.186550] UBIFS DBG (pid 52): mount_ubifs: UUID:                683A818A-F0AE-4E55-940F-366FFC30E09E
[    1.186556] UBIFS DBG (pid 52): mount_ubifs: big_lpt              0
[    1.186563] UBIFS DBG (pid 52): mount_ubifs: log LEBs:            3 (3 - 5)
[    1.186570] UBIFS DBG (pid 52): mount_ubifs: LPT area LEBs:       2 (6 - 7)
[    1.186577] UBIFS DBG (pid 52): mount_ubifs: orphan area LEBs:    2 (8 - 9)
[    1.186584] UBIFS DBG (pid 52): mount_ubifs: main area LEBs:      24 (10 - 33)
[    1.186590] UBIFS DBG (pid 52): mount_ubifs: index LEBs:          1
[    1.186597] UBIFS DBG (pid 52): mount_ubifs: total index bytes:   496 (0 KiB, 0 MiB)
[    1.186603] UBIFS DBG (pid 52): mount_ubifs: key hash type:       0
[    1.186608] UBIFS DBG (pid 52): mount_ubifs: tree fanout:         8
[    1.186614] UBIFS DBG (pid 52): mount_ubifs: reserved GC LEB:     12
[    1.186620] UBIFS DBG (pid 52): mount_ubifs: first main LEB:      10
[    1.186625] UBIFS DBG (pid 52): mount_ubifs: max. znode size      240
[    1.186631] UBIFS DBG (pid 52): mount_ubifs: max. index node size 192
[    1.186639] UBIFS DBG (pid 52): mount_ubifs: node sizes:          data 48, inode 160, dentry 56
[    1.186647] UBIFS DBG (pid 52): mount_ubifs: node sizes:          trun 56, sb 4096, master 512[    1.186655] UBIFS DBG (pid 52): mount_ubifs: node sizes:          ref 64, cmt. start 32, orph 32
[    1.186663] UBIFS DBG (pid 52): mount_ubifs: max. node sizes:     data 4144, inode 4256 dentry 312, idx 188
[    1.186670] UBIFS DBG (pid 52): mount_ubifs: dead watermark:      2048
[    1.186676] UBIFS DBG (pid 52): mount_ubifs: dark watermark:      6144
[    1.186682] UBIFS DBG (pid 52): mount_ubifs: LEB overhead:        2656
[    1.186690] UBIFS DBG (pid 52): mount_ubifs: max. dark space:     147456 (144 KiB, 0 MiB)
[    1.186698] UBIFS DBG (pid 52): mount_ubifs: maximum bud bytes:   634881 (620 KiB, 0 MiB)
[    1.186705] UBIFS DBG (pid 52): mount_ubifs: BG commit bud bytes: 507905 (496 KiB, 0 MiB)
[    1.186712] UBIFS DBG (pid 52): mount_ubifs: current bud bytes    110592 (108 KiB, 0 MiB)
[    1.186718] UBIFS DBG (pid 52): mount_ubifs: max. seq. number:    132
[    1.186724] UBIFS DBG (pid 52): mount_ubifs: commit number:       3
[    1.210829] UBI: attaching mtd7 to ubi2
[    1.210845] UBI DBG (pid 55): ubi_attach_mtd_dev: sizeof(struct ubi_ainf_peb) 48
[    1.210852] UBI DBG (pid 55): ubi_attach_mtd_dev: sizeof(struct ubi_wl_entry) 20
[    1.210860] UBI DBG (pid 55): io_init: min_io_size      2048
[    1.210866] UBI DBG (pid 55): io_init: max_write_size   2048
[    1.210872] UBI DBG (pid 55): io_init: hdrs_min_io_size 2048
[    1.210877] UBI DBG (pid 55): io_init: ec_hdr_alsize    2048
[    1.210883] UBI DBG (pid 55): io_init: vid_hdr_alsize   2048
[    1.210889] UBI DBG (pid 55): io_init: vid_hdr_offset   2048
[    1.210894] UBI DBG (pid 55): io_init: vid_hdr_aloffset 2048
[    1.210900] UBI DBG (pid 55): io_init: vid_hdr_shift    0
[    1.210905] UBI DBG (pid 55): io_init: leb_start        4096
[    1.210911] UBI DBG (pid 55): io_init: max_erroneous    16
[    1.210918] UBI: physical eraseblock size:   131072 bytes (128 KiB)
[    1.210923] UBI: logical eraseblock size:    126976 bytes
[    1.210928] UBI: smallest flash I/O unit:    2048
[    1.210934] UBI: VID header offset:          2048 (aligned 2048)
[    1.210939] UBI: data offset:                4096
[    1.181935] UBI DBG (pid 55): scan_all: scanning is finished
[    1.181954] UBI: max. sequence number:       818
[    1.188210] UBI: attached mtd7 to ubi2
[    1.188222] UBI: MTD device name:            "adj_volume"
[    1.188228] UBI: MTD device size:            10 MiB
[    1.188234] UBI: number of good PEBs:        80
[    1.188239] UBI: number of bad PEBs:         0
[    1.188243] UBI: number of corrupted PEBs:   0
[    1.188248] UBI: max. allowed volumes:       128
[    1.188253] UBI: wear-leveling threshold:    4096
[    1.188257] UBI: number of internal volumes: 1
[    1.188262] UBI: number of user volumes:     1
[    1.188266] UBI: available PEBs:             0
[    1.188271] UBI: total number of reserved PEBs: 80
[    1.188276] UBI: number of PEBs reserved for bad PEB handling: 2
[    1.188281] UBI: max/mean erase counter: 18/9
[    1.188286] UBI: image sequence number:  97122108
[    1.190247] UBI: background thread "ubi_bgt2d" started, PID 56
[    1.173231] UBIFS DBG (pid 60): ubifs_bg_thread: background thread "ubifs_bgt2_0" started, PID 60
[    1.151995] UBIFS: mounted UBI device 2, volume 0, name "adj_volume"
[    1.152011] UBIFS: file system size:   8126464 bytes (7936 KiB, 7 MiB, 64 LEBs)
[    1.152020] UBIFS: journal size:       1015809 bytes (992 KiB, 0 MiB, 6 LEBs)
[    1.152028] UBIFS: media format:       w4/r0 (latest is w4/r0)
[    1.152034] UBIFS: default compressor: lzo
[    1.152040] UBIFS: reserved for root:  383832 bytes (374 KiB)
[    1.152047] UBIFS DBG (pid 59): mount_ubifs: compiled on:         Dec  8 2014 at 17:01:40
[    1.152054] UBIFS DBG (pid 59): mount_ubifs: min. I/O unit size:  2048 bytes
[    1.152061] UBIFS DBG (pid 59): mount_ubifs: max. write size:     2048 bytes
[    1.152068] UBIFS DBG (pid 59): mount_ubifs: LEB size:            126976 bytes (124 KiB)
[    1.152074] UBIFS DBG (pid 59): mount_ubifs: data journal heads:  1
[    1.152084] UBIFS DBG (pid 59): mount_ubifs: UUID:                8E4FA44D-4C47-4F00-9B48-FF2B21B3985C
[    1.152090] UBIFS DBG (pid 59): mount_ubifs: big_lpt              0
[    1.152097] UBIFS DBG (pid 59): mount_ubifs: log LEBs:            3 (3 - 5)
[    1.152104] UBIFS DBG (pid 59): mount_ubifs: LPT area LEBs:       2 (6 - 7)
[    1.152110] UBIFS DBG (pid 59): mount_ubifs: orphan area LEBs:    2 (8 - 9)
[    1.152117] UBIFS DBG (pid 59): mount_ubifs: main area LEBs:      64 (10 - 73)
[    1.152123] UBIFS DBG (pid 59): mount_ubifs: index LEBs:          1
[    1.152131] UBIFS DBG (pid 59): mount_ubifs: total index bytes:   35944 (35 KiB, 0 MiB)
[    1.152137] UBIFS DBG (pid 59): mount_ubifs: key hash type:       0
[    1.152143] UBIFS DBG (pid 59): mount_ubifs: tree fanout:         8
[    1.152149] UBIFS DBG (pid 59): mount_ubifs: reserved GC LEB:     10
[    1.152154] UBIFS DBG (pid 59): mount_ubifs: first main LEB:      10
[    1.152160] UBIFS DBG (pid 59): mount_ubifs: max. znode size      240
[    1.152166] UBIFS DBG (pid 59): mount_ubifs: max. index node size 192
[    1.152174] UBIFS DBG (pid 59): mount_ubifs: node sizes:          data 48, inode 160, dentry 56
[    1.152182] UBIFS DBG (pid 59): mount_ubifs: node sizes:          trun 56, sb 4096, master 512[    1.152190] UBIFS DBG (pid 59): mount_ubifs: node sizes:          ref 64, cmt. start 32, orph 32
[    1.152199] UBIFS DBG (pid 59): mount_ubifs: max. node sizes:     data 4144, inode 4256 dentry 312, idx 188
[    1.152205] UBIFS DBG (pid 59): mount_ubifs: dead watermark:      2048
[    1.152212] UBIFS DBG (pid 59): mount_ubifs: dark watermark:      6144
[    1.152218] UBIFS DBG (pid 59): mount_ubifs: LEB overhead:        2656
[    1.152226] UBIFS DBG (pid 59): mount_ubifs: max. dark space:     393216 (384 KiB, 0 MiB)
[    1.152234] UBIFS DBG (pid 59): mount_ubifs: maximum bud bytes:   634881 (620 KiB, 0 MiB)
[    1.152242] UBIFS DBG (pid 59): mount_ubifs: BG commit bud bytes: 507905 (496 KiB, 0 MiB)
[    1.152250] UBIFS DBG (pid 59): mount_ubifs: current bud bytes    53248 (52 KiB, 0 MiB)
[    1.152256] UBIFS DBG (pid 59): mount_ubifs: max. seq. number:    134319
[    1.152262] UBIFS DBG (pid 59): mount_ubifs: commit number:       178
[    3.040784] Adding 30716k swap on /dev/zram0.  Priority:-1 extents:1 across:30716k SS
[    4.813353] Adding 40956k swap on /dev/mtdblock9.  Priority:-2 extents:1 across:40956k SS
[    4.823068] UBIFS DBG (pid 60): ubifs_bg_thread: background thread "ubifs_bgt2_0" stops
[    4.835292] UBIFS DBG (pid 40): ubifs_bg_thread: background thread "ubifs_bgt0_0" stops
[    4.839919] [dp lcd] stride value = 0
[    4.829285] d4_uservirt_to_phys: invalid userspace address.
[    6.228962] UBIFS: un-mount UBI device 1, volume 0
[    6.228995] UBIFS DBG (pid 53): ubifs_bg_thread: background thread "ubifs_bgt1_0" stops
[    6.217254] UBI DBG (pid 317): ubi_detach_mtd_dev: detaching mtd6 from ubi1
[    6.217654] UBI: mtd6 is detached from ubi1
[    6.232441] PM: Syncing filesystems ... done.
[    6.232587] Freezing user space processes ... (elapsed 0.01 seconds) done.
[    6.244569] PM: Shrinking memory...
[    6.291387] ...(6460 pages freed)
[    6.532265] ...(4182 pages freed)
[    6.546260] ...(1478 pages freed)
[    6.518216] ...(575 pages freed)
[    6.529879] ...(201 pages freed)
[    6.536325] ...(92 pages freed)
[    6.539636] ...(32 pages freed)
[    6.541831] ...(18 pages freed)
[    6.542033] ...(0 pages freed)
[    6.542042] PM: Shrinking memory is done...
[    6.542048] PM: Total 13038 pages freed
[    6.542060] PM: Freed 52152 kbytes in 0.55 seconds (94.82 MB/s)
[    6.542068] total = 7679, inuse = 2877
[    6.542074] total = 10239, inuse = 0
[    7.046609] PM: Preallocating image memory... done (allocated 15619 pages)
[    7.106017] PM: Allocated 62476 kbytes in 0.05 seconds (1249.52 MB/s)
[    7.106025] Freezing remaining freezable tasks ... (elapsed 0.01 seconds) done.
[    7.060907] android_suspend
[    7.060942] drime4-dwc3 drime4-dwc3: udc suspend 0
[    7.102362] PMU not responding (!ack)
[    7.102665] #####[D4/BE] drime4_bayer_suspend
[    7.102830] Trying to free nonexistent resource <0000000050080000-0000000050080fff>
[    7.102840] Trying to free nonexistent resource <0000000050081000-0000000050081fff>
[    7.102848] Trying to free nonexistent resource <0000000050082000-0000000050082fff>
[    7.102856] Trying to free nonexistent resource <0000000050083000-0000000050083fff>
[    7.102863] Trying to free nonexistent resource <0000000050084000-0000000050084fff>
[    7.102870] Trying to free nonexistent resource <0000000050085000-0000000050085fff>
[    7.102877] Trying to free nonexistent resource <0000000050086000-0000000050086fff>
[    7.102884] Trying to free nonexistent resource <0000000050087000-0000000050087fff>
[    7.103134] d4_ipcm d4_ipcm: [DRIMe4 IPCM] remove/suspend success.
[    7.103150]
[    7.103150]
[    7.103150]  [ mipi suspend start ]
[    7.103150]
[    7.103288] d4_mipi d4_mipi: mipi_release_iomap ret : 0
[    7.103296]
[    7.103296]
[    7.103296]  [ mipi suspend end ]
[    7.103296]
[    7.103456] mmc1: card 59b4 removed
[    7.105256] PM: freeze of devices complete after 52.907 msecs
[    7.105650] PM: late freeze of devices complete after 0.376 msecs
[    7.106126] PM: noirq freeze of devices complete after 0.462 msecs
[    7.106207] suspend_one_vic: suspending vic at f8250000
[    7.106215] suspend_one_vic: suspending vic at f8251000
[    7.106222] suspend_one_vic: suspending vic at f8252000
[    7.106250] start save_processor_state
[    7.106257] start __save_processor_state
[    7.106262] end __save_processor_state
[    7.106266] end save_processor_state
[    7.106271] PM: Creating hibernation image:
[    7.162994] PM: Need to copy 15573 pages
[    7.125611] PM: Error 1 creating hibernation image
[    7.125626] start restore_processor_state
[    7.125632] start __restore_processor_state
[    7.125637] end __restore_processor_state
[    7.125641] end restore_processor_state
[    7.125738] resume_one_vic: resuming vic at f8252000
[    7.125750] resume_one_vic: resuming vic at f8251000
[    7.125759] resume_one_vic: resuming vic at f8250000
[    7.126155] PM: noirq recover of devices complete after 0.371 msecs
[    7.126288] d4-i2c drime4-i2c.3: i2c_drime4_irq_nextbyte: called in STATE_STOP
[    7.126312] d4-i2c drime4-i2c.3: i2c_drime4_irq_nextbyte: called in STATE_STOP
[    7.128429] tsp: melfas_ts_get_data,606: i2c read fail[-5]
[    7.128803] PM: early recover of devices complete after 0.306 msecs
[    7.152531] d4-i2c drime4-i2c.0: slave address 0x10
[    7.152548] d4-i2c drime4-i2c.0: bus frequency set to 86 KHz
[    7.152562] d4-i2c drime4-i2c.1: slave address 0x10
[    7.152573] d4-i2c drime4-i2c.1: bus frequency set to 86 KHz
[    7.152584] d4-i2c drime4-i2c.2: slave address 0x10
[    7.152594] d4-i2c drime4-i2c.2: bus frequency set to 86 KHz
[    7.152605] d4-i2c drime4-i2c.3: slave address 0x10
[    7.152615] d4-i2c drime4-i2c.3: bus frequency set to 86 KHz
[    7.152626] d4-i2c drime4-i2c.4: slave address 0x10
[    7.152636] d4-i2c drime4-i2c.4: bus frequency set to 260 KHz
[    7.152646] d4-i2c drime4-i2c.6: slave address 0x10
[    7.152656] d4-i2c drime4-i2c.6: bus frequency set to 86 KHz
[    7.152668] pwm resueme:0
[    7.152675] pwm resueme:1
[    7.152681] pwm resueme:2
[    7.152688] pwm resueme:3
[    7.152693] pwm resueme:4
[    7.152699] pwm resueme:5
[    7.152705] pwm resueme:7
[    7.152711] pwm resueme:13
[    7.152776] jack jack: jack event CHGDET=mmc
[    7.152840] drime4-nand drime4-nand: Tacls=1, 7ns Twrph0=4 30ns, Twrph1=2 15ns
[    7.153118]
[    7.153118]
[    7.153118]  [ mipi resume start ]
[    7.153118]
[    7.153352]
[    7.153352]
[    7.153352]  [ mipi resume end ]
[    7.153352]
[    7.153405] d4_ipcm d4_ipcm: [DRIMe4 IPCM] device registered as /dev/d4_ipcm
[    7.153415] d4_ipcm d4_ipcm: [DRIMe4 IPCM] probe/resume success.
[    7.153438]
[    7.153438]
[    7.153438]  [ jpeg resume start ]
[    7.153438]
[    7.153507] d4_jpeg d4_jpeg: probe success.
[    7.153512]
[    7.153512]
[    7.153512]  [ jpeg resume end ]
[    7.153512]
[    7.154017] [D4/BAYER]..PROBE SUCCESS..Registered as /dev/drime4_be
[    7.154369] d4_srp d4_srp: device registered as /dev/d4_srp
[    7.154716] drime4-dwc3 drime4-dwc3: udc resume -973033336
[    7.154761] drime4_ss_udc_clk_ctrl() 00 dev->clk->state = 1, dev->clk->refcnt = 1, clk_ctrl = 1
[    7.154776] drime4_ss_udc_clk_ctrl() 00 dev->clk->state = 1, dev->clk->refcnt = 1, clk_ctrl = 2
[    7.155783] drime4_ss_udc_clk_ctrl() 99 dev->clk->state = 2, dev->clk->refcnt = 0, clk_ctrl = 2
[    7.155792] android_resume
[    7.155801] android_usb gadget: Same usb mode. Usb mode is not changed
[    7.157845] r2051k02 add [15] data [0xe0]
[    7.164387] [Device Resume Time(0-0032)] : 2 ticks, 10 ms
[    7.167772] not surport
[    7.167999] tsp: HW Revision:     0x04
[    7.168207] tsp: CORE Revision:   0x44
[    7.168414] tsp: CONFIG Revision: 0x04
[    7.171989] PM: recover of devices complete after 19.559 msecs
[    7.172369] Restarting tasks ... done.
[    7.191313] jack jack: jack event CHGDET=mmc
[    7.214750] mmc_host mmc0: [1205:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v [    7.241383] mmc_host mmc0: Bus speed (slot 0) = 50000000Hz (slot req 400000Hz, actual 396825HZ div = 63)
[    7.276253] mmc_host mmc0: [1205:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v [    7.316364] mmc_host mmc0: Bus speed (slot 0) = 50000000Hz (slot req 300000Hz, actual 297619HZ div = 84)
[    7.362501] mmc_host mmc0: [1205:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v [    7.375738] UBI: attaching mtd6 to ubi1
[    7.375754] UBI DBG (pid 269): ubi_attach_mtd_dev: sizeof(struct ubi_ainf_peb) 48
[    7.375762] UBI DBG (pid 269): ubi_attach_mtd_dev: sizeof(struct ubi_wl_entry) 20
[    7.375770] UBI DBG (pid 269): io_init: min_io_size      2048
[    7.375777] UBI DBG (pid 269): io_init: max_write_size   2048
[    7.375782] UBI DBG (pid 269): io_init: hdrs_min_io_size 2048
[    7.375788] UBI DBG (pid 269): io_init: ec_hdr_alsize    2048
[    7.375794] UBI DBG (pid 269): io_init: vid_hdr_alsize   2048
[    7.375800] UBI DBG (pid 269): io_init: vid_hdr_offset   2048
[    7.375806] UBI DBG (pid 269): io_init: vid_hdr_aloffset 2048
[    7.375811] UBI DBG (pid 269): io_init: vid_hdr_shift    0
[    7.375817] UBI DBG (pid 269): io_init: leb_start        4096
[    7.375823] UBI DBG (pid 269): io_init: max_erroneous    16
[    7.375829] UBI: physical eraseblock size:   131072 bytes (128 KiB)
[    7.375834] UBI: logical eraseblock size:    126976 bytes
[    7.375839] UBI: smallest flash I/O unit:    2048
[    7.375845] UBI: VID header offset:          2048 (aligned 2048)
[    7.375849] UBI: data offset:                4096
[    7.391296] mmc_host mmc0: Bus speed (slot 0) = 50000000Hz (slot req 200000Hz, actual 200000HZ div = 125)
[    7.394508] UBI DBG (pid 269): scan_all: scanning is finished
[    7.394525] UBI: max. sequence number:       13726
[    7.403944] UBI: attached mtd6 to ubi1
[    7.403955] UBI: MTD device name:            "rw_volume"
[    7.403961] UBI: MTD device size:            5 MiB
[    7.403967] UBI: number of good PEBs:        40
[    7.403972] UBI: number of bad PEBs:         0
[    7.403976] UBI: number of corrupted PEBs:   0
[    7.403981] UBI: max. allowed volumes:       128
[    7.403986] UBI: wear-leveling threshold:    4096
[    7.403991] UBI: number of internal volumes: 1
[    7.403996] UBI: number of user volumes:     1
[    7.404000] UBI: available PEBs:             0
[    7.404005] UBI: total number of reserved PEBs: 40
[    7.404010] UBI: number of PEBs reserved for bad PEB handling: 2
[    7.404015] UBI: max/mean erase counter: 711/342
[    7.404020] UBI: image sequence number:  1065175854
[    7.405174] UBI: background thread "ubi_bgt1d" started, PID 320
[    7.407958] UBIFS DBG (pid 321): ubifs_bg_thread: background thread "ubifs_bgt1_0" started, PID 321
[    7.430417] mmc_host mmc0: [1205:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v [    7.447947] UBIFS: recovery needed
[    7.456321] mmc_host mmc0: Bus speed (slot 0) = 50000000Hz (slot req 100000Hz, actual 100000HZ div = 250)
[    7.422149] UBIFS: recovery completed
[    7.422170] UBIFS: mounted UBI device 1, volume 0, name "rw_volume"
[    7.422180] UBIFS: file system size:   3047424 bytes (2976 KiB, 2 MiB, 24 LEBs)
[    7.422188] UBIFS: journal size:       1015809 bytes (992 KiB, 0 MiB, 6 LEBs)
[    7.422195] UBIFS: media format:       w4/r0 (latest is w4/r0)
[    7.422201] UBIFS: default compressor: lzo
[    7.422207] UBIFS: reserved for root:  143937 bytes (140 KiB)
[    7.422214] UBIFS DBG (pid 269): mount_ubifs: compiled on:         Dec  8 2014 at 17:01:40
[    7.422221] UBIFS DBG (pid 269): mount_ubifs: min. I/O unit size:  2048 bytes
[    7.422227] UBIFS DBG (pid 269): mount_ubifs: max. write size:     2048 bytes
[    7.422235] UBIFS DBG (pid 269): mount_ubifs: LEB size:            126976 bytes (124 KiB)
[    7.422241] UBIFS DBG (pid 269): mount_ubifs: data journal heads:  1
[    7.422250] UBIFS DBG (pid 269): mount_ubifs: UUID:                683A818A-F0AE-4E55-940F-366FFC30E09E
[    7.422256] UBIFS DBG (pid 269): mount_ubifs: big_lpt              0
[    7.422263] UBIFS DBG (pid 269): mount_ubifs: log LEBs:            3 (3 - 5)
[    7.422270] UBIFS DBG (pid 269): mount_ubifs: LPT area LEBs:       2 (6 - 7)
[    7.422277] UBIFS DBG (pid 269): mount_ubifs: orphan area LEBs:    2 (8 - 9)
[    7.422284] UBIFS DBG (pid 269): mount_ubifs: main area LEBs:      24 (10 - 33)
[    7.422290] UBIFS DBG (pid 269): mount_ubifs: index LEBs:          7
[    7.422298] UBIFS DBG (pid 269): mount_ubifs: total index bytes:   38680 (37 KiB, 0 MiB)
[    7.422305] UBIFS DBG (pid 269): mount_ubifs: key hash type:       0
[    7.422310] UBIFS DBG (pid 269): mount_ubifs: tree fanout:         8
[    7.422316] UBIFS DBG (pid 269): mount_ubifs: reserved GC LEB:     24
[    7.422322] UBIFS DBG (pid 269): mount_ubifs: first main LEB:      10
[    7.422328] UBIFS DBG (pid 269): mount_ubifs: max. znode size      240
[    7.422334] UBIFS DBG (pid 269): mount_ubifs: max. index node size 192
[    7.422342] UBIFS DBG (pid 269): mount_ubifs: node sizes:          data 48, inode 160, dentry 56
[    7.422351] UBIFS DBG (pid 269): mount_ubifs: node sizes:          trun 56, sb 4096, master 512
[    7.422359] UBIFS DBG (pid 269): mount_ubifs: node sizes:          ref 64, cmt. start 32, orph 32
[    7.422367] UBIFS DBG (pid 269): mount_ubifs: max. node sizes:     data 4144, inode 4256 dentry 312, idx 188
[    7.422374] UBIFS DBG (pid 269): mount_ubifs: dead watermark:      2048
[    7.422380] UBIFS DBG (pid 269): mount_ubifs: dark watermark:      6144
[    7.422386] UBIFS DBG (pid 269): mount_ubifs: LEB overhead:        2656
[    7.422394] UBIFS DBG (pid 269): mount_ubifs: max. dark space:     147456 (144 KiB, 0 MiB)
[    7.422402] UBIFS DBG (pid 269): mount_ubifs: maximum bud bytes:   634881 (620 KiB, 0 MiB)
[    7.422410] UBIFS DBG (pid 269): mount_ubifs: BG commit bud bytes: 507905 (496 KiB, 0 MiB)
[    7.422417] UBIFS DBG (pid 269): mount_ubifs: current bud bytes    161792 (158 KiB, 0 MiB)
[    7.422424] UBIFS DBG (pid 269): mount_ubifs: max. seq. number:    180703
[    7.422430] UBIFS DBG (pid 269): mount_ubifs: commit number:       8287
[    7.457329] rtc reset 0
[    7.466860] drime4-pinmux drime4-pinmux: pin SLCD_RESET_CON already requested by DRIME4*:42; cannot claim for DRIME4*:42
[    7.466879] drime4-pinmux drime4-pinmux: pin-43 (DRIME4*:42) status -22
[    7.466984] drime4-pinmux drime4-pinmux: pin UART1_CTS_CON already requested by DRIME4*:90; cannot claim for DRIME4*:90
[    7.466995] drime4-pinmux drime4-pinmux: pin-111 (DRIME4*:90) status -22
[    7.467016] drime4-pinmux drime4-pinmux: pin UART1_RTS_CON already requested by DRIME4*:91; cannot claim for DRIME4*:91
[    7.467026] drime4-pinmux drime4-pinmux: pin-112 (DRIME4*:91) status -22
[    7.467046] drime4-pinmux drime4-pinmux: pin SLCD_DATA4_CON already requested by DRIME4*:52; cannot claim for DRIME4*:52
[    7.467056] drime4-pinmux drime4-pinmux: pin-53 (DRIME4*:52) status -22
[    7.739018] keymask_status [0]
[    7.694270] jack jack: jack event CHGDET=mmc
[    7.694334] jack jack: jack event CHGDET=mmc
[    7.716279] mmc_host mmc1: [1205:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v [    7.744439] mmc_host mmc1: Bus speed (slot 0) = 13500000Hz (slot req 400000Hz, actual 397058HZ div = 17)
[    7.774307] mmc_host mmc1: [1205:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v [    7.832483] mmc_host mmc1: [1229:dw_mci_start_signal_voltage_switch()] current voltage : 1.8v [    7.954195] dw_mmc_sdcard dw_mmc_sdcard.0: dw_mci_start_command:sd switching error scenario
[    7.992779] dw_mmc_sdcard dw_mmc_sdcard.0: dw_mci_start_command:sd switching error scenario
[    7.992815] samsung card (manfid : 27, oemid : 21325) flag
[    7.992834] mmc1: new ultra high speed SDR104 SDHC card at address 0001
[    7.993180] mmcblk0: mmc1:0001 EB1QT 29.8 GiB
[    7.993749] mmc_host mmc1: Bus speed (slot 0) = 162000000Hz (slot req 162000000Hz, actual 162000000HZ div = 0)
[    7.996099]  mmcblk0: p1
[    8.009537]  mmcblk0: p1
[    8.014466] FAT_cache_get: buf_bh is null
[    8.016499] buf_cache_get: buf_bh is null
[    8.016761] buf_cache_get: buf_bh is null
[    8.017735] buf_cache_get: buf_bh is null
[    8.017767] buf_cache_get: buf_bh is null
[    8.017790] buf_cache_get: buf_bh is null
[    8.017811] buf_cache_get: buf_bh is null
[    7.979086] FAT_cache_get: buf_bh is null
[    7.979553] buf_cache_get: buf_bh is null
[    7.980170] FAT_cache_get: buf_bh is null
[    7.980485] buf_cache_get: buf_bh is null
[    7.988772] FAT_cache_get: buf_bh is null
[    7.989216] buf_cache_get: buf_bh is null
[    7.990282] buf_cache_get: buf_bh is null
[    7.990554] buf_cache_get: buf_bh is null
[    7.990585] buf_cache_get: buf_bh is null
[    8.034538] buf_cache_get: buf_bh is null
[    8.034578] buf_cache_get: buf_bh is null
[    8.034601] buf_cache_get: buf_bh is null
[    8.035287] buf_cache_get: buf_bh is null
[    8.278717] FAT_cache_get: buf_bh is null
[    8.267047] FAT_cache_get: buf_bh is null
[    8.288051] FAT_cache_get: buf_bh is null
[    8.300196] FAT_cache_get: buf_bh is null
[    8.647985] FAT_cache_get: buf_bh is null
[    8.876160] launchpad_prelo (369): /proc/369/oom_adj is deprecated, please use /proc/369/oom_score_adj instead.
[    9.072067] FAT_cache_get: buf_bh is null
[    9.361499] FAT_cache_get: buf_bh is null
[    9.396089] FAT_cache_get: buf_bh is null
[   11.401620] cfg80211: Calling CRDA to update world regulatory domain
[   11.401677] cfg80211: World regulatory domain updated:
[   11.401686] cfg80211:     (start_freq - end_freq @ bandwidth), (max_antenna_gain, max_eirp)
[   11.401696] cfg80211:     (2402000 KHz - 2472000 KHz @ 40000 KHz), (300 mBi, 2000 mBm)
[   11.401704] cfg80211:     (2457000 KHz - 2482000 KHz @ 20000 KHz), (300 mBi, 2000 mBm)
[   11.401712] cfg80211:     (2474000 KHz - 2494000 KHz @ 20000 KHz), (300 mBi, 2000 mBm)
[   11.401720] cfg80211:     (5140000 KHz - 5360000 KHz @ 40000 KHz), (N/A, 3000 mBm)
[   11.401727] cfg80211:     (5460000 KHz - 5860000 KHz @ 40000 KHz), (N/A, 3000 mBm)
[   11.415140] cfg80211: Calling CRDA for country: RU
[   11.415229] cfg80211: Regulatory domain changed to country: RU
[   11.415240] cfg80211:     (start_freq - end_freq @ bandwidth), (max_antenna_gain, max_eirp)
[   11.415249] cfg80211:     (2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A, 2000 mBm)
[   11.415257] cfg80211:     (5170000 KHz - 5250000 KHz @ 20000 KHz), (N/A, 2000 mBm)
[   11.415264] cfg80211:     (5250000 KHz - 5330000 KHz @ 20000 KHz), (N/A, 2000 mBm)
[   11.415271] cfg80211:     (5650000 KHz - 5710000 KHz @ 20000 KHz), (N/A, 2000 mBm)
[   11.415278] cfg80211:     (5735000 KHz - 5815000 KHz @ 20000 KHz), (N/A, 2000 mBm)
[   11.665509] ath6kl: [1751:ath6kl_sdio_init_drime4()] Enter
[   11.665664] ath6kl: [1701:ath6kl_pm_probe()]
[   11.665675] ath6kl: [1657:wlan_setup_power()] on
[   11.684812] sdhci_s3c_force_presence_change : Enter
[   11.690787] ath6kl: [1687:wlan_setup_power()] exit
[   11.700405] mmc_host mmc0: [1205:dw_mci_start_signal_voltage_switch()] current voltage : 3.3v [   11.725796] mmc_host mmc0: Bus speed (slot 0) = 50000000Hz (slot req 400000Hz, actual 396825HZ div = 63)
[   11.758877] mmc0: queuing unknown CIS tuple 0x01 (3 bytes)
[   11.766588] mmc0: queuing unknown CIS tuple 0x1a (5 bytes)
[   11.769695] mmc0: queuing unknown CIS tuple 0x1b (8 bytes)
[   11.770328] mmc0: queuing unknown CIS tuple 0x14 (0 bytes)
[   11.771300] mmc_host mmc0: Bus speed (slot 0) = 50000000Hz (slot req 50000000Hz, actual 50000000HZ div = 0)
[   11.772552] mmc0: queuing unknown CIS tuple 0x80 (1 bytes)
[   11.772622] mmc0: queuing unknown CIS tuple 0x81 (1 bytes)
[   11.772689] mmc0: queuing unknown CIS tuple 0x82 (1 bytes)
[   11.772726] mmc0: new high speed SDIO card at address 0001
[   11.773135] ath6kl: [1483:ath6kl_sdio_probe()] sdio probe
[   11.773253] ath6kl: [833:ath6kl_sdio_config()] sdio config
[   11.773345] ath6kl: [1901:ath6kl_core_init()] core init
[   11.804986] ath6kl: ath6kl_readwrite_file: file /mnt/mmc/bdata.bin filp_open error (file might not be existed)
[   11.805007] ath6kl: [786:ath6kl_fetch_board_file()] boarddata filename is ath6k/AR6003/hw2.1.1/bdata-nx300.bin
[   11.812420] ath6kl: ath6kl_mangle_mac_address: Read Mac Address on /data/misc/wifi/mac.info - 18
[   11.812791] cfg80211: Updating information on frequency 2412 MHz for a 20 MHz width channel with regulatory rule:
[   11.812805] cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
[   11.812813] cfg80211: Updating information on frequency 2417 MHz for a 20 MHz width channel with regulatory rule:
[   11.812822] cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
[   11.812829] cfg80211: Updating information on frequency 2422 MHz for a 20 MHz width channel with regulatory rule:
[   11.812838] cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
[   11.812844] cfg80211: Updating information on frequency 2427 MHz for a 20 MHz width channel with regulatory rule:
[   11.812852] cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
[   11.812858] cfg80211: Updating information on frequency 2432 MHz for a 20 MHz width channel with regulatory rule:
[   11.812866] cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
[   11.812872] cfg80211: Updating information on frequency 2437 MHz for a 20 MHz width channel with regulatory rule:
[   11.812879] cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
[   11.812886] cfg80211: Updating information on frequency 2442 MHz for a 20 MHz width channel with regulatory rule:
[   11.812893] cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
[   11.812899] cfg80211: Updating information on frequency 2447 MHz for a 20 MHz width channel with regulatory rule:
[   11.812907] cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
[   11.812913] cfg80211: Updating information on frequency 2452 MHz for a 20 MHz width channel with regulatory rule:
[   11.812920] cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
[   11.812926] cfg80211: Updating information on frequency 2457 MHz for a 20 MHz width channel with regulatory rule:
[   11.812933] cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
[   11.813483] cfg80211: Updating information on frequency 2462 MHz for a 20 MHz width channel with regulatory rule:
[   11.813500] cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
[   11.813507] cfg80211: Updating information on frequency 2467 MHz for a 20 MHz width channel with regulatory rule:
[   11.813516] cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
[   11.813523] cfg80211: Updating information on frequency 2472 MHz for a 20 MHz width channel with regulatory rule:
[   11.813531] cfg80211: 2402000 KHz - 2482000 KHz @ 40000 KHz), (N/A mBi, 2000 mBm)
[   11.813538] cfg80211: Disabling freq 2484 MHz
[   11.813544] cfg80211: Disabling freq 5170 MHz
[   11.813550] cfg80211: Updating information on frequency 5180 MHz for a 20 MHz width channel with regulatory rule:
[   11.813558] cfg80211: 5170000 KHz - 5250000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813565] cfg80211: Updating information on frequency 5190 MHz for a 20 MHz width channel with regulatory rule:
[   11.813573] cfg80211: 5170000 KHz - 5250000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813579] cfg80211: Updating information on frequency 5200 MHz for a 20 MHz width channel with regulatory rule:
[   11.813587] cfg80211: 5170000 KHz - 5250000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813593] cfg80211: Updating information on frequency 5210 MHz for a 20 MHz width channel with regulatory rule:
[   11.813600] cfg80211: 5170000 KHz - 5250000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813606] cfg80211: Updating information on frequency 5220 MHz for a 20 MHz width channel with regulatory rule:
[   11.813614] cfg80211: 5170000 KHz - 5250000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813620] cfg80211: Updating information on frequency 5230 MHz for a 20 MHz width channel with regulatory rule:
[   11.813628] cfg80211: 5170000 KHz - 5250000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813634] cfg80211: Updating information on frequency 5240 MHz for a 20 MHz width channel with regulatory rule:
[   11.813642] cfg80211: 5170000 KHz - 5250000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813648] cfg80211: Updating information on frequency 5260 MHz for a 20 MHz width channel with regulatory rule:
[   11.813656] cfg80211: 5250000 KHz - 5330000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813663] cfg80211: Updating information on frequency 5280 MHz for a 20 MHz width channel with regulatory rule:
[   11.813670] cfg80211: 5250000 KHz - 5330000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813677] cfg80211: Updating information on frequency 5300 MHz for a 20 MHz width channel with regulatory rule:
[   11.813684] cfg80211: 5250000 KHz - 5330000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813691] cfg80211: Updating information on frequency 5320 MHz for a 20 MHz width channel with regulatory rule:
[   11.813698] cfg80211: 5250000 KHz - 5330000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813704] cfg80211: Disabling freq 5500 MHz
[   11.813709] cfg80211: Disabling freq 5520 MHz
[   11.813714] cfg80211: Disabling freq 5540 MHz
[   11.813719] cfg80211: Disabling freq 5560 MHz
[   11.813724] cfg80211: Disabling freq 5580 MHz
[   11.813729] cfg80211: Disabling freq 5600 MHz
[   11.813733] cfg80211: Disabling freq 5620 MHz
[   11.813738] cfg80211: Disabling freq 5640 MHz
[   11.813744] cfg80211: Updating information on frequency 5660 MHz for a 20 MHz width channel with regulatory rule:
[   11.813752] cfg80211: 5650000 KHz - 5710000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813759] cfg80211: Updating information on frequency 5680 MHz for a 20 MHz width channel with regulatory rule:
[   11.813766] cfg80211: 5650000 KHz - 5710000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813773] cfg80211: Updating information on frequency 5700 MHz for a 20 MHz width channel with regulatory rule:
[   11.813780] cfg80211: 5650000 KHz - 5710000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813787] cfg80211: Updating information on frequency 5745 MHz for a 20 MHz width channel with regulatory rule:
[   11.813794] cfg80211: 5735000 KHz - 5815000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813801] cfg80211: Updating information on frequency 5765 MHz for a 20 MHz width channel with regulatory rule:
[   11.813808] cfg80211: 5735000 KHz - 5815000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813815] cfg80211: Updating information on frequency 5785 MHz for a 20 MHz width channel with regulatory rule:
[   11.813822] cfg80211: 5735000 KHz - 5815000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813829] cfg80211: Updating information on frequency 5805 MHz for a 20 MHz width channel with regulatory rule:
[   11.813836] cfg80211: 5735000 KHz - 5815000 KHz @ 20000 KHz), (N/A mBi, 2000 mBm)
[   11.813841] cfg80211: Disabling freq 5825 MHz
[   11.813846] cfg80211: Disabling freq 5920 MHz
[   11.813851] cfg80211: Disabling freq 5940 MHz
[   11.813856] cfg80211: Disabling freq 5960 MHz
[   11.813861] cfg80211: Disabling freq 5980 MHz
[   11.813866] cfg80211: Disabling freq 6000 MHz
[   11.813871] cfg80211: Disabling freq 6020 MHz
[   11.813875] cfg80211: Disabling freq 6040 MHz
[   11.813880] cfg80211: Disabling freq 6060 MHz
[   11.813885] cfg80211: Disabling freq 6080 MHz
[   11.817472] ath6kl: [1379:init_netdev()] ETH_HLEN-{14} + sizeof(struct ath6kl_llc_snap_hdr)-{8} + sizeof(struct wmi_data_hdr)-{6} + HTC_HDR_LENGTH-{6} + WMI_MAX_TX_META_SZ-{12} + ATH6KL_HTC_ALIGN_BYTES-{4} = 52
[   11.823142] ath6kl: temporary war to avoid sdio crc error
[   11.906371] ath6kl: [48:ath6kl_set_reg_dmn()] reg domain: 0x8283
[   11.908382] ath6kl: [3758:ath6kl_wmi_control_rx()] WMI_READY_EVENTID
[   11.908402] ath6kl: [596:ath6kl_ready_event()] mac addr = aa:bb:cc:dd:ee:ff
[   11.908457] ath6kl: ar6003 hw 2.1.1 sdio fw 3.2.0.30021 api 3
[   11.908878] ath6kl: [1564:ath6kl_sdio_probe()] wmi is ready
[   11.918291] ath6kl: [3790:ath6kl_wmi_control_rx()] WMI_REGDOMAIN_EVENTID
[   11.918314] ath6kl: [959:ath6kl_wmi_regdomain_event()] Country alpha2 being used: RU
[   11.918342] cfg80211: Calling CRDA for country: RU
[   12.194219] ath6kl: [1128:ath6kl_open()] Enter
[   12.194235] ath6kl: [1134:ath6kl_open()] wmi is ready
nx300:/#
```