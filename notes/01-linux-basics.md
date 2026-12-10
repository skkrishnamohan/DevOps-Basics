# Linux basics

Almost every DevOps tool I will meet runs on Linux. Docker was born on Linux. Kubernetes documentation assumes Linux. Ansible can manage Windows, and I will meet that later, but the machine I practice on is Linux. So I learned the shell before I learned any tool.

## Which shell am I in?

A shell is the program that reads what I type and runs it. There are several:

- Bourne shell (`sh`)
- C shell (`csh` or `tcsh`)
- Z shell (`zsh`)
- Bourne Again shell (`bash`)

On the lab machines in this material, bash is the one I get. I confirm it with:

```bash
echo $SHELL
```

I expect something like `/bin/bash`. `$SHELL` is a variable the system already filled in. `echo` prints it.

## The six commands I use every minute

| I want to… | I type | What I see |
| --- | --- | --- |
| Print text | `echo Hi` | `Hi` |
| List files and folders | `ls` | names such as `File.txt`, `my_dir1` |
| Go into a folder | `cd my_dir1` | the prompt changes; `ls` now shows that folder |
| See where I am | `pwd` | `/home/my_dir1` |
| Make a folder | `mkdir new_directory` | a new empty folder |
| Run two commands together | `cd new_directory; mkdir www; pwd` | I move, I create `www`, then I print the new path |

`pwd` means “present working directory.” The path `/home/my_dir1/new_directory` is the full address of the folder, starting from `/`, the root of the filesystem.

A semicolon runs the next command even if the previous one failed. I use it when I want a short sequence on one line.

## Folders

Copy a folder, including everything inside it. The `-r` means recursive, “go down into it”:

```bash
cp -r my_dir1 /tmp/my_dir1
```

Remove that copy:

```bash
rm -r /tmp/my_dir1
```

I am careful with `rm -r`. It deletes the folder and everything inside, and Linux does not put it in a recycle bin.

Making a deep path one folder at a time works:

```bash
mkdir /tmp/asia
mkdir /tmp/asia/india
mkdir /tmp/asia/india/bangalore
```

`-p` creates the missing parents for me, so this one line is enough:

```bash
mkdir -p /tmp/asia/india/bangalore
```

## Files

Create an empty file:

```bash
touch new_file.txt
```

Write into a file from the keyboard. `cat > file` means “send what I type into this file”:

```bash
cat > new_file.txt
```

I type the text, then I press `Ctrl+D` on its own line. That tells `cat` I am done. `>` replaces the file. If the file already had text, that text is gone.

Read it back:

```bash
cat new_file.txt
```

Copy it:

```bash
cp new_file.txt copy_file.txt
```

Rename it. `mv` is “move.” Moving inside the same folder is a rename:

```bash
mv new_file.txt sample_file.txt
```

Delete it:

```bash
rm sample_file.txt
```

`rm` on a file does not ask me twice. I read the name before I press Enter.

## Who am I, and who may I become?

Every command runs as a user. I check the current one:

```bash
whoami
id
```

`id` prints the user id, the group id, and the groups I belong to, for example `uid=1001(matthew)`.

Switch to another account on this machine:

```bash
su aparna
```

`su` asks for that user’s password. From my laptop I usually connect straight in as that user:

```bash
ssh aparna@192.168.1.2
```

`ssh` is a secure remote shell. The part before `@` is the user. The part after `@` is the machine’s IP address. SSH only works if the SSH service is running on the far side and the network path exists. I cover both in the lab and networking notes.

## root and sudo

`root` is the administrator. Some directories, like `/root`, belong to root. As a normal user:

```bash
ls /root
```

I get `Permission denied`. That is correct. The file is there. I am not allowed to see it.

`sudo` runs one command as root, if my user is listed in `/etc/sudoers`:

```bash
sudo ls /root
```

It asks for **my** password, then runs `ls` with root’s power. I use `sudo` for installs, services, and anything under `/etc`. I do not live as root all day. A typo as root can delete the system.

## Download a file

Two tools do the same job. I pick whichever is installed.

`curl`, and `-O` saves the file using the name from the URL:

```bash
curl http://www.some-site.com/some-file.txt -O
```

`wget`, and `-O` lets me choose the local name:

```bash
wget http://www.some-site.com/some-file.txt -O some-file.txt
```

If a download fails, I check three things: the URL, whether this machine has a route to the internet, and whether the tool itself is installed.

## Which Linux is this?

Package commands differ between families. CentOS and Red Hat use `yum` or `dnf`. Debian and Ubuntu use `apt`. I look before I guess:

```bash
ls /etc/*release*
cat /etc/*release*
```

On a CentOS machine I see files like `/etc/centos-release` and `/etc/os-release`, and text such as `CentOS Linux release 7` and `ID="centos"`. The labs in this material are CentOS-style, so the install commands I write use `yum`.

## The vi editor

I cannot always copy a file from my laptop. On the server I edit in place. `vi` (and `vim`, which feels the same) is on almost every Linux system.

Open a file:

```bash
vi index.html
```

vi has two modes, and this is the part that confused me:

- **Command mode** is where keys are orders (`x` deletes, `dd` deletes a line).
- **Insert mode** is where keys are text.

I start in command mode. I press `i` to insert text. I press `Esc` to go back to command mode. If letters start deleting my file, I am in command mode and I meant to type. I press `i` again.

### Moving, deleting, copying

These keys work in command mode:

| Key | What it does |
| --- | --- |
| `h` `j` `k` `l` | left, down, up, right |
| `x` | delete the character under the cursor |
| `dd` | delete the whole line |
| `yy` | copy (yank) the line |
| `p` | paste below the cursor |
| `Ctrl+u` | scroll up |
| `Ctrl+d` | scroll down |

### Saving and leaving

I press `:` to open the command line at the bottom:

| I type | What happens |
| --- | --- |
| `:w` | save |
| `:w filename` | save a copy under a new name |
| `:q` | quit, if I have not changed anything since the last save |
| `:wq` | save and quit |

If vi refuses to quit because I changed the file and I really want to throw the changes away, `:q!` forces the quit. I only use that when I mean it.

### Find a word

In command mode, `/of` searches for `of`. `n` jumps to the next match.

## A small practice I repeat

```bash
pwd
mkdir -p ~/practice/notes
cd ~/practice/notes
echo "hello from linux" > hello.txt
cat hello.txt
cp hello.txt hello-copy.txt
mv hello-copy.txt renamed.txt
ls
rm renamed.txt
```

`~` is short for my home directory. After this, `hello.txt` is the only file left, and I know copy, rename, and delete did what I think they did.

## What I check when the shell fights me

- `pwd` before any `rm` or `mv`.
- `whoami` if I get `Permission denied`. Then I decide whether `sudo` is appropriate.
- `cat /etc/*release*` before I follow an install guide written for a different Linux.
- `Esc`, then `:q!`, if vi trapped me and I do not want to save.
