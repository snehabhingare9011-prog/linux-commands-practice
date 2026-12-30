## 12. `man` – Manual

**Definition:** The `man` command stands for Manual. It is used to display detailed information about Linux commands, including their purpose, syntax, and available options.

**Syntax:**
```bash
man command_name
```

**Example:**
```bash
man ls
```

**Output:** Displays the manual page of the `ls` command.

**Important Points:**
- man stands for Manual.
- It provides detailed information about Linux commands.
- It explains the purpose, syntax, and available options of a command.
- Press q to exit the manual page.
- Use the arrow keys to scroll through the manual.

---

## 13. `clear` – Clear Screen

**Purpose:** The `clear` command is used to clear the visible content of the terminal screen and provide a clean workspace.

**Syntax:**
```bash
clear
```

**Example:**
```bash
clear
```

**Important:**
- It clears the visible terminal screen.
- It does not delete previously executed commands from shell history.
- Previous commands can still be accessed using the Up Arrow key.

**Interview Answer:**

"The `clear` command is used to clear the terminal screen. It provides a clean workspace, but it does not delete previously executed commands from shell history."

---

## 14. `whoami` – Who Am I

**Purpose:** The `whoami` command displays the username of the currently logged-in user.

**Syntax:**
```bash
whoami
```

**Example:**
```bash
whoami
```

**Output:**
```bash
sneha
```

**Interview Answer:**

"The `whoami` command is used to display the username of the currently logged-in user. It helps us identify which user is currently executing commands in the terminal."

---

## 15. `tail` – Display Last Lines of a File

**Purpose:** The `tail` command is used to display the last 10 lines of a file by default.

**Syntax:**
```bash
tail filename
```

**Example:**
```bash
tail file.txt
```

**Output:** Displays the last 10 lines of `file.txt`.

**Important Options:**

**1. `tail -n` – Display specific number of last lines**

```bash
tail -n 5 file.txt
```

**Interview Answer:**

"The `tail` command in Linux is used to display the last 10 lines of a file by default. We can use the `-n` option to display a specific number of lines."

---

## 16. `head` – Display First Lines of a File

**Purpose:** The `head` command is used to display the first 10 lines of a file by default.

**Syntax:**
```bash
head filename
```

**Example:**
```bash
head file.txt
```

**Output:** Displays the first 10 lines of `file.txt`.

**Important Options:**

**1. `head -n` – Display specific number of first lines**

```bash
head -n 5 file.txt
```

Displays the first 5 lines of the file.

**2. `head -n 20`**

```bash
head -n 20 file.txt
```

Displays the first 20 lines.

**Interview Answer:**

"The `head` command in Linux is used to display the first 10 lines of a file by default. We can use the `-n` option to display a specific number of lines."

---

## Difference Between `head` and `tail`

| Command | Purpose |
|---|---|
| `head` | Displays the first 10 lines by default. |
| `tail` | Displays the last 10 lines by default. |
| `head -n 5 file.txt` | Displays the first 5 lines. |
| `tail -n 5 file.txt` | Displays the last 5 lines. |

## 17. `history` – Command History

**Purpose:** The `history` command is used to display the list of previously executed commands in the terminal.

**Syntax:**
```bash
history
```

**Example:**
```bash
history
```

**Output:**
Displays the previously executed commands along with their command numbers.

**Important Options:**

**1. `history 5` – Display last 5 commands**

```bash
history 5
```

Displays the last 5 commands executed in the terminal.

**2. `history -c` – Clear command history**

```bash
history -c
```

Clears the current shell's in-memory command history.

**3. `!number` – !number executes a command using its history number.**

```bash
!5
```

Executes the command with history number 5.

**4. `!!` – Execute the previous command**

```bash
!!
```

Executes the last executed command again.

**Interview Answer:**

"The `history` command in Linux is used to display previously executed commands in the terminal. It helps users view and reuse commands without typing them again. We can also use `history -c` to clear the current shell's in-memory history."

**Important:**
- `history` displays previously executed commands.
- `history 5` displays the last 5 commands.
- `!!` repeats the last command.
- `!number` executes a command using its history number.

## 18. `file` – Determine File Type

**Purpose:** The `file` command is used to identify the type of a file. It tells us whether a file is a text file, image, PDF, executable, or another type of file.

**Syntax:**
```bash
file filename
```

**Example:**
```bash
file document.txt
```

**Output:**
```bash
document.txt: ASCII text
```

**Important Options:**

**1. `file *` – Determine types of all files**

```bash
file *
```

**Example Output:**
```bash
document.txt: ASCII text
image.png: PNG image data
report.pdf: PDF document
```
**Explanation:** It displays the file types of all files in the current directory.

## 19. `wc` – Word Count

**Purpose:** The `wc` command stands for Word Count. It is used to count the number of lines, words, characters, and bytes in a file.

**Syntax:**
```bash
wc filename
```

**Example:**
```bash
wc file.txt
```

**Output:**
```bash
5  20  120 file.txt
```

**Explanation:**
- `5` – Number of lines.
- `20` – Number of words.
- `120` – Number of bytes.
- `file.txt` – Filename.

### Important Options

| Command | Purpose |
|---|---|
| `wc -l document.txt` | Counts the total number of lines in a file. |
| `wc -w document.txt` | Counts the total number of words in a file. |
| `wc -c document.txt` | Counts the total number of bytes in a file. |
| `wc -m document.txt` | Counts the total number of characters in a file. |

---

## 20. `date` – Display Date and Time

**Purpose:** The `date` command is used to display the current system date and time in the terminal.

**Syntax:**
```bash
date
```

**Example:**
```bash
date
```

**Output:**
```bash
Sun Dec 27 23:14:00 IST 2026
```

**Important Options:**

**1. `date +%d` – Display day**

```bash
date +%d
```

**Output:**
```bash
27
```

Displays the current day of the month.

**2. `date +%m` – Display month**

```bash
date +%m
```

**Output:**
```bash
12
```

Displays the current month in numeric format.

**3. `date +%Y` – Display year**

```bash
date +%Y
```

**Output:**
```bash
2026
```

Displays the current year.

**4. `date +%H:%M:%S` – Display time**

```bash
date +%H:%M:%S
```

**Output:**
```bash
23:14:00
```

Displays the current time in hours, minutes, and seconds (24-hour format).

**5. `date "+%d-%m-%Y"` – Display formatted date**

```bash
date "+%d-%m-%Y"
```

**Output:**
```bash
27-12-2026
```

Displays the date in DD-MM-YYYY format.

**Interview Answer:**

"The `date` command in Linux is used to display the current system date and time. We can also use formatting options such as `%d`, `%m`, and `%Y` to display the day, month, and year in a specific format."

**Important:**
- `date` – Displays current date and time.
- `%d` – Day of the month.
- `%m` – Month.
- `%Y` – Four-digit year.
- `%H` – Hour (24-hour format).
- `%M` – Minutes.
- `%S` – Seconds.