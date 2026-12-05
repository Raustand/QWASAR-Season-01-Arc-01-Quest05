# quest05
# Welcome to Quest05
***

## Task
/* What is the problem? And where is the challenge? */
The objective of **Quest05** is to master shell file search, filtering, 
command chaining, and file patching utilities in a Unix/Linux environment. 
Specifically, the quest challenges you to:

```
- **ex00 (`my_count_files`)**: Count all regular files and directories recursively 
starting from the current directory (including `.`).

- **ex01 (`my_clean`)**: Find and delete temporary/backup files (ending with `~` or 
enclosed in `#...#`) recursively using a single command without chaining operators (`;` or `&&`).

- **ex02 (`my_find_sh`)**: Recursively locate all `.sh` shell scripts and print only 
their filenames stripped of paths and the `.sh` extension.

- **ex03 (`my_patch`)**: Apply a diff file (`sw.diff`) to an original text file (`a`) 
using `patch` to generate the exact target output file (`my_patch`).

```

## Description
/* How have you solved the problem? */
Each exercise is solved using standard POSIX/GNU command-line tools:

```
- **ex00 (`my_count_files`)**: Uses `find .` to list all entries in the current directory and subdirectories, piped into `wc -l` to count the total lines.
- **ex01 (`my_clean`)**: Uses `find .` with grouped `-name` patterns (`-name "*~" -o -name "#*#"`) combined with `-print -delete` to display and remove matching files in one command.
- **ex02 (`my_find_sh`)**: Uses `find . -type f -name "*.sh"` with `-exec basename {} .sh \;` to extract each script's base name without the `.sh` suffix.
- **ex03 (`my_patch`)**: Applies `patch` (with exact trailing newline preservation) to transform the original `a` file according to `sw.diff` into `ex03/my_patch`.

```

## Installation
/* How to install your project? npm install? make? make re? */
No compilation or package installation is required—the solutions 
consist of shell command-line scripts and a patched text file. 
Clone the repository and ensure the script files have execution permissions:

```bash
git clone git@git.us.qwasar.io:quest05_222370_7se6sm/quest05.git
cd quest05
chmod +x ex00/my_count_files ex01/my_clean ex02/my_find_sh

```

## Usage
/* How does it work? */
Run each exercise script from its respective directory or via relative path:


```
# Count files and directories
./ex00/my_count_files

# Find and delete backup/temporary files
./ex01/my_clean

# List .sh filenames without extensions
./ex02/my_find_sh

# Inspect the patched output file
cat ex03/my_patch
```

### The Core Team
Tessoh Tchinda Raustand (raustand_t)


<span><i>Made at <a href='https://qwasar.io'>Qwasar SV -- Software Engineering School</a></i></span>
<span><img alt='Qwasar SV -- Software Engineering School's Logo' src='https://storage.googleapis.com/qwasar-public/qwasar-logo_50x50.png' width='20px' /></span>