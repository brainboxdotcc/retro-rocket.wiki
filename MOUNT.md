#### MOUNT
```basic
MOUNT "mountpoint", "device", "fstype"
```

Mounts a filesystem of the specified type at the given mount point.  
- **mountpoint**: Path where the filesystem will appear in the directory tree (e.g., `"/harddisk"`).  
- **device**: Device identifier (e.g., `"hd0"` for the first hard disk). This can be an empty string for virtual filesystems.  
- **fstype**: Filesystem type to mount. Supported types are:
  - `iso9660`
  - `fat32`
  - `devfs`
  - `DummyFS`
  - `rfs`

Examples:
```basic
MOUNT "/devices", "", "devfs"
MOUNT "/harddisk", "hd0", "fat32"
```
