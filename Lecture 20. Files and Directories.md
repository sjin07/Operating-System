---
lecture number: n
Target: Introduction
Tags: []
---
# Key Storage Abstractions
* **Persistent Storage:** Storage devices (like HDDs and SSDs) keep data intact even in the event of a power loss.
* **File:** A linear array of bytes. Each file is identified at a system level by a low-level name called an **inode number**, which is typically hidden from the user.
* **Directory:** A special type of file containing a mapping list of user-readable names to low-level inode numbers. Directory structures form a hierarchical tree starting from the root directory (`/`).

Directory is also structured (file name / inode number)

# Basic File System Calls
* **Creating and Accessing Files (`open`):** Files are opened or created using the `open()` system call. Common flags include:
  * `O_CREAT`: Creates the file if it does not exist.
  * `O_WRONLY`: Opens the file for writing only.
  * `O_TRUNC`: Truncates the file size to zero if it already exists.
  * The call returns an integer known as a **file descriptor** (e.g., standard input is `0`, standard output is `1`, standard error is `2`).
* **Reading and Writing (`read` and `write`):** 
  * `read()` copies data from the file descriptor into a buffer.
  * `write()` writes data from a buffer to the file descriptor.
* **Non-Sequential Access (`lseek`):** `lseek` system call updates current offset explicitly

File descriptor has:
- **inode number**
- **file access mode**
- **offset**

# Consistency and File Management
* **Immediate Writing (`fsync`):** To guarantee that data is safely committed to disk immediately (such as in database systems), applications call `fsync()`
* **Atomic Renaming (`rename`):** The `rename(old, new)` system call changes a file name atomically. This is commonly used to safely update files by writing to a temporary file first, forcing the write with `fsync()`, and then swapping the name.

So if we change a file, make a copy **temp** and delete the target file and rename **temp** into the target file name 

# File Metadata and Directory Operations
* **Metadata (`stat` / `fstat`):** File metadata (such as file size, inode number, permissions, ownership, and timestamps) is stored in the **inode structure** and can be viewed using the `stat()` or `fstat()` calls.
* **Directory Creation and Deletion (`mkdir` / `rmdir`):** 
  * `mkdir()` creates a directory, which initially contains two default entries: `.` (representing itself) and `..` (representing the parent directory).
  * `rmdir()` deletes a directory, but only if it is empty (excluding `.` and `..`).
* **Reading Directories:** Programs like `ls` read directory contents sequentially by using `opendir()`, `readdir()`, and `closedir()` to parse individual directory entries represented by `struct dirent`.

`atime`,`mtime`, `ctime`
- **atime** is the time of last access
- **mtime** is the time of last modification
- **ctime** is the last **status change** (metadata change) time, mostly creation time

When removing file, `rm` call `unlink()` to remove file
**unlink() system call**
- Decrease link count of inode number
- Delete entry of directory
- if link count is zero, regain the resource of specific inode number
# Hard Links vs. Symbolic (Soft) Links
* **Hard Links (`link`):**
  * Created using `link(oldpath, newpath)` or the `ln` command.
  * Associates a new name with an existing inode number; there is no structural difference between the original file and the hard link.
  * Each inode contains a **reference count** (link count). Deleting a file via `unlink()` decrements this count. The file data is only permanently freed when the reference count reaches zero.
* **Symbolic Links (`ln -s`):**
  * A symbolic link is a distinct, third file type containing the pathname of the target file as its data.
  * Unlike hard links, symbolic links can link to directories or cross different disk partitions.
  * Removing the original file leaves the symbolic link intact, creating a **dangling reference** that points to a non-existent path.

# Creating and Mounting File Systems
* **`mkfs` (Make File System):** A utility used to format a disk partition with an empty file system structure, beginning with a root directory.
* **`mount` / `mount()`:** 
  * Attaches an existing file system on a device to a specific directory (the **mount point**) within the overall directory tree.

