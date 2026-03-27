# SED Command Masterclass - Complete Guide

## What is SED?

**SED** stands for **Stream Editor**. It's a powerful Unix/Linux command-line utility for parsing and transforming text in a stream (file or input).

### Key Characteristics:

- **Non-interactive** - Processes text automatically without user input
- **Line-by-line processing** - Reads and processes one line at a time
- **Pattern-based** - Uses regular expressions for pattern matching
- **In-place editing** - Can modify files directly with `-i` option
- **Piping friendly** - Works great in command pipelines

---

## Basic Syntax

```bash
sed [options] 'command' file
sed [options] -e 'command1' -e 'command2' file
sed [options] -f script.sed file
```

### Common Options:

|Option|Description|
|---|---|
|`-n`|Suppress automatic printing (only print what you specify)|
|`-e`|Execute multiple commands|
|`-i`|Edit file in-place (modify original file)|
|`-i.bak`|Edit in-place and create backup with .bak extension|
|`-f`|Read sed commands from a file|
|`-r` or `-E`|Use extended regular expressions|

---

## Essential SED Commands

### 1. Substitution (s) - Most Common

```bash
sed 's/pattern/replacement/' file
```

**Flags:**

- `g` - Global (replace all occurrences in line)
- `p` - Print the line if substitution was made
- `i` - Case-insensitive matching
- `1,2,3...` - Replace only the nth occurrence
- `w file` - Write lines with successful substitutions to file

**Examples:**

```bash
sed 's/old/new/'           # Replace first occurrence
sed 's/old/new/g'          # Replace all occurrences
sed 's/old/new/2'          # Replace only 2nd occurrence
sed 's/old/new/gi'         # Replace all, case-insensitive
```

### 2. Delete (d)

```bash
sed 'd' file               # Delete all lines
sed '3d' file              # Delete line 3
sed '2,5d' file            # Delete lines 2-5
sed '/pattern/d' file      # Delete lines matching pattern
```

### 3. Print (p)

```bash
sed -n 'p' file            # Print all lines
sed -n '3p' file           # Print line 3
sed -n '2,5p' file         # Print lines 2-5
sed -n '/pattern/p' file   # Print lines matching pattern
```

### 4. Append (a), Insert (i), Change (c)

```bash
sed '3a\New line' file     # Append after line 3
sed '3i\New line' file     # Insert before line 3
sed '3c\New line' file     # Replace line 3 with new text
```

### 5. Quit (q)

```bash
sed '5q' file              # Quit after line 5 (print first 5 lines)
sed '/pattern/q' file      # Quit when pattern is found
```

### 6. Multiple Commands (;)

```bash
sed 's/old/new/; s/foo/bar/' file
sed -e 's/old/new/' -e 's/foo/bar/' file
```

---

## Address Ranges

SED can target specific lines or patterns:

```bash
sed '3s/old/new/' file              # Only line 3
sed '2,5s/old/new/' file            # Lines 2 to 5
sed '2,5!s/old/new/' file           # All except lines 2-5
sed '/start/,/end/s/old/new/' file  # From pattern to pattern
sed '1~2s/old/new/' file            # Every 2nd line starting from 1
sed '2~3s/old/new/' file            # Every 3rd line starting from 2
sed '$s/old/new/' file              # Last line only
```

---

## Regular Expressions in SED

### Special Characters:

