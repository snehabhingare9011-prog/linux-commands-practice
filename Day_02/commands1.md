## 1. `sort` – Sort Lines of a File

**Definition:** The `sort` command in Linux is used to arrange the lines of a file in a specific order.

By default, it sorts the lines in **ascending alphabetical order (A to Z)** and displays the sorted output on the terminal without modifying the original file.

**Syntax:**
```bash
sort [options] filename
```

**Important Options:**

1. **`sort -r`** – Sorts the lines in descending alphabetical order (Z to A).

   **Syntax:**
   ```bash
   sort -r filename
   ```

2. **`sort -n`** – Sorts numbers in ascending numerical order.

   **Syntax:**
   ```bash
   sort -n filename
   ```

3. **`sort -nr`** – Sorts numbers in descending numerical order.

   **Syntax:**
   ```bash
   sort -nr filename
   ```

4. **`sort -u`** – Sorts the lines and removes duplicate entries.

   **Syntax:**
   ```bash
   sort -u filename
   ```

5. **`sort -o`** – Saves the sorted output into a file instead of displaying it only on the terminal.

   **Syntax:**
   ```bash
   sort input_file -o output_file
   ```

   **Example:**
   ```bash
   sort names.txt -o new.txt
   ```

   - `names.txt` – Existing input file containing unsorted data.
   - `new.txt` – Output file where sorted data is saved.
   - If `new.txt` does not exist, Linux creates it automatically.

   **Note:** The original input file remains unchanged.

---

## 2. `nano` – Text Editor

**Definition:** `nano` is a command-line text editor in Linux used to create, open, edit, and save text files directly from the terminal.

It is beginner-friendly and provides keyboard shortcuts at the bottom of the editor.

**Syntax:**
```bash
nano filename
```

**Example:**
```bash
nano notes.txt
```

This command opens the `notes.txt` file in the Nano editor. If the file does not exist, Nano creates a new file when it is saved.

---

## 3. `cal` – Display Calendar

**Definition:** The `cal` command in Linux is used to display a calendar in the terminal. By default, it displays the current month's calendar.

**Syntax:**
```bash
cal [options] [month] [year]
```

**Examples:**

1. **`cal`** – Displays the current month's calendar.
   ```bash
   cal
   ```

2. **`cal 2026`** – Displays the calendar for the entire year.
   ```bash
   cal 2026
   ```

3. **`cal 12 2026`** – Displays the calendar for December 2026.
   ```bash
   cal 12 2026
   ```

4. **`cal -3`** – Displays the previous, current, and next month's calendars.
   ```bash
   cal -3
   ```

5. **`cal -y`** – Displays the calendar for the current year.
   ```bash
   cal -y
   ```
---

## 4. `echo` – Display Text

### Definition
The `echo` command in Linux is used to display text, messages, or the values of variables on the terminal.

### Syntax
```bash
echo [options] [string]
```

### Examples

**1. Display a message**

Displays the given text on the terminal.

```bash
echo "Hello World"
```

**Output:**
```text
Hello World
```

**2. Display a variable value**

Displays the value stored in a variable.

```bash
name="Rahul"
echo $name
```

**Output:**
```text
Rahul
```

**3. Write text into a file (`>`)**

Writes text into a file. Creates the file if it does not exist and overwrites existing content.

```bash
echo "Hello Linux" > notes.txt
```

**4. Append text to a file (`>>`)**

Adds text at the end of a file without removing its existing content.

```bash
echo "Learning Linux" >> notes.txt
```

**5. Display text without a new line (`-n`)**

Displays text without adding a new line at the end.

```bash
echo -n "Hello"
```

**6. Enable escape sequences (`-e`)**

Enables the interpretation of escape sequences such as `\n` (new line) and `\t` (tab).

```bash
echo -e "Hello\nWorld"
```

**Output:**
```text
Hello
World
```

### Important Points

- `>` overwrites the existing file content.
- `>>` appends content to the existing file.
- `-n` prevents adding a new line at the end.
- `-e` enables escape sequence interpretation.

---

## 5. `grep` Command in Linux

## 1. Definition

The **`grep` command** in Linux is used to search for a specific word, text, or pattern inside a file.
## 2. Syntax

```bash
grep [options] "pattern" filename
```

**Parameters:**
- `grep` – Command name.
- `options` – Specifies additional search operations.
- `pattern` – Word or text to search for.
- `filename` – Name of the file in which we want to search.

## 3. Examples of grep Command

### 1. Search for a Specific Word

**Command:**

```bash
grep "error" log.txt
```

**Explanation:** Searches for the word `error` in `log.txt` and displays all lines containing that text.

### 2. Case-Insensitive Search (`-i`)

**Command:**

```bash
grep -i "error" log.txt
```

**Explanation:** Searches for the given word without considering uppercase and lowercase letters.

It matches:
- error
- Error
- ERROR

### 3. Display Line Numbers (`-n`)

**Command:**

```bash
grep -n "error" log.txt
```

**Explanation:** Displays matching lines along with their corresponding line numbers.

**Output:**

```text
2:error occurred
5:Error in connection
```

### 4. Count Matching Lines (`-c`)

**Command:**

```bash
grep -c "error" log.txt
```

**Explanation:** Counts and displays the number of lines containing the given pattern.

**Output:**

```text
2
```

### 5. Display Non-Matching Lines (`-v`)

**Command:**

```bash
grep -v "error" log.txt
```

**Explanation:** Displays all lines that do not contain the specified text.

### 6. Search for an Exact Word (`-w`)

**Command:**

```bash
grep -w "cat" file.txt
```

**Explanation:** Searches for the exact word `cat` instead of matching it as part of another word.

For example, it matches `cat` but not `category`.

### 7. Display Only Matching Text (`-o`)

**Command:**

```bash
grep -o "error" log.txt
```

**Explanation:** Displays only the matching text instead of displaying the complete line.

## 4. Important Options of grep

| Option | Description |
|---|---|
| `-i` | Ignore uppercase and lowercase differences |
| `-n` | Display matching lines with line numbers |
| `-c` | Count matching lines |
| `-v` | Display non-matching lines |
| `-w` | Search for an exact word |
| `-r` | Search recursively inside directories |
| `-o` | Display only matching text |

