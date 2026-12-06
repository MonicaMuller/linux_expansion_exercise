<p align="center">
<img src="https://i.imgur.com/IaocaW1.png" height="40%" width="60%" alt="Linux"/>
</p>

# Linux Exercise: Expansion

In this exercise, I used brace expansion, wildcard expansion, and command substitution to efficiently create files and nested directory structures, generate filenames dynamically, and work with multiple files based on filename patterns.

Credit to Colt Steele’s Udemy course, **The Linux Command Line Bootcamp: Beginner to Power User**, for providing both the exercise and the knowledge needed to complete it.
<br />

## Commands, Options, Operators, & Shell Expansion

### Commands & Options

- `touch` — Creates empty files if they do not already exist or updates the timestamps of existing files.
- `mkdir` — Creates directories.
  - `-p` — Creates any necessary parent directories that do not already exist.
- `mv` — Moves or renames files and directories.
- `ls` — Lists directory contents.
  - `-1` — Displays one directory entry per line.
  - `-R` — Recursively lists directories and their contents.
- `wc` — Counts lines, words, and bytes.
  - `-l` — Displays the line count.
- `date` — Displays the current date and time.
  - `+"%m-%d-%y"` — Displays the current date in month-day-year format.
    - `%m` — Two-digit month.
    - `%d` — Two-digit day of the month.
    - `%y` — Two-digit year.

### Shell Operators

- `|` — Passes the standard output (stdout) of one command to the standard input (stdin) of the next command, forming a pipeline.
- `&&` — Executes the next command only if the preceding command completes successfully.

### Shell Expansion

#### Brace Expansion

- `{a,b,c}` — Generates multiple strings using a comma-separated list of values.
- `{1..30}` — Generates a numerical sequence from 1 through 30.
- Multiple brace expansions can be combined to generate every combination of the specified values.

#### Wildcard Expansion (Globbing)

- `*` — Matches zero or more characters.
- `?` — Matches exactly one character.
- Wildcards can be combined with other characters to match specific filename patterns.

#### Command Substitution

- `$(command)` — Executes the specified command and substitutes its standard output in place of the expression.

## The Exercise

### Part 1

1. Create the following 60 files **using a single command** with the power of expansion!
    
    ```bash
    morning-day-1
    morning-day-2
    ...
    morning-day-30
    
    afternoon-day-1
    afternoon-day-2
    ... 
    afternoon-day-30
    ```
    
2. For this next bit, you'll need to use the following command: `date +"%m-%d-%y"`. This command will print out the current date using the format *month-day-year*, like **09-19-21**. Use this command to create a new file with the name ***todos-DATE.txt***, where DATE is the output of the above date command.  For example, if we ran the command on September 19th, 2021, the resulting file would be named `todos-09-19-21.txt`.

### Part 2

Using the files created in the previous section...
- List out all the files that end with the number `9`
- List out all the filenames where the second-to-last character is `1`
- List out all the files that start with `afternoon` and then end with the number `7`
- Make a new folder called `Mornings`, and move all the files that start with `morning` inside of it.

### Part 3

1. Using a SINGLE command (with expansion), create the following folder structure.

```bash
Year/
	Winter/
		Yard/
		House/
	Spring/
		Yard/
		House/
	Summer/
		Yard/
		House/
	Fall/
		Yard/
		House/
```

2. Finally, in each of the `Yard/` and `House/` directories, create a `todos.txt` file and a `done.txt` file. Do this with a single line, without changing directories! Use expansion! The resulting folder/file structure should look like this:

```bash
Year/
	Winter/
		Yard/
			todos.txt
			done.txt
		House/
			todos.txt
			done.txt
	Spring/
		Yard/
			todos.txt
			done.txt
		House/
			todos.txt
			done.txt
	Summer/
		Yard/
			todos.txt
			done.txt
		House/
			todos.txt
			done.txt
	Fall/
		Yard/
			todos.txt
			done.txt
		House/
			todos.txt
			done.txt
```

## What I Did

### Part 1

**1. Create the 60 files shown above in the "The Exercise" section **using a single command** with the power of expansion!**
<p>
<img src="https://i.imgur.com/OGzKd0H.png" height="100%" width="100%"/>
</p>

