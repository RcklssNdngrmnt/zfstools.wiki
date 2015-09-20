### zfs-auto-snapshot mods for zfs property support

This is an experimental fork, inspired by an idea from zfsonlinux/zfs-auto-snapshot,
to place the snapshot interval (yearly, monthly, daily, hourly, etc.) into a zfs property,
instead of just being part of the snapshot name. The goal is to have a uniform snapshot name for Samba's shadow copy, enabling view of previous versions from any snapshot period.

     #Samba configuration: (Ensure shadow_copy2 is the first entry)
     vfs objects  = shadow_copy2, zfsacl, recycle
     shadow:snapdir = .zfs/snapshot
     shadow:sort = desc
     shadow:localtime = no
     shadow:format = zfs-auto-snap-%Y-%m-%d-%H%MZ

Default behavior is not changed, and names will still contain the interval _unless_ the "-s" flag is passed to zfs-auto-snapshot.  With "-s" or "--samba" the behavior of creating new snapshots changes to remove the interval from the name. The interval will _always_ placed in a new property "com.sun:auto-snapshot-period"
regardless of this flag. Setting "-s" also implies "-u" for UTC timestamps.

Examples of the naming below show original behavior, then new behavior, then finally new behavior with "-s" flag.

     NAME                                                                   COM.SUN:AUTO-SNAPSHOT-PERIOD
     zroot/usr@zfs-auto-snap_monthly-2015-09-01-0907                        -
     zroot/usr@zfs-auto-snap_weekly-2015-09-19-0807                         weekly
     zroot/usr@zfs-auto-snap-2015-09-20-0507Z                               daily
     zroot/usr@zfs-auto-snap-2015-09-20-0646Z                               hourly

Expiring old snapshots checks for interval in either the new property or embedded in 
snapshot name, for backward compatibility.

Care should be taken to not schedule multiple periodic snapshots at the same time, as there would no longer be a difference in names, for example, in a daily and weekly snapshot taken in the exact same minute.

Lastly, I am not a ruby coder, so be careful of how you use this, and verify all the changes yourself.
I have not tested any of this on a system with zfs 'bookmarks' for parallel snapshots, or mysql datasets.