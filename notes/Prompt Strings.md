# Shell Prompts and Types - Exam Prep Guide

A comprehensive reference for understanding different shell types and customizing shell prompts in Linux.

---

## Types of Shells

Linux systems support various shell types, each with different features and syntax:

### Common Shell Types

|Shell|Description|Path|
|---|---|---|
|**bash**|Bourne Again Shell (most common)|`/bin/bash`|
|**sh**|Bourne Shell (original Unix shell)|`/bin/sh`|
|**zsh**|Z Shell (enhanced features)|`/bin/zsh`|
|**ksh**|Korn Shell|`/bin/ksh`|
|**csh**|C Shell (C-like syntax)|`/bin/csh`|
|**tcsh**|Enhanced C Shell|`/bin/tcsh`|
|**fish**|Friendly Interactive Shell|`/bin/fish`|

**Check Current Shell:**

```bash
echo $SHELL          # Shows default shell
echo $0              # Shows current shell
```

---

## Bash Prompt Variables

Bash uses four special prompt variables to control what you see in the terminal:

### PS1 (Primary Prompt)

```bash
PS1='[\u@\h \W]\$ '
```

**Purpose:** The main command prompt you see when the shell is ready for input.

**Default Format:** `user@hostname:current_directory$`

**Example:**

```bash
export PS1='[\u@\h \W]\$ '
# Output: [john@laptop Documents]$
```

---

### PS2 (Secondary Prompt)

```bash
PS2='> '
```

**Purpose:** Continuation prompt shown when a command spans multiple lines (unclosed quotes, brackets, or backslash continuation).

**When It Appears:**

- Unclosed single or double quotes
- Unclosed brackets `(`, `{`, `[`
- Line continuation with `\`

**Example:**

```bash
$ echo "Hello
> World"
```

---

### PS3 (Select Loop Prompt)

```bash
PS3='Please select an option: '
```

**Purpose:** Used by the `select` command for menu-driven scripts.

**Example Script:**

```bash
#!/bin/bash
PS3='Choose a color: '
select color in Red Green Blue
do
    echo "You selected: $color"
    break
done
```

**Output:**

```
1) Red
2) Green
3) Blue
Choose a color: 2
You selected: Green
```

---

### PS4 (Debug/Trace Prompt)

```bash
PS4='+ '
```

**Purpose:** Shown before each command when tracing is enabled with `set -x`.

**Usage:**

```bash
set -x              # Enable trace mode
echo "Testing"
set +x              # Disable trace mode
```

**Example Output:**

```bash
+ echo Testing
Testing
```

**Custom PS4 for Better Debugging:**

```bash
export PS4='Line ${LINENO}: '
```

---

## Escape Sequences for PS1 Customization

Special backslash-escaped characters to customize your prompt:

### Common Escape Sequences

|Sequence|Description|Example Output|
|---|---|---|
|`\u`|Username|`john`|
|`\h`|Hostname (short)|`laptop`|
|`\H`|Hostname (full FQDN)|`laptop.example.com`|
|`\w`|Full working directory|`/home/john/Documents`|
|`\W`|Basename of working directory|`Documents`|
|`\d`|Date (Weekday Month Date)|`Mon Dec 20`|
|`\t`|Time (24-hour HH:MM:SS)|`14:35:22`|
|`\T`|Time (12-hour HH:MM:SS)|`02:35:22`|
|`\@`|Time (12-hour AM/PM)|`02:35 PM`|
|`\A`|Time (24-hour HH:MM)|`14:35`|
|`\#`|Command history number|`342`|
|`\!`|History number of command|`342`|
|`\$`|`#` for root, `$` for user|`$` or `#`|
|`\n`|Newline||
|`\\`|Backslash|`\`|
|`\[`|Begin non-printing characters||
|`\]`|End non-printing characters||

---

## Practical PS1 Examples

### Basic Time and Date

```bash
export PS1='\t \d [\u@\h \W]\$ '
# Output: 14:35:22 Mon Dec 20 [john@laptop Documents]$
```

### With Command History Number

```bash
export PS1='[\#] \u@\h:\W\$ '
# Output: [342] john@laptop:Documents$
```

### Colorized Prompt

```bash
export PS1='\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
# Output: user@host:directory$ (with colors)
```

### Multi-line Prompt

```bash
export PS1='[\u@\h]\n[\W]\$ '
# Output:
# [john@laptop]
# [Documents]$
```

### Minimal Prompt

```bash
export PS1='\W\$ '
# Output: Documents$
```

---

## Making Prompt Changes Permanent

### Edit .bashrc

```bash
nano ~/.bashrc
# Add your PS1 export at the end
export PS1='[\u@\h \W]\$ '
```

### Apply Changes Without Logout

```bash
source ~/.bashrc
# or
. ~/.bashrc
```

**Note:** Changes in `.bashrc` only affect new shell sessions unless you use `source`.

---

## Python Interactive Mode Prompts

Python has its own prompt system for the interactive interpreter:

### sys.ps1 (Primary Python Prompt)

```python
import sys
sys.ps1 = '>>> '     # Default
sys.ps1 = 'py> '     # Custom
```

**Purpose:** The main prompt in Python interactive mode.

### sys.ps2 (Secondary Python Prompt)

```python
import sys
sys.ps2 = '... '     # Default
sys.ps2 = '  > '     # Custom
```

**Purpose:** Continuation prompt for multi-line statements.

### Example Usage

```python
>>> import sys
>>> sys.ps1 = 'Python> '
Python> sys.ps2 = '     -> '
Python> for i in range(3):
     ->     print(i)
     -> 