I used `touch {morning,afternoon}-day-{1..30}` to create all 60 files using a single command. The first brace expansion, `{morning,afternoon}`, generated the two filename prefixes, while the second, `{1..30}`, generated the numerical sequence from 1 through 30 for each prefix.

I then used `ls` to visually inspect the filenames, followed by `ls -1 | wc -l` to confirm that all 60 files had been successfully created. This also allowed me to apply the piping skills I learned in my previous exercise.

<br />
<br />


**2. For this next bit, you'll need to use the following command: `date +"%m-%d-%y"`. This command will print out the current date using the format *month-day-year*, like 09-19-21. Use this command to create a new file with the name *todos-DATE.txt*, where DATE is the output of the above date command.  For example, if we ran the command on September 19th, 2021, the resulting file would be named `todos-09-19-21.txt`.**
<p>
<img src="https://i.imgur.com/hlEX3xd.png" height="100%" width="100%"/>
</p>

I used `touch todos-$(date +"%m-%d-%y").txt` to create a new file with the current date incorporated into its filename. The command substitution syntax, `$()`, executes the `date` command and substitutes its output directly into the filename, eliminating the need to manually enter the date each time.

I then used `ls t*` with the wildcard character (`*`) to list entries beginning with the letter `t` and confirm that the file, `todos-12-05-26.txt`, had been successfully created.

<br />
<br />


### Part 2

**1. Using the files created in the previous section, 1) list out all the files that end with the number `9`, 2) list out all the filenames where the second-to-last character is `1`, 3) list out all the files that start with `afternoon` and then end with the number `7`, and 4) make a new folder called `Mornings`, and move all the files that start with `morning` inside of it.**
<p>
<img src="https://i.imgur.com/MWFCTUQ.png" height="100%" width="100%"/>
</p>

I used globbing (wildcard expansion) to list files that matched specific filename patterns:
- `ls *9` — Listed all files ending with the number `9`.
- `ls *1?` — Listed all files where the second-to-last character was `1`. The `*` wildcard matches zero or more characters, while `?` matches exactly one character.
- `ls afternoon*7` — Listed all files beginning with `afternoon` and ending with the number `7`.

I then used `mkdir -p Mornings && mv morning* Mornings` to create the `Mornings` directory and move all files beginning with `morning` into it. By using `&&`, I ensured that the `mv` command would only execute if the `mkdir` command completed successfully.

Finally, I used `ls Mornings/` to verify that all 30 morning files were present in the new directory. This allowed me to build on my previous knowledge of conditional command execution while incorporating wildcard expansion to work with multiple files efficiently.

<br />
<br />


### Part 3

**1. Using a SINGLE command (with expansion), create the above folder structure shown in the "The Exercise" section.**
<p>
<img src="https://i.imgur.com/3wIUJAw.png" height="100%" width="100%"/>
</p>

I used `mkdir -p Year/{Winter/,Spring/,Summer/,Fall/}{Yard/,House/}` to create the entire directory structure using a single command. The first brace expansion generated the four seasonal directories, while the second generated the `Yard` and `House` subdirectories within each season. The `-p` option allowed me to create all necessary parent directories without having to create them individually.

I then used `ls` to confirm that the `Year` directory had been created, followed by `ls -R Year/` to recursively list its contents and verify that the entire directory structure matched the exercise requirements.

<br />
<br />

**2. Finally, in each of the `Yard/` and `House/` directories, create a `todos.txt` file and a `done.txt` file. Do this with a single line, without changing directories! Use expansion!**
<p>
<img src="https://i.imgur.com/rkyj1Oy.png" height="100%" width="100%"/>
</p>

I used `touch Year/{Winter,Spring,Summer,Fall}/{Yard,House}/{todos,done}.txt` to create all 16 files using a single command without changing directories. The three brace expansions generated every combination of seasonal directories, `Yard` and `House` subdirectories, and filenames, allowing me to specify the `.txt` extension only once.

I then used `ls -R` with relative paths to recursively list the contents of each seasonal directory individually and verify that both `todos.txt` and `done.txt` were successfully created in every `Yard` and `House` subdirectory.

<br />
<br />

✨ I really enjoyed seeing how much can be accomplished with shell expansion using just a single command. It was also fun revisiting brace expansion, which I had previously explored on my own, and building on that knowledge with wildcard expansion and command substitution. I'm excited to discover more efficient ways to work in the Linux terminal, especially as I work toward learning automation.
