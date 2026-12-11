# ${\color{blue}\textbf{Linux Archiving and Compression}}$

In Linux, archiving and compression are commonly used for taking backups, saving disk space, managing files and transferring data between servers.

## ${\color{red}\textbf{1. Archiving}}$

- Archiving is the process of combining multiple files and directories into a single file.
- The resulting file is called an **archive**.
- It makes storing, managing and transferring multiple files easier.
- Archiving alone does not reduce the file size through compression.
- Example: `tar` (Tape Archive).

## ${\color{red}\textbf{2. Compression}}$

- Compression is the process of reducing the size of a file.
- It helps save disk space and network bandwidth.
- It makes file transfer between servers more efficient.
- Examples: `gzip`, `bzip2`, `xz`.

### Difference between Archiving and Compression

| Archiving | Compression |
|---|---|
| Combines multiple files into one file | Reduces the size of a file |
| Makes file management easier | Saves disk space |
| Does not compress data by itself | Compresses data |
| Example: tar | Example: gzip, bzip2, xz |

---

## ${\color{red}\textbf{3. Methods of Archiving and Compression}}$

In Linux, there are different methods available to archive and compress files and directories.

We can choose a suitable method depending on file size, compression speed and requirements.

| Method | Extension | Purpose |
|---|---|---|
| tar | `.tar` | Only archiving |
| tar + gzip | `.tar.gz` | Archiving with gzip compression |
| tar + bzip2 | `.tar.bz2` | Archiving with bzip2 compression |
| tar + xz | `.tar.xz` | Archiving with xz compression |
| zip | `.zip` | Archiving and compression together |

**Note:** The `tar` command can be combined with different compression utilities to perform archiving and compression in a single command.

---

## ${\color{red}\textbf{4. tar Command Options}}$

| Option | Description |
|---|---|
| `c` | Create a new archive |
| `v` | Verbose — display files being processed |
| `f` | Specify the archive filename |
| `z` | Use gzip compression |
| `j` | Use bzip2 compression |
| `J` | Use xz compression |
| `x` | Extract an archive |
| `C` | Change directory before performing an operation |
| `t` | List archive contents |

---

## ${\color{red}\textbf{5. Check the Size of a File or Directory}}$

```bash
du -sh /etc
```

- `du` — Disk usage.
- `s` — Display total disk usage.
- `h` — Display size in human-readable format (KB, MB, GB).

To check the size of an archive:

```bash
du -sh backup.tar.gz
```

---

## ${\color{red}\textbf{6. Archiving and Compression Commands}}$

### Method 1: tar (Only Archiving)

The `tar` command combines multiple files and directories into a single archive without compression.

**To create an archive:**

```bash
tar -cvf backup.tar /etc
```

**To extract an archive:**

```bash
tar -xvf backup.tar -C /opt
```

---

### Method 2: gzip Compression

Gzip is one of the most commonly used compression methods in Linux because of its fast compression speed.

**To create a compressed backup:**

```bash
tar -cvzf backup.tar.gz /etc
```

**To extract a compressed backup:**

```bash
tar -xvzf backup.tar.gz -C /opt
```

---

### Method 3: bzip2 Compression

Bzip2 generally provides better compression than gzip but takes more time to compress files.

**To create a compressed backup:**

```bash
tar -cvjf backup.tar.bz2 /etc
```

**To extract a compressed backup:**

```bash
tar -xvjf backup.tar.bz2 -C /opt
```

---

### Method 4: xz Compression

XZ generally provides a higher compression ratio than gzip and bzip2 but requires more processing time and memory.

**To create a compressed backup:**

```bash
tar -cvJf backup.tar.xz /etc
```

**To extract a compressed backup:**

```bash
tar -xvJf backup.tar.xz -C /opt
```

---

### Method 5: ZIP Compression

ZIP performs both archiving and compression together. It is commonly used for sharing files between Linux, Windows and macOS systems.

**To zip a directory:**

```bash
zip -r backup.zip /etc
```

- `-r` — Recursively include all files and subdirectories.

**To unzip a directory:**

```bash
unzip backup.zip -d /opt
```

- `-d` — Specify the destination directory.

---

## ${\color{red}\textbf{7. View Archive Contents Without Extracting}}$

**For tar:**

```bash
tar -tvf backup.tar
```

**For gzip:**

```bash
tar -tvzf backup.tar.gz
```

**For bzip2:**

```bash
tar -tvjf backup.tar.bz2
```

**For xz:**

```bash
tar -tvJf backup.tar.xz
```

**For ZIP:**

```bash
unzip -l backup.zip
```

These commands allow us to check the files and directories present inside an archive without extracting it.

---

## ${\color{red}\textbf{8. Comparison of Compression Methods}}$

| Feature | gzip | bzip2 | xz |
|---|---|---|---|
| Compression speed | Fast | Slow | Generally slower |
| Compression ratio | Good | Better | Generally highest |
| Resource utilization | Low | Moderate | Generally higher |
| File extension | `.gz` | `.bz2` | `.xz` |
| tar option | `z` | `j` | `J` |

**Note:** Actual compression speed and compression ratio depend on the type of data, compression settings and available system resources.

---

## ${\color{red}\textbf{9. Real-Time Uses in IT Companies}}$

- Taking backups of application files.
- Taking backups of system configuration files.
- Archiving and compressing old log files.
- Reducing disk space utilization on servers.
- Transferring files between multiple servers.
- Packaging application artifacts in CI/CD pipelines.
- Uploading compressed backups to cloud storage such as AWS S3.
- Maintaining backups for disaster recovery.

### Real-Time Scenario

Suppose you are working as a DevOps Engineer in an IT company.

The development team wants to deploy a new version of an application on a production server.

Before deploying the new version, you need to take a backup of the existing application files.

**Step 1: Check the application directory size.**

```bash
du -sh /var/www/html
```

**Step 2: Create a compressed backup.**

```bash
tar -cvzf app-backup.tar.gz /var/www/html
```

**Step 3: Verify the backup contents.**

```bash
tar -tvzf app-backup.tar.gz
```

**Step 4: Check the compressed backup size.**

```bash
du -sh app-backup.tar.gz
```

**Step 5: Extract the backup to a separate location for verification.**

```bash
mkdir -p /opt/restore
tar -xvzf app-backup.tar.gz -C /opt/restore
```

If the new deployment fails, the verified backup can help restore the previous application files as part of the rollback process.

---

