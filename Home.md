### zfs-auto-snapshot mods for zfs property support

This is an experimental fork, inspired by an idea from zfsonlinux/zfs-auto-snapshot,
to place the snapshot interval (yearly, monthly, daily, hourly, etc.) into a zfs property,
instead of just being part of the snapshot name.

The initial goal was uniform snapshot names for Samba's shadow copy, but should be useful 
as well when those periodic key words might appear in an actual filesystem name.
Use: `shadow:format = zfs-auto-snap-%F-%H%MZ`

Default behavior is not changed at this point, and names still contain the interval
_unless_ the "-s" flag is passed to zfs-auto-snapshot.

With "-s" or "--samba" the behavior of new snapshots changes to remove the interval
from the name. The interval is _always_ placed in a new property "com.sun:auto-snapshot-period"
regardless of this flag. "-s" also sets "-u" for UTC timestamps.

Expiring old snapshots currently looks for interval in either the new property or embedded in 
snapshot name, for backward compatibility, though this could be problematic in that
case mentioned above, where the special interval key words are part of a filesystem name.

Lastly, I am not a ruby coder, so be careful of how you use this, and verify all the changes yourself.
I have not tested any of this on a system with zfs 'bookmarks' for parallel snapshots, or mysql datasets.