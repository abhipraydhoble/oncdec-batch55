# $${\color{blue}\textbf{Linux Practical Assignment}}$$

## Task 1: File Permissions and Ownership

1. Create two users named `tony` and `steve`.
2. Create a group named `avengers`.
3. Add both users to the `avengers` group.
4. Create a directory named `/avengers`.
5. Inside `/avengers`, create the following files:
   - `ironman.txt`
   - `captain.txt`
   - `thor.txt`
   - `hulk.txt`
6. Add some content to each file.
7. Change the owner of `ironman.txt` to `tony`.
8. Change the group owner of `captain.txt` to `avengers`.
9. Change the owner and group of `thor.txt` to `steve` and `avengers`.
10. Assign the following permissions using **numeric mode**:

| File | Owner | Group | Others |
|---|---|---|---|
| ironman.txt | rwx | r-x | r-- |
| captain.txt | rw- | rw- | r-- |
| thor.txt | rwx | r-x | --- |
| hulk.txt | rw- | --- | r-- |

11. Perform the following operations using **symbolic mode**:
    - Add execute permission to the owner of `captain.txt`.
    - Remove read permission from others on `ironman.txt`.
    - Add write permission to the group of `thor.txt`.
    - Remove all permissions from others on `hulk.txt`.

12. Verify all file permissions and ownership.

---

## Task 2: Access Control List (ACL)

1. Grant read and write permissions to `steve` on `ironman.txt` using ACL.
2. Grant read permission to `tony` on `hulk.txt` using ACL.
3. Display the ACL permissions of both files.
4. Remove the ACL permissions assigned to `steve` on `ironman.txt`.
5. Verify the updated ACL permissions.

---

## Task 3: Archiving and Compression

1. Create a directory named `/backup`.
2. Check the size of the `/avengers` directory.
3. Create a compressed backup of the `/avengers` directory using gzip.
4. Name the backup file `avengers.tar.gz`.
5. Store the backup file inside `/backup`.
6. Check the size of the compressed backup file.
7. Compare the size of the original directory and the compressed backup.
8. Display the contents of the archive without extracting it.
9. Create a directory named `/restore`.
10. Extract `avengers.tar.gz` inside `/restore`.
11. Verify all extracted files and their permissions.

---