- `.` - Any single character
- `*` - Zero or more of preceding character
- `^` - Start of line
- `$` - End of line
- `[]` - Character class
- `\` - Escape special characters
- `&` - Matched string in replacement
- `\1, \2...` - Backreferences to captured groups

### Examples:

```bash
sed 's/^/PREFIX: /' file           # Add prefix to each line
sed 's/$/ SUFFIX/' file             # Add suffix to each line
sed 's/^$/BLANK/' file              # Replace blank lines
sed 's/[0-9]*/NUM/' file            # Replace numbers
sed 's/\(word\)/[\1]/' file        # Capture and reuse: word → [word]
sed 's/.*/&.txt/' file              # Append .txt: line → line.txt
```

---

## Practical Examples

### 1. Remove Comments

```bash
sed '/^#/d' file                    # Delete lines starting with #
sed 's/#.*//' file                  # Remove everything after #
```

### 2. Remove Empty Lines

```bash
sed '/^$/d' file
sed '/^[[:space:]]*$/d' file        # Also remove lines with only spaces
```

### 3. Number Lines

```bash
sed = file | sed 'N;s/\n/ /'        # Add line numbers
```

### 4. Double Space

```bash
sed G file                          # Add blank line after each line
```

### 5. Search and Replace with Backup

```bash
sed -i.bak 's/old/new/g' file       # Modify file, keep original as file.bak
```

### 6. Replace Tab with Spaces

```bash
sed 's/\t/    /g' file              # Replace tab with 4 spaces
```

### 7. Extract Specific Lines

```bash
sed -n '10,20p' file                # Print lines 10-20
```

### 8. Convert to Uppercase/Lowercase

```bash
sed 's/.*/\U&/' file                # Uppercase (\U)
sed 's/.*/\L&/' file                # Lowercase (\L)
```

---

## Practice Questions

### Level 1: Basic Operations

**Question 1:** You have a file `data.txt`:

```
Hello World
Linux is great
Hello Universe
```

Replace all occurrences of "Hello" with "Hi".

<details> <summary>Answer</summary>

```bash
sed 's/Hello/Hi/g' data.txt
```

</details>

---

**Question 2:** From the same file, print only line 2.

<details> <summary>Answer</summary>

```bash
sed -n '2p' data.txt
```

</details>

---

**Question 3:** Delete the first line of the file.

<details> <summary>Answer</summary>

```bash
sed '1d' data.txt
```

</details>

---

### Level 2: Intermediate Operations

**Question 4:** You have `employees.txt`:

```
John,Developer,50000
Jane,Manager,80000
Bob,Developer,55000
Alice,Designer,60000
```

Replace "Developer" with "Software Engineer" only in the first occurrence of each line.

<details> <summary>Answer</summary>

```bash
sed 's/Developer/Software Engineer/' employees.txt
```

</details>

---

**Question 5:** From the same file, delete all lines containing "Manager".

<details> <summary>Answer</summary>

```bash
sed '/Manager/d' employees.txt
```

</details>

---

**Question 6:** Add "Employee: " at the beginning of each line.

<details> <summary>Answer</summary>

```bash
sed 's/^/Employee: /' employees.txt
```

</details>

---

**Question 7:** Extract only lines 2 to 3 from the file.

<details> <summary>Answer</summary>

```bash
sed -n '2,3p' employees.txt
```

</details>

---

### Level 3: Advanced Operations

**Question 8:** You have `config.txt`:

```
# This is a comment
database=localhost
# Another comment
port=3306
username=admin
```

Remove all comment lines (lines starting with #).

<details> <summary>Answer</summary>

```bash
sed '/^#/d' config.txt
```

</details>

---

**Question 9:** From the same file, remove both comment lines and empty lines.

<details> <summary>Answer</summary>

```bash
sed '/^#/d; /^$/d' config.txt
# or
sed -e '/^#/d' -e '/^$/d' config.txt
```

</details>

---

**Question 10:** Replace "localhost" with "192.168.1.100" and save the changes in place with a backup.

<details> <summary>Answer</summary>

```bash
sed -i.backup 's/localhost/192.168.1.100/' config.txt
```

</details>

---

**Question 11:** You have `log.txt`:

```
ERROR: Connection failed
INFO: Server started
WARNING: Low memory
ERROR: Timeout occurred
INFO: Request processed
```

Print only lines containing "ERROR".

<details> <summary>Answer</summary>

```bash
sed -n '/ERROR/p' log.txt
```

</details>

---

**Question 12:** From the same file, replace "ERROR" with "CRITICAL" only on lines that contain "Connection".

<details> <summary>Answer</summary>

```bash
sed '/Connection/s/ERROR/CRITICAL/' log.txt
```

</details>

---

### Level 4: Expert Operations

**Question 13:** You have `phone.txt`:

```
John: 123-456-7890
Jane: 987-654-3210
Bob: 555-123-4567
```

Replace the phone number format from `XXX-XXX-XXXX` to `(XXX) XXX-XXXX`.

<details> <summary>Answer</summary>

```bash
sed 's/\([0-9]\{3\}\)-\([0-9]\{3\}\)-\([0-9]\{4\}\)/(\1) \2-\3/' phone.txt
# or with -E for extended regex:
sed -E 's/([0-9]{3})-([0-9]{3})-([0-9]{4})/(\1) \2-\3/' phone.txt
```

</details>

---

**Question 14:** You have `html.txt`:

```
<p>Hello</p>
<p>World</p>
<div>Test</div>
```

Extract only the text between `<p>` tags.

<details> <summary>Answer</summary>

```bash
sed -n 's/<p>\(.*\)<\/p>/\1/p' html.txt
```

</details>

---

**Question 15:** You have `data.csv`:

```
name,age,city
John,25,NYC
Jane,30,LA
Bob,35,SF
```

Swap the first and second columns (name and age).

<details> <summary>Answer</summary>

```bash
sed 's/\([^,]*\),\([^,]*\),\(.*\)/\2,\1,\3/' data.csv
```

</details>

---

**Question 16:** You have `text.txt`:

```
This is line 1
This is line 2
This is line 3
This is line 4
This is line 5
```

Print only odd-numbered lines (1, 3, 5).

<details> <summary>Answer</summary>

```bash
sed -n '1~2p' text.txt
```

</details>

---

**Question 17:** Insert "START" before the first line and "END" after the last line.

<details> <summary>Answer</summary>

```bash
sed '1i\START' text.txt | sed '$a\END'
# or in one command:
sed '1i\START
$a\END' text.txt
```

</details>

---

**Question 18:** You have `duplicates.txt`:

```
apple
banana
apple
orange
banana
grape
```

Remove consecutive duplicate lines.

<details> <summary>Answer</summary>

```bash
sed '$!N; /^\(.*\)\n\1$/!P; D' duplicates.txt
# Simpler approach (though not pure sed):
uniq duplicates.txt
```

</details>

---

### Level 5: Real-World Scenarios

**Question 19:** You have an Apache access log with this format:

```
192.168.1.100 - - [21/Dec/2025:10:30:45] "GET /index.html HTTP/1.1" 200
192.168.1.101 - - [21/Dec/2025:10:31:50] "POST /api/data HTTP/1.1" 404
```

Extract only the IP addresses.

<details> <summary>Answer</summary>

```bash
sed 's/^\([0-9.]*\).*/\1/' access.log
# or
sed -E 's/^([0-9.]+).*/\1/' access.log
```

</details>

---

**Question 20:** You have `script.sh`:

```bash
#!/bin/bash
echo "Starting script"
# TODO: Add error handling
ls -la
# TODO: Add logging
echo "Script complete"
```

Remove all TODO comments.

<details> <summary>Answer</summary>

```bash
sed '/# TODO:/d' script.sh
```

</details>

---

**Question 21:** You have a CSV file where some entries have extra spaces:

```
John , 25 , NYC
Jane,30, LA  
Bob,  35,SF
```

Remove all spaces around commas.

<details> <summary>Answer</summary>

```bash
sed 's/ *, */,/g; s/ *$//' data.csv
```

</details>

---

**Question 22:** Convert a file from DOS format (CRLF) to Unix format (LF).

<details> <summary>Answer</summary>

```bash
sed 's/\r$//' dosfile.txt > unixfile.txt
# or in-place:
sed -i 's/\r$//' dosfile.txt
```

</details>

---

**Question 23:** You have `emails.txt`:

```
Contact: john@example.com
Support: support@company.org
Sales: sales@business.net
```

Mask email addresses: show only first 3 characters before @, rest as asterisks.

<details> <summary>Answer</summary>

```bash
sed 's/\([a-zA-Z]\{3\}\)[a-zA-Z]*@/\1***@/g' emails.txt
# Result: joh***@example.com
```

</details>

---

**Question 24:** You have source code with old function names:

```c
int oldFunction() {
    oldFunction();
    return oldFunction();
}
```

Replace `oldFunction` with `newFunction` but only when followed by `()`.

<details> <summary>Answer</summary>

```bash
sed 's/oldFunction()/newFunction()/g' code.c
```

</details>

---

**Question 25:** Print the last 10 lines of a file using sed (simulate `tail -10`).

<details> <summary>Answer</summary>

```bash
sed -e :a -e '$q;N;11,$D;ba' file
```

</details>

---

## Common Pitfalls & Tips

### ⚠️ Common Mistakes:

1. **Forgetting the `g` flag** - Only replaces first occurrence
    
    ```bash
    sed 's/old/new/'    # ❌ Only first
    sed 's/old/new/g'   # ✅ All occurrences
    ```
    
2. **Not using `-n` with `p`** - Prints lines twice
    
    ```bash
    sed '/pattern/p' file      # ❌ Prints matching lines twice
    sed -n '/pattern/p' file   # ✅ Prints only matching lines
    ```
    
3. **Special characters in patterns** - Need escaping
    
    ```bash
    sed 's/www.example.com/other/' # ❌ . matches any character
    sed 's/www\.example\.com/other/' # ✅ Escaped dots
    ```
    
4. **In-place editing without backup** - Irreversible
    
    ```bash
    sed -i 's/old/new/' file     # ❌ No backup
    sed -i.bak 's/old/new/' file # ✅ Creates file.bak
    ```
    

### 💡 Pro Tips:

- Test commands without `-i` first
- Use `-E` for easier regex (no escaping needed for `+`, `?`, `{}`, `()`)
- Combine with other commands: `grep`, `awk`, `cut`
- Use `sed -n 'l'` to see invisible characters
- Chain multiple sed commands for complex operations

---

## Quick Reference Card

```bash
# SUBSTITUTION
sed 's/old/new/'              # Replace first occurrence
sed 's/old/new/g'             # Replace all occurrences
sed 's/old/new/2'             # Replace 2nd occurrence
sed 's/old/new/gi'            # Global, case-insensitive

