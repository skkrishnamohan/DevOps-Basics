# Packages and services

Installing software by hand means downloading one file and hoping its libraries are already there. They usually are not. A package manager installs the program and the pieces it depends on. A service manager keeps that program running after I close the terminal.

The labs I am following are CentOS-style, so I learn RPM, YUM, and systemd.

## RPM is one package file

An `.rpm` file is a single package. RPM can install it, remove it, and tell me if it is there:

```bash
rpm -i telnet.rpm
rpm -e telnet
rpm -q telnet
```

`-i` installs, `-e` erases, `-q` queries. RPM does not go and fetch dependencies for me. If the package needs five libraries, I have to know that and install them too. That is why I almost never start with `rpm -i` for a real application.

## YUM installs the program and its dependencies

YUM sits on top of RPM. When I ask for Ansible, YUM also pulls in what Ansible needs, such as Python, PyYAML, and sshpass:

```bash
yum install ansible
```

YUM knows where to download from because of repository files in `/etc/yum.repos.d/`. I list the repos the machine trusts:

```bash
yum repolist
ls /etc/yum.repos.d/
```

A repo file has a name and a `baseurl`. A short example of the shape, from the CentOS extras repo:

```ini
[extras]
name=CentOS-$releasever - Extras
baseurl=http://mirror.centos.org/centos/$releasever/extras/$basearch/
```

`$releasever` and `$basearch` are filled in for me (for example `7` and `x86_64`). Extra products such as MySQL or MongoDB show up here only after I add their repo file. If `yum install` says the package does not exist, the repo is missing or disabled. I check `yum repolist` before I assume the package name is wrong.

Useful everyday commands:

```bash
yum list ansible
yum --showduplicates list ansible
yum install ansible-2.4.2.0
yum remove ansible
```

`yum list` tells me whether it is installed and which version. `--showduplicates` shows older versions still in the repos, so I can pin a version when a lab asks for one. `yum remove` uninstalls it.

I need root for these, so in practice I type `sudo yum install ...`.

## A service is a program the OS supervises

If I start a web app in my terminal, it dies when I log out. A service keeps running in the background, starts at boot if I ask it to, and restarts if I configure that.

On modern Linux, systemd does this job. The older `service` command still works and usually forwards to systemd:

```bash
service httpd start
systemctl start httpd
```

Both start the Apache HTTP server. I prefer `systemctl` because it is the one I will see in unit files and in status output.

| I want to… | Command |
| --- | --- |
| Start now | `systemctl start httpd` |
| Stop now | `systemctl stop httpd` |
| See if it is running | `systemctl status httpd` |
| Start automatically at boot | `systemctl enable httpd` |
| Stop starting at boot | `systemctl disable httpd` |

`enable` does not start it this minute. `start` does not enable it for the next reboot. After a fresh install I usually do both: `start`, then `enable`, then `status`.

`status` is the first place I look. A healthy service says `active (running)` and shows a main PID (the process id). A failed service says `failed` and prints the last log lines.

## My own app can be a service

Suppose my app is a small Python program:

```bash
/usr/bin/python3 /opt/code/my_app.py
```

While it runs, it listens on `http://127.0.0.1:5000/` and answers `Hello, World!`. I do not want to keep a terminal open for it. I describe it to systemd in a unit file.

I create `/etc/systemd/system/my_app.service`:

```ini
[Unit]
Description=My python web application

[Service]
ExecStart=/usr/bin/python3 /opt/code/my_app.py
Restart=always

[Install]
WantedBy=multi-user.target
```

What each part means, in my own words:

- `[Unit]` is the label. `Description` is the sentence `status` shows me.
- `ExecStart` is the exact command systemd runs. I use full paths, because a service does not have my shell’s shortcuts.
- `Restart=always` means “if it exits, start it again.”
- `WantedBy=multi-user.target` means “bring this up when the machine reaches normal multi-user boot.” `systemctl enable` uses this section.

Optional hooks I sometimes see, and now I know what they are:

- `ExecStartPre` runs a command before the app, such as a database setup script.
- `ExecStartPost` runs a command after the app has been started, such as a status mail.

After I write or edit a unit file, systemd does not notice until I reload:

```bash
systemctl daemon-reload
systemctl start my_app
systemctl status my_app
curl http://localhost:5000
```

`curl` is my quick test. If status is running and curl prints `Hello, World!`, the service is doing its job.

A real unit, such as Docker’s, has more lines: it waits for the network, it depends on another service (`containerd`), it limits file handles, and it restarts. I do not memorise that file. I recognise the same three sections: Unit, Service, Install.

## The order I follow every install

1. `cat /etc/*release*` so I know which package manager I am talking to.
2. `sudo yum install <name>`
3. `systemctl start <name>` and `systemctl enable <name>`
4. `systemctl status <name>`
5. The application’s own check, usually `curl` or a version command.

If step 2 fails, I read the missing-dependency line and check `yum repolist`. If step 4 says running but I still cannot connect, the problem has moved to networking or to the address and port. Those notes come next.
