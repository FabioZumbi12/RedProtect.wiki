## **Rent System**
The rent system allow your player to rent for regions and self renew their rented regions. The date is the same format as is on configuration on **region-settings > date-format**.

Other options are on **region-settings > rent**. See on config file: [[Click here!|https://github.com/FabioZumbi12/RedProtect/blob/master/src/main/resources/config.yml]]

**Commands**
Command|Alias|Description|Permission
------ | --- | --------- | --------
/rp renew-rent | ren-rent | To renew a rent | redprotect.renewrent

/rp add-rent [player] [value] [date] [member,admin or leader]|addrent|To add a player in a region for rent|redprotect.addrent
/rp del-rent [player]|delrent|To remove a player from a rented region|redprotect.delrent
/rp edit-rent [player] [value/date]|editrent|To edit a rent on region|redprotect.editrent

Other permissions:\\
{{{- redprotect.rent.others- To add, del and edit rent in other player regions.}}}\\