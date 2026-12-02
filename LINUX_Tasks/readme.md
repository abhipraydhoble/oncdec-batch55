# CDEC-B55 Linux — Practical Assignment 1

**Topics:** Basic Linux Commands, Directory Navigation, File Management, Copy, Move, Rename & Terminal Shortcuts

### Task 1 — Directory Navigation

1. Check your current directory using `pwd`.
2. Navigate to your home directory.
3. List files and directories using `ls`
4. Navigate to the root directory `/` and return to your home directory.
5. Check the contents of `/home`, `/etc`, and `/var`.

### Task 2 — Create Files & Directories

1. Create a directory named `mycompany`.
2. Inside it, create four directories:
   - `development`
   - `testing`
   - `production`
   - `backup`
3. Create three empty files inside `development`:
   - `app.txt`
   - `config.txt`
   - `readme.txt`
4. Verify the files using `ls `.

### Task 3 — File Content

1. Add the following content to `development/app.txt` using `echo` and `>`:

   `Application: Shopping App`

2. Add these lines using `echo` and `>>`:
   - `Developer: Your Name`
   - `Environment: Development`
   - `Port: 8080`
   - `Status: Active`
3. Display the contents using `cat`.

### Task 4 — Copy, Move & Rename

1. Copy `app.txt` from `development` to `testing`.
2. Rename the copied file to `test-app.txt`.
3. Copy the complete `development` directory into `backup` using `cp -r`.
4. Move `test-app.txt` from `testing` to `production`.
5. Rename `production/test-app.txt` to `production/live-app.txt`.
6. Verify the files and directories using `ls`.

### Task 5 — Delete Files & Directories

1. Create an empty file named `temp.txt` inside `testing`.
2. Delete `temp.txt` using `rm`.
3. Create a directory named `oldfiles` inside `mycompany`.
4. Delete the empty directory using `rmdir`.

### Task 6 — Linux Terminal Shortcuts

Practice the following shortcuts:

- `Tab` — Auto-completion
- `↑` / `↓` — Command history
- `Ctrl + C` — Interrupt a running command
- `Ctrl + L` — Clear the terminal
- `Ctrl + A` — Move to beginning of line
- `Ctrl + E` — Move to end of line


### Assignment Submission Instructions

- Complete all practical tasks on your Linux machine.

- Create a Microsoft Word document (.docx) named Linux_Assignment_YourName.docx.

- Include your name, batch name and task details.

- Add clear, properly arranged screenshots showing the commands executed and their outputs for each task.

- Add a short explanation below each screenshot if required.

- Upload your completed Word document to your GitHub repository.
