# 🐧 Day 01 – Linux Basic Commands

## 1. `pwd` – Print Working Directory
**Purpose:** It is used to display the absolute path of the current working directory.

## 2. `ls` – List
**Purpose:** Displays the files and directories present in the current directory.

1. ls -l – Long listing format

Displays detailed information about files and directories, such as:
- Permissions
- Owner
- Group
- File size
- Last modification date
- File name

2. ls -a – All files

Displays all files and directories, including hidden files.
In Linux, hidden files usually start with a dot (.), such as .bashrc.

3. ls -al 

It displays:
All files, including hidden files.
Detailed information about every file and directory.

## 3. `cd` – Change Directory
**Purpose:** It is used to navigate from one directory to another.

cd Documents        # Moves into the Documents directory.
cd ..               # Move to the parent directory
cd ~                # Move to the home directory
cd /                # Move to the root directory

## 4. `mkdir` – Make Directory
**Definition:** The `mkdir` command is used to create a new directory (folder) in Linux.

**Syntax:**  mkdir directory_name

**Examples:**
**1. Create a single directory:**
mkdir projects  #This command creates a directory named `projects`.

**2. Create nested directories using `-p`:**
mkdir -p project/frontend/react
This command creates nested directories (`project`, `frontend`, and `react`), including their parent directories if they do not already exist.

**Interview Answer:**
"The `mkdir` command stands for Make Directory. It is used to create new directories in Linux. We can use the `-p` option to create nested directories, including parent directories if they do not exist."

## 5. `rmdir` – Remove Directory
**Definition:** The `rmdir` command removes only empty directories. It cannot remove directories containing files.

**Syntax:** rmdir directory_name

## 6. `touch` 
"The touch command is used to create empty files in Linux. If the file already exists, it updates its timestamps instead of creating a new file."

```
**Examples:**

**1. Create a single file:**
```bash
touch index.html
```
This command creates an empty file named `index.html`.

**2. Create multiple files:**
```bash
touch index.html style.css script.js
```
This command creates three empty files: `index.html`, `style.css`, and `script.js`.

**3. Update the timestamp of an existing file:**
```bash
touch index.html
```
If the file already exists, this command updates its access and modification timestamps.

## vim
Vim is a command-line text editor in Linux. It is used to create, edit, modify and save files directly from the terminal.

1. Create or open a file:
vim index.html
This command opens the index.html file. If the file does not exist, Vim creates it when you save it.

2. Enter Insert Mode:
Press i to start inserting or editing text.

3. Save and Exit:
Press Esc and type:
:w	Save the file
:q	Quit Vim
:wq	Save and quit
:q!	Quit without saving

## 7. `cat` – Concatenate
**Purpose:** It is used to display file contents, create files, and combine the contents of multiple files in Linux.

## 7. `cat` – Concatenate

**Definition:** The `cat` command stands for Concatenate. It is used to display the contents of a file, create files, and combine the contents of multiple files in Linux.

**Examples:**

**1. Display the contents of a file:**
```bash
cat index.html
```
This command displays the contents of `index.html` in the terminal.

**2. Create a new file:**
```bash
cat > file.txt
```
This command creates a new file. You can type content and press `Ctrl + D` to save and exit.

**3. Display multiple files:**
```bash
cat file1.txt file2.txt
```
This command displays the contents of both files.

**4. Combines the contents of multiple files into one file:**
```bash
cat file1.txt file2.txt > combined.txt
```
This command combines the contents of `file1.txt` and `file2.txt` into `combined.txt`.

## 8. `cp` – Copy
The cp command stands for Copy. It is used to create a copy of files or directories.
For example, if I want to create a copy of notes.txt named backup.txt, I use `cp notes.txt backup.txt`.

## 9. `mv` – Move

**Definition:** The `mv` command is used to move files and directories from one location to another. It is also used to rename files and directories in Linux.

**Syntax:**
```bash
mv source destination
```

**Examples:**

**1. Move a file into another directory:**
```bash
mv file.txt Documents/
```
This command moves `file.txt` into the `Documents` directory without changing its name.

**2. Rename a file:**
```bash
mv old.txt new.txt
```
This command renames `old.txt` to `new.txt` while keeping it in the same directory.

## 10. `rm` – Remove
**Definition:** The `rm` command stands for Remove. It is used to delete files and directories in Linux.

**Examples:**

**1. Delete a file:**
```bash
rm notes.txt
```
This command deletes the `notes.txt` file.

**2. Delete a directory and its contents:**
```bash
rm -r foldername
```
This command deletes the specified directory along with all its files and subdirectories.

**3. Delete a file with confirmation:**
```bash
rm -i notes.txt
```
This command asks for confirmation before deleting the file.

**Interview Answer:**
"The `rm` command stands for Remove. It is used to delete files and directories in Linux. We use `rm` to delete individual files and `rm -r` to delete directories along with their contents. We can also use the `-i` option to ask for confirmation before deleting the file."

**Important:** Use the `rm` command carefully because deleted files generally do not go to the recycle bin and may be difficult to recover.