
## 1. `less` Command in Linux

## Definition

The `less` command is used to view file contents page by page. It is useful for reading large files because it supports forward and backward navigation, searching, and scrolling without modifying the original file.

## Syntax

```bash
less [options] filename
```

## Example

```bash
less students.txt
```
Opens the file and displays its content page by page.

## Important Navigation Keys

| Key | Description |
|---|---|
| `Space` | Move one page forward |
| `b` | Move one page backward |
| `Enter` | Move one line forward |
| `k` | Move one line backward |
| `g` | Go to the beginning of the file |
| `G` | Go to the end of the file |
| `q` | Quit the less command |
| `/word` | Search forward for a word |
| `?word` | Search backward for a word |
| `n` | Find the next occurrence |
| `N` | Find the previous occurrence |

---

## 2. `uniq` Command in Linux

### Definition

The `uniq` command in Linux is used to identify or remove consecutive duplicate lines from a file. It can also display duplicate lines, unique lines, and count consecutive occurrences. 

### Syntax

```bash
uniq [options] filename
```

### Examples

**1. Remove Consecutive Duplicate Lines**

```bash
uniq names.txt
```
Displays the file content after removing consecutive duplicate lines.

**2. Display Only Duplicate Lines**

```bash
uniq -d names.txt
```
Displays only lines that occur more than once consecutively.

**3. Display Only Unique Lines**

```bash
uniq -u names.txt
```
Displays only lines that occur exactly once in their consecutive group.

**4. Count Consecutive Occurrences**

```bash
uniq -c names.txt
```
Displays each line along with the number of consecutive occurrences.

**5. Remove All Duplicate Lines**

```bash
sort names.txt | uniq
```
Sorts the lines first and then removes duplicate lines, including those that were not originally consecutive.

**6. Count All Occurrences**

```bash
sort names.txt | uniq -c
```
Sorts the lines and displays each unique line along with its total number of occurrences.

### Important Options

| Option | Description |
|---|---|
| `-c` | Displays each line along with its occurrence count. |
| `-d` | Displays only lines that occur more than once consecutively. |
| `-u` | Displays only lines that occur once in their consecutive group. |

---
