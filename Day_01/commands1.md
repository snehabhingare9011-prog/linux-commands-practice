# 🐧 Day 01 – Linux Basic Commands

> Learning and practicing essential Linux commands with syntax, examples, and interview explanations.

---

## 1. `pwd` – Print Working Directory

**Purpose:** It is used to display the absolute path of the current working directory.

**Example:**

```bash
pwd
```

---

## 2. `ls` – List

**Purpose:** Displays the files and directories present in the current directory.

### 1. `ls -l` – Long Listing Format

Displays detailed information about files and directories, such as:

- Permissions:Shows who can read, write, or execute a file.
- Owner
- Group
- File size in bytes
- Last modification date and time
- File name

### 2. `ls -a` – All Files

Displays all files and directories, including hidden files.

In Linux, hidden files usually start with a dot (`.`), such as `.bashrc`.

### 3. `ls -al`

It displays:

- All files, including hidden files.
- Detailed information about every file and directory.

---

## 3. `cd` – Change Directory

**Purpose:** It is used to navigate from one directory to another.

**Examples:**

```bash
cd Documents        # Moves into the Documents directory.
cd ..               # Move to the parent directory
cd ~                # Move to the home directory
cd /                # Move to the root directory
```

---

## 4. `mkdir` – Make Directory

**Definition:** The `mkdir` command is used to create a new directory (folder) in Linux.

**Syntax:**

```bash
mkdir directory_name
```

**Examples:**

### 1. Create a Single Directory

```bash
mkdir projects
```

This command creates a directory named `projects`.

### 2. Create Nested Directories Using `-p`

```bash
mkdir -p project/frontend/react
```

This command creates nested directories (`project`, `frontend`, and `react`), including their parent directories if they do not already exist.

**Interview Answer:**

"The `mkdir` command stands for Make Directory. It is used to create new directories in Linux. We can use the `-p` option to create nested directories, including parent directories if they do not exist."

---

## 5. `rmdir` – Remove Directory

**Definition:** The `rmdir` command removes only empty directories. It cannot remove directories containing files.

**Syntax:**

```bash
rmdir directory_name
```

---

## 6. `touch` – Create an Empty File

**Definition:** The touch command is used to create empty files in Linux. If the file already exists, it updates its timestamps instead of creating a new file.

**Examples:**

### 1. Create a Single File

```bash
touch index.html
```

This command creates an empty file named `index.html`.

### 2. Create Multiple Files

```bash
touch index.html style.css script.js
```

This command creates three empty files: `index.html`, `style.css`, and `script.js`.

### 3. Update the Timestamp of an Existing File

```bash
touch index.html
```

If the file already exists, this command updates its access and modification timestamps.

---

## 7. `vim` – Vi Improved

**Definition:** Vim is a command-line text editor in Linux. It is used to create, edit, modify and save files directly from the terminal.

**Examples:**

### 1. Create or Open a File

```bash
vim index.html
```

This command opens the `index.html` file. If the file does not exist, Vim creates it when you save it.

### 2. Enter Insert Mode

Press `i` to start inserting or editing text.

### 3. Save and Exit

Press `Esc` and type:

| Command | Purpose |
|---|---|
| `:w` | Save the file |
| `:q` | Quit Vim |
| `:wq` | Save and quit |
| `:q!` | Quit without saving |

---

## 8. `cat` – Concatenate

**Definition:** The `cat` command stands for Concatenate. It is used to display the contents of a file, create files, and combine the contents of multiple files in Linux.

**Examples:**

### 1. Display the Contents of a File

```bash
cat index.html
```

This command displays the contents of `index.html` in the terminal.

### 2. Create a New File

```bash
cat > file.txt
```

This command creates a new file. You can type content and press `Ctrl + D` to save and exit.

### 3. Display Multiple Files

```bash
cat file1.txt file2.txt
```

This command displays the contents of both files.

### 4. Combine Multiple Files into One File

```bash
cat file1.txt file2.txt > combined.txt
```

This command combines the contents of `file1.txt` and `file2.txt` into `combined.txt`.

---

## 9. `cp` – Copy

**Definition:** The cp command stands for Copy. It is used to create a copy of files or directories.

**Example 1: Copy a File**

```bash
cp notes.txt backup.txt
```

**Use:** This command creates a copy of `notes.txt` named `backup.txt` in the same directory.

**Example 2: Copy a Directory**

```bash
cp -r Documents Backup 
```

**Use:** This command copies the Documents directory and all its contents into a new directory named Backup.

**Interview Answer:**

"The `cp` command is used to create copy of files and directories. We use the `-r` option to copy directories along with their contents."

## 10. `mv` – Move

**Definition:** The `mv` command is used to move files and directories from one location to another. It is also used to rename files and directories in Linux.

**Syntax:**

```bash
mv source destination
```

**Examples:**

### 1. Move a File into Another Directory

```bash
mv file.txt Documents/
```

This command moves `file.txt` into the `Documents` directory without changing its name.

### 2. Rename a File

```bash
mv old.txt new.txt
```

This command renames `old.txt` to `new.txt` while keeping it in the same directory.

---

## 11. `rm` – Remove

**Definition:** The `rm` command stands for Remove. It is used to delete files and directories in Linux.

**Examples:**

### 1. Delete a File

```bash
rm notes.txt
```

This command deletes the `notes.txt` file.

### 2. Delete a Directory and Its Contents

```bash
rm -r foldername
```

This command deletes the specified directory along with all its files and subdirectories.

### 3. Delete a File with Confirmation

```bash
rm -i notes.txt
```

This command asks for confirmation before deleting the file.

**Interview Answer:**

"The `rm` command stands for Remove. It is used to delete files and directories in Linux. We use `rm` to delete individual files and `rm -r` to delete directories along with their contents. We can also use the `-i` option to ask for confirmation before deleting the file."

**Important:** Use the `rm` command carefully because deleted files generally do not go to the recycle bin and may be difficult to recover.

---

### In Linux, -r stands for recursive.
It means applying an operation to a directory and all the files and subdirectories inside it.

**Important Points**
- -r means recursive.
- It is commonly used with cp and rm.
- It allows commands to work on directories and their contents.