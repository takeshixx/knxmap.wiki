# Group Messages

KNXmap allows one to write arbitrary values to any group address on the bus. The following example writes the value `1` to the group address `0/0/1`:

```
knxmap.py write 192.168.1.100 0/0/1 1
```