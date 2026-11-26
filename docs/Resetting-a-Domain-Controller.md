# Resetting a Domain Controller

1. Check `repadmin /showrepl` for any errors, and fix any that appear
2. Move roles to another DC with `Move-ADDirectoryServerOperationMasterRole -Identity <other DC> -OperationMasterRole 0,1,2,3,4`
3. Run `Test-ADDSDomainControllerUninstallation -DemoteOperationMasterRole` to test whether the DC can be properly demoted
4. Demote the DC with `Uninstall-ADDSDomainController -DemoteOperationMasterRole`
5. When the server reboots, reimage it by PXE booting
6. Remove the Computer object from another DC
7. Set the server back up again as normal using Ansible
