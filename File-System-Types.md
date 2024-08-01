### [File Systems](./Operating-Systems/File-Systems)

File systems manage how data is stored and retrieved on a disk. They provide a structured way to organize, store, and access data efficiently.

#### File System Types

1. **FAT32 (File Allocation Table 32)**:
   - **Definition**: A simple file system for small volumes.
   - **Pros**: Wide compatibility, simple structure.
   - **Cons**: Limited file size (4 GB), no built-in security.

2. **NTFS (New Technology File System)**:
   - **Definition**: An advanced file system with support for metadata, security, and large volumes.
   - **Pros**: Enhanced security, support for large files, built-in compression, and encryption.
   - **Cons**: Limited compatibility with non-Windows systems.

3. **ext4 (Fourth Extended Filesystem)**:
   - **Definition**: A popular file system for Linux.
   - **Pros**: Support for large files, journaling for reliability, and high performance.
   - **Cons**: Limited compatibility with non-Linux systems.

#### File System Operations

1. **Create**:
   - **Definition**: Allocate space for a new file and add it to the directory.
   - **Example**:
     ```c
     FILE *file = fopen("example.txt", "w");
     if (file) {
         // File created successfully
         fclose(file);
     }
     ```

2. **Delete**:
   - **Definition**: Remove a file from the directory and deallocate its space.
   - **Example**:
     ```c
     if (remove("example.txt") == 0) {
         // File deleted successfully
     }
     ```

3. **Read/Write**:
   - **Definition**: Transfer data between the file and a process.
   - **Example**:
     ```c
     FILE *file = fopen("example.txt", "r");
     if (file) {
         char buffer[100];
         fread(buffer, sizeof(char), 100, file);
         fclose(file);
     }
     ```

4. **Open/Close**:
   - **Definition**: Prepare a file for reading or writing and release resources when done.
   - **Example**:
     ```c
     FILE *file = fopen("example.txt", "r");
     if (file) {
         // File opened successfully
         fclose(file);
     }
     ```

#### Journaling

- **Definition**: A technique used to protect the integrity of the file system by keeping a journal (log) of changes that are applied.
- **Benefit**: Helps in recovering from crashes and ensures data consistency.

#### File Permissions

- **Definition**: Mechanisms to control who can read, write, or execute a file.
- **Example**:
  ```bash
  # Change file permissions to read-write-execute for the owner, and read-execute for others
  chmod 755 example.txt
  ```

---

File systems are fundamental to operating systems, providing a structured way to store, organize, and access data. Different file systems offer various features and are suited to different types of storage requirements and operating environments.