# DELETE
sed '5d'                      # Delete line 5
sed '1,3d'                    # Delete lines 1-3
sed '/pattern/d'              # Delete matching lines
sed '/^$/d'                   # Delete empty lines

# PRINT
sed -n '5p'                   # Print line 5
sed -n '1,3p'                 # Print lines 1-3
sed -n '/pattern/p'           # Print matching lines

# INSERT/APPEND
sed '5i\text'                 # Insert before line 5
sed '5a\text'                 # Append after line 5
sed '5c\text'                 # Change line 5

# MULTIPLE COMMANDS
sed 's/a/A/g; s/b/B/g'       # Multiple substitutions
sed -e 's/a/A/g' -e 's/b/B/g'

# RANGES
sed '1,5s/old/new/'          # Lines 1-5
sed '/start/,/end/d'         # Pattern range
sed '1~2d'                   # Every 2nd line

# IN-PLACE EDITING
sed -i 's/old/new/g' file    # Modify file
sed -i.bak 's/old/new/g' file # Keep backup
```

---

## Practice Challenge

Create a sed script that:

1. Removes all comments (# and //)
2. Removes empty lines
3. Converts all text to lowercase
4. Replaces multiple spaces with single space
5. Adds line numbers

<details> <summary>Solution</summary>

```bash
sed '/^#/d; /^\/\//d; /^$/d; s/.*/\L&/; s/  */ /g' file | sed = | sed 'N;s/\n/ /'
```

</details>

---

## Further Learning

- Practice with real files from `/etc/` directory
- Combine sed with `grep`, `awk`, `cut` in pipelines
- Study sed scripts (`.sed` files) for complex operations
- Explore `sed` man page: `man sed`
- Try GNU sed info: `info sed`

**Happy SED-ing! 🚀**