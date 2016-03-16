Work in progress dmesg log
----
[  188.098521] IBMVSCSIS fabric module v0.1 on Linux/ppc64leon 4.5.0-rc1  
[  188.098529] ibmvscsis: getsysteminfo  
[  188.098558] ibmvscsis: start register template  
[  188.098564] Setup generic discovery  
[  188.098566] Setup generic wwn  
[  188.098568] Setup generic wwn_fabric_stats  
[  188.098570] Setup generic tpg  
[  188.098572] Setup generic tpg_base  
[  188.098574] Setup generic tpg_port  
[  188.098576] Setup generic tpg_port_stat  
[  188.098579] Setup generic tpg_lun  
[  188.098581] Setup generic tpg_np  
[  188.098583] Setup generic tpg_np_base  
[  188.098584] Setup generic tpg_attrib  
[  188.098586] Setup generic tpg_auth  
[  188.098588] Setup generic tpg_param  
[  188.098591] Setup generic tpg_nacl  
[  188.098594] Setup generic tpg_nacl_base  
[  188.098596] Setup generic tpg_nacl_attrib  
[  188.098598] Setup generic tpg_nacl_auth  
[  188.098600] Setup generic tpg_nacl_param  
[  188.098602] Setup generic tpg_nacl_stat  
[  188.098604] Setup generic tpg_mappedlun  
[  188.098605] Setup generic tpg_mappedlun_stat  
[  188.098635] ibmvscsis: Probe for UA 0x3000000c  
[  188.098638] ibmvscsis: tport probe pointer:c0000000fd01ba00  
[  188.098641] ibmvscsis: Probe: liobn 0x1000000c, riobn 0x1300000c  
[  188.099195] ibmvscsi 3000000b: partner initialized  
[  188.099255] ibmvscsis: case viosrp mad crq: 0x80, 0x2, 0x0, 0x0, 0x1e, 0x100, 0x18010300  
[  188.099264] libsrp: srp_iu_get  
[  188.099305] ibmvscsis: get_remote_info: 0x94 0x1000000c 0xc230000 0x1300000c 0xd008010000000000  
[  188.099313] ibmvscsis: Client connect: z2434ev2 (50331648)  
[  188.099338] ibmvscsis: send info to remote: 0x94 0x1000000c 0xc230000 0x1300000c 0xd008010000000000  
[  188.099357] ibmvscsis: send_iu: 0x18 0x1000000c 0xc120000 0x1300000c 0x18010300  
[  188.099370] ibmvscsis: crq pre cooked: 0x2, 0x18, 0xc0000001faf10588  
[  188.099382] ibmvscsis: send crq: 0x3000000c, 0x8002009900000018, 0x8805f1fa010000c0  
[  188.099398] ibmvscsi 3000000b: host srp version: 16.a, host partition z2434ev2 (3), OS 33554432, max io 512  
[  188.099410] ibmvscsi 3000000b: sent SRP login  
[  188.099424] ibmvscsis: case viosrp mad crq: 0x80, 0x1, 0x0, 0x0, 0x3c, 0x100, 0x18010400  
[  188.099428] libsrp: srp_iu_get  
[  188.099438] ibmvscsis: process srpiu  
[  188.099440] ibmvscsis: srploginreq  
[  188.099445] ibmvscsis: send_iu: 0x34 0x1000000c 0xc130000 0x1300000c 0x18010400  
[  188.099454] ibmvscsis: crq pre cooked: 0x1, 0x34, 0xc0000001faf10760  
[  188.099459] ibmvscsis: send crq: 0x3000000c, 0x8001009900000034, 0x6007f1fa010000c0  
[  188.099474] ibmvscsi 3000000b: SRP_LOGIN succeeded  
[  191.726481] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: iscsi  
[  191.726488] target_core_register_fabric() trying autoload for iscsi   
[  191.843690] Setup generic discovery  
[  191.843698] Setup generic wwn  
[  191.843700] Setup generic wwn_fabric_stats  
[  191.843701] Setup generic tpg  
[  191.843703] Setup generic tpg_base  
[  191.843705] Setup generic tpg_port  
[  191.843706] Setup generic tpg_port_stat  
[  191.843708] Setup generic tpg_lun  
[  191.843709] Setup generic tpg_np  
[  191.843710] Setup generic tpg_np_base  
[  191.843712] Setup generic tpg_attrib  
[  191.843713] Setup generic tpg_auth  
[  191.843714] Setup generic tpg_param  
[  191.843715] Setup generic tpg_nacl  
[  191.843717] Setup generic tpg_nacl_base  
[  191.843718] Setup generic tpg_nacl_attrib  
[  191.843720] Setup generic tpg_nacl_auth  
[  191.843721] Setup generic tpg_nacl_param  
[  191.843722] Setup generic tpg_nacl_stat  
[  191.843723] Setup generic tpg_mappedlun  
[  191.843725] Setup generic tpg_mappedlun_stat  
[  191.843758] TARGET_CORE[iSCSI]: Allocated portal_group for endpoint: (null), Proto: -1, Portal Tag: 1  
[  191.844171] Target_Core_ConfigFS: REGISTER -> Located fabric: iscsi  
[  191.844175] Target_Core_ConfigFS: REGISTER tfc_wwn_cit -> c0000000fbc25138  
[  191.844179] Target_Core_ConfigFS: REGISTER -> Allocated Fabric: iscsi  
[  191.876317] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: usb_gadget  
[  191.876319] target_core_register_fabric() trying autoload for usb_gadget  
[  191.876321] target_core_get_fabric() failed for usb_gadget  
[  191.876554] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: qla2xxx  
[  191.876556] target_core_register_fabric() trying autoload for qla2xxx  
[  191.876557] target_core_get_fabric() failed for qla2xxx  
[  191.876893] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: srpt  
[  191.876895] target_core_register_fabric() trying autoload for srpt  
[  191.876896] target_core_get_fabric() failed for srpt  
[  191.877084] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: loopback  
[  191.877086] target_core_register_fabric() trying autoload for loopback  
[  191.886045] Setup generic discovery  
[  191.886048] Setup generic wwn  
[  191.886057] Setup generic wwn_fabric_stats  
[  191.886066] Setup generic tpg  
[  191.886068] Setup generic tpg_base  
[  191.886070] Setup generic tpg_port  
[  191.886073] Setup generic tpg_port_stat  
[  191.886075] Setup generic tpg_lun  
[  191.886077] Setup generic tpg_np  
[  191.886080] Setup generic tpg_np_base  
[  191.886082] Setup generic tpg_attrib  
[  191.886090] Setup generic tpg_auth  
[  191.886099] Setup generic tpg_param  
[  191.886102] Setup generic tpg_nacl  
[  191.886109] Setup generic tpg_nacl_base  
[  191.886114] Setup generic tpg_nacl_attrib  
[  191.886121] Setup generic tpg_nacl_auth  
[  191.886129] Setup generic tpg_nacl_param  
[  191.886131] Setup generic tpg_nacl_stat  
[  191.886133] Setup generic tpg_mappedlun  
[  191.886135] Setup generic tpg_mappedlun_stat  
[  191.886367] Target_Core_ConfigFS: REGISTER -> Located fabric: loopback  
[  191.886372] Target_Core_ConfigFS: REGISTER tfc_wwn_cit -> c00000000d389938  
[  191.886378] Target_Core_ConfigFS: REGISTER -> Allocated Fabric: loopback  
[  191.894384] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: ibmvscsis  
[  191.894387] Target_Core_ConfigFS: REGISTER -> Located fabric: ibmvscsis  
[  191.894389] Target_Core_ConfigFS: REGISTER tfc_wwn_cit -> c0000000fb4fa138  
[  191.894391] Target_Core_ConfigFS: REGISTER -> Allocated Fabric: ibmvscsis  
[  191.895404] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: vhost  
[  191.895406] target_core_register_fabric() trying autoload for vhost  
[  191.895408] target_core_get_fabric() failed for vhost  
[  191.895651] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: fc  
[  191.895653] target_core_register_fabric() trying autoload for fc  
[  191.895654] target_core_get_fabric() failed for fc  
[  193.237678] make_tport(3000000c), pointer:c0000000fd01ba00  
[  193.237681] ibmvscsis: make_tport name:3000000c, 4  
[  193.271232] ibmvscsis: make_tpg name:tpgt_1, tport_proto_id:4  
[  193.271252] TARGET_CORE[ibmvscsis]: Allocated portal_group for endpoint: 3000000c, Proto: 4, Portal Tag: 1  
[  193.271254] ibmvscsis: make nexus  
[  193.271264] ibmvscsis_TPG[1] - Added DYNAMIC ACL with TCQ Depth: 1 for ibmvscsis Initiator Node: tpgt_1  
[  193.271268] TARGET_CORE[ibmvscsis]: Registered fabric_sess_ptr: c0000001f95d1050  
[  194.912578] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: usb_gadget  
[  194.912585] target_core_register_fabric() trying autoload for usb_gadget  
[  194.912587] target_core_get_fabric() failed for usb_gadget  
[  194.912815] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: qla2xxx  
[  194.912817] target_core_register_fabric() trying autoload for qla2xxx  
[  194.912818] target_core_get_fabric() failed for qla2xxx  
[  194.913082] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: srpt  
[  194.913084] target_core_register_fabric() trying autoload for srpt  
[  194.913085] target_core_get_fabric() failed for srpt  
[  194.922342] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: vhost  
[  194.922350] target_core_register_fabric() trying autoload for vhost  
[  194.922352] target_core_get_fabric() failed for vhost  
[  194.922636] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: fc  
[  194.922638] target_core_register_fabric() trying autoload for fc  
[  194.922639] target_core_get_fabric() failed for fc  
[  198.562666] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: usb_gadget  
[  198.562673] target_core_register_fabric() trying autoload for usb_gadget  
[  198.562675] target_core_get_fabric() failed for usb_gadget  
[  198.562902] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: qla2xxx  
[  198.562904] target_core_register_fabric() trying autoload for qla2xxx  
[  198.562905] target_core_get_fabric() failed for qla2xxx  
[  198.563329] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: srpt  
[  198.563331] target_core_register_fabric() trying autoload for srpt  
[  198.563333] target_core_get_fabric() failed for srpt  
[  198.575446] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: vhost  
[  198.575452] target_core_register_fabric() trying autoload for vhost  
[  198.575454] target_core_get_fabric() failed for vhost  
[  198.575699] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: fc  
[  198.575701] target_core_register_fabric() trying autoload for fc  
[  198.575702] target_core_get_fabric() failed for fc  
[  203.787482] ibmvscsis: drop nexus  
[  203.787486] TARGET_CORE[ibmvscsis]: Deregistered fabric_sess  
[  203.787490] TARGET_CORE[ibmvscsis]: Deallocating portal_group for endpoint: 3000000c, Proto: 4, Portal Tag: 1  
[  205.636041] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: usb_gadget  
[  205.636044] target_core_register_fabric() trying autoload for usb_gadget  
[  205.636046] target_core_get_fabric() failed for usb_gadget  
[  205.636270] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: qla2xxx  
[  205.636273] target_core_register_fabric() trying autoload for qla2xxx  
[  205.636274] target_core_get_fabric() failed for qla2xxx  
[  205.636538] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: srpt  
[  205.636539] target_core_register_fabric() trying autoload for srpt  
[  205.636541] target_core_get_fabric() failed for srpt  
[  205.644163] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: vhost  
[  205.644167] target_core_register_fabric() trying autoload for vhost  
[  205.644169] target_core_get_fabric() failed for vhost  
[  205.644438] Target_Core_ConfigFS: REGISTER -> group: d0000000066a45f0 name: fc  
[  205.644440] target_core_register_fabric() trying autoload for fc  
[  205.644441] target_core_get_fabric() failed for fc  