0
1
2
```

### Making Python Prompts Permanent

Create or edit `~/.pythonrc`:

```python
import sys
sys.ps1 = 'py> '
sys.ps2 = '... '
```

Then set in `.bashrc`:

```bash
export PYTHONSTARTUP=~/.pythonrc
```

---

## Quick Reference Commands

### View Current Prompts

```bash
echo $PS1           # Show primary prompt
echo $PS2           # Show secondary prompt
echo $PS3           # Show select prompt
echo $PS4           # Show debug prompt
```

### Test Prompts Without Changing

```bash
# Temporarily set in current shell
PS1='NEW_PROMPT> '
# Exit shell to revert
```

### Enable/Disable Debug Trace

```bash
set -x              # Enable (shows PS4)
set +x              # Disable
```

### Check Shell Type

```bash
echo $SHELL         # Default shell
ps -p $$            # Current shell process
```

---

## Exam Tips

1. **PS1 is the most important** - It's the primary prompt you interact with
2. **PS2 appears automatically** when commands are incomplete (unclosed quotes/brackets)
3. **Remember escape sequences:**
    - `\t` = time
    - `\d` = date
    - `\#` = command history number
    - `\u` = username
    - `\h` = hostname
    - `\W` = current directory (basename)
4. **source ~/.bashrc** reloads configuration without logout
5. **set -x enables PS4** for debugging scripts
6. **Python prompts** are in the `sys` module (ps1, ps2 - lowercase!)
7. **PS3 is for select loops** in shell scripts only

---

## Common Mistakes to Avoid

❌ **Wrong:** Confusing `\w` (full path) with `\W` (basename) ✅ **Right:** `\W` shows just the directory name, `\w` shows full path

❌ **Wrong:** Forgetting to export PS1 changes ✅ **Right:** `export PS1='...'` or add to `.bashrc`

❌ **Wrong:** Python prompts: `sys.PS1` (uppercase) ✅ **Right:** `sys.ps1` (lowercase)

❌ **Wrong:** Testing PS3 in normal shell ✅ **Right:** PS3 only appears in `select` loops

---

## Practice Exercises

1. **Set prompt to show time and username:**
    
    ```bash
    export PS1='[\t \u]\$ '
    ```
    
2. **Create a select menu with custom PS3:**
    
    ```bash
    PS3='Enter choice: '
    select opt in Option1 Option2; do echo $opt; break; done
    ```
    
3. **Enable debug mode and observe PS4:**
    
    ```bash
    set -x
    echo "test"
    set +x
    ```
    
4. **Customize Python prompts:**
    
    ```python
    import sys
    sys.ps1 = 'In> '
    sys.ps2 = '..> '
    ```
