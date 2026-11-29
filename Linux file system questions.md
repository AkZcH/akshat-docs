**what is a device node?**
It is a special file(e.g- sdb, s) inside `/dev` that acts as an interface between user-space programs and a device handled by the Linux kernel.

---
dev/sdb
   |——> /dev/sdb1

dev/sdb is the entire storage device
dev/sdb1 is the first partition

---
### Where is your actual data?
Not inside `/dev/sdb1`.

---
does /dev handle all the device drivers as well?

---
The filesystem also stores the corresponding inodes in its inode structures.
- This is talking about the 

---
**what is ext4, sdb1,** 
It is a filesystem implementation and format. The Linux kernel has an ext4 filesystem driver that understands how to interpret ext4 structures, including inodes, directory entries and data blocks.

---
where is the mapping of /dev/sdb1 to /mnt/usb stored?
in the Linux Kernal's Virtual File System So what I think is that the actual data is stored inside data blocks, the data blocks inside /dev/sdb1 or /dev/sdb, because it has to be in either of the two. The physical presence of the data should be in either of the two because we are using the external devices' storage.

Mountain information.

---
External storage devices contain a file system. The file systems can be like EXT4 or SDB1, something like that. Those are partitions. 

**External SSD**

**Filesystem metadata**
- Superblock
- Block group descriptors
- Allocation bitmaps
    

**Inode tables**
- Inode 100
- Inode 101
- Inode 102
- Inode 103
    

**Directory data blocks**
- `photos → inode 100`
- `jasmine.png → inode 102`
    

**File data blocks**
- Actual photo contents
- Actual document contents

---
Suppose we run:

```
cd /home/akshat
touch hello.txt
```

Now imagine the system uses **ext4**.

At a conceptual level, what do you think happens inside the filesystem when `touch hello.txt` creates the file?

---
## 2. A filesystem gives structure to that storage

When you format a partition as ext4:

```
/dev/nvme0n1p2
        │
        ▼
      ext4
        │
        ├── filesystem metadata
        ├── directories
        ├── inodes
        ├── allocation information
        ├── journal
        └── file data
```

Now the operating system has a systematic way to answer:

> "Where is `/home/akshat/hello.txt`, what are its permissions, who owns it, how large is it, and where are its bytes?"

So:

```
RAW STORAGE
     ↓
FILESYSTEM
     ↓
FILES + DIRECTORIES + METADATA
```

This distinction is fundamental.

---
1. **Directory entries are stored in the directory's data blocks**, not in inode structures.
2. `hello.txt` and `photos` refer to **their own inode numbers**, not the inode number of `/dev/sdb1`.
---
Directory entry-
`hello.txt → inode 2001`

---
/dev/sdb
   │
   ├── partition table
   │
   ├── /dev/sdb1
   │      │
   │      └── ext4 filesystem
   │             ├── superblock
   │             ├── inode structures
   │             ├── directory data
   │             └── file data blocks
   │
   └── /dev/sdb2
          └── another filesystem, perhaps


**`/dev/sdb` is the entire disk**, not a filesystem and not necessarily a partition.

**`/dev/sdb1` is the first partition** on that disk.

And critically:

> `/dev/sdb1` already contains the ext4 filesystem.

That means its **superblocks, inode structures, directories, and file data all physically live inside the partition's storage**.

When you mount it:

```
/dev/sdb1
    ↓
ext4 filesystem
    ↓
mount at /mnt/usb
```

You are **not moving the filesystem's data into `/mnt/usb`**.

`/mnt/usb` is simply the point through which the kernel exposes that filesystem's root directory.

---
## Where does the directory mapping live?
The **directory entry itself lives inside the directory's data blocks**, as part of the filesystem.

For ext4, think of it like this:


Directory: /home/akshat/photos/

Directory's inode
      │
      ▼
Directory data blocks
      │
      ├── "jasmine.png" → inode 18452
      ├── "cat.jpg"     → inode 18453
      └── "notes.txt"   → inode 18454


So:

- **Directory inode** → metadata about the directory and pointers to its data blocks.
- **Directory data blocks** → contain directory entries: `filename → inode number`.
- **Inode table** → contains inode 18452, 18453, etc., with metadata and pointers/extents to the actual file data.

The important distinction is:

> **The inode does NOT contain the filename. The directory entry contains the filename and inode number.**

And both the directory's inode and its directory data blocks belong to the **filesystem containing that directory**.