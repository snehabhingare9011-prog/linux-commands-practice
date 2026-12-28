# Linux File System – Basic Concepts

## 1. Root Directory (`/`)

**Definition:** The root directory is the top-most directory in the Linux file system. All files and directories in Linux exist under the root directory.

**Important Points:**
- It is represented by `/`.
- It is the starting point of the Linux file system.
- All other directories, including `home`, `etc`, `bin`, and `var`, exist under it.

**Example:**
```bash
/
├── home
├── etc
├── bin
├── var
├── tmp
└── root
```
---

## 2. Home Directory (`/home`)

**Definition:** The home directory is a personal directory assigned to each user in Linux. It is used to store the user's personal files, folders, documents, and settings.

**Example:**

Suppose Rahul and Priya are using the same Linux computer.

- Rahul has his own home directory: `/home/rahul`
- Priya has her own home directory: `/home/priya`

Both users can store their personal files and folders in their respective home directories.

**Command:**

```bash
cd ~
```

**Use:** This command takes us to our home directory.

**Important:** The `~` symbol represents the current user's home directory.

---

## 3. Absolute Path

**Definition:** An absolute path is the complete path of a file or directory starting from the root directory (/). It shows the exact location of a file or directory in the Linux file system.  

**Example:**

Suppose the directory structure is:

```bash
/
└── home
    └── sneha
        └── Documents
            └── notes.txt
```

The absolute path of `notes.txt` is:

```bash
/home/sneha/Documents/notes.txt
```

**Important Points:**
- It always starts with `/`.
- It provides the complete location of a file or directory.

---

## 4. Relative Path

**Definition:** A relative path specifies the location of a file or directory from our current working directory.

**Example:**

Suppose we are currently inside `/home/sneha` and want to go to the Documents folder.

**Current Location:**
```bash
/home/sneha
```

**Command:**
```bash
cd Documents
```

**Use:** This command takes us to the Documents folder from our current location.

**Another Example:**
```bash
cd ..
```

**Use:** This command takes us one directory level back to the parent directory. Here, `..` represents the parent directory.

**Important Points:**
- A relative path does not start with `/`.
- It depends on our current working directory.
- It is used to access files and folders from our current location.

---

## Shell and Terminal in Linux

### 1. Shell

**Definition:** A shell is a command-line interpreter that acts as an interface between the user and the operating system. It accepts commands from the user, interprets them, and executes them through the operating system.

**Examples of Shells:**
- Bash
- Zsh (Z Shell)
- Fish

### 2. Terminal

**Definition:** A terminal is an application that provides an interface where users can enter commands and see their output.

**Examples of Commands:**

When we open the Linux terminal, we get a screen where we can type commands such as:

```bash
pwd
ls
mkdir test
```

**Remember:**
- **Terminal:** Where we type commands and see the output.
- **Shell:** Understands and executes the commands.