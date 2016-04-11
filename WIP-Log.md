Work in progress dmesg log
----
[    0.581485] hctosys: unable to open rtc device (rtc0)   
[    0.582572] Freeing unused kernel memory: 6080K (c000000000e90000 - c000000001480000)   
[    0.592917] random: systemd-udevd urandom read with 20 bits of entropy available   
[    0.626820] ibmvscsi 30000003: SRP_VERSION: 16.a   
[    0.627171] ibmvscsi 30000003: Maximum ID: 64 Maximum LUN: 32 Maximum Channel: 3   
[    0.627179] scsi host0: IBM POWER Virtual SCSI Adapter 1.5.9   
[    0.627568] ibmvscsi 30000003: partner initialization complete   
[    0.627612] ibmvscsi 30000003: host srp version: 16.a, host partition z2434evios (1), OS 3, max io 262144   
[    0.627681] ibmvscsi 30000003: Client reserve enabled   
[    0.627693] ibmvscsi 30000003: sent SRP login   
[    0.627731] ibmvscsi: loginrsp - max_it_iu_len: 100 tag:c0000001faf00760   
[    0.627736] ibmvscsi 30000003: SRP_LOGIN succeeded   
[    0.627740] ibmvscsi: login_rsp, req:c3   
<SNIP>
[    0.645281] ibmvscsis: Probe for UA 0x3000000e   
[    0.645285] ibmvscsis: probe- adapter: c0000001f375b800, target:c0000001f3732080, tpg:c0000001f39e5000, tport:c0000001f3854000 tport_name:3000000e   
[    0.645288] ibmvscsis: Probe: liobn 0x1000000e, riobn 0x1300000e   
[    0.650536] ibmvscsis: Partner adapter not ready   
[    0.650686] ibmvscsis: failed crq_queue_create ret: 0   
[    0.650687] ibmvscsis: ibmvscsis_send_crq(0x3000000e, 0xc001000000000000, 0x0000000000000000)   
[    0.650691] ibmvscsis: ibmvcsis_send_crq rc = 0x2   
[    0.650692] ibmvscsis: Failed to send CRQ message   
[    0.666399] scsi 0:0:2:0: Direct-Access     AIX      VDASD            0001 PQ: 0 ANSI: 3   
[    0.728057] sd 0:0:1:0: [sda] 209715200 512-byte logical blocks: (107 GB/100 GiB)   
[    0.728092] sd 0:0:1:0: Attached scsi generic sg0 type 0   
[    0.728113] sd 0:0:1:0: [sda] Write Protect is off   
[    0.728118] sd 0:0:1:0: [sda] Mode Sense: 17 00 00 08   
[    0.728167] sd 0:0:1:0: [sda] Cache data unavailable   
[    0.728173] sd 0:0:1:0: [sda] Assuming drive cache: write through   
[    0.728459] sd 0:0:2:0: Attached scsi generic sg1 type 0   
[    0.728468] sd 0:0:2:0: [sdb] 10485760 512-byte logical blocks: (5.37 GB/5.00 GiB)   
[    0.728515] sd 0:0:2:0: [sdb] Write Protect is off   
[    0.728521] sd 0:0:2:0: [sdb] Mode Sense: 17 00 00 08   
[    0.728568] sd 0:0:2:0: [sdb] Cache data unavailable   
[    0.728572] sd 0:0:2:0: [sdb] Assuming drive cache: write through   
[    0.742256] sd 0:0:2:0: [sdb] Attached SCSI disk   
[    0.749935]  sda: sda1 sda2 sda3   
[    0.750350] sd 0:0:1:0: [sda] Attached SCSI disk   
[    1.364017] EXT4-fs (dm-0): mounted filesystem with ordered data mode. Opts: (null)   
[    1.473076] random: nonblocking pool is initialized   
[    1.872848] systemd[1]: systemd 229 running in system mode. (+PAM +AUDIT +SELINUX +IMA +APPARMOR +SMACK +SYSVINIT +UTMP +LIBCRYPTSETUP +GCRYPT +GNUTLS +ACL +XZ -LZ4 +SECCOMP +BLKID +ELFUTILS +KMOD -IDN)   
[    1.872966] systemd[1]: Detected architecture ppc64-le.   
[    1.873241] systemd[1]: Set hostname to <z2434ep2>.   
[    2.482562] systemd[1]: Listening on /dev/initctl Compatibility Named Pipe.   
[    2.482602] systemd[1]: Reached target User and Group Name Lookups.   
[    2.482624] systemd[1]: Listening on LVM2 metadata daemon socket.   
[    2.482639] systemd[1]: Listening on fsck to fsckd communication Socket.   
[    2.482712] systemd[1]: Listening on Journal Audit Socket.   
[    2.482744] systemd[1]: Started Forward Password Requests to Wall Directory Watch.   
[    2.482776] systemd[1]: Listening on Journal Socket.   
[    2.482803] systemd[1]: Listening on Device-mapper event daemon FIFOs.   
[    2.482895] systemd[1]: Created slice System Slice.   
[    2.498160] systemd[1]: Mounting Huge Pages File System...   
[    2.498746] systemd[1]: Started Read required files in advance.   
[    2.578224] systemd[1]: Starting Load Kernel Modules...   
[    2.578289] systemd[1]: Listening on Journal Socket (/dev/log).   
[    2.578817] systemd[1]: Starting Uncomplicated firewall...   
[    2.579263] systemd[1]: Starting LSB: Create aliases for SCSI devices under /dev/scsi...   
[    2.579289] systemd[1]: Listening on udev Kernel Socket.   
[    2.579830] systemd[1]: Starting Create list of required static device nodes for the current kernel...   
[    2.580032] systemd[1]: Set up automount Arbitrary Executable File Formats File System Automount Point.   
[    2.580484] systemd[1]: Starting Monitoring of LVM2 mirrors, snapshots etc. using dmeventd or progress polling...   
[    2.580498] systemd[1]: Reached target Encrypted Volumes.   
[    2.580602] systemd[1]: Created slice system-systemd\x2dfsck.slice.   
[    2.580702] systemd[1]: Created slice system-serial\x2dgetty.slice.   
[    2.580786] systemd[1]: Created slice User and Session Slice.   
[    2.580798] systemd[1]: Reached target Slices.   
[    2.580892] systemd[1]: Created slice system-getty.slice.   
[    2.606983] systemd[1]: Mounting POSIX Message Queue File System...   
[    2.607064] systemd[1]: Listening on udev Control Socket.   
[    2.607713] systemd[1]: Mounting Debug File System...   
[    2.607794] systemd[1]: Listening on Syslog Socket.   
[    2.608658] systemd[1]: Starting Journal Service...   
[    2.608700] systemd[1]: Listening on LVM2 poll daemon socket.   
[    2.611097] systemd[1]: Mounted Huge Pages File System.   
[    2.611159] systemd[1]: Mounted POSIX Message Queue File System.   
[    2.611204] systemd[1]: Mounted Debug File System.   
[    2.634537] systemd[1]: Started Uncomplicated firewall.   
[    2.644664] systemd[1]: Started Create list of required static device nodes for the current kernel.   
[    2.666275] systemd[1]: Starting Create Static Device Nodes in /dev...   
[    2.684962] Loading iSCSI transport class v2.0-870.   
[    2.787444] iscsi: registered transport (tcp)   
[    2.797567] systemd[1]: Started Journal Service.   
[    3.011517] iscsi: registered transport (iser)   
[    3.308639] EXT4-fs (dm-0): re-mounted. Opts: errors=remount-ro   
[    3.351869] systemd-journald[570]: Received request to flush runtime journal from PID 1   
[    3.502164] pseries_rng: Registering IBM pSeries RNG driver   
[    3.670224] rtc-generic rtc-generic: rtc core: registered rtc-generic as rtc0   
[    3.752827] Adding 4292544k swap on /dev/mapper/z2434ep2--vg-swap_1.  Priority:-1 extents:1 across:4292544k FS   
[    3.914575] EXT4-fs (sda2): mounting ext2 file system using the ext4 subsystem   
[    3.922409] EXT4-fs (sda2): mounted filesystem without journal. Opts: (null)   
[    4.397446] audit: type=1400 audit(1460388199.392:2): apparmor="STATUS" operation="profile_load" name="/sbin/dhclient" pid=944 comm="apparmor_parser"   
[    4.397455] audit: type=1400 audit(1460388199.392:3): apparmor="STATUS" operation="profile_load" name="/usr/lib/NetworkManager/nm-dhcp-client.action" pid=944 comm="apparmor_parser"   
[    4.397461] audit: type=1400 audit(1460388199.392:4): apparmor="STATUS" operation="profile_load" name="/usr/lib/NetworkManager/nm-dhcp-helper" pid=944 comm="apparmor_parser"   
[    4.397465] audit: type=1400 audit(1460388199.392:5): apparmor="STATUS" operation="profile_load" name="/usr/lib/connman/scripts/dhclient-script" pid=944 comm="apparmor_parser"   
[    4.412079] audit: type=1400 audit(1460388199.408:6): apparmor="STATUS" operation="profile_load"  name="/usr/sbin/tcpdump" pid=944 comm="apparmor_parser"   
[    6.147282] DCCP: Activated CCID 2 (TCP-like)   
[    6.948034] nf_conntrack version 0.5.0 (65536 buckets, 262144 max)   
[    6.974180] openvswitch: Open vSwitch switching datapath   
[    7.533703] Target_Core_ConfigFS: REGISTER -> group: d0000000017d54f8 name: iscsi   
[    7.533707] target_core_register_fabric() trying autoload for iscsi   
[    7.566737] Setup generic discovery   
[    7.566739] Setup generic wwn   
[    7.566740] Setup generic wwn_fabric_stats   
[    7.566742] Setup generic tpg   
[    7.566743] Setup generic tpg_base      
[    7.566744] Setup generic tpg_port   
[    7.566745] Setup generic tpg_port_stat   
[    7.566746] Setup generic tpg_lun   
[    7.566747] Setup generic tpg_np   
[    7.566748] Setup generic tpg_np_base   
[    7.566749] Setup generic tpg_attrib   
[    7.566750] Setup generic tpg_auth   
[    7.566751] Setup generic tpg_param   
[    7.566752] Setup generic tpg_nacl   
[    7.566753] Setup generic tpg_nacl_base   
[    7.566753] Setup generic tpg_nacl_attrib   
[    7.566754] Setup generic tpg_nacl_auth   
[    7.566755] Setup generic tpg_nacl_param   
[    7.566756] Setup generic tpg_nacl_stat   
[    7.566757] Setup generic tpg_mappedlun   
[    7.566758] Setup generic tpg_mappedlun_stat   
[    7.566774] TARGET_CORE[iSCSI]: Allocated portal_group for endpoint: (null), Proto: -1, Portal Tag: 1   
[    7.566924] Target_Core_ConfigFS: REGISTER -> Located fabric: iscsi   
[    7.566929] Target_Core_ConfigFS: REGISTER tfc_wwn_cit -> c0000001ee84a138   
[    7.566932] Target_Core_ConfigFS: REGISTER -> Allocated Fabric: iscsi   
[    7.567425] Target_Core_ConfigFS: REGISTER -> group: d0000000017d54f8 name: usb_gadget   
[    7.567427] target_core_register_fabric() trying autoload for usb_gadget   
[    7.567429] target_core_get_fabric() failed for usb_gadget   
[    7.567774] Target_Core_ConfigFS: REGISTER -> group: d0000000017d54f8 name: qla2xxx   
[    7.567775] target_core_register_fabric() trying autoload for qla2xxx   
[    7.567777] target_core_get_fabric() failed for qla2xxx   
[    7.568136] Target_Core_ConfigFS: REGISTER -> group: d0000000017d54f8 name: srpt   
[    7.568137] target_core_register_fabric() trying autoload for srpt   
[    7.568139] target_core_get_fabric() failed for srpt   
[    7.568331] Target_Core_ConfigFS: REGISTER -> group: d0000000017d54f8 name: loopback   
[    7.568332] target_core_register_fabric() trying autoload for loopback   
[    7.575172] Setup generic discovery   
[    7.575174] Setup generic wwn   
[    7.575175] Setup generic wwn_fabric_stats   
[    7.575176] Setup generic tpg   
[    7.575177] Setup generic tpg_base   
[    7.575178] Setup generic tpg_port   
[    7.575179] Setup generic tpg_port_stat   
[    7.575180] Setup generic tpg_lun   
[    7.575181] Setup generic tpg_np   
[    7.575182] Setup generic tpg_np_base   
[    7.575183] Setup generic tpg_attrib   
[    7.575184] Setup generic tpg_auth   
[    7.575185] Setup generic tpg_param   
[    7.575186] Setup generic tpg_nacl   
[    7.575187] Setup generic tpg_nacl_base   
[    7.575188] Setup generic tpg_nacl_attrib   
[    7.575189] Setup generic tpg_nacl_auth   
[    7.575190] Setup generic tpg_nacl_param   
[    7.575191] Setup generic tpg_nacl_stat   
[    7.575192] Setup generic tpg_mappedlun   
[    7.575193] Setup generic tpg_mappedlun_stat   
[    7.575316] Target_Core_ConfigFS: REGISTER -> Located fabric: loopback   
[    7.575320] Target_Core_ConfigFS: REGISTER tfc_wwn_cit -> c0000001eea69138   
[    7.575323] Target_Core_ConfigFS: REGISTER -> Allocated Fabric: loopback   
[    7.581973] Target_Core_ConfigFS: REGISTER -> group: d0000000017d54f8 name: ibmvscsis   
[    7.581977] Target_Core_ConfigFS: REGISTER -> Located fabric: ibmvscsis   
[    7.581978] Target_Core_ConfigFS: REGISTER tfc_wwn_cit -> c0000001f39e4938   
[    7.581980] Target_Core_ConfigFS: REGISTER -> Allocated Fabric: ibmvscsis   
[    7.582376] Target_Core_ConfigFS: REGISTER -> group: d0000000017d54f8 name: vhost   
[    7.582378] target_core_register_fabric() trying autoload for vhost   
[    7.582380] target_core_get_fabric() failed for vhost   
[    7.582649] Target_Core_ConfigFS: REGISTER -> group: d0000000017d54f8 name: fc   
[    7.582651] target_core_register_fabric() trying autoload for fc   
[    7.582652] target_core_get_fabric() failed for fc   
[    7.661559] Target_Core_ConfigFS: DEREGISTER -> Looking up iscsi in tf list   
[    7.661562] Target_Core_ConfigFS: DEREGISTER -> located fabric: iscsi   
[    7.661564] Target_Core_ConfigFS: DEREGISTER -> Releasing ci iscsi   
[    7.662152] TARGET_CORE[iSCSI]: Deallocating portal_group for endpoint: (null), Proto: -1, Portal Tag: 1   
[    7.730767] Target_Core_ConfigFS: DEREGISTER -> Looking up loopback in tf list   
[    7.730770] Target_Core_ConfigFS: DEREGISTER -> located fabric: loopback   
[    7.730771] Target_Core_ConfigFS: DEREGISTER -> Releasing ci loopback   
[    7.808962] Target_Core_ConfigFS: DEREGISTER -> Looking up ibmvscsis in tf list   
[    7.808964] Target_Core_ConfigFS: DEREGISTER -> located fabric: ibmvscsis   
[    7.808966] Target_Core_ConfigFS: DEREGISTER -> Releasing ci ibmvscsis   
[    7.809527] ibmvscsis: Unregister IBM virtual SCSI driver   
[    7.809537] ibmvscsis:rem- adapter: c0000001f375b800, target:c0000001f3732080, tpg:c0000001f39e5000, tport:c0000001f3854000   
[    7.903484] TARGET_CORE[0]: Released ConfigFS Fabric Infrastructure   
[    7.903516] CORE_HBA[0] - Detached Ramdisk HBA: 0 from Generic Target Core   
[    7.903518] CORE_HBA[0] - Detached HBA from Generic Target Core   
[    8.100580] TARGET_CORE[0]: Loading Generic Kernel Storage Engine: v5.0 on Linux/ppc64le on 4.5.0-rc5-custom   
[    8.100816] TARGET_CORE[0]: Initialized ConfigFS Fabric Infrastructure: v5.0 on Linux/ppc64le on 4.5.0-rc5-custom   
[    8.100818] Setup generic dev   
[    8.100819] Setup generic dev_attrib   
[    8.100820] Setup generic dev_pr   
[    8.100821] Setup generic dev_wwn   
[    8.100822] Setup generic dev_alua_tg_pt_gps   
[    8.100823] Setup generic dev_stat   
[    8.100824] TCM: Registered subsystem plugin: rd_mcp struct module:           (null)   
[    8.100826] CORE_HBA[0] - TCM Ramdisk HBA Driver v4.0 on Generic Target Core Stack v5.0   
[    8.100827] CORE_HBA[0] - Attached HBA to Generic Target Core   
[    8.100830] RAMDISK: Referencing Page Count: 8   
[    8.100832] RAMDISK: Setting NULLIO flag: 1   
[    8.100833] CORE_RD[0] - Added TCM MEMCPY Ramdisk Device ID: 0 of 8 pages in 0 tables, 524288 total bytes   
[    8.100835] Rounding down aligned max_sectors from 4294967295 to 4294967168   
[    8.100868]   Vendor: LIO-ORG   
[    8.100870]   Model: RAMDISK-MCP   
[    8.100871]   Revision: 4.0   
[    8.100873]   Type:   Direct-Access   
[    8.107263] Setup generic dev   
[    8.107266] Setup generic dev_attrib   
[    8.107267] Setup generic dev_pr   
[    8.107269] Setup generic dev_wwn   
[    8.107270] Setup generic dev_alua_tg_pt_gps   
[    8.107271] Setup generic dev_stat   
[    8.107273] TCM: Registered subsystem plugin: pscsi struct module: d000000002f03e80   
[    8.112738] Setup generic dev   
[    8.112741] Setup generic dev_attrib   
[    8.112743] Setup generic dev_pr   
[    8.112744] Setup generic dev_wwn   
[    8.112745] Setup generic dev_alua_tg_pt_gps   
[    8.112746] Setup generic dev_stat   
[    8.112748] TCM: Registered subsystem plugin: iblock struct module: d000000002f63200   
[    8.119835] Setup generic dev   
[    8.119838] Setup generic dev_attrib   
[    8.119840] Setup generic dev_pr   
[    8.119841] Setup generic dev_wwn   
[    8.119842] Setup generic dev_alua_tg_pt_gps   
[    8.119843] Setup generic dev_stat   
[    8.119845] TCM: Registered subsystem plugin: fileio struct module: d000000002fc3180   
[    8.627594] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: iscsi      
[    8.627598] target_core_register_fabric() trying autoload for iscsi   
[    8.637013] Setup generic discovery   
[    8.637016] Setup generic wwn   
[    8.637017] Setup generic wwn_fabric_stats   
[    8.637018] Setup generic tpg   
[    8.637020] Setup generic tpg_base   
[    8.637021] Setup generic tpg_port   
[    8.637022] Setup generic tpg_port_stat   
[    8.637023] Setup generic tpg_lun   
[    8.637024] Setup generic tpg_np   
[    8.637025] Setup generic tpg_np_base   
[    8.637027] Setup generic tpg_attrib   
[    8.637028] Setup generic tpg_auth   
[    8.637029] Setup generic tpg_param   
[    8.637030] Setup generic tpg_nacl   
[    8.637031] Setup generic tpg_nacl_base   
[    8.637033] Setup generic tpg_nacl_attrib   
[    8.637034] Setup generic tpg_nacl_auth   
[    8.637035] Setup generic tpg_nacl_param   
[    8.637036] Setup generic tpg_nacl_stat   
[    8.637037] Setup generic tpg_mappedlun   
[    8.637039] Setup generic tpg_mappedlun_stat   
[    8.637061] TARGET_CORE[iSCSI]: Allocated portal_group for endpoint: (null), Proto: -1, Portal Tag: 1   
[    8.637237] Target_Core_ConfigFS: REGISTER -> Located fabric: iscsi   
[    8.637239] Target_Core_ConfigFS: REGISTER tfc_wwn_cit -> c0000001fafab138   
[    8.637242] Target_Core_ConfigFS: REGISTER -> Allocated Fabric: iscsi   
[    8.637537] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: usb_gadget   
[    8.637539] target_core_register_fabric() trying autoload for usb_gadget   
[    8.637540] target_core_get_fabric() failed for usb_gadget   
[    8.637776] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: qla2xxx   
[    8.637777] target_core_register_fabric() trying autoload for qla2xxx   
[    8.637778] target_core_get_fabric() failed for qla2xxx      
[    8.638190] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: srpt   
[    8.638193] target_core_register_fabric() trying autoload for srpt   
[    8.638196] target_core_get_fabric() failed for srpt   
[    8.638498] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: loopback   
[    8.638499] target_core_register_fabric() trying autoload for loopback   
[    8.640717] Setup generic discovery   
[    8.640720] Setup generic wwn   
[    8.640721] Setup generic wwn_fabric_stats   
[    8.640723] Setup generic tpg   
[    8.640724] Setup generic tpg_base   
[    8.640726] Setup generic tpg_port   
[    8.640727] Setup generic tpg_port_stat   
[    8.640728] Setup generic tpg_lun   
[    8.640730] Setup generic tpg_np   
[    8.640731] Setup generic tpg_np_base   
[    8.640733] Setup generic tpg_attrib   
[    8.640734] Setup generic tpg_auth   
[    8.640735] Setup generic tpg_param   
[    8.640737] Setup generic tpg_nacl   
[    8.640739] Setup generic tpg_nacl_base   
[    8.640741] Setup generic tpg_nacl_attrib   
[    8.640742] Setup generic tpg_nacl_auth   
[    8.640744] Setup generic tpg_nacl_param   
[    8.640745] Setup generic tpg_nacl_stat   
[    8.640746] Setup generic tpg_mappedlun   
[    8.640749] Setup generic tpg_mappedlun_stat   
[    8.640914] Target_Core_ConfigFS: REGISTER -> Located fabric: loopback   
[    8.640917] Target_Core_ConfigFS: REGISTER tfc_wwn_cit -> c0000001ee647938   
[    8.640925] Target_Core_ConfigFS: REGISTER -> Allocated Fabric: loopback   
[    8.644571] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: vhost   
[    8.644574] target_core_register_fabric() trying autoload for vhost   
[    8.644576] target_core_get_fabric() failed for vhost   
[    8.644862] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: fc   
[    8.644863] target_core_register_fabric() trying autoload for fc   
[    8.644865] target_core_get_fabric() failed for fc   
[  164.967223] IBMVSCSIS fabric module v0.1 on Linux/ppc64leon 4.5.0-rc5-custom   
[  164.967227] ibmvscsis: getsysteminfo   
[  164.967247] ibmvscsis: start register template   
[  164.967250] Setup generic discovery   
[  164.967252] Setup generic wwn   
[  164.967253] Setup generic wwn_fabric_stats   
[  164.967254] Setup generic tpg   
[  164.967256] Setup generic tpg_base   
[  164.967257] Setup generic tpg_port   
[  164.967258] Setup generic tpg_port_stat   
[  164.967259] Setup generic tpg_lun   
[  164.967260] Setup generic tpg_np   
[  164.967262] Setup generic tpg_np_base   
[  164.967263] Setup generic tpg_attrib   
[  164.967264] Setup generic tpg_auth   
[  164.967265] Setup generic tpg_param   
[  164.967267] Setup generic tpg_nacl   
[  164.967268] Setup generic tpg_nacl_base   
[  164.967269] Setup generic tpg_nacl_attrib   
[  164.967270] Setup generic tpg_nacl_auth   
[  164.967272] Setup generic tpg_nacl_param   
[  164.967273] Setup generic tpg_nacl_stat   
[  164.967274] Setup generic tpg_mappedlun   
[  164.967275] Setup generic tpg_mappedlun_stat   
[  164.967293] ibmvscsis: Probe for UA 0x3000000e   
[  164.967296] ibmvscsis: probe- adapter: c0000001f945c800, target:c0000001f9479d80, tpg:c00000000c08f000, tport:c0000001ed747600 tport_name:3000000e   
[  164.967298] ibmvscsis: Probe: liobn 0x1000000e, riobn 0x1300000e   
[  164.972679] ibmvscsis: Partner adapter not ready   
[  164.972834] ibmvscsis: failed crq_queue_create ret: 0   
[  164.972836] ibmvscsis: ibmvscsis_send_crq(0x3000000e, 0xc001000000000000, 0x0000000000000000)   
[  164.972840] ibmvscsis: ibmvcsis_send_crq rc = 0x2   
[  164.972841] ibmvscsis: Failed to send CRQ message   
[  177.116454] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: usb_gadget   
[  177.116459] target_core_register_fabric() trying autoload for usb_gadget   
[  177.116460] target_core_get_fabric() failed for usb_gadget   
[  177.116686] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: qla2xxx   
[  177.116688] target_core_register_fabric() trying autoload for qla2xxx   
[  177.116689] target_core_get_fabric() failed for qla2xxx   
[  177.117019] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: srpt   
[  177.117021] target_core_register_fabric() trying autoload for srpt   
[  177.117022] target_core_get_fabric() failed for srpt   
[  177.123228] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: ibmvscsis   
[  177.123232] Target_Core_ConfigFS: REGISTER -> Located fabric: ibmvscsis   
[  177.123233] Target_Core_ConfigFS: REGISTER tfc_wwn_cit -> c00000000c08e138   
[  177.123235] Target_Core_ConfigFS: REGISTER -> Allocated Fabric: ibmvscsis   
[  177.124249] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: vhost   
[  177.124250] target_core_register_fabric() trying autoload for vhost   
[  177.124252] target_core_get_fabric() failed for vhost   
[  177.124498] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: fc   
[  177.124500] target_core_register_fabric() trying autoload for fc   
[  177.124501] target_core_get_fabric() failed for fc   
[  188.608599] Setup generic dev   
[  188.608602] Setup generic dev_attrib   
[  188.608604] Setup generic dev_pr   
[  188.608605] Setup generic dev_wwn   
[  188.608606] Setup generic dev_alua_tg_pt_gps   
[  188.608607] Setup generic dev_stat   
[  188.608609] TCM: Registered subsystem plugin: user struct module: d0000000034a3d80   
[  188.608733] CORE_HBA[1] - Attached HBA to Generic Target Core   
[  188.633859] CORE_HBA[2] - Attached HBA to Generic Target Core   
[  188.634552] Target_Core_ConfigFS: fileio_1/LUN_0 set udev_path: /tmp/tmp.img   
[  188.634753] fileio: Adding to default ALUA LU Group: core/alua/lu_gps/default_lu_gp   
[  188.634807]   Vendor: LIO-ORG   
[  188.634809]   Model: FILEIO   
[  188.634810]   Revision: 4.0   
[  188.634811]   Type:   Direct-Access   
[  188.635037] Target_Core_ConfigFS: Set emulated VPD Unit Serial: ada637ab-0782-430a-8096-766805e74dd5   
[  194.588442] ibmvscsis: make_tport(3000000e), pointer:c0000001ed747600 tport_id:4   
[  194.588512] ibmvscsis: maketpg   
[  194.588515] ibmvscsis: make_tpg name:3000000e, tport_proto_id:4, tpgt:1   
[  194.588522] TARGET_CORE[ibmvscsis]: Allocated portal_group for endpoint: 3000000e, Proto: 4, Portal Tag: 1   
[  200.572273] ibmvscsis_TPG[1]_LUN[0] - Activated ibmvscsis Logical Unit from CORE HBA: 2   
[  202.471859] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: usb_gadget   
[  202.471864] target_core_register_fabric() trying autoload for usb_gadget   
[  202.471866] target_core_get_fabric() failed for usb_gadget   
[  202.472090] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: qla2xxx   
[  202.472092] target_core_register_fabric() trying autoload for qla2xxx   
[  202.472093] target_core_get_fabric() failed for qla2xxx   
[  202.472355] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: srpt   
[  202.472356] target_core_register_fabric() trying autoload for srpt   
[  202.472358] target_core_get_fabric() failed for srpt   
[  202.479012] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: vhost   
[  202.479017] target_core_register_fabric() trying autoload for vhost   
[  202.479018] target_core_get_fabric() failed for vhost   
[  202.479375] Target_Core_ConfigFS: REGISTER -> group: d000000002e754f8 name: fc   
[  202.479377] target_core_register_fabric() trying autoload for fc   
[  202.479379] target_core_get_fabric() failed for fc   
[  210.030068] ibmvscsis: there is an interrupt   
[  210.030079] ibmvscsis: ibmvscsis_send_crq(0x3000000e, 0xc002000000000000, 0x0000000000000000)   
[  210.030086] ibmvscsis: ibmvcsis_send_crq rc = 0x0   
[  210.032079] ibmvscsis: there is an interrupt   
[  210.032087] ibmvscsis: case viosrp mad crq: 0x80, 0x1, 0x0, 0x0, 0x0, 0x40, 0x1e000   
[  210.032089] libsrp: srp_iu_get   
[  210.032099] ibmvscsis: process srpiu   
[  210.032100] ibmvscsis: srploginreq   
[  210.032102] ibmvscsis: make nexus   
[  210.032104] ibmvscsis: make_nexus: se_sess:c0000001f7a80f00, tpg(c00000000c08f000)   
[  210.032107] ibmvsciss: initiator name:(null), se_tpg:          (null)   
[  210.032114] TARGET_CORE[ibmvscsis]->TPG[1]_LUN[0] - Adding READ-WRITE access for LUN in Demo Mode   
[  210.032120] ibmvscsis_TPG[1] - Added DYNAMIC ACL with TCQ Depth: 1 for ibmvscsis Initiator Node: 3000000e   
[  210.032123] TARGET_CORE[ibmvscsis]: Registered fabric_sess_ptr: c00000000c08f000   
[  210.032125] ibmvscsis: process_login, tag:3314649325744685056   
[  210.032128] ibmvscsis: send_iu: 0x34 0x1000000e 0xf210000 0x1300000e 0x1e000   
[  210.032133] ibmvscsis: crq pre cooked: 0x1, 0x34, 0x2e00000000000000   
[  210.032135] ibmvscsis: send crq: 0x3000000e, 0x8001009900000034, 0x2e   
[  210.032137] libsrp: srp_iu_put   
[  210.032139] ibmvscsis: ibmvscsis_send_crq(0x3000000e, 0x8001009900000034, 0x000000000000002e)   
[  210.032143] ibmvscsis: ibmvcsis_send_crq rc = 0x0   
[  211.404823] ibmvscsis: there is an interrupt   
[  211.404830] ibmvscsis: case viosrp mad crq: 0x80, 0x1, 0x0, 0x0, 0x0, 0x40, 0x1e000   
[  211.404833] libsrp: srp_iu_get   
[  211.404838] ibmvscsis: process srpiu   
[  211.404839] ibmvscsis: srpcmd   
[  211.404842] ibmvscsis: process_srp_iu, iu_entry: c0000000fba80000   
[  211.404843] ibmvscsis: ibmvscsis_queuecommand   
[  211.404847] ibmvscsis: report_luns   
[  211.404853] libsrp: srp transfer data   
[  211.404862] ibmvscsis: send_iu: 0x36 0x1000000e 0xf220000 0x1300000e 0x1e000   
[  211.404866] ibmvscsis: crq pre cooked: 0x1, 0x36, 0x2f00000000000000   
[  211.404868] ibmvscsis: send crq: 0x3000000e, 0x8001009900000036, 0x2f   
[  211.404869] libsrp: srp_iu_put   
[  211.404872] ibmvscsis: ibmvscsis_send_crq(0x3000000e, 0x8001009900000036, 0x000000000000002f)   
[  211.404876] ibmvscsis: ibmvcsis_send_crq rc = 0x0   
[  211.404878] libsrp: srp_iu_put   
[  211.407119] ibmvscsis: there is an interrupt   
[  211.407127] ibmvscsis: case viosrp mad crq: 0x80, 0x1, 0x0, 0x0, 0x0, 0x40, 0x1e000   
[  211.407129] libsrp: srp_iu_get   
[  211.407134] ibmvscsis: process srpiu   
[  211.407135] ibmvscsis: srpcmd   
[  211.407137] ibmvscsis: process_srp_iu, iu_entry: c0000001f1d10000   
[  211.407139] ibmvscsis: ibmvscsis_queuecommand    
[  211.407141] ibmvscsis: inquiry  
[  211.407146] libsrp: srp transfer data   
[  211.407154] ibmvscsis: send_iu: 0x36 0x1000000e 0xf230000 0x1300000e 0x1e000  
[  211.407158] ibmvscsis: crq pre cooked: 0x1, 0x36, 0x3000000000000000   
[  211.407160] ibmvscsis: send crq: 0x3000000e, 0x8001009900000036, 0x30   
[  211.407162] libsrp: srp_iu_put   
[  211.407165] ibmvscsis: ibmvscsis_send_crq(0x3000000e, 0x8001009900000036, 0x0000000000000030)   
[  211.407169] ibmvscsis: ibmvcsis_send_crq rc = 0x0   
[  211.407170] libsrp: srp_iu_put  