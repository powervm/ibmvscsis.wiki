Configuration files for targetcli
----
/var/target/fabric/ibmvscsis.spec

    # The ibmvscsis fabric module specfile.
    #
       
    # The ibmvscsis fabric module features set.
    features = tpgts

    # Obviously, this module uses IQN strings as WWNs.
    wwn_from_cmds = "cat /sys/module/ibmvscsis/drivers/vio\:ibmvscsis/3000000c/devspec"
    wwn_from_cmds_filter = "sed 's/^[^0-9]*//g'"

    # This is default too
    kernel_module = ibmvscsis
    
    # The configfs group name, default too
    configfs_group = ibmvscsis

/var/target/policy/fabric_ibmvscsis.lio

    fabric ibmvscsis {
        target %str tpgt %int {
            lun %int backend %backend
        }
    }