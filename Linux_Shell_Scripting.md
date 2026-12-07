# Linux & Shell Scripting Interview Questions

969 unique questions (duplicates across source PDFs removed).

---

## 1. What is a zombie process and how do you handle it?

```text
A zombie is a process that has completed execution but still has an entry in the process table because its parent
  hasn't read its exit status. It doesn't consume resources itself; you fix it by getting the parent process to call
  wait(), or by killing the parent if it's misbehaving.

2. Git & Version Control
```

<sub>Source: 100devopsinterview</sub>

## 2. How do you handle a disagreement with a developer about a deployment process?

```text
Focus on the shared goal (reliable, fast delivery) rather than the disagreement itself, back your position with
data (deployment failure rates, incident history) rather than opinion, and be open to their constraints — a good
process has to work for both dev velocity and operational stability.
```

<sub>Source: 100devopsinterview</sub>

## 3. What's the difference between a process and a thread?

```text
A process is an independent execution unit with its own memory space; threads are lightweight units within a
process that share the same memory space but have their own stack. Threads are cheaper to create and
communicate faster, but a crash in one can affect the whole process.
```

<sub>Source: 100devopsinterview</sub>

## 4. Explain the Linux boot process.

```text
BIOS/UEFI POST → bootloader (GRUB) loads the kernel → kernel initializes hardware and mounts root
filesystem → kernel starts init/systemd (PID 1) → systemd starts targets/services in dependency order → login
prompt or display manager loads.
```

<sub>Source: 100devopsinterview</sub>

## 5. How do you check which process is using a specific port?

```text
Use `sudo lsof -i :PORT` or `sudo netstat -tulpn | grep PORT` or the modern equivalent `sudo ss -tulpn | grep
PORT`. This shows the PID and process name bound to that port, useful for resolving 'address already in use'
errors.
```

<sub>Source: 100devopsinterview</sub>

## 6. What are file permissions 755 and 644 used for?

```text
755 (rwxr-xr-x) is typical for executables/scripts and directories — owner has full access, group and others can
read/execute. 644 (rw-r--r--) is typical for regular files — owner can read/write, others can only read.
```

<sub>Source: 100devopsinterview</sub>

## 7. How do you find and kill a process consuming high CPU?

```text
Use `top` or `htop` to identify the PID by CPU%, then `kill -15 PID` for a graceful shutdown or `kill -9 PID` to
force kill. `ps aux --sort=-%cpu | head` is a quick one-liner to list top consumers.
```

<sub>Source: 100devopsinterview</sub>

## 8. Website is down, server SSH works. What steps do you follow?

```text
A (triage checklist):

   systemctl status nginx
   ss -lntp | grep -E ':80|:443'

   curl -I http://localhost
   journalctl -u nginx -n 100 --no-pager

242) DNS resolves but connection fails

Q: DNS resolves but connection refused.
   nslookup example.com
   curl -v https://example.com
   ss -tulpn

243) CI deploy succeeded but app not updated

Q: Deploy job success but old version running.
A: Possible caching, wrong tag, rollout not triggered.

   kubectl rollout status deploy/<name>
   kubectl describe deploy/<name>
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 9. Disk 100% full. What do you do first?

```text
df -h
   sudo du -sh /* 2>/dev/null | sort -hr | head
   sudo journalctl --vacuum-time=7d

Quick Interview Answer Framework (Use This!)

When answering any DevOps question, structure it like this:
✅ 1) What is it? (definition) ✅ 2) Why do we use it? (purpose) ✅ 3) How does it work? (flow) ✅ 4) How
do you troubleshoot? (commands + steps) ✅ **5) Production best practices
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 10. How do you check disk usage and identify the largest directories?

```text
A (steps + commands):

   df -h
   sudo du -sh /* 2>/dev/null | sort -hr | head -10
   sudo du -sh /var/* 2>/dev/null | sort -hr | head

Follow-up: How do you find large files over 1GB?

   sudo find / -type f -size +1G 2>/dev/null -exec ls -lh {} \; | sort -k5 -hr |
   head
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 11. What does Linux load average mean?

```text
Load average represents processes running or waiting (especially I/O wait). High load doesn’t always
mean CPU is high.
Commands:

   uptime
   top
   vmstat 1 5
Follow-up: How do you detect I/O wait bottleneck?

   iostat -xz 1 5
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 12. How do you find which processes consume CPU?

```text
A (commands):

   top
   ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head
Follow-up: How do you stop it gracefully?

   kill -TERM <PID>
   kill -KILL <PID>
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 13. What is swap and how do you check swap usage?

```text
Swap is disk-based memory. Some swap is okay, but heavy swapping causes slowness.
Commands:

   swapon --show
   free -h
   vmstat 1 5
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 14. How do you debug “Permission denied”?

```text
Check file ownership, permissions, and SELinux.
Commands:

   ls -l /path/to/file
   namei -l /path/to/file
   getenforce
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 15. Builds fail due to workspace full. Fix?

```text
sudo du -sh /var/lib/jenkins/workspace/* | sort -hr | head
   sudo rm -rf /var/lib/jenkins/workspace/<job>
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 16. How do you check logs when a service fails?

```text
A (commands):

   sudo journalctl -u <service> -n 200 --no-pager
   sudo systemctl status <service>
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 17. What does chmod 755 mean?

```text
Owner: rwx (7), Group: r-x (5), Others: r-x (5)

Section B — Git & Version Control (46–75)
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 18. How do you find high memory usage processes?

```text
A (commands):

   free -h
   ps -eo pid,comm,%mem,rss --sort=-%mem | head
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 19. How do you find which process is listening on a port?

```text
A (commands):

   sudo ss -lntp | grep :8080
   sudo lsof -i :8080
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 20. How do you identify Linux distribution and kernel?

```text
A (commands):

   cat /etc/os-release
   uname -a
   uname -r
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 21. Shell Script - Service Monitoring

```text
#!/bin/bash
SERVICE="nginx"

if systemctl is-active --quiet $SERVICE
then

       echo "$SERVICE is running"
else

       echo "$SERVICE is down. Restarting..."
       systemctl restart $SERVICE
fi
```

<sub>Source: 2/DevOps Interview Scripts</sub>

## 22. What is permission boundary?

```text
A permission boundary restricts the maximum permissions an IAM user or role can have. Even if a
user is granted additional permissions, they cannot exceed the boundary limits. Used in large
organizations to prevent privilege escalation.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 23. How does DevOps improve the software development process?

```text
DevOps improves the software development process by fostering
         collaboration between development and operations teams, automating
         workflows, ensuring continuous integration and delivery, and enhancing
         monitoring and feedback loops, which leads to faster and more reliable
         software releases.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 24. A cron job that's supposed to run nightly silently stopped running. How do you debug it?

```text
Check '/var/log/syslog' or 'journalctl -u cron' for execution and errors, confirm the crontab
entry still exists and the PATH/environment variables available in cron differ from an
interactive shell (a very common silent failure cause), and verify the script has execute
permissions.
```

<sub>Source: 50 real time production</sub>

## 25. How do you find which process is consuming all the memory on a production Linux server?

```text
'ps aux --sort=-%mem | head' or 'top' sorted by memory quickly shows the top
consumers; cross-reference with 'free -h' for overall usage and check for memory leaks
over time using monitoring history rather than a single snapshot.
```

<sub>Source: 50 real time production</sub>

## 26. A production server suddenly has 100% CPU usage. How do you diagnose it live without taking the service down?

```text
Use 'top'/'htop' to identify the offending process, then 'strace -p ' or 'perf top' to see what
it's actually doing, and check application logs for the same time window for a runaway
loop, retry storm, or a sudden traffic spike.
```

<sub>Source: 50 real time production</sub>

## 27. Text Processing Utilities

```text
• grep – Search for patterns within files o grep 'pattern' file.txt – Search for a pattern in a file o grep -r 'pattern' /dir/ – Recursively search for a pattern
Page | 8

• sed – Stream editor for filtering and transforming text o sed 's/old/new/g' file.txt – Replace old with new globally
• awk – A powerful text processing language o awk '{print $1}' file.txt – Print the first column of each line in a file
• cut – Remove sections from each line of a file o cut -d ':' -f 1 /etc/passwd – Print the first field of each line, delimited by ":"
• sort – Sort lines of text files o sort file.txt – Sort file content in ascending order
• uniq – Report or omit repeated lines in a file o sort file.txt | uniq – Sort and remove duplicate lines
• tee – Read from standard input and write to standard output and files o echo "text" | tee file.txt – Write to file and show output on screen
• tr – Translate or delete characters o echo "hello" | tr 'a-z' 'A-Z' – Convert lowercase to uppercase
• paste – Merge lines of files o paste file1.txt file2.txt – Combine lines of file1 and file2 side by side
• wc – Word, line, character, and byte count o wc -l file.txt – Count lines in a file o wc -w file.txt – Count words in a file
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux command </sub>

## 28. Package Management (Depends on Distribution)

```text
Debian-based (e.g., Ubuntu)

• apt-get – APT package handling utility o apt-get install <package> – Install a package o apt-get update – Update package list o apt-get upgrade – Upgrade installed packages o apt-get remove <package> – Remove a package
• apt-cache – Query APT cache o apt-cache search <package> – Search for a package o apt-cache show <package> – Show package details

Red Hat-based (e.g., CentOS, Fedora)

Page | 4

• yum – Package manager for RPM-based systems o yum install <package> – Install a package o yum update – Update installed packages o yum remove <package> – Remove a package
• dnf – Next-generation package manager (Fedora, CentOS 8+) o dnf install <package> – Install a package o dnf update – Update installed packages o dnf remove <package> – Remove a package
General Commands
• rpm – RPM package manager o rpm -i <package.rpm> – Install an RPM package o rpm -e <package> – Remove an RPM package
• dpkg – Debian package manager o dpkg -i <package.deb> – Install a Debian package o dpkg -r <package> – Remove a Debian package
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux command </sub>

## 29. System Diagnostics and Troubleshooting

```text
• dmesg – Print the kernel ring buffer messages (system boot and hardware-related messages)
• journalctl – Query and view logs from systemd’s journal • strace – Trace system calls and signals
o strace <command> – Trace a command’s system calls • lsof – List open files (useful for debugging)
o lsof <file> – Show processes using a specific file • vmstat – Report virtual memory statistics • iostat – Report CPU and I/O statistics • mpstat – Report CPU usage statistics • pidstat – Report statistics by process • free – Display memory usage • uptime – How long the system has been running • watch – Execute a program periodically, showing output
o watch -n 1 free – Watch memory usage every second • lshw – List hardware configuration • htop – Interactive process viewer (better than top) • netstat – Network statistics (deprecated in favor of ss) • ss – Show socket statistics (more efficient than netstat)
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux command </sub>

## 30. File Viewing and Editing

```text
• cat – Concatenate and display file content • tac – Concatenate and display file content in reverse • more – View file content interactively (page by page) • less – View file content interactively (scrollable) • head – Output the first part of a file • tail – Output the last part of a file • nano – Text editor (terminal-based) • vim / vi – Advanced text editors • emacs – Text editor • grep – Search text using patterns • sed – Stream editor for filtering and transforming text • awk – Pattern scanning and processing language • cut – Remove sections from each line of files • sort – Sort lines of text files

Page | 1

• uniq – Report or omit repeated lines
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux Cheat Sheet; linux/Linux command </sub>

## 31. System Services and Daemon Management

```text
• systemctl – Control the systemd system and service manager o systemctl start <service> – Start a service o systemctl stop <service> – Stop a service o systemctl restart <service> – Restart a service o systemctl enable <service> – Enable a service to start on boot o systemctl disable <service> – Disable a service from starting on boot o systemctl status <service> – Check service status
• service – Older service management command (used in nonsystemd systems) o service <service> start – Start a service o service <service> stop – Stop a service o service <service> restart – Restart a service o service <service> status – Check service status
Page | 5
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux command </sub>

## 32. Archiving and Compression

```text
• tar – Archive files o tar -czf archive.tar.gz /path/to/directory – Compress files using gzip o tar -xzf archive.tar.gz – Extract gzipped tarball o tar -cf archive.tar /path/to/directory – Create a tarball o tar -xf archive.tar – Extract tarball
• zip – Package and compress files into a ZIP archive • unzip – Extract files from a ZIP archive • gzip – Compress files using the gzip algorithm • gunzip – Decompress files compressed with gzip • bzip2 – Compress files using the bzip2 algorithm • bunzip2 – Decompress files compressed with bzip2 • xz – Compress files using the xz algorithm • unxz – Decompress files compressed with xz
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux Cheat Sheet; linux/Linux command </sub>

## 33. Filesystem Permissions and Security

```text
• chmod – Change file permissions o chmod 755 file.txt – Give read, write, and execute permissions to owner, and read-execute permissions to others
• chown – Change file owner and group o chown user:group file.txt – Change owner and group of a file
• chgrp – Change group ownership of a file o chgrp group file.txt – Change the group of a file
• umask – Set default permissions for new files o umask 022 – Set default permissions for newly created files to 755
• setfacl – Set access control lists (ACL) for file permissions • getfacl – Get access control lists (ACL) for file permissions
Page | 10
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux command </sub>

## 34. File and Directory Management

```text
• ls – List directory contents • cd – Change directory • pwd – Print working directory • cp – Copy files and directories • mv – Move or rename files and directories • rm – Remove files or directories • mkdir – Make directories • rmdir – Remove empty directories • touch – Change file timestamps or create empty files • find – Search for files in a directory hierarchy • locate – Find files by name • tree – Display directories in a tree-like format • chmod – Change file permissions • chown – Change file owner and group • chgrp – Change group ownership • stat – Display file or file system status
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux command </sub>

## 35. File Permissions and Security

```text
• chmod – Change file permissions • chown – Change file owner and group • chgrp – Change the group ownership of a file • umask – Set default permissions for new files • setfacl – Set file access control lists (ACL) • getfacl – Get file access control lists (ACL) • sudo – Execute a command as another user (usually root) • visudo – Edit the sudoers file safely • passwd – Change a user’s password • sudoers – Manage sudo access for users • gpasswd – Administer group password • ss – Display socket statistics (for secure network connections)
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux command </sub>

## 36. User and Group Management

```text
• useradd – Add a user to the system • usermod – Modify a user account • userdel – Delete a user account • groupadd – Add a group to the system • groupdel – Delete a group • passwd – Change user password • chage – Change user password expiry information • whoami – Print the current logged-in user • who – Show who is logged in • w – Show who is logged in and what they’re doing • id – Display user and group information • groups – Show user’s groups
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux command </sub>

## 37. File System Mounting and Management

```text
• mount – Mount a file system o mount /dev/sda1 /mnt – Mount partition to a directory
• umount – Unmount a file system o umount /mnt – Unmount the file system mounted at /mnt
• fstab – File system table (configuration file for mounting file systems) o /etc/fstab – View and configure persistent mount points
• blkid – Display block device attributes • fsck – Check and repair a file system
o fsck /dev/sda1 – Check and repair /dev/sda1
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux command </sub>

## 38. System Information and Monitoring

```text
• uname – Print system information • hostname – Show or set the system’s hostname • uptime – How long the system has been running • dmesg – Boot and system messages • free – Display memory usage • top – Display Linux tasks • vmstat – Report virtual memory statistics

Page | 3

• lscpu – Display information about the CPU architecture • lsusb – List USB devices • lspci – List PCI devices • lshw – List hardware configuration
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux command </sub>

## 39. System Backup and Restore

```text
• rsync – Remote file and directory synchronization o rsync -avz source/ destination/ – Synchronize files o rsync -avz -e ssh source/ user@remote:/destination/ – Sync over SSH
• cpio – Copy files to and from archives • dd – Low-level copying and backup of entire filesystems
Page | 6

o dd if=/dev/sda of=/path/to/backup.img – Backup a disk/partition
o dd if=/path/to/backup.img of=/dev/sda – Restore a disk/partition
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux command </sub>

## 40. Scheduling Tasks

```text
• cron – Daemon for running scheduled commands o crontab -e – Edit cron jobs for the current user o crontab -l – List the current user’s cron jobs o crontab -r – Remove the current user's cron jobs
• at – Run commands at a specified time o at 09:00 – Schedule a command to run at 09:00 AM
• batch – Run commands when the system load is low • sleep – Delay for a specified time
o sleep 5s – Sleep for 5 seconds
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux command </sub>

## 41. System Shutdown and Reboot

```text
• shutdown – Shut down the system o shutdown -h now – Immediately shut down o shutdown -r now – Reboot the system o shutdown -h +10 – Shut down after 10 minutes
• reboot – Reboot the system • halt – Halt the system immediately (equivalent to turning off
power) • poweroff – Power off the system
Page | 9

• init – Change the runlevel (old-style system manager) o init 0 – Shutdown o init 6 – Reboot
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux command </sub>

## 42. Can you diﬀerentiate between continuous testing and automation testing?

```text
The diﬀerence between continuous testing and automation testing is given below:

         Continuous Testing      Automation Testing

         This is the process of  This is a process that replaces
         executing all the       manual testing by helping the
         automated test cases    developers create test cases that
         and is done as part of  can be run multiple times without
         the delivery process.   manual intervention.

         This process focuses    This process helps the developer to
         on the business risks   know whether the features they
         associated with         have developed are bug-free or not
         releasing so ware as    by having set of pass/fail points as a
         early as possible.      reference.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 43. What is the use of SSH?

```text
SSH stands for Secure Shell and is an administrative protocol that lets users have
access and control the remote servers over the Internet to work using the command
line.

SSH is a secured encrypted version of the previously known Telnet which was
unencrypted and not secure. This ensured that the communication with the remote
server occurs in an encrypted form.

SSH also has a mechanism for remote user authentication, input communication
between the client and the host, and sending the output back to the client.
```

<sub>Source: Important DevOps Interview Questions; linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 44. What is the concept behind sudo in Linux OS?

```text
Sudo stands for ‘superuser do’ where the superuser is the root user of Linux. It is a
program for Linux/Unix-based systems that gives provision to allow the users with
superuser roles to use certain system commands at their root level.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 45. Zombie Processes in Containers

```text
• Why it happens: Orphaned processes not cleaned up.
• How to fix: Use proper init process (tini), monitor processes, fix app termination logic.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 46. What is the difference between grep and sed, and when should each be used?

```text
• grep (“global regular expression print”) searches and filters — it scans input and
         prints the lines that match a pattern (or, with flags, counts matches, shows context
         lines, or inverts the match). It does not modify content.
            – Example: grep -i "error" app.log — find lines mentioning “error”.
            – Example: kubectl get pods -A | grep CrashLoopBackOff — filter for
                  failing pods.

   • sed (“stream editor”) transforms text — it can substitute, delete, insert, or otherwise
         rewrite lines as they stream through, and can edit files in place.
            – Example: sed 's/foo/bar/g' file.txt — replace all occurrences of “foo”
                  with “bar”.
            – Example: sed -i 's/image: v1.2/image: v1.3/' deployment.yaml
                  — bump a version string in a manifest in place.

Rule of thumb: use grep when you want to find/filter lines; use sed when you want to
change the content of those lines (often the two are piped together: grep to locate, sed to fix).
For anything beyond simple line-based substitution (structured YAML/JSON editing), tools like
yq/jq are safer than sed.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 47. What is xargs in Unix?

```text
We use xargs command to build and execute commands that take input from standard input. It is generally used in chaining of commands.

Xargs breaks the list of arguments into small sub lists that can be handled by a command.

Following is a sample command:

% find /path -type f -print | xargs rm

The above command uses find to get the list of all files in /path directory. Then xargs command passes this list to rm command so that they can be
deleted.

           Want to go higher in your career?

                   Take your career to the next level with these knowledgeable books on the latest technology areas from
                   KnowledgePowerhouse.
                   • Top 50 Amazon AWS Interview Questions
                   • Microservices Interview Questions
                   • Top 50 Cloud Computing Interview Questions
                   • Top 50 Apache Hadoop Interview Questions
                   • Top 50 Apache Hive Interview Questions
                   • Top 50 Java 8 Latest Interview Questions
                   • Top 50 Unix Interview Questions
                   • Top 100 Java Tricky Interview Questions
                   • Top 50 SQL Tricky Interview Questions

Thanks!!!
```

<sub>Source: adavance interview questions; quetions </sub>

## 48. What are the Three Ways of DevOps?

```text
Three Ways of DevOps refers to three basic principles of DevOps culture. These are as follows:

         I. The First Way: Systems Thinking : In this principle we see the DevOps as a flow of work from left to right.
               This is the time taken from Code check in to the feature being released to End customer. In DevOps culture
               we try to identify the bottlenecks in this.

        II. The Second Way: Feedback Loops : Whenever there is an issue in production it is a feedback about the
               whole development and deployment process. We try to make the feedback loop more efficient so that teams
               can get the feedback much faster. It is a way of catching defect much earlier in process than it being reported
               by customer.

       III. The Third Way: Continuous Learning : We make use of first and second way principles to keep on making
               improvements in the overall process. This is the third principle in which over the time we make the process and
               our operations highly efficient, automated and error free by continuously improving them.
```

<sub>Source: adavance interview questions; quetions </sub>

## 49. How will you set the value of Environment variables in Unix?

```text
We can use 'setenv' command to set the value of environment variables.
E.g. % setenv [Name] [value]
% setenv MAX_TIME 10
To print the value of environment variable we can use 'printenv' command.
E.g. % printenv MAX_TIME
If we just use printenv then it lists all the environment variables and their values.
To unset or delete an environment variable we use unsetenv command.
E.g. % unsetenv MAX_TIME
To use an environment variable in a command we use the prefix $ with the name of variable.
What is the special rule about Shell and Environment variable in Bourne Shell?
In Bourne Shell, there is not much difference between Shell variable and Environment variable.
Once we start a Bourne Shell, it gets the value of environment variables and defines a corresponding Shell variable. From that time onwards the
shell only refers to Shell variable. But if a change is made to a Shell variable, then we have to explicitly export it to environment so that other shell
or child processes can use it.
Also for Shell variables we use set and unset commands.
```

<sub>Source: adavance interview questions; quetions </sub>

## 50. What are the main responsibilities of a Unix Shell?

```text
Some of the main responsibilities of a Unix Shell are as follows:

1. Program Execution: A shell is responsible for executing the commands and script files in Unix. User can either interactively enter the commands
in Command Line Interface called terminal or they can run a script file containing a program.

2. Environment Setup: A shell can define the environment for a user. We can set many environment variables in a shell and use the value of these
variables in our program.

3. Interpreter: A shell acts as an interpreter for our scripts. It has a built in programming language that can be used to implement the logic.

4. Pipeline: A shell also can hookup a pipeline of commands. When we run multiple commands separated by | pipe character, the shell takes the
output of a command and passes it to next one in the pipeline.

5. I/O Redirection: Shell is also responsible for taking input from command line interface (CLI) and sending the output back to CLI. We use >, <,
>> characters for this purpose.
```

<sub>Source: adavance interview questions; quetions </sub>

## 51. What are the networking commands in Unix that you have used?

```text
Some of the popular networking commands in Unix that we use are as follows:

         I. ping : We use this command to test the reachability of a host on an Internet Protocol (IP) network.
        II. telnet : This is another useful command to access another machine on the network. This is command uses Telnet protocol.
       III. tracert : This is short for Traceroute. It is a diagnostic command to display the route and transit delays of packets across Internet

              Protocol.
       IV. ftp : We use ftp commands to transfer files over the network. ftp uses File Transfer Protocol.
        V. su : This unix command is used to execute commands with the privileges of another user. It is also known as switch user, substitute

              user.
       VI. ssh : This is a secure command that is preferred over Telnet for connecting to another machine. It creates a secure channel over an

              unsecured network. It uses cryptographic protocol to make the communication secure.
```

<sub>Source: adavance interview questions; quetions </sub>

## 52. What are the main steps taken by a Unix Shell for processing a command?

```text
A Unix Shell takes following main steps to process a command:

         I. Parse : First step is to parse the command or set of commands given in a Command Line Interface (CLI). In this step multiple
              consecutive spaces are replaced by single space. Multiple commands that are delimited by a symbol are divided into multiple
              individual actions.

        II. Variable : In next step Shell identifies the variables mentioned in commands. Generally any word prefixed by $ sign is a variable.
       III. Command Substitution : In this step, Shell executes the commands that are surrounded by back quotes and replaces that section

              with the output from the command.
       IV. Wild Card : Once these steps are done, Shell replaces the Wild card characters like asterisk * with the relevant substitution.
        V. Execute : Finally, Shell executes all the commands and follows the sequence in which Commands are given in CLI.
```

<sub>Source: adavance interview questions; quetions </sub>

## 53. How do you apply DevOps principles to make system Secure?

```text
Security of a system is one of the most important goals for an organization. We use following ways to apply DevOps to
security.

         I. Automated Security Testing : We automate and integrate Security testing techniques for Software
               Penetration testing and Fuzz testing in software development process.

        II. Early Security Checks : We ensure that teams know about the security concerns at the beginning of a
               project, rather than at the end of delivery. It is achieved by conducting Security trainings and knowledge
               sharing sessions.

       III. Standard Process : At DevOps we try to follow standard deployment and development process that has
               already gone through security audits. This helps in minimizing the introduction of any new security loopholes
               due to change in the standard process.
```

<sub>Source: adavance interview questions; quetions </sub>

## 54. What are the File modes in Unix?

```text
In Unix, there are three main permissions for a File.

         I. r = It means a user can read the file
        II. w = It means that a user can write to this file
       III. x = It means the a user can execute a file like a shell script
Further there are three permission sets.

         I. Owner: User who created the file
        II. Group: This applies to user of a group to which owner belongs
       III. Other: This is rest of the users in Unix system

With the combination of these three sets permissions of file in Unix are specified.

E.g. If a file has permissions –rwxr-xr-- , it means that owner has read, write, execute access. Group has read and execute access. Others have
just read access. So the owner or admin has to specifically grant access to Others to execute the file.
```

<sub>Source: adavance interview questions; quetions </sub>

## 55. What is your favorite scripting language for DevOps?

```text
In DevOps, we use different scripting languages for different purposes. There is no single language that can work in all the
scenarios. Some of the popular scripting languages that we use are as follows:

         I. Bash : On Unix based systems we use Bash shell scripting for automating tasks.
        II. Python : For complicated programming and large modules we use Python. We can easily use a wide variety of

               standard libraries with Python.

       III. Groovy : This is a Java based scripting language. We need JVM installed in an environment to use Groovy. It
               is very powerful and it provides very powerful features.

       IV. Perl : This is another language that is very useful for text parsing. We use it in web applications.
```

<sub>Source: adavance interview questions; quetions </sub>

## 56. What is a Sticky bit in Unix?

```text
A Sticky bit is a file/directory permission feature in Unix.

Sometimes when we give write permission to another user then that user can delete the file without the owner knowing about it. To prevent such an
accidental deletion of file we use sticky bit.

When we mark a file/directory with a sticky bit, no user other than owner of file/directory gets the privilege to delete a file/directory.

To set the sticky bit we use following command:
% chmod +t filename
When we do ls for a file or directory, the entries with sticky bit are listed with letter t in the end of permissions.
E.g. % ls –lrt
-rwxrwxrwt 5 abc abc 4096 Jan 1 10:10 abc.txt

To remove the sticky bit we use following command:
% chmod –t filename
```

<sub>Source: adavance interview questions; quetions </sub>

## 57. What is the difference between the –v and –x options in Bash shell scripts?

```text
In a BASH Unix shell we can specify the options –v and –x on top of a script as follows:
#!/bin/bash -x –v

With –x option BASH shell will echo the commands like for, select, case etc. after substituting the arguments and variables. So it will be an
expanded form of the command that shows all the actions of the script. It is very useful for debugging a shell script.
With –v option BASH shell will echo every command before substituting the values of arguments and variables. In –v option Unix will print each
line as it reads.
In –v option, If we run the script, the shell prints the entire file and then executes. If we run the script interactively, it shows each command after
pressing enter.
```

<sub>Source: adavance interview questions; quetions </sub>

## 58. What is Kernel in Unix operating system?

```text
Kernel is the central core component of a Unix operating system (OS).
A Kernel is the main component that can control everything within Unix OS.
It is the first program that is loaded on startup of Unix OS. Once it is loaded it will manage the rest of the startup process.
Kernel manages memory, scheduling as well as communication with peripherals like printers, keyboards etc.
But Kernel does not directly interact with a user. For a new task, Kernel will spawn a shell and user will work in a shell.
Kernel provides many system calls. A software program interacts with Kernel by using system calls.
Kernel has a protected memory area that cannot be overwritten accidentally by any process.
```

<sub>Source: adavance interview questions; linux/inux interview q; quetions </sub>

## 59. What is the significance of 755 in chmod 755 command?

```text
We use chmod command to change the permissions of a file in Unix. In this command we can pass the file permissions in the form of a three-digit
number.

In this number 755, first digit 7 is the permissions given to owner, second digit 5 is the permissions of group and third digit 5 is the permissions of
all others.

Also the numbers 7 and 5 are made from following rules:
4 = read permission
2 = write permission
1 = execute permission

So 7 = 4 + 2 + 1 = Read + Write + Execute permission
5 = 4 + 1 = Read + Execute permission

In out example 755 means, owner has read, write and execute permissions. Group and others have read and execute permissions.
```

<sub>Source: adavance interview questions; quetions </sub>

## 60. How will you customize your environment in Unix?

```text
In Unix, almost all the popular shells provide options to customize the environment by using environment variables. To make these customizations
permanent we can write these to special files that are specific to a user in a shell.
Once we write our customizations to these files, we keep on getting same customization when we open a new shell with same user account.
The special files for storing customization information for different shells at login time are:

         I. C shell: /etc/.login or ~/.cshrc
        II. TC shell: /etc/.login or ~/.tshrc
       III. Korn shell: ~etc/ksh.kshrc
       IV. Bash: ~/.bash_profile
```

<sub>Source: adavance interview questions; quetions </sub>

## 61. What is the difference between a Zombie and Orphan process in Unix?

```text
Zombie is a defunct child process in Unix that still has entry in process table.
Sometimes a child process is terminated in Unix, but the parent process still waits on it.
A Zombie process is different from an Orphan process. An orphan process is a child process whose parent process had died. Once a process is
orphan it is adopted by init process. So effectively it is not an orphan.
Therefore if a process exits without cleaning its child processes, they do not become Zombie. Instead init process adopts these child processes.
Zombie processes are the ones that are not yet adopted by init process.
```

<sub>Source: adavance interview questions; quetions </sub>

## 62. What are the popular commands for user management in Unix?

```text
In Unix we use following commands for User Management:

         I. id : This command gives the active user id with login and groups to which user belongs.
        II. who : This command gives the user that is currently logged on system. It also gives the time of login.
       III. last : This command shows the previous logins to the system in a chronological order.
       IV. adduser : We use this command to add a new user.
        V. groupadd : We use this command to add a new group in the system.
       VI. usermod : We user usermod command to add/remove a user to a group in Unix.
```

<sub>Source: adavance interview questions; quetions </sub>

## 63. What is a Pipeline in Unix?

```text
A Pipeline in Unix is a chain of commands that are connected through a stream in such a way that output of one command becomes input for
another command.

E.g. ls –l | grep “abc” | wc –l

In the above example we have created pipeline of three commands ls, grep and wc.

First ls –l command is executed and gives the list of files in a directory. Then grep command searches for any line with word “abc” in it. Finally wc
–l command counts the number of lines that are returned by grep command.

In general a Pipeline is uni-directional. The data flows from left to right direction.
```

<sub>Source: adavance interview questions; quetions </sub>

## 64. We wrote a shell script in Unix but it is not doing anything. What could be the reason?

```text
After writing a shell script we have to give it execute permission so that it can be run in Unix shell.

We can use chmod command to change the permission of a file in Unix. In general we use chmod +x to give execute permission to users for
executing the shell script.

E.g. chmod +x abc.txt will give execute permission to users for executing the file abc.txt.

With chmod command we can also specify to which user/group the permission should be granted. The options are:

             173. u is the owner user
             174. g is the owner group
             175. o is others
```

<sub>Source: adavance interview questions; quetions </sub>

## 65. What is the difference between absolute path and relative path in Unix file system?

```text
Absolute path is the complete path of a file or directory from the root directory. In general root directory is represented by / symbol. If we are in a
directory and want to know the absolute path, we can use pwd command.

Relative path is the path relative the current location in directory.

E.g. In a directory structure /var/user/kevin/mail if we are in kevin directory then pwd command will give absolute path as /var/user/kevin.

Absolute path of mail folder is /var/user/kevin/mail. For mail folder ./mail is the relative path of mail directory from kevin folder.
```

<sub>Source: adavance interview questions; quetions </sub>

## 66. How will you count the number of lines and words in a file in Unix?

```text
We can use wc (word count) command for counting the number of lines and words in a file. The wc command provides very good options for
collecting statistics of a file. Some of these options are:
l : This option gives line count
m : This option gives character count
c : This option gives byte count
w : This option gives word count
L: This option gives the length of the longest line
In case we give more than one files as input to wc command then it gives statistics for individual files as well as the total statistics for all files.
```

<sub>Source: adavance interview questions; quetions </sub>

## 67. How will you debug a shell script in Unix?

```text
A shell script is a program that can be executed in Unix shell. Sometimes a shell script does not work as intended. To debug and find the problem
in shell script we can use the options provided by shell to debug the script.

In bash shell there are x and v options that can be used while running a script.

% bash –xv <scriptName>

With option v all the input lines are printed by shell. With option x all the simple commands are printed in expanded format. We can see all the
arguments passed to a command with –x option.
```

<sub>Source: adavance interview questions; quetions </sub>

## 68. What are the different outputs from Kill command in Unix?

```text
Kill command in Unix can return following outputs:
         I. 0: It means Kill command was successful
        II. -1: When we get -1 from Kill command it shows that there was some error. In addition to -1 we get EPERM or ESRCH in output.
                   EPERM denotes that system does not permit the process to be killed.
                   ESRCH denotes that process with PID mentioned in Kill command does not exist anymore. Or due to security restrictions we
                   cannot access that process.
```

<sub>Source: adavance interview questions; quetions </sub>

## 69. What is a Filter in Unix command?

```text
In Unix there are many Filter commands like- cat, awk, grep, head, tail cut etc.
A Filter is a software program that takes an input and produces an output, and it can be used in a stream operation.
E.g. cut -d : -f 2 /etc/passwd | grep abc
We can mix and match multiple filters to create a complex command that can solve a problem.

Awk and Sed are complex filters that provide fully programmable features.
Even Data scientists use Unix filters to get the overview of data stored in the files.
```

<sub>Source: adavance interview questions; quetions </sub>

## 70. How can you redirect I/O in Unix?

```text
In Unix we can redirect the output of command or operation to a file instead of command line interface (CLI). For this we sue redirection pointers.

These are symbols > and >>.

If we want to write the output of ls –lrt command to a file we use following:
% ls –lrt > fileList.txt

If we want to copy one file to another file we use following:
% cat srcFile > copyFile

If we want to append the contents of one file at the end of another file we use following:
% cat srcFile >> appendToFile
```

<sub>Source: adavance interview questions; quetions </sub>

## 71. What is a Shell in Unix OS?

```text
Shell in Unix is a user interface that is used by a user to access Unix services.
Generally a Unix Shell is a command line interface (CLI) in which users enter commands by typing or uploading a file.
We use a Shell to run different commands and programs on Unix operating system.
A Shell also has a command interpreter that can take our commands and send these to be executed by Unix operating system.
Some of the popular Shells on Unix are: Korn shell, BASH, C shell etc.
```

<sub>Source: adavance interview questions; quetions </sub>

## 72. What is Command Substitution in Unix?

```text
Command substitution is a mechanism by which Shell passes the output of a command as an argument to another command. We can even use it to
set a variable or use an argument list in a for loop.

E.g. rm `cat files_to_delete`
In this example files_to_delete is a file containing the list of files to be deleted. cat command outputs this file and gives the output to rm command.
rm command deletes the files.

In general Command Substitution is represented by back quotes `.
```

<sub>Source: adavance interview questions; quetions </sub>

## 73. What is a Shell variable?

```text
A Unix Shell variable is an internal variable that a shell maintains. It is local to that Shell. It is not made available to the parent shell or child shell.

We generally use lower case names for shell variables in C shell.

We can set the value of a shell variable by set command.

E.g. % set max_threads=10

To delete a Shell variable we can use unset command.

To use a Shell variable in a script we use $ sign in front of the variable name.

E.g. echo $max_threads
```

<sub>Source: adavance interview questions; quetions </sub>

## 74. What is a Superuser in Unix?

```text
Superuser is a special user account. It is used for Unix system administration. This user can access all files on the file system. Also Superuser can
also run any command on a system.
Generally Superuser permission is given to root user.
Most of the users work on their own user accounts. But when they need to run some additional commands, they can use su to switch to Superuser
account.
It is a best practice to not use Superuser account for regular operations.
```

<sub>Source: adavance interview questions; quetions </sub>

## 75. What are the popular options of grep command in Unix?

```text
In Unix, grep is one of the very useful commands. It provides many useful options. Some of the popular options are:
% grep –i : This option ignores case while doing search.
% grep –x : This option is used to search exact word in a file.
% grep –v: We use this option to find the lines that do not have the text we are searching.
% grep –A 10: This option displays 10 lines after the match is found.
% grep –c: We can use it to count the number of matching lines.
```

<sub>Source: adavance interview questions; quetions </sub>

## 76. How will you remove blank lines from a file in Unix?

```text
We can use grep command for this option. Grep command gives –v option to exclude lines that do not match a pattern.
In an empty line there is nothing from start to end. In Grep command, ^ denotes that start of line and $ denotes the end of line.
% grep –v ‘^$’ lists the lines that are empty from start to the end.
Once we get this result, we can use > operator to write the output to a new file. So exact command will be:
% grep –v ‘^$’ file1.txt > file2.txt
```

<sub>Source: adavance interview questions; quetions </sub>

## 77. How does alias work in Unix?

```text
We use alias in Unix to give a short name to a long command. We can even use it to combine multiple commands and give a short convenient
name.
E.g. alias c=’clear’
With this alias we just need to type c for running clear command.
In bash we store alias in .bash_profile file.
To get the list of all active alias in a shell we can run the alias command without any argument on command line.
% alias
alias h='history'
alias ki='kill -9'
alias l='last'
```

<sub>Source: adavance interview questions; quetions </sub>

## 78. What is Bash shell?

```text
Bash stands for Bourne Again Shell. It is free software written to replace Bourne shell.
We can see following line in shell scripts for Bash shell.
#!/bin/bash
In Bash we use ~/.profile at login to set environment variables.
In Bash we can execute commands in batch mode or concurrent mode.
In batch mode commands are separated by semi colon.
% command1; command2

In concurrent mode we separate commands by & symbol.
% command1 & command2
```

<sub>Source: adavance interview questions; devops interview1; quetions </sub>

## 79. How can we run a process in background in Unix? How can we kill a process running in background?

```text
In Unix shell we can use symbol & to run a command in background.

E.g. % ls –lrt &

Once we use & option it runs the process in background and prints the process ID. We cannot down this process ID for using it in kill command.

We can also use ps –ef command to get the process ID of processes running in background.

Once we know the process ID of a process we can kill it by following command:
% kill -9 processId
```

<sub>Source: adavance interview questions; quetions </sub>

## 80. How will you find which process is taking most CPU time in Unix?

```text
In Unix, we can use top command to list the CPU time and memory used by various processes. The top command lists the process IDs and CPU
time, memory etc used by top most processes.
Top command keeps refreshing the screen at a specified interval. So we can see over the time which process is always appearing on the top most
row in the result of top command.
This is the process that is consuming most CPU time.
```

<sub>Source: adavance interview questions; quetions </sub>

## 81. What is the difference between Soft link and Hard link in Unix?

```text
A soft link is a pointer to a file, directory or a program located in a different location. A hard link can point to a program or a file but not to a
directory.
If we move, delete or rename a file, the soft link will be broken. But a hard link still remains after moving the file/program.
We use the command ln –s for creating a soft link. But a hard link can be created by ln command without –s option.
```

<sub>Source: adavance interview questions; quetions </sub>

## 82. How will you search for a name in Unix files?

```text
We can use grep command to search for a name or any text in a Unix file.
Grep stands for Globally search a Regular Expression and Print.
Grep command can search for a text in one file as well as multiple files.
We can also specify the text to be searched in regular expression pattern.
% grep ^z *.txt
Above command searches for lines starting with letter z in all the .txt files in current directory.
```

<sub>Source: adavance interview questions; quetions </sub>

## 83. What is the difference between a System Call and a library function?

```text
System calls are low-level kernel calls. These are handled by the kernel. System calls are implemented in kernel of Unix. An application has to
execute special hardware and system dependent instruction to run a System call.

A library function is also a low level call but it is implemented in user space. A library call is a regular function call whose code resides in a shared
library.
```

<sub>Source: adavance interview questions; quetions </sub>

## 84. What is an Inode in Unix?

```text
An Inode is a Data Structure in Unix that denotes a file or a directory on file system. It contains information about file like- location of file on the
disk, access mode, ownership, file type etc.

Each Inode has a number that is used in the index table. Unix kernel uses Inode number to access the contents of an Inode.

We can use ls -i command to get the inode number of a file.
```

<sub>Source: adavance interview questions; quetions </sub>

## 85. What are the different shells in Unix that you know about?

```text
Unix has many flavors of Shell. Some of these are as follows:

      Bourne shell: We use sh for Bourne shell.
      Bourne Again shell: We use bash to run this shell.
      Korn shell: We can use ksh to for Korn shell.
      Z shell: The command to use this is zsh
      C shell: We use csh to run C shell.
      Enhanced C shell: tcsh is the command for enhanced C shell.
```

<sub>Source: adavance interview questions; quetions </sub>

## 86. How will you check the information about a process in Unix?

```text
We can use ps command to check the status of a process in Unix. It is short for Process Status.
On running ps command we get the list of processes that are executing in the Unix environment.
Generally we use ps –ef command. In this e stands for every process and f stands for full format.
This command gives us id of the process. We can use this id to kill the process.
```

<sub>Source: adavance interview questions; quetions </sub>

## 87. What is the purpose of nohup in Unix?

```text
In Unix, nohup command can be used to run a command in background. But it is different from & option to run a process in background.
Nohup stands for No Hangup. A nohup process does not stop even if the Unix user that started the process has logged out from the system.
But the process started with option & will stop when the user that started the process logs off.
```

<sub>Source: adavance interview questions; quetions </sub>

## 88. How will you find which processes are using a file?

```text
We can use lsof command to find the list of Process IDs of the processes that are accessing a file in Unix.
Lsof stands for List Open Files.
Sample command is:
% lsof /var

It will list the processes that are accessing /var directory in current unix system.
We can use options –i, -n and –P for different uses.
% lsof –i will only list IP sockets.
```

<sub>Source: adavance interview questions; quetions </sub>

## 89. What is the difference between whoami and who am i commands in Unix?

```text
Both the commands whoami and who am i are used to get the user information in Unix.
When we login as root user on the network, then both whoami and who am i commands will show the user as root.
But when any other user let say john logs in remotely and runs su –root, whoami will show root, but who am i will show the original user john.
```

<sub>Source: adavance interview questions; quetions </sub>

## 90. What is the use of tee command in Unix?

```text
We use tee command in a shell to read the input by user (standard input) and write it to screen (standard output) as well as to a file.
We can use tee command to split the output of a program so that it is visible on command line interface (CLI) as well as stored on a file for later
use.
Syntax is tee [-a] [-i] [file …]
```

<sub>Source: adavance interview questions; quetions </sub>

## 91. What are the important Shell variables that are initialized on starting a Shell?

```text
There are following important Shell variables that are automatically initialized when a Shell starts:
user:
term:
home:
path:

These Shell variables take values from environment variables.
If we change the value of these Shell variables then the corresponding environment variable value is also changed.
```

<sub>Source: adavance interview questions; quetions </sub>

## 92. How will you get the last executed command in Unix?

```text
We can use history command to get the list commands that were executed in Unix. Since we are only interested in the last executed command we
have to use tail to get the last entry.
Exact command would be as follows:
% history | tail -2
```

<sub>Source: adavance interview questions; quetions </sub>

## 93. How will you create a read only file in Unix?

```text
We can create a file with Vi editor, cat or any other command. Once the file is created we have to give read only permissions to file. To change file
permission to read only we use following command:
% chmod 400 filename
```

<sub>Source: adavance interview questions; quetions </sub>

## 94. What is the meaning of “2>&1” in a Unix shell?

```text
In Unix shell file descriptor 1 is for standard output.
File description 2 is for standard error.
We can use “2>&1” in a command so that all the errors from standard error go to standard output.
% cat file 2>&1
```

<sub>Source: adavance interview questions; quetions </sub>

## 95. How do you secure a Linux server?

```text
Keep the system patched with regular updates, use a firewall like ufw or iptables to restrict access, enforce SSH
security by disabling root login and requiring key-based authentication, install fail2ban to block repeated failed login
attempts, and monitor logs while restricting permissions on sensitive files with chmod and chown.

          KEY POINTS TO MENTION
          • Patch regularly, firewall, SSH hardening, fail2ban, log monitoring, tight file permissions
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 96. What is a shell script?

```text
Give an example of how you might use it in DevOps.

A shell script automates a sequence of commands for a shell interpreter like Bash. I use them for things like
deploying an application, applying server configuration changes, or scheduling routine backups -- anywhere a
repeatable sequence of commands would otherwise be run manually.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 97. How would you deal with high CPU usage on a Linux server?

```text
Identify the culprit process with top or htop, adjust its priority with nice or renice if appropriate, check whether the load
is genuinely CPU-bound versus stemming from high I/O or memory pressure, review system logs for related errors,
and optimize or tune the specific application if it turns out to be the actual root cause.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 98. How would you optimize a Linux system for performance?

```text
Disable unnecessary services with systemctl, tune kernel parameters via sysctl, monitor and manage disk I/O with
iotop and use faster storage where it matters, adjust swappiness to control how aggressively the system swaps, and
use profiling tools like perf to actually find bottlenecks instead of guessing.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 99. Explain how Linux file permissions work (rwx).

```text
Permissions split into owner, group, and others, each with read, write, and execute bits -- something like rwxr-xr--
means the owner has full access, the group can read and execute, and everyone else can only read.

                 What is the systemctl command, and why is it important for a DevOps
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 100. engineer?

```text
systemctl controls systemd, the service manager on modern Linux distributions -- starting, stopping, restarting
services, checking status, and managing boot targets. It's essential for managing critical infrastructure components
like web servers and databases running as systemd services.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 101. What is a kernel panic, and how would you troubleshoot it?

```text
A kernel panic is a system crash from an unrecoverable kernel error. I'd check /var/log/kern.log or journalctl for the
messages leading up to the panic, use dmesg to look for hardware or driver issues, and consider memory testing or
reviewing recent kernel updates as likely culprits.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 102. How would you troubleshoot a Linux system that is running out of memory?

```text
Check memory usage with free -h or vmstat, identify the memory-hogging process with top or htop, review swap
usage with swapon -s, check for memory leaks with ps aux --sort=-%mem or smem, and analyze dmesg for
kernel-level memory issues or OOM killer activity.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 103. What is LVM, and why is it useful in DevOps?

```text
LVM lets me manage disks flexibly by creating logical volumes that can span multiple physical disks, enabling
dynamic resizing and snapshots -- genuinely useful in environments that need to scale storage needs on the fly, like
cloud infrastructure.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 104. How do you monitor system performance in Linux?

```text
top or htop for real-time CPU, memory, and process usage; vmstat for system performance stats; iostat for disk I/O;
netstat or ss for network connections and traffic; and sar from the sysstat package for comprehensive, historical
performance data.
```

<sub>Source: all devops interview; devops over all/1785088563664; linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 105. What is the use of the subprocess module in DevOps scripting?

```text
subprocess lets a Python script spawn and manage other processes, capturing their output and return codes, which
is useful for automating shell commands, deploying code, or wrapping CLI tools like Docker directly inside a Python
automation script.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 106. Explain the purpose of the grep command in Linux.

```text
grep searches for specific patterns within files or command output, letting me extract exactly the relevant lines by
matching regular expressions or plain strings -- it's one of the tools I reach for constantly when digging through logs.
```

<sub>Source: all devops interview; devops over all/1785088563664; linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 107. What are runlevels in Linux, and how do they affect system startup?

```text
Runlevels define which services run in a given operational mode -- single-user, multi-user, reboot/shutdown. Modern
systemd-based systems have largely replaced runlevels with targets like multi-user.target and graphical.target
instead.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 108. Explain the difference between a process and a daemon in Linux.

```text
A process is a running instance of a program identified by a unique PID. A daemon is a background process, typically
started at boot, that runs continuously performing a specific ongoing task -- things like sshd or cron.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 109. What is the difference between a hard link and a soft link (symlink)?

```text
A hard link shares the same inode as the original file, so the underlying data persists as long as any hard link to it still
exists. A soft link just points to a file path, so it breaks if the target is moved or deleted.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 110. How do you install a specific version of a package in Linux?

```text
On Debian/Ubuntu, apt-cache policy lists available versions and sudo apt-get install = installs a specific one. On Red
Hat/CentOS, yum --showduplicates list shows available versions and sudo yum install - installs it.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 111. What is SSH and how is it useful in a DevOps context?

```text
SSH is a cryptographic protocol for secure communication between machines, and it's fundamental to DevOps work
-- remote server access, executing commands remotely, and securely transferring files all run through it.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 112. What is the role of cron in Linux?

```text
cron is a time-based job scheduler that runs tasks automatically at specified times or intervals -- I use it for
scheduling maintenance tasks, backups, and automated scripts that need to run on a recurring schedule.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 113. How do you check the free disk space in Linux?

```text
df shows disk space usage across mounted filesystems, and df -h gives that same output in a human-readable
format -- that's the first thing I check when a server is behaving oddly and disk pressure is a suspect.
```

<sub>Source: all devops interview; devops over all/1785088563664; devops over all/200 Linux Interview Q&A - Cheat Sheet</sub>

## 114. What is a symlink in Linux?

```text
A symlink is a file that points to another file or directory, acting as an indirect reference -- if the target moves or is
deleted, the symlink breaks, which is worth remembering when scripts depend on one.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 115. How can you manage software packages in Ubuntu/Debian-based systems?

```text
apt commands like apt-get or apt-cache handle installing, removing, updating, or searching for packages -- sudo
apt-get install being the most common one.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 116. Explain how you can schedule a one-time task in Linux.

```text
The at command schedules a one-time task -- echo "sh backup.sh" | at 02:00 runs backup.sh at 2 AM. atq shows
pending jobs, and atrm removes them.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 117. Explain the purpose of the chmod command in Linux.

```text
chmod changes file or directory permissions, controlling read, write, and execute access separately for the owner,
group, and others.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 118. Identify large files with du -sh /* | sort -h.

```text
3. Clear logs (/var/log/) or move them to S3.
   4. Extend the volume via AWS Console (EC2 → Volumes → Modify Volume).
   5. Resize the filesystem with sudo resize2fs /dev/xvdf.

6. EC2 Instance Terminated Unexpectedly
Troubleshooting Steps:

   1. Check CloudTrail logs for termination events.
   2. Verify AWS Auto Scaling settings (if in a group).
   3. Check if the instance hit a billing or spot pricing limit.
   4. Review termination protection settings in EC2.
   5. Restore the instance using an AMI or snapshot.

7. ELB Not Accepting HTTPS
Requests Troubleshooting Steps:

   1. Ensure an SSL certificate is attached to the ELB (ACM → Certificates).
   2. Verify that the listener is set to HTTPS (443).
   3. Check security group rules allowing port 443.
   4. Confirm backend instances accept HTTPS traffic.
   5. Review logs in CloudTrail and CloudWatch for SSL-related errors.

8. EC2 High CPU
Utilization
Troubleshooting Steps:

   1. Check CloudWatch metrics for spikes in CPU usage.

   2. Use top or htop to identify high CPU processes.
   3. Restart heavy processes or optimize application code.
   4. Consider increasing instance type (vertical scaling).
   5. Use Auto Scaling (horizontal scaling) if necessary.

9. Auto Scaling Group Not Launching
Instances Troubleshooting Steps:

   1. Check the launch template or configuration for errors.
   2. Ensure the AMI used is valid and accessible.
   3. Verify instance limits for your AWS account.
   4. Check if an insufficient subnet/IP issue exists.
   5. Review scaling policies and CloudWatch alarms.

10. EC2 Spot Instance Terminated
Suddenly Troubleshooting Steps:

   1. Check spot price history (EC2 → Spot Requests).
   2. Set a higher maximum bid for spot pricing.
   3. Use Spot Fleet or On-Demand instances for reliability.
   4. Review AWS Auto Scaling policies to replace terminated instances.
   5. Store important data in persistent storage (EBS or S3).

S3 & IAM Issues

11. Access Denied to S3
Bucket Troubleshooting Steps:

   1. Check the bucket policy for Deny statements.
   2. Verify IAM role/user permissions (s3:GetObject, s3:ListBucket).
   3. Ensure the bucket is public if needed.
   4. Confirm the correct AWS region is being used.
   5. Check CloudTrail logs for any permission-related events.

12. S3 Bucket Not Allowing Public
Access Troubleshooting Steps:

   1. Check Block all public access settings in S3.
   2. Modify bucket ACLs to allow public read (GetObject).
   3. Update the bucket policy with appropriate permissions.
   4. Use pre-signed URLs for secure access if needed.
   5. Verify IAM permissions for anonymous access.

13. S3 Object Upload
Failing Troubleshooting
Steps:

   1. Ensure correct permissions (s3:PutObject).
   2. Check bucket encryption settings (if enforced).
   3. Verify object size limits (5GB for a single upload).
   4. Use multipart upload for large files.
   5. Check for AWS SDK errors or misconfigured credentials.

14. IAM User Unable to Assume
Role Troubleshooting Steps:

   1. Check IAM role trust policy (sts:AssumeRole).
   2. Ensure MFA is enabled if required.
   3. Verify the correct session duration is set.
   4. Use AWS STS to manually assume the role and troubleshoot.
   5. Review CloudTrail logs for any policy denial.

15. IAM Access Key
Compromised Troubleshooting
Steps:

   1. Immediately disable or delete the key in IAM.
   2. Rotate credentials and update all services using the key.
   3. Check CloudTrail for suspicious API calls.
   4. Enforce MFA for all users.
   5. Review security policies and limit excessive permissions.

16. S3 Bucket Versioning Not
Working Troubleshooting Steps:

   1. Ensure versioning is enabled (S3 → Bucket → Properties).
   2. Check permissions for s3:PutObjectVersion.
   3. Verify lifecycle policies are not deleting old versions.
   4. Use AWS CLI aws s3api list-object-versions to confirm.
   5. Check CloudTrail logs for versioning changes.

17. EC2 Instance Role Not Able to Access
S3 Troubleshooting Steps:

   1. Verify IAM role attached to the instance (EC2 → IAM Role).
   2. Ensure correct permissions (s3:ListBucket, s3:GetObject).
   3. Confirm instance metadata service (IMDSv2) is accessible.

   4. Run aws s3 ls from the instance to test.
   5. Review CloudTrail logs for permission errors.

18. S3 Bucket Lifecycle Rules Not Deleting
Objects Troubleshooting Steps:

   1. Ensure lifecycle rules are correctly configured.
   2. Check the prefix and tag filters in the policy.
   3. Verify IAM permissions (s3:DeleteObject).
   4. Manually delete an object to test.
   5. Check AWS Config for any policy conflicts.

19. S3 Transfer Acceleration Not
Working Troubleshooting Steps:

   1. Ensure acceleration is enabled (S3 → Bucket → Properties).
   2. Use the correct endpoint (.s3-accelerate.amazonaws.com).
   3. Check AWS region compatibility.
   4. Test with AWS CLI aws s3 cp --endpoint-url.
   5. Verify CloudFront settings if used with S3.

20. AWS CLI Authentication
Failing Troubleshooting Steps:

   1. Run aws configure and check credentials.
   2. Ensure ~/.aws/credentials file exists and is valid.
   3. Verify IAM permissions.
   4. Check environment variables (AWS_ACCESS_KEY_ID).
   5. Update AWS CLI to the latest version.

RDS, DynamoDB & Database Issues

21. RDS Instance Not
Connecting Troubleshooting
Steps:

   1. Verify that the RDS instance is in the "available" state (RDS → Instances).
   2. Check security groups and allow inbound traffic on the correct port

       (e.g., 3306 for MySQL, 5432 for PostgreSQL).
   3. Ensure the database credentials are correct.
   4. Verify that the database's parameter group and subnet group

       are properly configured.
   5. Test connection using telnet <RDS_ENDPOINT> <PORT> or nc -zv

       <RDS_ENDPOINT> <PORT>.

22. RDS High CPU
Utilization Troubleshooting
Steps:

   1. Check CloudWatch metrics for CPU utilization (RDS → Monitoring).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 119. SUPPOSE BY CHANCE IF ADMIN USER(A) HAS REMOVED ITS OWN PERMISSION BY MISTAKE AND IN THIS CASE

```text
ONLY ROOT USER IS THERE WHO CAN GIVE BACK THE ADMIN PERMISSION TO A.
3. BILLING AND COST MANAGEMENT ACCESS IS NOT ASSIGNED TO ADMIN USER BY DEFAULT BUT THESE ACCESS
ARE ASSIGN TO ROOT USER BY DEFAULT.
4. ONLY ROOT USER CAN CLOSE YOUR AWS ACCOUNT AND IAM ADMIN CAN'T CLOSE THE ACCOUNT.
5. SUPPORT PLAN CAN ONLY BE CHANGED BY ROOT USER AND NOT BY IAM ADMIN.

IN AWS IDENTITY AND ACCESS MANAGEMENT (IAM), WHEN A USER IS ASSOCIATED WITH
MULTIPLE GROUPS, THE PERMISSIONS ARE CUMULATIVE. THIS MEANS THAT IF YOU ATTACH A
USER TO TWO GROUPS—ONE WITH PERMISSIONS TO READ AND WRITE IN AMAZON S3, AND
ANOTHER WITH EXPLICIT DENIALS TO READ AND WRITE IN S3—THE USER WILL ULTIMATELY BE
DENIED THOSE PERMISSIONS. IN IAM, EXPLICIT DENIALS TAKE PRECEDENCE OVER
PERMISSIONS GRANTED. THIS IS KNOWN AS THE "DENY OVERRIDES" PRINCIPLE. SO, IF ANY
GROUP THE USER BELONGS TO DENIES A CERTAIN PERMISSION, EVEN IF THE OTHER GROUPS
GRANT THAT PERMISSION, THE DENIAL WILL TAKE PRECEDENCE AND THE USER WILL BE DENIED
ACCESS.

                          CLOUDFRONT

AMAZON CLOUDFRONT IS A CONTENT DELIVERY NETWORK (CDN) SERVICE PROVIDED BY AMAZON WEB
SERVICES (AWS). IT IS DESIGNED TO ACCELERATE THE DELIVERY OF WEB CONTENT TO USERS BY
DISTRIBUTING IT THROUGH A NETWORK OF DATA CENTRES AROUND THE WORLD. CLOUDFRONT HELPS
REDUCE LATENCY AND IMPROVE THE OVERALL PERFORMANCE OF WEBSITES, APIS, AND OTHER WEB
APPLICATIONS BY CACHING AND DELIVERING CONTENT FROM THE EDGE LOCATIONS CLOSEST TO THE END-
USERS.

HERE ARE SOME KEY FEATURES AND CONCEPTS ASSOCIATED WITH AMAZON CLOUDFRONT:

CONTENT DISTRIBUTION: CLOUDFRONT HELPS DISTRIBUTE CONTENT, SUCH AS WEB PAGES, IMAGES,
VIDEOS, AND OTHER STATIC OR DYNAMIC ASSETS, TO MULTIPLE EDGE LOCATIONS GLOBALLY. THESE EDGE
LOCATIONS ARE STRATEGICALLY POSITIONED IN VARIOUS GEOGRAPHIC REGIONS, ALLOWING USERS TO
ACCESS CONTENT FROM A NEARBY LOCATION, REDUCING THE TIME IT TAKES TO LOAD WEB PAGES AND

RESOURCES

CONTENT CACHING: CLOUDFRONT CACHES COPIES OF YOUR CONTENT AT ITS EDGE LOCATIONS. WHEN A
USER REQUESTS A PIECE OF CONTENT, CLOUDFRONT CHECKS IF IT ALREADY HAS A CACHED COPY AT THE
NEAREST EDGE LOCATION. IF IT DOES, CLOUDFRONT SERVES THE CACHED COPY, REDUCING THE LOAD ON
YOUR ORIGIN SERVER AND IMPROVING RESPONSE TIMES.

ORIGIN SERVER: THE ORIGIN SERVER IS THE SOURCE OF THE ORIGINAL CONTENT. THIS CAN BE AN AMAZON
S3 BUCKET, AN AWS ELASTIC LOAD BALANCER, AN EC2 INSTANCE, OR AN ON-PREMISES SERVER.
CLOUDFRONT RETRIEVES CONTENT FROM THE ORIGIN SERVER AS NEEDED AND CACHES IT AT THE EDGE
LOCATIONS.

CUSTOMIZATION: CLOUDFRONT ALLOWS YOU TO CUSTOMIZE THE BEHAVIOUR OF YOUR DISTRIBUTIONS,
INCLUDING SETTING CACHE BEHAVIOURS, CONTENT COMPRESSION, AND DOMAIN ALIASES (CUSTOM
DOMAIN NAMES)

LOW LATENCY: BY SERVING CONTENT FROM EDGE LOCATIONS DISTRIBUTED WORLDWIDE, CLOUDFRONT
HELPS REDUCE THE LATENCY FOR END-USERS, IMPROVING THE OVERALL USER EXPERIENCE.

AMAZON CLOUDFRONT IS COMMONLY USED FOR WEBSITES, WEB APPLICATIONS, AND APIS THAT REQUIRE
LOW LATENCY, HIGH AVAILABILITY, AND EFFICIENT CONTENT DELIVERY TO A GLOBAL AUDIENCE. IT IS PART OF
AWS'S EXTENSIVE SUITE OF CLOUD COMPUTING SERVICES AND CAN BE EASILY INTEGRATED WITH OTHER
AWS SERVICES TO CREATE SCALABLE AND HIGHLY PERFORMANT APPLICATIONS.
```

<sub>Source: aws/AWS Guide</sub>

## 120. What are the top 10 advantages of Cloud Computing?

```text
• Pay as you Go Model.
• Increased Mobility.
• Less or No CAPEX.
• High Availability.
• Easy to Manage.
• High Productivity.
• Environment Friendly.
• Less Deployment Time.
• Dynamic Scaling.
• Shared Resources.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 121. 9 Who Maintains Linux?

```text
• Linus Torvalds: Still leads kernel development

         • Linux Foundation: Coordinates funding, security, and enterprise support
         • Thousands of contributors from companies like Google, Red Hat, Intel,

             Meta, Microsoft
Interesting fact: Microsoft is now one of the top 10 contributors to the Linux kernel.

    1.10 Real-World Applications of Linux
         • Cloud Platforms: AWS, Azure, GCP all use Linux underneath
         • Web Servers: Apache, NGINX, HAProxy, Node.js — all commonly run on Linux
         • DevOps Tools: Docker, Kubernetes, Jenkins, GitLab — all built for Linux first
         • AI/ML/Dev Environments: TensorFlow, PyTorch — commonly deployed
             on Ubuntu/Debian
         • Gaming: Steam Deck uses Arch Linux; Proton enables Windows game compatibility

1.11 Linux Today: Stats and Impact

Metric  Value

Cloud Workloa~d9s6% run on Linux

Supercompute1r0s 0% run Linux

Mobile Market75% (Android) is Linux-based

Web Servers ~70% use Linux

1.12 Challenges in Using Linux (For Beginners)
    • Initial learning curve (especially CLI-based interaction)
    • Hardware driver support for niche devices
    • Gaming ecosystem (improving steadily via Proton)
    • Fragmentation of distributions (many choices can confuse newcomers)

1.13 Summary & What’s Next

Linux is not just an OS; it’s an ecosystem, a philosophy, and the foundation of modern
computing — from smartphones and supercomputers to containers and clouds.

Module 2: Linux Architecture

2.1 Overview of Linux Architecture

At a high level, Linux architecture is divided into two main domains:

+               +

| User Space    |

| (Applications & Shells) |
+               +

| Kernel Space  |
| (Core OS: Drivers, Memory |

| Mgmt, File Systems, etc) |
+               +

   • User Space: Programs, GUIs, CLI tools, shells, services

   • Kernel Space: The core OS that interacts directly with hardware

The kernel is the heart — managing CPU, memory, I/O, filesystems, and inter-process
    communication (IPC).

    ⬛ 2.2 The Linux Kernel: What It Actually Does
The kernel performs 5 primary functions:

Subsystem               Function

Process Scheduler Manages CPU time for processes

Memory Manager Allocates RAM, handles swapping

File System Interface Mounts and manages filesystems (ext4, xfs, btrfs)

Device Drivers          Interfaces with hardware (disks, NICs, GPUs)

System Call Interface Provides APIs for user applications to interact with kernel

9„•.˙ System calls like open(), read(), fork() are how userspace apps request services from
the kernel.

2.3 Linux Kernel Types

Kernel Type Description

Monolithic  Everything (drivers, memory, scheduling) in one large binary – Linux follows
            this

Microkernel Minimal core + userspace services (e.g., MINIX, QNX)

Hybrid      Mix of monolithic + micro (e.g., Windows NT, macOS XNU)

2.4 Boot Process in Detail (BIOS to Shell)
The Linux boot process involves the following sequence:

    1. BIOS/UEFI: Power-On Self Test (POST), locates bootloader
    2. Bootloader (e.g., GRUB, LILO): Loads the kernel image (vmlinuz)
    3. Kernel Initialization: Mounts root filesystem, starts PID 1
    4. Init System (systemd, SysVinit, upstart):

             o Mounts additional partitions
             o Initializes services (systemctl start nginx)
             o Brings system to a target (multi-user, graphical)

C˛* Key Files Involved:
    • /boot/vmlinuz-* → Kernel binary
    • /boot/initrd.img → Init RAM disk
    • /etc/fstab → Filesystem mount instructions
    • /etc/systemd/system/*.service → Services configuration

2.5 Init Systems: systemd vs Others

Feature     systemd                  SysVinit             Upstart

Parallel Startup ⬛ Yes               + No                 ⬛ Yes

Socket Activation ⬛ Yes              + No                 ⬛ Yes

Service Dependencie⬛ s Yes           + No                 ⬛ Yes

Default in  RHEL 7+, Ubuntu 15+ Old Debian/RHEL Ubuntu 14

9„•.˙ Run systemctl list-units or systemctl status nginx to inspect service states.

    2.6 Understanding System Calls
System calls are how user apps interact with the kernel:

     CategoryExamples
     File open(), read(), write(), close()
     Process fork(), exec(), wait()
     Memory mmap(), brk()
     Signals kill(), signal()
     Networkisnogcket(), bind(), connect()
Use strace ls to trace system calls made by ls command.

2.7 How Linux Creates a Process (fork-exec model)
    1. fork() → Clones current process (parent + child)

         2. exec() → Child replaces memory with new binary
         3. wait() → Parent waits for child completion
^` Example in C:
pid_t pid = fork();
if (pid == 0) {
  execlp("/bin/ls", "ls", NULL); // child
} else {
  wait(NULL); // parent
    }
Run pstree -p to visualize process trees

2.8 Threads vs Processes in Linux

Feature Process  Thread

PID Unique       Shared within same PID (uses TID)

MemoryIsolated Shared

ScheduliInngdependent Shared timeslice

     Tools ps, top, kill htop, ps -eLf, pthread
Linux implements threads using clone() syscall — making them lightweight.

    2.9 Interrupts, Context Switching, Scheduling
         • Interrupt: Hardware signals the CPU (e.g., network packet arrival)
         • Context Switch: CPU saves state of current process and switches to another
         • Schedulers:
                  o CFS (Completely Fair Scheduler): Default
                  o Real-Time: SCHED_FIFO, SCHED_RR

Use vmstat, pidstat, and top to observe context switching.

2.10 Virtual Memory Management
    • Paging: Physical memory divided into pages
    • Swapping: Move inactive pages to disk
    • mmap(): Map files or devices to memory

Tools:
    • free, top, /proc/meminfo, vmstat

2.11 Kernel Modules
Kernel can dynamically load/unload modules (drivers) at runtime:

Command         Purpose

lsmod           List loaded modules

modprobe e1000  Load Ethernet driver

rmmod           Remove a module

/lib/modules/<kernel>/ Location of modules

2.12 The /proc and /sys Virtual Filesystems
    • /proc: Process and kernel information as files
             o /proc/cpuinfo, /proc/meminfo, /proc/<PID>/
    • /sys: Exposes kernel objects (devices, buses, modules)

These are essential for monitoring and debugging system
state.

2.13 Filesystems and VFS Layer
    • VFS (Virtual File System) provides abstraction over various file systems.
    • Supported filesystems: ext4, xfs, btrfs, vfat, ntfs, proc,

tmpfs Mount Example:
sudo mount -t ext4 /dev/sda1 /mnt

2.14 Devices and Udev
    • Linux treats devices as files: /dev/sda, /dev/null, /dev/random
    • udev dynamically manages device nodes
    • Use udevadm monitor to watch real-time device events

2.15 Summary
Linux’s architecture is highly modular, efficient, and open. Whether it’s process
management, memory allocation, or filesystem abstraction, the Linux kernel orchestrates
everything through cleanly defined interfaces and syscalls — giving you unmatched power
and flexibility.

Module 3: Filesystem Hierarchy & Linux Directories

3.1 Filesystem Hierarchy Standard (FHS) – The Foundation

The FHS defines the directory structure of Linux. It ensures consistent placement of files and
directories across distributions.

Top-level layout:

/
├── bin/
├── boot/
├── dev/
├── etc/
├── home/
├── lib/
├── media/
├── mnt/
├── opt/
├── proc/
├── root/
├── run/
├── sbin/
├── srv/
├── sys/
├── tmp/
├── usr/
└── var/
Each of these directories has a specific purpose, which we’ll now explore in extreme detail.

3.2 / – The Root Directory

    • Top of the directory tree.

    • Everything starts from here.

    • Mounted first during boot.

„•˙.9 Analogy: Like C:\ in Windows — but in Linux, all disks mount under this tree.

3.3 /bin – Essential Binaries

    • Stores basic user commands needed in single-user mode.

    • Available before /usr is mounted.

         • Examples: ls, cat, cp, mv, rm, echo, bash
Try:
ls /bin

    3.4 /sbin – System Binaries
         • Contains critical system administration binaries.
         • Typically used by root or scripts during boot/init.
         • Examples: init, ifconfig, reboot, fsck, iptables

    3.5 /etc – System Configuration
         • Contains host-specific system-wide config files.
         • Should NOT contain binaries or user files.
         • Examples:
                  o /etc/fstab – Mount points
                  o /etc/hostname – System name
                  o /etc/passwd – User accounts
                  o /etc/ssh/sshd_config – SSH settings

Explore:
grep bash /etc/passwd

    3.6 /dev – Device Files
         • Treats devices as files: hard disks, terminals, USBs
         • Managed by udev
         • Examples:
                  o /dev/sda1 – First disk partition
                  o /dev/null – Bit bucket
                  o /dev/random – Random number generator

C˛* This abstraction allows Linux to interact with hardware uniformly.

3.7 /proc – Process and Kernel Info (Virtual Filesystem)
    • Dynamically generated system info.
    • Mounts at runtime; not stored on disk.
    • Examples:
             o /proc/cpuinfo
             o /proc/meminfo
             o /proc/<PID>/status

Try:
cat /proc/meminfo

3.8 /sys – Kernel Device Tree (sysfs)
    • Interface between kernel and userspace
    • Used to configure devices and kernel parameters
    • Example: /sys/class/net/ lists all

interfaces Try:
cat /sys/class/net/eth0/address

3.9 /lib, /lib64 – Shared Libraries
    • Required for binaries in /bin and /sbin
    • Holds .so shared object files (dynamic libraries)
    • Contains kernel modules: /lib/modules/$(uname -

r)/ Do NOT confuse with /usr/lib.

3.10 /home – User Directories
    • Each user gets a personal space: /home/alice, /home/bob
    • Default shell config files: .bashrc, .profile

         • Permissions ensure user
    isolation Try:
ls -la /home

    3.11 /root – Superuser’s Home
         • Root user’s personal home (not /home/root)
         • Only accessible by root
         • Useful during system recovery

Don’t confuse / (root directory) with /root (root’s home).

    3.12 /boot – Boot Loader Files
         • Contains kernel, initrd, and GRUB bootloader
         • Key files:
                  o vmlinuz-* – Kernel binary
                  o initrd.img – Initial RAM disk
                  o grub.cfg – Boot menu configuration

Try:
ls /boot

    3.13 /run – Volatile Runtime Data
         • Stores process ID files, sockets, and other temp info
         • Cleared at every reboot
         • Replaces older /var/run

    3.14 /tmp – Temporary Files
         • Used by programs to store temporary data
         • Auto-cleared on reboot
         • World-writable

Try:
touch /tmp/testfile

    3.15 /var – Variable Data
         • Logs, spool files, PID files, mail queues, databases
         • Grows over time
         • Key subdirs:
                  o /var/log – Logs
                  o /var/spool – Print/mail queues
                  o /var/tmp – Persistent temporary files

Try:
tail -f /var/log/syslog

    3.16 /usr – User System Resources
         • Secondary hierarchy (mounted post boot)
         • Contains non-essential binaries, libraries, docs
         • Key subdirs:
                  o /usr/bin – Most user commands
                  o /usr/sbin – Sysadmin commands
                  o /usr/lib – Shared libraries
                  o /usr/local – Locally installed software

    /usr ≠ “user” — it means Unix System Resources

    3.17 /opt – Optional Packages
         • For installing 3rd-party software (like Oracle, Chrome)
         • Self-contained apps that don't follow FHS
         • Example: /opt/google/chrome/

3.18 /media and /mnt – Mount Points
Directory Purpose
/media Auto-mounted external devices (USB, CD-ROM)
/mnt Temporary mounts (e.g., ISO, disks for troubleshooting)

3.19 /srv – Service Data
    • Stores site or service-specific files
    • Used in enterprise setups
    • Example: /srv/www/, /srv/ftp/

3.20 Permissions, Mounts, 
...
```

<sub>Source: cloud_computing/Comprehensive Guide to Linux; linux/Linux and Shell Scripting Interview Q&A</sub>

## 122. 1 Why Master Linux Commands?

```text
Mastering Linux commands is the backbone of system administration, DevOps, shell
scripting, troubleshooting, and automation. It helps you:

    • Reduce dependence on GUI tools
    • Work across any Linux server or cloud VM
    • Build scripts, pipelines, and monitoring tools
    • Debug systems quickly and efficiently

◆ Section 1: File and Directory Management
◆ ls – List Directory Contents
ls -lah /etc

    • -l: Long listing
    • -a: Show hidden files
    • -h: Human-readable sizes
Pro Tip: Use ls --color=auto for syntax highlighting.

◆ cd – Change Directory
cd /var/log
cd ~ # Go to home
cd - # Go to previous directory

◆ pwd – Show Current Directory
pwd

◆ mkdir – Make Directories
mkdir -p /tmp/project/{logs,src,bin}

Creates nested dirs using brace expansion.

◆ rm – Remove Files/Directories
rm -rf /tmp/project/

    • -r: Recursive
    • -f: Force (no prompt)
. ı Be extremely careful with rm -rf.

◆ cp – Copy Files
cp file.txt /tmp/
cp -r /etc /tmp/backup/

◆ mv – Move/Rename Files
mv old.txt new.txt
mv /tmp/file.txt ~/Downloads/

◆ Section 2: Viewing and Editing Files

◆ cat, tac, more, less

cat file.txt

tac file.txt  # Reverse lines

less /var/log/syslog # Page view with scroll

◆ head and tail
head -n 20 /etc/passwd
tail -f /var/log/syslog

    • -f: Follow logs in real time

    ◆ nano / vim – Text Editors
nano file.txt
vim file.txt

    ◆ Section 3: Searching Files & Content

    ◆ find – Locate Files Based on Conditions
find /var -name "*.log"
find . -type f -size +10M

    ◆ grep – Search Inside Files
grep "error" /var/log/syslog
grep -r "port 80" /etc

         • -r: Recursive
         • -i: Ignore case
         • -A3: Show 3 lines after match

    ◆ locate – Fast File Lookup
locate nginx.conf

 .ı Needs updatedb to be run for indexing.

    ◆ Section 4: Process & Resource Monitoring

    ◆ ps – View Running Processes
ps aux | grep nginx

◆ top and htop – Interactive Process View
top
htop # Requires installation

◆ kill, pkill, killall
kill -9 <pid>
pkill nginx

◆ free, vmstat, iostat
free -h
vmstat 1 5
iostat -xz 1 5
Track memory, CPU, and disk I/O.

◆ Section 5: Disk & Filesystem Usage

◆ df – Disk Free Space
df -hT

◆ du – Directory Size
du -sh /var/*

◆ mount, umount, lsblk, blkid
lsblk
mount /dev/sdb1 /mnt

◆ Section 6: Permission & Ownership

◆ chmod – Change Permissions
chmod 755 script.sh
chmod u+x file.sh

◆ chown – Change Ownership
chown user:group file.txt

◆ umask – Default Permission Mask
umask # Show current
umask 022 # Set new default

◆ Section 7: Package Management

Debian/Ubuntu:
sudo apt update
sudo apt install nginx
sudo apt remove apache2

RHEL/CentOS:
sudo yum install httpd
sudo dnf remove nginx

◆ Section 8: Archiving & Compression

◆ tar, gzip, xz

tar -czvf archive.tar.gz /home/user/
tar -xvf archive.tar.gz

    ◆ zip and unzip
zip -r project.zip folder/
unzip project.zip

    ◆ Section 9: User & Group Commands

    ◆ User Management
useradd devops
passwd devops
usermod -aG docker devops

    ◆ Group Management
groupadd admins
gpasswd -a user admins

    ◆ Section 10: Network Commands

    ◆ ip and ifconfig
ip a
ip r

    ◆ ping, netstat, ss, nmap

ping 8.8.8.8
ss -tulnp
nmap -sT localhost

◆ Section 11: Misc Tools

◆ date, uptime, hostname
date
uptime
hostname -I

◆ history, alias, whoami
history | grep ssh
alias ll='ls -lAh'
whoami

◆ watch, xargs, tee
watch -n 1 df -h
ls *.log | xargs grep "fatal"
df -h | tee disk_report.txt

Pro Tips for Command-Line Ninjas
    • Use !! to repeat last command
    • Use Ctrl + R for reverse history search
    • Use tab for auto-completion
    • Combine commands using &&, ||, and |
    • Create .bash_aliases for common commands

Summary
Mastering these commands lets you:

    • Administer Linux servers confidently
    • Automate daily tasks with shell scripts
    • Debug and recover broken systems
    • Succeed in Linux interviews and real-world DevOps work

Module 5: File/Folder Permissions in Linux

5.1 Why Permissions Matter
In a multi-user system, Linux enforces strict access controls to:

    • Prevent unauthorized data access
    • Protect system files from accidental changes
    • Enforce isolation and
privacy Linux uses:
    • User (u) – File owner
    • Group (g) – Group with shared access
    • Others (o) – Everyone else
    • Permission types – r (read), w (write), x (execute)

⬛ 5.2 Viewing Permissions with ls -l
ls -l myfile.txt
Output:
-rwxr-xr-- 1 aditya devops 4096 Apr 1 12:00 myfile.txt
Explanation:

    • - = regular file (d for directory, l for symlink)
    • rwx = user (owner) permissions
    • r-x = group permissions
    • r-- = others' permissions

5.3 Changing Permissions with chmod
Numeric (Octal) Method:
chmod 755 script.sh

Entity Binary Octal Meaning
rwx 111 7 Read, Write, Execute
rw- 110 6 Read, Write
r-- 100 4 Read Only

   z‘’ Examples:
chmod 700 secret.txt # Only owner can access
chmod 644 file.txt # Owner can write, others read-only
Symbolic Method:
chmod u+x file.sh # Add execute to user
chmod go-r file.txt # Remove read from group and others

5.4 Changing Ownership with chown
chown user file
chown user:group
file Examples:
chown devops:admins script.sh

5.5 Changing Group Ownership with chgrp
chgrp devops file.txt

5.6 Understanding Default umask
umask defines default permissions for new files/directories.

Default Mask File Permission Directory Permission

0022  644 (rw-r--r--) 755 (rwxr-xr-x)

View & Change:
Umask
umask 0077

5.7 Special Permissions: SUID, SGID, Sticky Bit
◆ SUID (Set User ID)

    • When executed, runs with file owner's privileges
    • Common for commands needing root temporarily (e.g. passwd)
chmod u+s /usr/bin/passwd
ls -l /usr/bin/passwd
# -rwsr-xr-x

◆ SGID (Set Group ID)
    • On files: runs with file group’s permissions
    • On directories: new files inherit the group of the directory

chmod g+s /shared
ls -ld /shared
# drwxr-sr-x

◆ Sticky Bit
    • Applied on directories to restrict deletion to owner only
    • Common in /tmp

chmod +t /shared/tmp
ls -ld /shared/tmp
# drwxrwxrwt

5.8 Real-World Use Cases

Scenario                  Solution

Secure temp storage       Use sticky bit

Share folder but protect group ownership Use SGID on folder

Scenario                              Solution
Limit command execution               Use chmod, chown, sudo
Run scripts as root without sudo      Use SUID carefully (only on safe binaries)

5.9 Access Control Lists (ACLs)
ACLs offer granular permission beyond owner/group/others.
Enable ACLs (if not default):
mount -o remount,acl /
Set ACLs:
setfacl -m u:devops:r-- file.txt
getfacl file.txt

5.10 Directory Permissions Explained

Permission Effect

r  List contents

w  Create, delete, rename files

x  Access files inside (requires r to list them)

9„•.˙ A user can access a file only if they have execute permission on all parent
directories.

5.11 View All Users' Access with namei
namei -l /var/www/html/index.html
Shows permissions on each directory in the path.

5.12 Permission Troubleshooting Tips

Problem            Cause

Permission denied  No x on directory or no r on file

Operation not permitted File owned by root/user has no rights

Cannot delete      Sticky bit or wrong w permission

•••••• Use ls -l, namei, stat, getfacl to debug.

5.13 Summary

Linux permissions are the foundation of a secure system. Mastering chmod, chown, umask,
ACLs, and special bits like SUID/SGID/sticky gives you surgical control over who can do
what and protects systems from misconfiguration or intrusion.

Module 5: File/Folder Permissions in Linux – Ultra Deep Dive

5.1 Why Permissions Matter
In a multi-user system, Linux enforces strict access controls to:

    • Prevent unauthorized data access
    • Protect system files from accidental changes
    • Enforce isolation and
privacy Linux uses:
    • User (u) – File owner
    • Group (g) – Group with shared access
    • Others (o) – Everyone else
    • Permission types – r (read), w (write), x (execute)

5.2 Viewing Permissions with ls -l
ls -l myfile.txt
Output:
-rwxr-xr-- 1 aditya devops 4096 Apr 1 12:00 myfile.txt
Explanation:

    • - = regular file (d for directory, l for symlink)
    • rwx = user (owner) permissions
    • r-x = group permissions
    • r-- = others' permissions

5.3 Changing Permissions with
chmod Numeric (Octal) Method:
chmod 755 script.sh

  Entity Binary Octal Meaning
  rwx 111 7 Read, Write, Execute
  rw- 110 6 Read, Write
  r-- 100 4 Read Only
   z‘’ Examples:
chmod 700 secret.txt # Only owner can access
chmod 644 file.txt # Owner can write, others read-only
Symbolic Method:
chmod u+x file.sh # Add execute to user
chmod go-r file.txt # Remove read from group and others

5.4 Changing Ownership with chown
chown user file
chown user:group
file Examples:
chown devops:admins script.sh

5.5 Changing Group Ownership with chgrp
chgrp devops file.txt

5.6 Understanding Default umask
umask defines default permissions for new files/directories.

Default Mask File Permission Directory Permission

0022        644 (rw-r--r--) 755 (rwxr-xr-x)

View & Change:

umask

umask 0077

5.7 Special Permissions: SUID, SGID, Sticky Bit
◆ SUID (Set User ID)

    • When executed, runs with file owner's privileges
    • Common for commands needing root temporarily (e.g. passwd)
chmod u+s /usr/bin/passwd
ls -l /usr/bin/passwd
# -rwsr-xr-x

◆ SGID (Set Group ID)
    • On files: runs with file group’s permissions
    • On directories: new files inherit the group of the directory

chmod g+s /shared
ls -ld /shared
# drwxr-sr-x

◆ Sticky Bit
    • Applied on directories to restrict deletion to owner only
    • Common in /tmp

chmod +t /shared/tmp
ls -ld /shared/tmp
# drwxrwxrwt

5.8 Real-World Use Cases

Scenario                  Solution

Secure temp storage       Use sticky bit

Share folder but protect group ownership Use SGID on folder

Scenario                               Solution
Limit command execution                Use chmod, chown, sudo
Run scripts as root without sudo       Use SUID carefully (only on safe binaries)

5.9 Access Control Lists (ACLs)
ACLs offer granular permission beyond owner/group/others.
Enable ACLs (if not default):
mount -o remount,acl /
Set ACLs:
setfacl -m u:devops:r-- file.txt
getfacl file.txt

5.10 Directory Permissions Explained

Permission Effect

r        List contents

w        Create, delete, rename files

x        Access files inside (requires r to list them)

A user can access a file only if they have execute permission on all parent directories.

5.11 View All Users' Access with namei
namei -l /var/www/html/index.html
Shows permissions on each directory in the path.

5.12 Permission Troubleshooting Tips

Problem                 Cause

Permission denied       No x on directory or no r on file

Problem        Cause

Operation not permitted File owned by root/user has no rights

Cannot delete  Sticky bit or wrong w permission

Use ls -l, namei, stat, getfacl to debug.

⬛ 5.13 Summary

Linux permissions are the foundation of a secure system. Mastering chmod, chown, umask,
ACLs, and special bits like SUID/SGID/sticky gives you surgical control over who can do
what and protects systems from misconfiguration or intrusion.

Module 6: User and Group Management in Linux
6.1 Why User & Group Management Is Critical
In multi-user systems like servers, CI/CD machines, and production boxes, managing access
based on roles, privileges, and group policies ensures:

    • Accountability
    • Least privilege enforcement
    • Security hardening
    • Separation of duties

◆ Section 1: Understanding User Accounts

◆ Types of Users

User Type Description

Root  Superuser (UID=0) – full control

System Users Non-login accounts for services (e.g., nginx, mysql)

Regular Users Interactive human users (UID >= 1000 on most distros)
System users can be seen using awk -F: '$3 < 1000' /etc/passwd

◆ User Account Fields (/etc/passwd)
Each line:
username:x:UID:GID:comment:home:shell
Example:
aditya:x:1001:1001:Aditya Jaiswal:/home/aditya:/bin/bash

    • 
...
```

<sub>Source: cloud_computing/Comprehensive Guide to Linux; linux/Linux and Shell Scripting Interview Q&A</sub>

## 123. 1 What is systemd?

```text
systemd is a system and service manager for Linux, responsible for:

    • Bootstrapping the user space and bringing the system to operational state
    • Managing system services (nginx, docker, ssh, etc.)
    • Tracking system states and dependencies
    • Offering powerful tools like logging, socket activation, timers, and targets
It replaces traditional init systems with a parallel, dependency-aware boot-up sequence.

10.2 systemd Components Overview

Component Purpose

unit    Basic object that systemd handles (e.g., service, mount, device)

service Unit for background daemons

target  Group of units to reach a system state

timer   Replaces cron

socket  Listens for events before starting services

journal Logging system

cgroups Resource control and monitoring

10.3 Common systemctl
Commands Start, stop, enable,
disable services
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx

sudo systemctl enable nginx
sudo systemctl disable nginx
Check status
systemctl status nginx
List all active services
systemctl list-units --type=service
Show all services (even inactive)
systemctl list-unit-files --type=service

10.4 Analyzing the Boot
Process Check boot duration
systemd-analyze
Breakdown by service
systemd-analyze blame

10.5 systemd Unit Types
Type Description
.service System daemon or app
.socket Socket-activated services
.target Boot goal or group
.mount Mount points
.timer Scheduled jobs
.path File path triggers
.device Devices like /dev/sda1

10.6 Anatomy of a Service Unit File

    Example: /etc/systemd/system/custom.service
[Unit]
Description=My Custom Service
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 /opt/myscript.py

    Restart=on-failure
User=ubuntu

[Install]
WantedBy=multi-user.target

    Key Sections:
         • [Unit]: Meta and dependencies
         • [Service]: Execution details
         • [Install]: Enable

    rules Enable and start it:
sudo systemctl daemon-reexec
sudo systemctl enable --now custom.service

    10.7 Reloading After Editing Unit Files
Whenever you change a .service or .target file:
sudo systemctl daemon-reload To

    reenable and start:
sudo systemctl restart myservice

    10.8 systemd Targets

Targets are like runlevels.
Examples:

Target     Purpose

default.target The default boot target

graphical.target GUI mode

multi-user.target Command-line multi-user mode

rescue.target Single-user rescue mode

emergency.target Minimal emergency shell

Set a different default:
sudo systemctl set-default multi-user.target

10.9 Logging with journalctl
View service logs:
journalctl -u nginx
View system boot logs:
journalctl -b
Follow logs in real time:
journalctl -f
Show logs by date:
journalctl --since "2 hours ago"

10.10 Timers: systemd Replacement for cron
Example timer to run a script every day:
backup.service
[Unit]
Description=Run backup script

[Service]

Type=oneshot
ExecStart=/opt/backup.sh
backup.timer
[Unit]
Description=Daily backup

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
Enable and start:
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer
List timers:
systemctl list-timers

10.11 Debugging systemd Issues

Problem  Check

Service not starting systemctl status, journalctl -xe

Unit file not found Check location and filename

ExecStart path wrong Ensure full path and permissions

Permission issues Use correct User= in service

10.12 Best Practices
    • Avoid editing unit files in /lib/systemd/ — use /etc/systemd/ instead
    • Use Restart=on-failure for long-running services
    • Use ExecStartPre and ExecStartPost for setup/cleanup
    • Set User= to avoid running as root unless required
    • Monitor and manage timers instead of relying on cron

    10.13 Summary
systemd is much more than a service manager — it’s a full init and event-based framework for

    Linux. Mastering systemctl, .service files, journalctl, targets, and timers will allow you to
    manage, troubleshoot, and automate Linux systems reliably and professionally.

    Module 11: Disk, Partitioning, LVM, and Filesystems – Ultra Deep Dive

11.1 Introduction to Linux Storage Architecture
Linux treats all storage devices as files (e.g., /dev/sda, /dev/nvme0n1) and uses layers to
abstract and manage storage:
Block Devices → Partitions → Filesystems → Mount Points

          ↳ LVM/RAID

11.2 Identify Attached Disks
lsblk – Block device listing
lsblk -f
fdisk -l – View partitions on all disks
sudo fdisk -l
blkid – Get UUIDs and labels
sudo blkid
df -h – Filesystem usage
df -h
du -sh – Directory size
du -sh /var/log

11.3 Partitioning Disks with
fdisk Create partitions
sudo fdisk /dev/sdb
Within fdisk:

    • n: new partition
    • p: primary
    • w: write changes
    • d: delete
    • t: change type

         • q: quit without saving
    Format new partition
sudo mkfs.ext4 /dev/sdb1

    11.4 Mounting Filesystems
    Manual mount
sudo mount /dev/sdb1 /mnt
    Unmount
sudo umount /mnt
    Persistent mount via /etc/fstab
UUID=1234-5678 /mnt/data ext4 defaults 0 2
    View current mounts
mount | grep /mnt

    11.5 Filesystem Types
     FilesysteDmescription
     ext4 Most common for Linux, journaling
     xfs High performance, RHEL default
     btrfs Modern, snapshots, compression
     ntfs Windows filesystem (read-write via ntfs-3g)
     vfat USB/SD card compatibility
Create filesystem:
mkfs.ext4 /dev/sdc1
mkfs.xfs /dev/sdd1

    11.6 Logical Volume Manager (LVM)

Why LVM?
    • Combine multiple disks
    • Resize volumes dynamically
    • Snapshots and cloning
    • Thin provisioning

LVM Architecture
Physical Volume (PV) → Volume Group (VG) → Logical Volume (LV)

11.7 Step-by-Step LVM Setup
1. Create Physical Volume
sudo pvcreate /dev/sdb1 /dev/sdc1
2. Create Volume Group
sudo vgcreate datavg /dev/sdb1 /dev/sdc1
3. Create Logical Volume
sudo lvcreate -L 10G -n datalv datavg
4. Format and mount LV
sudo mkfs.ext4 /dev/datavg/datalv
sudo mkdir /data
sudo mount /dev/datavg/datalv /data

11.8 Resizing Volumes
Increase size of Logical
Volume
sudo lvextend -L +5G /dev/datavg/datalv
sudo resize2fs /dev/datavg/datalv
Shrink (careful!)
sudo umount /data
sudo e2fsck -f /dev/datavg/datalv
sudo resize2fs /dev/datavg/datalv 5G

sudo lvreduce -L 5G /dev/datavg/datalv
sudo mount /data

11.9 LVM Snapshots
Create snapshot
sudo lvcreate -s -L 1G -n datasnap /dev/datavg/datalv
Mount snapshot for backup
sudo mount /dev/datavg/datasnap /mnt/snapshot
Delete snapshot
sudo lvremove /dev/datavg/datasnap

11.10 LVM Thin Provisioning
Useful for allocating space on demand:
lvcreate --type thin-pool -L 20G -n thinpool datavg
lvcreate -V 10G -T datavg/thinpool -n thinvol
mkfs.ext4 /dev/datavg/thinvol

11.11 Monitoring and Managing LVM

Command    Purpose

pvs        List physical volumes

vgs        Volume group summary

lvs        Logical volume summary

lvdisplay  Detailed LV info

vgextend, vgreduce Modify volume groups

lvremove, vgremove Delete LVs and VGs

11.12 RAID Overview (Optional Add-on)

         • RAID 0: Striping (fast, no redundancy)
         • RAID 1: Mirroring
         • RAID 5: Striping + Parity
         • RAID 10: Mirrored +
    Striped Tool: mdadm
Create RAID 1:
mdadm --create --verbose /dev/md0 --level=1 --raid-devices=2 /dev/sdb1 /dev/sdc1

    11.13 Filesystem Check & Repair
sudo fsck /dev/sdb1
sudo fsck -y /dev/datavg/datalv
Schedule regular checks via /etc/fstab:
UUID=... /data ext4 defaults 0 2

    11.14 Automounting with systemd
Create mount unit /etc/systemd/system/data.mount
[Unit]
Description=Mount LVM Volume

[Mount] What=/dev/datavg/datalv
    Where=/data

Type=ext4
[Install]
WantedBy=multi-user.target

    Enable it:
systemctl daemon-reload
systemctl enable data.mount

11.15 Summary
Linux disk and volume management is highly flexible through fdisk, mkfs, mount options,
and the Logical Volume Manager (LVM). By understanding how to partition disks, create
filesystems, manage LVM snapshots, and automate mounts, you're equipped to handle real-
world infrastructure and production storage systems.

Module 12: Linux Security

12.1 Layers of Linux Security
Linux security can be enforced through multiple mechanisms:

    • User and group ownership
    • File permissions and ACLs
    • Pluggable Authentication Modules (PAM)
    • Mandatory Access Control (SELinux, AppArmor)
    • Network firewalls (iptables/nftables)
    • Service-level isolation (systemd, containers)

12.2 File and Directory Security
File Permissions Recap
chmod 644 file.txt # Owner rw-, group r--, others r--
chmod 700 ~/.ssh # Owner full, no access to others
Set Permissions with Symbolic Mode
chmod u+rwx,g-r,o-r file.txt
Ownership
chown user:group file.txt
View recursive permissions
ls -lR /secure_dir

12.3 Access Control Lists (ACLs)
ACLs offer per-user or per-group file permissions beyond the traditional model.
Set ACL
setfacl -m u:john:rw file.txt
View ACL
getfacl file.txt

12.4 sudo and Privilege Management

Limit who can run what as root.
Edit safely
visudo
Allow specific command
john ALL=(ALL) /usr/sbin/service nginx restart
Add user to sudo group
usermod -aG sudo john

12.5 PAM – Pluggable Authentication Modules
Used for:

    • Login policies
    • Password complexity
    • Account lockout
Example: Lock account after failed login attempts
vim /etc/pam.d/common-auth
Add:
auth required pam_tally2.so deny=5 unlock_time=300

12.6 Password Policy & Account
Expiry Password aging
chage -M 90 -W 10 john
Expire user account on a date
chage -E 2025-12-31 john

12.7 Detecting and Managing SUID/SGID Files
SUID/SGID can be dangerous if misused.
Find SUID binaries
find / -perm -4000 -type f 2>/dev/null

Find world-writable files
find / -type f -perm -o+w 2>/dev/null

12.8 Logging and Audit
Monitor logins and authentication
last
lastb
journalctl -u ssh
Use auditd for system-wide auditing
auditctl -w /etc/passwd -p wa -k passwd_watch
ausearch -k passwd_watch

12.9 SELinux (Security Enhanced Linux)
Mandatory Access Control for RHEL-based systems.
Status
getenforce
sestatus
Modes:

    • Enforcing (default): Denies unauthorized access
    • Permissive: Logs violations only
    • Disabled: No policy applied
Set to permissive temporarily
setenforce 0
Change context of a file
chcon -t httpd_sys_content_t index.html
Restore default SELinux context
restorecon -Rv /var/www/html

12.10 AppArmor (Ubuntu-based MAC)
Check AppArmor status
aa-status
Manage profiles
aa-complain /etc/apparmor.d/usr.sbin.mysqld
aa-enforce /etc/apparmor.d/usr.sbin.mysqld

12.11 Firewalls with iptables / firewalld /
nftables Basic iptables examples
Allow SSH
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
Drop ICMP ping
iptables -A INPUT -p icmp -j DROP
List rules
iptables -L -v -n
Persist rules
iptables-save > /etc/iptables/rules.v4

Using firewalld (RHEL/Fedora)
firewall-cmd --get-zones
firewall-cmd --add-service=http --permanent
firewall-cmd --reload

nftables (modern replacement for iptables)
nf t list ruleset
nf t add rule inet filter input tcp dport 22 accept

12.12 Port Scanning and Intrusion Detection

Detect open ports
ss -tuln
nmap -sT localhost
Install fail2ban
sudo apt install fail2ban
Auto-ban repeated failed SSH attempts.

12.13 Kernel Hardening with
sysctl View settings
sysctl -a
Block IP spoofing
echo "net.ipv4.conf.all.rp_filter = 1" >> /etc/sysctl.conf
sysctl -p

12.14 Service Isolation and Hardening
Use systemd directives in .service
files: [Service]
ProtectSystem=full
ProtectHome=yes
PrivateTmp=yes
NoNewPrivileges=yes
These restrict filesystem access, prevent privilege escalation, and isolate services.

12.15 Summary
Securing a Linux system is a layered process. You must combine:

    • Proper user/group permission hygiene
    • Privilege limitation via sudo and PAM
    • Mandatory access controls with SELinux/AppArmor

         • Network filtering via iptables/nftables
         • Logging and monitoring for proactive defense
Mastering these tools will enable you to deploy hardened Linux 
...
```

<sub>Source: cloud_computing/Comprehensive Guide to Linux; linux/Linux and Shell Scripting Interview Q&A</sub>

## 124. 1 What Is Shell Scripting?

```text
A shell script is a plain text file containing commands to be executed by the shell interpreter
(e.g., bash, sh, zsh). It automates repetitive tasks like system updates, backups, file parsing,
CI/CD workflows, and server health checks.

9.2 Shell Types

Shell  Path                   Description

Bourne shell /bin/sh          Original Unix shell

Bash   /bin/bash Most widely used shell

Zsh    /bin/zsh Advanced user shell

Fish   /usr/bin/fish Friendly interactive shell

Most scripting is done in bash, which we'll use throughout this module.

9.3 Writing Your First Shell
Script hello.sh
#!/bin/bash
echo "Hello, world!"
Make it executable:
chmod +x hello.sh
./hello.sh

9.4 Variables and Data Types
name="DevOps Shack"
echo "Welcome to $name"
Environment variables:
echo $HOME

export MYVAR="value"
Read input:
read -p "Enter your name: " username
echo "Hello $username"

9.5 Conditionals
if [ $age -ge 18 ]; then
 echo "You are eligible"
else
 echo "Not eligible"
fi
Numeric operators:

    • -eq, -ne, -gt, -lt, -ge, -le
String comparison:
if [ "$user" = "admin" ]; then
 echo "Welcome Admin"
fi

9.6 File Test Operators
if [ -f myfile.txt ]; then
 echo "File exists"
fi

Test Description

-f  Regular file

-d  Directory

-e  Exists

-r, -w, - Readable, writable, executable
x

9.7 Loops
For loop
for i in {1..5}; do
 echo "Count $i"
done
While loop
counter=1
while [ $counter -le 5 ]; do
 echo "Count $counter"
 ((counter++))
done
Until loop
until [ "$input" = "yes" ]; do
 read -p "Type yes to continue: " input
done

9.8 Case Statement
read -p "Enter choice: " choice
case $choice in
 start) echo "Starting service...";;
 stop) echo "Stopping service...";;
 *) echo "Invalid";;
esac

9.9 Functions in Shell
greet() {
 echo "Hello, $1"
}

greet "DevOps"
Return values:
bash
CopyEdit
sum() {
 return $(($1 + $2))
}
sum 3 5
echo $?

9.10 Script Arguments
echo "Script name: $0"
echo "First arg: $1"
echo "All args: $@"
Loop through all:
for arg in "$@"; do
 echo "Arg: $arg"
done

9.11 Exit Codes and Error Handling
cp file1.txt file2.txt
if [ $? -ne 0 ]; then
 echo "Copy failed"
 exit 1
fi
Use set for strict error checking:
set -euo pipefail

9.12 Logging and Redirection
echo "Info message" >> logfile.txt
echo "Error occurred" 2>> error.log
Suppress output:
command > /dev/null 2>&1

9.13 Cron Jobs – Task Scheduling
Edit crontab:
crontab -e
Format:
* * * * * /path/to/script.sh
Field order:
min hour day month weekday command
Example:
0 2 * * * /backup/backup.sh
List cron jobs:
crontab -l

9.14 Real-World Examples
Website Health Check
#!/bin/bash
URL="https://example.com"
STATUS=$(curl -s -o /dev/null -w "%{http_code}" $URL)
if [ $STATUS -ne 200 ]; then
fi

Disk Usage Alert
#!/bin/bash
USAGE=$(df / | grep / | awk '{ print $5 }' | sed 's/%//g')
if [ $USAGE -gt 80 ]; then
fi
S3 Backup
#!/bin/bash
tar -czf /tmp/backup.tar.gz /var/www
aws s3 cp /tmp/backup.tar.gz s3://mybucket/backups/

9.15 Best Practices
    • Always start with #!/bin/bash
    • Use set -euo pipefail for safety
    • Validate inputs (if [ -z "$1" ])
    • Use logging and timestamps
    • Use trap to handle signals (trap 'cleanup' EXIT)
    • Keep scripts readable, modular, and version controlled

9.16 Summary
Shell scripting is the foundation of DevOps and automation. It empowers you to
interact with the OS, write CI/CD logic, monitor systems, manage backups, and much
more — all using native Linux tools.

Module 10: Systemd and Service Management – Ultra Deep Dive
```

<sub>Source: cloud_computing/Comprehensive Guide to Linux; linux/Linux and Shell Scripting Interview Q&A</sub>

## 125. 4 Why Use Linux?

```text
Use Case Example

Servers   95% of public cloud workloads (e.g., Ubuntu, RHEL, Amazon Linux)

Desktops Ubuntu, Fedora, Pop!_OS

Mobile    Android is Linux-based

Embedded Routers, TVs, Raspberry Pi

Containers Alpine Linux, BusyBox

Supercomputi1n0g0% of top 500 supercomputers run Linux

1.5 Key Benefits of Linux

Feature   Explanation

Open Source Modify, inspect, and redistribute freely

Customizability Build your own Linux distro (e.g., Arch, Gentoo)

Security  Powerful access control and namespaces

Community Millions of contributors worldwide

Package Ecosysteampt, yum, snap, flatpak, pacman

CLI Proficiency Rich shell environments (bash, zsh, fish)

1.6 Linux vs Windows – Deep Comparison

Feature Linux                           Windows

Source CodeOpen                         Closed

User InterfacGeUI + CLI                 GUI-focused

Security ModPeelrmissions + Root + SELinux ACL + UAC

Updates Modular, less rebooting         Frequent reboots

Virus Risk Lower                        Higher

Feature           Linux                      Windows

Performance Lightweight, scalable            Heavy on resources

Target Users Developers, sysadmins, hackers General consumers

1.7 The Philosophy Behind Linux
    • Everything is a File: Devices, sockets, pipes, configs — all treated as files
    • Small is Beautiful: Programs do one thing and do it well
    • Text is the Universal Interface: Use plain-text config files, scripts, and logs
    • Transparency: Logs, processes, services — everything is inspectable

1.8 Linux Distributions (Distros)

A distribution = Linux Kernel + Package Manager + Default Utilities + Desktop/CLI + System
Configs

Popular Distros:

Category          Examples

General Use       Ubuntu, Debian, Fedora

Enterprise        Red Hat (RHEL), SUSE, Oracle Linux

Lightweight       Alpine, Arch, Puppy Linux

Cloud/Server      Ubuntu Server, Amazon Linux, CentOS Stream
```

<sub>Source: cloud_computing/Comprehensive Guide to Linux; linux/Linux and Shell Scripting Interview Q&A</sub>

## 126. 1 What is Linux?

```text
Linux is a powerful, open-source Unix-like operating system kernel first developed by Linus
Torvalds in 1991. Unlike Windows or macOS, which are proprietary OSes, Linux is part of a
broader ecosystem where freedom, modularity, and transparency are core principles.
◆ Technical Definition:
Linux = A monolithic kernel at the core of a Unix-like OS.
GNU/Linux = Linux kernel + GNU tools/utilities (bash, coreutils, etc.)
◆ Characteristics:

• Multitasking
• Multi-user support
• Portability across architectures (x86, ARM, RISC-V, etc.)
• Security via permission models, namespaces, cgroups
• Stability and Uptime (often runs for years without reboot)

1.2 History of Linux – A Revolution Born from Minix

Year Milestone

1969 UNIX created at Bell Labs

1983 Richard Stallman launches GNU Project

1987  MINIX (educational Unix-like OS) released by Andrew
1991  Tanenbaum
      Linus Torvalds writes Linux kernel for x86 on MINIX

1992 Linux licensed under GPL (v2) — becoming truly open-source

1994 Linux 1.0 released

2000s Enterprise adoption grows (Red Hat, SUSE)

2010s+ Cloud, IoT, Android, WSL, Containers use Linux extensively

1.3 GNU vs Linux vs UNIX vs POSIX
    • GNU (GNU’s Not Unix): Open-source tools intended to replace UNIX tools.
    • Linux: Just the kernel originally. GNU + Linux = GNU/Linux (complete OS).
    • UNIX: Proprietary operating systems like Solaris, AIX, HP-UX.
    • POSIX: A standard for UNIX compatibility.

„•˙.9 Think of Linux as a LEGO set — you can assemble your own operating system the
way you want.
```

<sub>Source: cloud_computing/Comprehensive Guide to Linux; linux/Linux and Shell Scripting Interview Q&A</sub>

## 127. SSH Tunneling

```text
ssh -L local_port:remote_host:remote_port
user@hostname
```

<sub>Source: cloud_computing/comands</sub>

## 128. SSH Key Authentication

```text
ssh-keygen -t rsa
ssh-copy-id user@hostname
```

<sub>Source: cloud_computing/comands</sub>

## 129. File Permissions

```text
chmod +x filename
chown user:group filename
```

<sub>Source: cloud_computing/comands</sub>

## 130. Create Symbolic Link

```text
ln -s /path/to/source /path/to/link
```

<sub>Source: cloud_computing/comands</sub>

## 131. SSH Configurations

```text
nano ~/.ssh/config
```

<sub>Source: cloud_computing/comands</sub>

## 132. diff - Compare two files line by line.

```text
23.tar - Archive files into a tarball.
                24.zip/unzip - Compress and extract ZIP files.
                25.df - Display disk space usage.
                26.du - Display directory size.
                27.top - Monitor system processes in real time.
                28.ps - Display active processes.
                29.kill - Terminate a process by its PID.
                30.ping - Check network connectivity.
                31.wget - Download files from the internet.
                32.curl - Transfer data from or to a server.
                33.scp - Securely copy files between systems.
                34.rsync - Synchronize files and directories.

Advanced Linux Commands

    35.awk - Text processing and pattern scanning.
    36.sed - Stream editor for filtering and transforming text.
    37.cut - Remove sections from each line of a file.
    38.tr - Translate or delete characters.
    39.xargs - Build and execute command lines from standard input.
    40.ln - Create symbolic or hard links.
    41.df -h - Display disk usage in human-readable format.
    42.free - Display memory usage.
    43.iostat - Display CPU and I/O statistics.
    44.netstat - Network statistics (use ss as modern alternative).
    45.ifconfig/ip - Configure network interfaces (use ip as modern alternative).
    46.iptables - Configure firewall rules.
    47.systemctl - Control the systemd system and service manager.
    48.journalctl - View system logs.
    49.crontab - Schedule recurring tasks.
    50.at - Schedule tasks for a specific time.
    51.uptime - Display system uptime.
    52.whoami - Display the current user.
    53.users - List all users currently logged in.
    54.hostname - Display or set the system hostname.
    55.env - Display environment variables.
    56.export - Set environment variables.

Networking Commands

    57.ip addr - Display or configure IP addresses.
    58.ip route - Show or manipulate routing tables.
    59.traceroute - Trace the route packets take to a host.
    60.nslookup - Query DNS records.
    61.dig - Query DNS servers.
    62.ssh - Connect to a remote server via SSH.
    63.ftp - Transfer files using the FTP protocol.
    64.nmap - Network scanning and discovery.
    65.telnet - Communicate with remote hosts.
    66.netcat (nc) - Read/write data over networks.

File Management and Search

    67.locate - Find files quickly using a database.
    68.stat - Display detailed information about a file.

    69.tree - Display directories as a tree.
    70.file - Determine a file’s type.
    71.basename - Extract the filename from a path.
    72.dirname - Extract the directory part of a path.

System Monitoring

    73.vmstat - Display virtual memory statistics.
    74.htop - Interactive process viewer (alternative to top).
    75.lsof - List open files.
    76.dmesg - Print kernel ring buffer messages.
    77.uptime - Show how long the system has been running.
    78.iotop - Display real-time disk I/O by processes.

Package Management

    79.apt - Package manager for Debian-based distributions.
    80.yum/dnf - Package manager for RHEL-based distributions.
    81.snap - Manage snap packages.
    82.rpm - Manage RPM packages.

Disk and Filesystem

    83.mount/umount - Mount or unmount filesystems.
    84.fsck - Check and repair filesystems.
    85.mkfs - Create a new filesystem.
    86.blkid - Display information about block devices.
    87.lsblk - List information about block devices.
    88.parted - Manage partitions interactively.

Scripting and Automation

    89.bash - Command interpreter and scripting shell.
    90.sh - Legacy shell interpreter.
    91.cron - Automate tasks.
    92.alias - Create shortcuts for commands.
    93.source - Execute commands from a file in the current shell.

Development and Debugging

    94.gcc - Compile C programs.
    95.make - Build and manage projects.
    96.strace - Trace system calls and signals.
    97.gdb - Debug programs.
    98.git - Version control system.
    99.vim/nano - Text editors for scripting and editing.

Other Useful Commands

100.  uptime - Display system uptime.
101.  date - Display or set the system date and time.
102.  cal - Display a calendar.
103.  man - Display the manual for a command.
104.  history - Show previously executed commands.
105.  alias - Create custom shortcuts for commands.

Basic Git Commands

Git is your code time machine. It tracks every change, enables team collaboration without
conflicts, and lets you undo mistakes. These commands help manage source code versions
like a professional developer.

    1. git init
         Initializes a new Git repository in the current directory.
         Example: git init

    2. git clone
         Copies a remote repository to the local machine.
         Example: git clone https://github.com/user/repo.git

    3. git status
         Displays the state of the working directory and staging area.
         Example: git status

    4. git add
         Adds changes to the staging area.
         Example: git add file.txt

    5. git commit
         Records changes to the repository.
         Example: git commit -m "Initial commit"

    6. git config
         Configures user settings, such as name and email.
         Example: git config --global user.name "Your Name"

    7. git log
         Shows the commit history.
         Example: git log

    8. git show
         Displays detailed information about a specific commit.
         Example: git show <commit-hash>

    9. git diff
         Shows changes between commits, the working directory, and the staging area.
         Example: git diff

    10.git reset
         Unstages changes or resets commits.
         Example: git reset HEAD file.txt

Branching and Merging

    11.git branch
         Lists branches or creates a new branch.
         Example: git branch feature-branch

    12.git checkout
         Switches between branches or restores files.
         Example: git checkout feature-branch

    13.git switch
         Switches branches (modern alternative to git checkout).
         Example: git switch feature-branch

    14.git merge
         Combines changes from one branch into another.
         Example: git merge feature-branch

    15.git rebase
         Moves or combines commits from one branch onto another.
         Example: git rebase main

    16.git cherry-pick
         Applies specific commits from one branch to another.
         Example: git cherry-pick <commit-hash>

Remote Repositories

    17.git remote
         Manages remote repository connections.
         Example: git remote add origin https://github.com/user/repo.git

    18.git push
         Sends changes to a remote repository.
         Example: git push origin main

    19.git pull
         Fetches and merges changes from a remote repository.
         Example: git pull origin main

    20.git fetch
         Downloads changes from a remote repository without merging.
         Example: git fetch origin

    21.git remote -v
         Lists the URLs of remote repositories.
         Example: git remote -v

Stashing and Cleaning

    22.git stash
         Temporarily saves changes not yet committed.
         Example: git stash

    23.git stash pop
         Applies stashed changes and removes them from the stash list.
         Example: git stash pop

    24.git stash list
         Lists all stashes.
         Example: git stash list

    25.git clean
         Removes untracked files from the working directory.
         Example: git clean -f

Tagging

    26.git tag
         Creates a tag for a specific commit.
         Example: git tag -a v1.0 -m "Version 1.0"

    27.git tag -d
         Deletes a tag.
         Example: git tag -d v1.0

    28.git push --tags
         Pushes tags to a remote repository.
         Example: git push origin --tags

Advanced Commands

    29.git bisect
         Finds the commit that introduced a bug.
         Example: git bisect start

    30.git blame
         Shows which commit and author modified each line of a file.
         Example: git blame file.txt

    31.git reflog
         Shows a log of changes to the tip of branches.
         Example: git reflog

    32.git submodule
         Manages external repositories as submodules.
         Example: git submodule add https://github.com/user/repo.git

    33.git archive
         Creates an archive of the repository files.
         Example: git archive --format=zip HEAD > archive.zip

    34.git gc
         Cleans up unnecessary files and optimizes the repository.
         Example: git gc

GitHub-Specific Commands

    35.gh auth login
         Logs into GitHub via the command line.
         Example: gh auth login

    36.gh repo clone
         Clones a GitHub repository.
         Example: gh repo clone user/repo

    37.gh issue list
         Lists issues in a GitHub repository.
         Example: gh issue list

    38.gh pr create
         Creates a pull request on GitHub.
         Example: gh pr create --title "New Feature" --body "Description
         of the feature"

    39.gh repo create
         Creates a new GitHub repository.
         Example: gh repo create my-repo

Basic Docker Commands -

Docker packages applications into portable containers - like shipping containers for software.
These commands help build, ship, and run applications consistently across any
environment.

    1. docker --version
         Displays the installed Docker version.
         Example: docker --version

    2. docker info
         Shows system-wide information about Docker, such as the number of containers and
         images.
         Example: docker info

    3. docker pull
         Downloads an image from a Docker registry (default: Docker Hub).
         Example: docker pull ubuntu:latest

    4. docker images
         Lists all downloaded images.
         Example: docker images

    5. docker run
         Creates and starts a new container from an image.
         Example: docker run -it ubuntu bash

    6. docker ps
         Lists running containers.
         Example: docker ps

    7. docker ps -a
         Lists all containers, including stopped ones.
         Example: docker ps -a

    8. docker stop
         Stops a running container.
         Example: docker stop container_name

    9. docker start
         Starts a stopped container.
         Example: docker start container_name

    10.docker rm
         Removes a container.
         Example: docker rm container_name

    11.docker rmi
         Removes an image.
         Example: docker rmi image_name

    12.docker exec
         Runs a command inside a running container.
         Example: docker exec -it container_name bash

Intermediate Docker Commands

13.docker build
    Builds an image from a Dockerfile.
    Example: docker build -t my_image .

14.docker commit
    Creates a new image from a container’s changes.
    Example: docker commit container_name my_image:tag

15.docker logs
    Fetches logs from a container.
    Example: docker logs container_name

16.docker inspect
    Returns detailed information about an object (container or image).
    Example: docker inspect container_name

17.docker stats
    Displays live resource usage statistics of running containers.
    Example: docker stats

18.docker cp
    Copies files between a container and the host.
    Example: docker cp container_name:/path/in/container
    /path/on/host

19.docker rename
    Renames a container.
    Example: docker rename old_name new_name

20.docker network ls
    Lists all Docker networks.
    Example: docker network ls

21.docker network create
    Creates a new Docker network.
    Example: docker network create my_network

22.docker network inspect
    Shows details about a Docker network.
    Example: docker network inspect my_network

23.docker network connect
    Connects a container to a network.
    Example: docker network connect my_network container_name

24.docker volume ls
    Lists all Docker volumes.
  
...
```

<sub>Source: cloud_computing/commands_1; devops_cheatsheet; linux/Linux Commands Sheet</sub>

## 133. How do you mount secrets at build time securely?

```text
# syntax=docker/dockerfile:1.4

RUN --mount=type=secret,id=npm_token \

      NPM_TOKEN=$(cat /run/secrets/npm_token) npm install

                                  a

Secrets are available only during build, not baked into the image.

Verm Q83. What is the USER instruction in Dockerfile?
d Sets the user for all subsequent instructions (RUN, CMD, ENTRYPOINT). Best practice: create a non-
in root user and switch to it before the CMD instruction.
by Arv Q84. What does docker inspect show?

Detailed JSON metadata about a container or image: network settings, volumes, environment

d variables, labels, resource limits, IP addresses, and mount points.
are Q85. What is Docker content trust?
Prep A feature that ensures image integrity and publisher verification using digital signatures. Enable

with DOCKER_CONTENT_TRUST=1. Only signed images can be pulled or run.
```

<sub>Source: devops interview</sub>

## 134. What does the chmod 755 command do?

```text
Verm Sets file permissions: owner gets read+write+execute (7), group gets read+execute (5), others get

 read+execute (5). The 7 = 4+2+1, 5 = 4+0+1.

ind Q3. How do you find all files modified in the last 24 hours?
by Arv find /var/log -mtime -1 -type f

 -mtime -1 means modified less than 1 day ago.

red Q4. What is the difference between > and >> in shell?
Prepa > overwrites the file. >> appends to the file.
```

<sub>Source: devops interview</sub>

## 135. How do you find the top 10 largest files in a directory?

```text
vind du -ah /var/log | sort -rh | head -10
by Ar Q10. What is the difference between kill and kill -9?
d kill sends SIGTERM (15) — a polite request to terminate, allowing cleanup. kill -9 sends
e SIGKILL — immediately terminates; cannot be caught or ignored by the process.
Prepar Q11. How do you create a cron job that runs every 15 minutes?
crontab -e

# Add:

*/15 * * * * /path/to/script.sh
```

<sub>Source: devops interview</sub>

## 136. What is eBPF?

```text
Extended Berkeley Packet Filter — a technology for running sandboxed programs in the Linux
kernel. Enables high-performance networking, observability, and security without kernel modules.
Powers Cilium (Kubernetes networking) and Falco.
```

<sub>Source: devops interview</sub>

## 137. What is grep -r "error" /var/log?

```text
Recursively searches all files in /var/log for the string "error" and prints matching lines with
filename.
```

<sub>Source: devops interview</sub>

## 138. How do you check which process is listening on port 8080?

```text
ss -tlnp | grep 8080
# or
lsof -i :8080
```

<sub>Source: devops interview</sub>

## 139. Can you write a shell script to monitor disk usage?

```text
#!/bin/bash

 THRESHOLD=80
 df -H | grep -vE '^Filesystem|tmpfs|cdrom' | awk '{ print $5 " " $1 }' | while read OUTPUT;
 do
 USAGE=$(echo $OUTPUT | awk '{ print $1}' | cut -d'%' -f1)
 PARTITION=$(echo $OUTPUT | awk '{ print $2 }')
 if [ $USAGE -ge $THRESHOLD ]; then
 echo "WARNING: Disk usage on $PARTITION is ${USAGE}%"
 fi
 done
 This script checks all mounted partitions and alerts if usage exceeds 80%.
```

<sub>Source: devops interview1</sub>

## 140. How would you troubleshoot a high CPU utilization issue?

```text
1) Run 'top' or 'htop' to identify the PID of the high-CPU process. 2) Use 'ps aux --sort=-%cpu | head'
for a snapshot. 3) Run 'strace -p ' to see system calls. 4) Check 'perf top' for kernel-level profiling. 5) Review
application logs for infinite loops or abnormal activity. 6) Check for zombie processes with 'ps aux | grep Z'. 7)
Use 'nice' or 'renice' to lower process priority temporarily.
```

<sub>Source: devops interview1</sub>

## 141. Can you explain the purpose of grep, awk, and sed?

```text
grep: searches for patterns in text. Example: 'grep -i error /var/log/syslog' finds all lines containing
'error'. awk: processes and transforms structured text/columns. Example: 'awk -F: "{print $1}" /etc/passwd'
prints all usernames. sed: stream editor for find-and-replace. Example: 'sed -i s/old/new/g file.txt' replaces all
occurrences of 'old' with 'new' in a file.
```

<sub>Source: devops interview1</sub>

## 142. What are cron jobs, and when would you use them?

```text
Cron jobs are scheduled tasks that run automatically at defined intervals using the cron daemon.
They follow the format: 'minute hour day month weekday command'. Use cases: automated backups, log
rotation, sending reports, database cleanup, health-check pings. Edit with 'crontab -e'. Example: '0 2 * * *
/backup.sh' runs backup.sh at 2 AM daily.
```

<sub>Source: devops interview1</sub>

## 143. What is the difference between a process and a thread?

```text
A process is an independent program with its own memory space, file descriptors, and resources. A
thread is a lightweight unit of execution within a process — threads share the same memory space. Processes
are isolated (one crashing doesn't affect others), while threads communicate faster but a bug in one thread can
crash the entire process.
```

<sub>Source: devops interview; devops interview1</sub>

## 144. What is the difference between soft links and hard links?

```text
A hard link is a direct pointer to the same inode (actual data) on disk — deleting the original file
doesn't remove the data as long as the hard link exists. A soft link (symlink) is a pointer to the file path — if the
original file is deleted, the symlink breaks. Hard links cannot span filesystems or link to directories; symlinks
can.
```

<sub>Source: 100devopsinterview; devops interview1; linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 145. What happens when a Linux server boots?

```text
The boot process follows BIOS/UEFI → Bootloader (GRUB) → Kernel loading → initramfs →
systemd (PID 1) → target units (runlevel). BIOS/UEFI performs hardware POST, GRUB loads the kernel into
memory, the kernel initialises hardware and mounts the root filesystem, then systemd starts all services in
parallel based on unit dependencies.
```

<sub>Source: devops interview1</sub>

## 146. How do Linux file permissions work?

```text
Permissions are shown as 'rwxrwxrwx' — three groups of three: owner, group, others. r=read(4),
w=write(2), x=execute(1). Example: 'chmod 755 file' = owner has rwx, group and others have r-x. 'chown
user:group file' changes ownership. Special bits: setUID (4), setGID (2), sticky bit (1). 'ls -l' shows current
permissions.
```

<sub>Source: devops interview1; linux////Linux Interview Question///</sub>

## 147. How do you check CPU, memory, and disk utilization in Linux?

```text
CPU: 'top' or 'htop' (interactive), 'mpstat -P ALL 1' (per-core stats). Memory: 'free -h'
(human-readable), 'vmstat 1' (real-time). Disk: 'df -h' (disk space), 'du -sh /path' (directory size), 'iostat -x 1' (I/O
stats). Combined: 'sar' for historical data, 'glances' for an all-in-one view.
```

<sub>Source: devops interview1</sub>

## 148. What is the difference between Linux and Unix?

```text
Linux is an open-source Unix-like operating system kernel, while Unix is a proprietary
operating system developed by AT&T Bell Labs. Unix requires a license, whereas Linux is free
and open-source.
```

<sub>Source: devops over all/200 Linux Interview Q&A - Cheat Sheet</sub>

## 149. What is the difference between su and sudo?

```text
su switches the user to the root account, requiring the root password. sudo allows a
permitted user to execute a command as the superuser or another user, requiring the user's
password.
```

<sub>Source: devops over all/200 Linux Interview Q&A - Cheat Sheet</sub>

## 150. Explain the Linux file system hierarchy.

```text
The Linux file system hierarchy is structured in a tree-like format starting from the root
directory (/). Important directories include /bin, /etc, /home, /var, /usr, and /tmp.
```

<sub>Source: devops over all/200 Linux Interview Q&A - Cheat Sheet</sub>

## 151. What is the root account?

```text
The root account is the superuser account in Linux with unrestricted access to all
commands, files, and system resources. It is used for system administration tasks.
```

<sub>Source: devops over all/200 Linux Interview Q&A - Cheat Sheet</sub>

## 152. How do you view running processes in Linux?

```text
Use the ps or top command. For a snapshot:

ps aux

For a dynamic view:

top
```

<sub>Source: devops over all/200 Linux Interview Q&A - Cheat Sheet; linux////Linux Interview Question///</sub>

## 153. How do you display disk usage of directories?

```text
Use the du command:

du -sh /path/to/directory
```

<sub>Source: devops over all/200 Linux Interview Q&A - Cheat Sheet</sub>

## 154. How do you check the current runlevel?

```text
Use the runlevel command:

runlevel
```

<sub>Source: devops over all/200 Linux Interview Q&A - Cheat Sheet</sub>

## 155. How do you list all installed packages in a Debian-based system?

```text
Use the dpkg command:

dpkg --list
```

<sub>Source: devops over all/200 Linux Interview Q&A - Cheat Sheet</sub>

## 156. Using pandas for ETL Processes

```text
● Performing ETL with pandas:
python
import pandas as pd
# Extract data = pd.read_csv('source.csv')
# Transform data['new_column'] = data['existing_column'].apply(lambda x: x * 2)
# Load data.to_csv('destination.csv', index=False)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 157. Data Transformation with Pandas

```text
● Using pandas for data manipulation:
python
import pandas as pd
df = pd.read_csv('data.csv') df['new_column'] = df['existing_column'] * 2 df.to_csv('output.csv', index=False)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 158. Handlers - name: Install Nginx apt

```text
name: nginx state: present notify: Restart Nginx
handlers: - name: Restart Nginx service:
name: nginx state: restarted
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 159. Linux Essentials

```text
Linux is the backbone of DevOps. These commands are used for navigation, file
management, and system monitoring.

Command              Description

ls -l                List files with details

pwd                  Print working directory

cd /path             Change directory

cp src dest          Copy file

mv src dest          Move or rename file

rm -rf dir           Delete file/dir

cat file             Show file content

tail -f log.txt      Stream logs

free -h              Show memory usage

Command                   Description
top                       Show running processes
```

<sub>Source: devops over all/DevOps Cheat Sheet </sub>

## 160. Using watchdog for File System Monitoring

```text
● Monitor changes in a directory:
    python
    from watchdog.observers import Observer
    from watchdog.events import FileSystemEventHandler

    class MyHandler(FileSystemEventHandler):
       def on_modified(self, event):
          print(f'File modified: {event.src_path}')

    event_handler = MyHandler()
    observer = Observer()
    observer.schedule(event_handler, path='path/to/monitor', recursive=False)
    observer.start()

    try:
       while True:
          time.sleep(1)

    except KeyboardInterrupt:
       observer.stop()

    observer.join()
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 161. System Security and Permissions

```text
● umask: Set default permissions for new files.
    umask 022 # Set default permissions to 755 for new files
● chmod: Change file or directory permissions.
    chmod 700 file.txt # Owner only read, write, execute
● chattr: Change file attributes.
    sudo chattr +i file.txt # Make file immutable
● lsattr: List file attributes.
    lsattr file.txt # Show attributes for a file
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 162. Using paramiko for SSH Connections

```text
● Execute commands on a remote server via SSH:
    python
    import paramiko
    client = paramiko.SSHClient()
    client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    client.connect('hostname', username='user', password='your_password')
    stdin, stdout, stderr = client.exec_command('ls -la')
    print(stdout.read().decode())
    client.close()
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 163. Automated Load Testing (Using Apache Benchmark)

```text
Introduction: This script runs load tests using Apache Benchmark (ab) to simulate
traffic on an application. It helps measure the performance and scalability of the
application.

bash

#!/bin/bash

# Target URL
URL="https://your-application-url.com"

# Run Apache Benchmark with 1000 requests and 10 concurrent requests
ab -n 1000 -c 10 $URL
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 164. Data Manipulation and Processing

```text
● paste: Merge lines of files.
    paste file1.txt file2.txt # Combine lines from two files
● join: Join lines of two files on a common field.
    join file1.txt file2.txt # Join files on matching lines
● column: Format text output into columns.
    cat data.txt | column -t # Display data in columns
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 165. Troubleshooting and Debugging

```text
● strace: Trace system calls and signals.
    strace -p 1234 # Trace process with PID 1234
● lsof: List open files by processes.
    lsof -i :8080 # List processes using port 8080
● dmesg: Print kernel ring buffer messages.
    dmesg | tail -10 # View last 10 kernel messages
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 166. Automated Email Reports (Server Health Report)

```text
Introduction: This script generates a server health report using system commands
like top and sends it via email. It helps keep track of server performance and
health.
#!/bin/bash

# Server Health Report
REPORT=$(top -n 1 | head -n 10)

# Send report via email
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 167. Disk and File System Analysis

```text
● lsblk: List block devices.
    lsblk -f # Show filesystems and partitions

● blkid: Display block device attributes.
    sudo blkid # Show UUIDs for devices

● ncdu: Disk usage analyzer with a TUI.
    ncdu / # Analyze root directory space usage
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 168. Using pandas for Data Manipulation

```text
● Load and manipulate data in a CSV file:
    python

    import pandas as pd

    df = pd.read_csv('data.csv')
    print(df.head())

    # Filter data
    filtered_df = df[df['column_name'] > 10]
    print(filtered_df)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 169. Using xml.etree.ElementTree for XML Processing

```text
● Parse an XML file:
    python
    import xml.etree.ElementTree as ET
    tree = ET.parse('data.xml')
    root = tree.getroot()
    for child in root:
       print(child.tag, child.attrib)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 170. Creating a Bash Script with subprocess

```text
● Run shell commands from Python:
    python
    import subprocess
    subprocess.run(['echo', 'Hello, World!'])
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 171. A Git checkout fails with "Permission denied (publickey)". How do you fix it?

```text
• SSH Agent: Use the SSH Agent Plugin to load the correct key:
stage('Checkout') {
 steps {

  sshagent(['github-ssh-key']) {
   checkout scm
  }
 }
}
    • Key Permissions: Verify the key has 600 permissions on the agent.
    • GitHub Access: Confirm the key is added to the GitHub account’s SSH keys.

G. How would you troubleshoot a pipeline that works locally but fails on Jenkins?
Answer:

    • Environment Parity: Replicate the Jenkins environment locally (e.g., Docker image,
         JDK version).

    • Tool Paths: Check installations (e.g., mvn -version, node -v) on the agent.
    • User Permissions: Ensure Jenkins has write access to directories

         (e.g., /var/lib/jenkins/workspace).
    • Proxy Issues: If Jenkins uses a proxy, configure it in Manage Jenkins > Plugin

         Manager > Advanced.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 172. A user can’t access a job despite having permissions. What’s wrong?

```text
• RBAC Misconfiguration: Check folder-level permissions with the Role-Based
         Plugin.

    • Matrix Auth: Verify the user/group is added in Manage Jenkins > Configure Global
         Security.

    • Caching Issues: Restart Jenkins to apply permission changes.
    • AD/LDAP Sync: If using LDAP, ensure group memberships are up-to-date.

7. Plugins s Customization
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 173. Linux File System Structure

```text
The Linux file system is a hierarchical directory structure that starts from the root
(/) directory and branches out to other subdirectories.

Root Directory /

    • The top-level directory of the Linux file system.
    • All files and directories start from here.
    • It is the parent of all other directories.

Standard Directories Under /

Directory    Description
/bin         Essential user binaries (commands): ls, cp, mv, rm, etc.
/sbin        System binaries: Admin-level tools like iptables, reboot, ifconfig.
/boot        Contains bootloader files, Linux kernel (vmlinuz), initrd, GRUB
             config.
/dev         Device files: e.g., /dev/sda, /dev/tty0. Represents hardware devices as
             files.
/etc         System-wide configuration files: e.g., /etc/passwd, /etc/hosts,
             /etc/fstab.
/home        User home directories: /home/riyas, /home/mohan.
/lib         Essential shared libraries for binaries in /bin and /sbin.
/media       Mount point for removable media: USB, CD/DVD auto-mounted here.
/mnt         Used for temporarily mounting file systems manually by the user.
/opt         Optional application packages (e.g., third-party apps like Chrome,
             VMware).
/proc        Virtual filesystem providing process and kernel info (e.g.,
             /proc/cpuinfo).
/root        Home directory of root user. Different from /home/root.
/run         Runtime data since the last boot, like PID files, socket files.
/sys         Virtual filesystem showing kernel info about devices.
/tmp         Temporary files. Cleared on reboot.

Linux for DevOps – Complete Study Guide                           AwaisUmarHayat

/usr              Secondary hierarchy for read-only user data; has subdirs like
/var              /usr/bin, /usr/lib.

                  Variable data like logs, spool files, cache, and emails.

Important /etc Files

File                  Purpose
/etc/passwd           Stores user account information
/etc/shadow           Contains user password hashes
/etc/group            Stores group info
/etc/hostname         Sets system hostname
/etc/fstab            Contains auto-mount information
/etc/hosts            Maps IP addresses to hostnames
/etc/resolv.conf      DNS configuration
/etc/systemd/         Contains service files and system boot configuration

Important /var Subdirectories

Directory         Purpose
/var/log          System log files (important for troubleshooting)
/var/spool        Print and mail spools
/var/tmp          Temp files preserved between reboots
/var/cache        Cached data from applications
/var/www          Web files (for Apache/Nginx servers)

Virtual Filesystems: /proc, /sys, /dev

/proc
    • Dynamic, virtual filesystem.
    • Used to access process info, system uptime, memory stats.
    • Example: cat /proc/cpuinfo, cat /proc/meminfo.

/sys
    • Interfaces with kernel devices.
    • Helps in examining and interacting with hardware.

/dev

Linux for DevOps – Complete Study Guide        AwaisUmarHayat

• Represents devices as files.
• Example: /dev/sda = hard disk, /dev/ttyUSB0 = USB device.

Package & Binary Locations

Path              Use
/bin              Essential system binaries
/usr/bin          Non-essential user commands
/sbin, /usr/sbin  Admin commands
/lib, /usr/lib    Shared libraries
/opt              Third-party packages

Linux File System Hierarchy Diagram

     /

Linux for DevOps – Complete Study Guide  AwaisUmarHayat

     ├── bin
     ├── boot
     ├── dev
     ├── etc
     ├── home
     │ ├── user1
     │ └── user2
     ├── lib
     ├── media
     ├── mnt
     ├── opt
     ├── proc
     ├── root
     ├── run
     ├── sbin
     ├── srv
     ├── sys
     ├── tmp
     ├── usr
     │ ├── bin
     │ ├── lib
     │ └── share
     └── var

        ├── log
        ├── cache
        └── tmp

Key Concepts to Remember

    • Everything in Linux is a file (including hardware and processes).
    • The file system follows FHS (Filesystem Hierarchy Standard).
    • Root (/) is the origin — all other directories are children of it.
    • Separation of concerns: logs, binaries, configs, libraries — all have dedicated

         locations.

Document Prepared: 19 February 2025
```

<sub>Source: linux devops; linux/linux </sub>

## 174. VIM Editor in Linux

```text
What is Vim?

Vim (Vi IMproved) is a modal text editor in Linux. Used for editing config files,
shell scripts, YAML, Docker, Terraform, and more — especially in headless servers
and DevOps workflows. Runs in the terminal and is lightweight, powerful, and
scriptable.

Vim Has 3 Primary Modes

Linux for DevOps – Complete Study Guide                            AwaisUmarHayat

Mode Name         Purpose                  Enter Mode              Exit Mode
1. Normal Mode                                                     Press i, v, or :
                  Default mode — for       Open Vim or
2. Insert Mode    navigation, deleting,    press Esc
                  copying
3. Command-Line                            Press i, I, a, A, o,    Press Esc
Mode              Typing text (like in     O                       Press Enter or Esc
                  Notepad)
                                           Press : from
                  Save, exit, search, run  Normal Mode
                  commands

Normal Mode – The Control Hub

Action                      Key
Move cursor                 h (left), l (right), j (down), k (up)
Word jump                   w (next word), b (previous word)
Start of line               0
End of line                 $
Top of file                 gg
Bottom of file              G
Delete line                 dd
Copy (yank) line            yy
Paste                       p
Undo                        u
Redo                        Ctrl + r

Insert Mode – For Writing or Editing Text

Key               Function

i                 Insert before cursor

I                 Insert at start of line

a                 Insert after cursor

A                 Insert at end of line

o                 Open a new line below

O                 Open a new line above

Once in insert mode, you type normally like any text editor. Press Esc to go back to
Normal Mode.

Linux for DevOps – Complete Study Guide                    AwaisUmarHayat

Command-Line Mode – For Save, Quit, Search

From Normal Mode, press : (colon) to enter Command Mode.

Command            Meaning

:w                 Save file

:q                 Quit

:wq or ZZ          Save and quit

:q!                Force quit without saving

:x                 Save and exit (if changes made)

:set nu            Show line numbers

:set nonu          Hide line numbers

Editing Operations in Vim (DevOps Oriented)

File & Config Editing

     - vim /etc/nginx/nginx.conf

    • Navigate to the line using arrow keys or j/k.
    • Press i to enter insert mode.
    • Make changes.
    • Press Esc, then type :wq to save and exit.

Searching and Replacing

     - /nginx

Then press n (next match) or N (previous match)

          :%s/oldtext/newtext/g # Replace all occurrences

Copy, Cut, Paste (Yank, Delete, Put)

Action                            Key
Copy (line)                       yy
Copy (3 lines)                    3yy
Delete (cut) line                 dd
Delete 5 lines                    5dd
Paste below                       p
Paste above                       P

Linux for DevOps – Complete Study Guide                AwaisUmarHayat

Line and Block Editing

    • Visual Mode (v): Select characters/words
    • Visual Line Mode (V): Select entire lines
    • Visual Block Mode (Ctrl + v): Select columns
Then you can press y, d, or p to copy, cut, or paste.

Practical DevOps Examples

Task                     Vim Command
Edit crontab             crontab -e (uses Vim by default)
Change pod name in YAML  vim pod.yaml, /name, i, edit
Format Terraform code    vim main.tf, use =G to auto-indent
Edit Dockerfile          vim Dockerfile
Restart NGINX config     Edit nginx.conf then sudo systemctl restart nginx

Vim Cheat Sheet Summary

Mode     Enter             Purpose                     Exit
Normal   Open Vim / Esc    Navigation, editing         i, :, v
Insert   i, a, o, etc.     Typing text                 Esc
Command  :                 Save, quit, search          Enter or Esc
```

<sub>Source: linux devops; linux/linux </sub>

## 175. Linux File & Directory Permissions

```text
Why Permissions Matter?

Linux is a multi-user OS, and permissions protect files, scripts, and system settings
from unauthorized access or modification. Common in DevOps, cloud
environments, and CI/CD pipelines where secure access is critical.

User Categories

Symbol   User Type
u        User (Owner)
g        Group

Linux for DevOps – Complete Study Guide                  AwaisUmarHayat

o           Others (Everyone else)

Permission Types

Symbol      Permission    Meaning
r           Read          View content
w           Write         Modify content
x           Execute       Run file (scripts, binaries) or enter directory

Example Output from ls -l

   -rwxr-xr-- 1 devops team 2048 Jul 1 deploy.sh

Part        Meaning

-           File type (- = file, d = directory)

rwx         Owner: read, write, execute

r-x         Group: read, execute

r--         Others: read only

devops      Owner username

team        Group name

Numeric (Octal) Permissions

Permission        Binary                          Octal
r                 100                             4
w                 010                             2
x                 001                             1

rwx combo               Value
rwx                     7
rw-                     6
r--                     4
r-x                     5

Linux for DevOps – Complete Study Guide                            AwaisUmarHayat

chmod – Change Permissions

Symbolic Method

     - chmod u+x script.sh # Add execute to user
     - chmod g-w file.txt # Remove write from group
     - chmod o=r file.txt # Others: read-only

Numeric (Octal) Method

     - chmod 644 file.txt # rw-r--r--
     - chmod 755 script.sh # rwxr-xr-x
     - chmod 700 secrets.txt # rwx------ (only owner can access)

chown – Change Ownership

     - chown user:group file
     - chown devops:team deploy.sh

Permissions for Directories

Permission  Effect
r           Can list files (ls)
w           Can add/remove files
x           Can enter directory (cd)

Special Permissions

Symbol      Name                     Use
s           Setuid / Setgid
t           Sticky Bit               Run program with owner/group privileges

                                     Used in /tmp so only file owner can delete their
                                     files

chmod +t /shared/folder

DevOps Use Cases – Permissions

Task                                 Related Permission
Make shell script executable         chmod +x script.sh
Restrict .env to user only           chmod 600 .env
Secure private keys                  chmod 400 key.pem
Allow group to deploy                chown :deployers deploy.sh

Linux for DevOps – Complete Study Guide                     AwaisUmarHayat

Lock config file           chmod 444 config.yml (read-only)

Permissions Summary Table

Octal        Symbolic      Meaning
777          rwxrwxrwx     Everyone full access
755          rwxr-xr-x     Owner full, others can read/execute
```

<sub>Source: linux devops; linux/linux </sub>

## 176. Linux Package Management

```text
What Is Package Management?

Packages are compressed files that contain programs, libraries, or tools. Package
managers are tools to install, update, remove, or search for software on Linux.
DevOps often relies on package management to automate infrastructure setup
(e.g., installing Docker, Ansible, or monitoring tools).

Types of Linux Package Managers

Distro Family               Tool           File Extension

Linux for DevOps – Complete Study Guide                                    AwaisUmarHayat

Debian/Ubuntu            apt, dpkg                           .deb
RHEL/CentOS/Fedora       yum, dnf, rpm                       .rpm
Arch Linux               pacman                              .pkg.tar.zst
Universal                snap, flatpak, AppImage             —

APT (Advanced Packaging Tool) – Ubuntu/Debian

Task                     Command
Update list of packages  sudo apt update
Upgrade all packages     sudo apt upgrade
Install package          sudo apt install nginx
Remove package           sudo apt remove nginx
Search package           apt search <name>
Get info                 apt show <package>
Clean old packages       sudo apt autoremove

Install from .deb File

     - sudo dpkg -i file.deb
     - sudo apt -f install # Fix missing dependencies

YUM/DNF – RHEL, CentOS, Fedora

DNF is the newer replacement for YUM.

Task     YUM                                            DNF

Install  sudo yum install nginx                         sudo dnf install nginx

Remove   sudo yum remove nginx                          sudo dnf remove nginx

Update system sudo yum update                           sudo dnf upgrade

Search   yum search nginx                               dnf search nginx

- sudo rpm -ivh package.rpm # Install from .rpm

pacman – Arch Linux

- sudo pacman -Syu      # Full system update

- sudo pacman -S package # Install

- sudo pacman -R package # Remove

- sudo pacman -Ss search # Search

Linux for DevOps – Complete Study Guide                       AwaisUmarHayat

snap – Universal Package Manager

    • Works across distros.
    • Packages include all dependencies (like containers).
    • Slower but very easy to use.

     - sudo snap install code --classic
     - sudo snap remove code
     - snap list

flatpak – Alternative Universal Manager

     - flatpak install flathub com.spotify.Client
     - flatpak run com.spotify.Client

Package Management Summary

Action             APT          YUM/DNF             RPM       Snap
Install            apt install                                snap install
Remove             apt remove   yum install         rpm -ivh  snap remove
Update system      apt upgrade                                —
List installed     dpkg -l      yum remove          rpm -e    snap list

                                yum update          —

                                yum          list rpm -qa
                                installed
```

<sub>Source: linux devops; linux/linux </sub>

## 177. Linux User Management

```text
Why Is User Management Important?

In a multi-user system (like Linux servers or cloud environments), managing users,
groups, and permissions ensures: Security & isolation, Controlled access to
files/scripts/services, Auditing and accountability.

Types of Users    Description
                  Superuser with all permissions
 User Type        Created by services (e.g., nginx, mysql)
 Root             Created by admins for login and tasks
 System Users
 Regular Users

Create, Delete, and Manage Users

Create User

     - sudo adduser riyas

    • Adds user with home directory: /home/riyas
    • Prompts to set password

     - sudo useradd -m riyas
     - sudo passwd riyas

Delete User

- sudo deluser awais     # Keeps home dir

- sudo deluser --remove-home awais

- sudo userdel -r awais

Linux for DevOps – Complete Study Guide                                AwaisUmarHayat

Modify User

     - sudo usermod -aG devops awais # Add to 'devops' group
     - sudo usermod -l newname oldname # Rename user
     - sudo usermod -d /new/home/path awais # Change home dir

Key User Info Files  Purpose
                     User account info (username, UID, GID, shell)
 File                Encrypted passwords
 /etc/passwd         Group definitions
 /etc/shadow         Who can use sudo
 /etc/group
 /etc/sudoers

View User Info

     - cat /etc/passwd | grep awais
     - id awais # Show UID, GID, groups
     - groups awais # Show group memberships

Group Management

     - sudo groupadd devops
     - sudo usermod -aG devops riyas
     - sudo gpasswd -d awais devops
     - sudo groupdel devops

Sudo (Superuser Do) Access

Grant Sudo Access

     - sudo usermod -aG sudo riyas
     - sudo visudo
     - awais ALL=(ALL:ALL) ALL

Limited Sudo (for security)

     - awais ALL=(ALL) NOPASSWD: /bin/systemctl restart nginx

Lock and Unlock Users

     - sudo usermod -L awais # Lock Account
     - sudo usermod -U awais # Unlock Account
     - sudo usermod -s /usr/sbin/nologin awais # Disable Login Shell

Linux for DevOps – Complete Study Guide                     AwaisUmarHayat

Real DevOps Use Cases – User Management

Task                 Command

Create a user for Jenkins agent adduser jenkins_agent

Restrict a user to deploy only usermod -aG docker deployer

Setup SSH-only user  Create user, disable password, set up SSH key

Group-level permission for Create webdev group, set directory group ownership
/var/www

Give NGINX team restart sudo visudo + command restriction
permission only

SFTP-only access     Create chrooted SFTP users with nologin shell

User Management Cheat Sheet

Task                 Command
Add user             adduser <name>
Delete user          deluser <name> or userdel -r
Add to group         usermod -aG <group> <user>
List groups          groups <user>
Create group         groupadd <group>
Lock account         usermod -L <user>
Give sudo access     usermod -aG sudo <user>
```

<sub>Source: linux devops; linux/linux </sub>

## 178. Linux Network Management

```text
Why Network Management Matters

In Linux-based systems (servers, containers, VMs), network management helps to:
Configure IP addresses, DNS, routing | Check connectivity and troubleshoot issues
| Manage firewalls, ports, and network services | Set up virtual networks
(important in Docker/Kubernetes)

Essential Networking Commands

- ip addr show # Modern — Check IP Address & Interfaces

- ifconfig # Legacy (requires net-tools)

- hostname -I # Show IP only

- ip route show # View Routing Table

- route -n

- cat /etc/resolv.conf # Check DNS Info

- hostname     # Show hostname

Linux for DevOps – Complete Study Guide                                 AwaisUmarHayat

     - hostnamectl set-hostname newname # Change Hostname

Connectivity & Troubleshooting Tools

Tool                    Use
ping <host>             Check if host is reachable
traceroute <host>       Show path to host
nslookup <host>         DNS resolution
dig <host>              Advanced DNS info
telnet <host> <port>    Test port connectivity
nmap <host>             Scan open ports
netstat -tulnp          Show listening ports (TCP/UDP)
ss -tuln                Modern version of netstat
curl, wget              Test HTTP/HTTPS connections
tcpdump                 Packet capture tool
ip a, ip r, ip link     Interface and routing config

Configure Network Interfaces

Using ip (Modern Tool)

     - sudo ip addr add 192.168.1.10/24 dev eth0 # Assign IP manually
     - sudo ip link set eth0 up
     - sudo ip addr del 192.168.1.10/24 dev eth0 # Remove IP

Using nmcli (NetworkManager CLI)

- nmcli device status  # Show devices

- nmcli connection up "Wired connection 1" # Enable connection

Network Configuration Files              Purpose
                                         Map hostnames to IPs manually
 File                                    System's hostname
 /etc/hosts                              DNS nameservers
 /etc/hostname                           Debian-based static IP config
 /etc/resolv.conf                        RHEL-based network config
 /etc/network/interfaces
 /etc/sysconfig/network-scripts/ifcfg-*

Linux for DevOps – Complete Study Guide                       AwaisUmarHayat

Firewall Management

UFW (Ubuntu/Debian)

     - sudo ufw status
     - sudo ufw allow 22 # Allow SSH
     - sudo ufw deny 80
     - sudo ufw enable

Firewalld (RHEL/CentOS/Fedora)

     - sudo firewall-cmd --list-all
     - sudo firewall-cmd --add-port=8080/tcp --permanent
     - sudo firewall-cmd --reload

iptables (Legacy/Manual)

- sudo iptables -L                    # List rules

- sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

Host to Host Communication

Task                   Command
Test SSH               ssh user@host
Share file             scp file.txt user@host:/path
Sync folders           rsync -av /source/ user@host:/target/
Setup port forwarding  ssh -L 8080:localhost:80 user@remote
```

<sub>Source: linux devops; linux/linux </sub>

## 179. Linux Troubleshooting

```text
What Is Troubleshooting?

Troubleshooting in Linux means identifying and fixing: System errors, Service
failures, Performance bottlenecks, Network issues, Disk problems, Permissions
and access issues.

System Health Check

- top       # Check load average
- htop      # Check memory usage
- uptime    # System performance in real-time
- free -h
- vmstat 1

Linux for DevOps – Complete Study Guide                        AwaisUmarHayat

- df -h           # Show available disk space

- du -sh *        # Check size of subdirectories

- lsblk           # List block devices

- dmesg | grep -i error

- sudo smartctl -a /dev/sda

Log Files (Goldmine of Info)             Purpose
                                         General system logs
 Location                                Login attempts, sudo access
 /var/log/syslog or /var/log/messages    Kernel and hardware logs
 /var/log/auth.log                       Web server logs
 /var/log/dmesg                          DB logs
 /var/log/nginx/ or /var/log/httpd/      systemd logs (if journald enabled)
 /var/log/mysql/
 /var/log/journal/

     - tail -n 50 /var/log/syslog
     - journalctl -xe

Service Failures (Systemd-based systems)

     - systemctl status nginx
     - journalctl -u nginx -b
     - sudo systemctl restart nginx
     - sudo systemctl daemon-reload

Permission Issues

Common symptoms: Permission denied errors | Files not executable | Services
unable to read config files

     - ls -l filename
     - chmod +x script.sh
     - chown user:group file

Application Debugging

Tool                          Use
bash -x script.sh             Debug bash scripts line by line

Linux for DevOps – Complete Study Guide                        AwaisUmarHayat

python3 -m pdb script.py       Python debugger
npm run dev or node app.js     Watch console logs for Node.js
curl -v                        Verbose API call debugging

Process & Resource Issues

- ps -ef, top, htop           # List processes

- kill <PID> or pkill <name>  # Kill process

- ps aux --sort=-%mem | head  # Memory hogs

- ps aux --sort=-%cpu | head  # CPU hogs

Reboot, Shutdown, Recovery

Task                        Command
Reboot                      sudo reboot
Shutdown                    sudo shutdown now
Rescue Mode (grub)          Hold Shift at boot > Select Advanced > Recovery mode
Remount root fs             mount -o remount,rw /
Filesystem check            fsck /dev/sda1 (carefully, needs unmounted disk)

Troubleshooting Checklist

    • Is the service running?
    • Is the port open and listening?
    • Can you ping / curl the target?
    • Do you see anything in the logs?
    • Is it a permission or ownership problem?
    • Is the disk or memory full?
    • Has anything changed (deployment, config, updates)?
```

<sub>Source: linux devops; linux/linux </sub>

## 180. Linux Service Management

```text
What is a Service?

A service (also called a daemon) is a background process, like: nginx, docker, sshd,
mysql, etc. Services start manually (on demand) or automatically (at boot). In
Linux, services are managed using init systems: Older: SysVinit (commands:
service, chkconfig) | Modern: systemd (commands: systemctl, journalctl)

systemctl – Modern Service Manager

Most modern Linux distributions (Ubuntu >=15, CentOS 7+, Debian >=8, RHEL 7+)
use systemd.

Task                            Command

Start a service                 sudo systemctl start nginx

Stop a service                  sudo systemctl stop nginx

Restart a service               sudo systemctl restart nginx

Linux for DevOps – Complete Study Guide                         AwaisUmarHayat

Reload without restart          sudo systemctl reload nginx
Check status                    systemctl status nginx

Enable/Disable at Boot

Action                          Command
Enable auto-start               sudo systemctl enable nginx
Disable auto-start              sudo systemctl disable nginx
Check if enabled                systemctl is-enabled nginx

View Service Logs

    - journalctl -u nginx

Option                          Description

-u                              Show logs for specific service

-f                              Follow logs (like tail -f)

--since '10 min ago'            Filter by time

    - journalctl -u docker -f

Anatomy of a .service File

     # /etc/systemd/system/myapp.service
     [Unit]
     Description=My Flask App
     After=network.target

     [Service]
     ExecStart=/usr/bin/python3 /opt/myapp/app.py
     WorkingDirectory=/opt/myapp
     Restart=always
     User=ubuntu

     [Install]
     WantedBy=multi-user.target

     - sudo systemctl daemon-reload
     - sudo systemctl enable myapp
     - sudo systemctl start myapp

Linux for DevOps – Complete Study Guide                   AwaisUmarHayat

Legacy Commands (SysVinit-based distros)

Task                         Command
Start                        sudo service nginx start
Stop                         sudo service nginx stop
Restart                      sudo service nginx restart
Enable at boot               chkconfig nginx on
Disable                      chkconfig nginx off

Service Management – systemctl Cheat Sheet

Command                        Use
systemctl start <service>      Start service now
systemctl stop <service>       Stop it
systemctl restart <service>    Restart it
systemctl status <service>     Show status
systemctl enable <service>     Start on boot
systemctl disable <service>    Don't start on boot
journalctl -u <service>        View logs
systemctl daemon-reexec        Reload systemd itself
```

<sub>Source: linux devops; linux/linux </sub>

## 181. CRUD Operations in Linux

```text
CRUD stands for: Create, Read, Update, Delete
In Linux, CRUD operations can be performed on: Files, Directories, File content,
System records (like user data or processes)

C – CREATE Operations

Create a File

     - touch filename.txt

Create a File with Content

     - echo "Hello, Linux!" > hello.txt
     - cat > data.txt

Type your content, then Press Ctrl+D to save

Create a Directory (Folder)

     - mkdir foldername
     - mkdir projects

Create Nested Directories

     - mkdir -p devops/scripts/yaml

Linux for DevOps – Complete Study Guide                       AwaisUmarHayat

R – READ Operations

View File Content

     - cat filename.txt
     - less filename.txt # Scrollable
     - more filename.txt # Page-wise output

View First or Last Lines

     - head filename.txt # First 10 lines
     - tail filename.txt # Last 10 lines

Read a Directory

- ls     # List files
- ls -l  # Detailed view
- ls -a   # Show hidden files

Read a Specific Line

     - sed -n '3p' filename.txt # Show 3rd line
     - awk 'NR==3' filename.txt # Another method

U – UPDATE Operations

Append to File

     - echo "New line" >> file.txt

Edit File (Using Editors)
    • nano filename.txt – beginner-friendly terminal editor
    • vim filename.txt – powerful but advanced editor

Replace Text in File

     - sed -i 's/oldtext/newtext/g' filename.txt
     - sed -i 's/Devops/Linux DevOps/g' notes.txt

Rename File or Folder

     - mv oldname.txt newname.txt

Move File to Different Location

     - mv file.txt /home/user/docs/

D – DELETE Operations

Delete a File

     - rm filename.txt

Delete a Directory

Linux for DevOps – Complete Study Guide                         AwaisUmarHayat

     - rm -r foldername

Force Delete

⚠️ - rm -rf foldername
     Be careful with rm -rf / — it can wipe out the entire OS.

Real-Time DevOps Use Cases of CRUD in Linux

Task                        Linux Command
Create a config file        touch nginx.conf
Read server logs            less /var/log/syslog
Update YAML for deployment  nano deployment.yaml
Delete temporary files      rm -rf /tmp/*
Move backup                 mv backup.tar.gz /mnt/backup/

Sample Exercise to Practice

     # Step 1: Create a directory and file
     - mkdir devops_practice
     - cd devops_practice
     - touch inventory.txt
     # Step 2: Add data
     - echo "Server1: 192.168.1.1" >> inventory.txt
     - echo "Server2: 192.168.1.2" >> inventory.txt
     # Step 3: Read and edit
     - cat inventory.txt
     - sed -i 's/192.168.1.2/10.0.0.2/' inventory.txt
     # Step 4: Delete the file
     - rm inventory.txt
```

<sub>Source: linux devops; linux/linux </sub>

## 182. Linux Process Management

```text
What Is a Process?

A process is any program or command that is running on your Linux system. It has
a unique PID (Process ID) and can be running, sleeping, stopped, or zombie.

Process States

State  Meaning
R      Running
S      Sleeping (idle but waiting)
T      Stopped

Linux for DevOps – Complete Study Guide                     AwaisUmarHayat

Z  Zombie (terminated but not cleaned up)

D  Uninterruptible sleep (I/O wait)

View Running Processes

     - ps -ef

Shows user, PID, parent PID (PPID), time, and command

     - top

Interactive, live view of CPU, memory, and processes

     - htop
     - sudo apt install htop # Debian/Ubuntu
     - sudo yum install htop # RHEL/CentOS

Search for a Specific Process

     - ps aux | grep nginx
     - pgrep nginx # Show PID(s) of nginx

Understand Process Hierarchy

     - pstree # Visualizes parent-child process structure

Start a Process

         ./script.sh
         ./script.sh & # Run in Background
     - nohup ./script.sh & # Keep Running After Logout

Kill/Stop/Manage a Process

Action                 Command
Kill by PID            kill <PID>
Force kill             kill -9 <PID>
Kill by name           pkill nginx
Kill all matching      killall nginx

   kill -9 1243
   - pkill -f python

Foreground vs Background Jobs

Linux for DevOps – Complete Study Guide                           AwaisUmarHayat

- ./longtask.sh # Run in Foreground

Press Ctrl + Z → pauses task, then run bg → resumes in background

jobs           # View Jobs

fg %1          # Bring Back to Foreground

Set Priority (nice, renice)

- nice -n 10 ./task.sh     # Launch with Low Priority
- renice -n 5 -p 1234      # Change Priority of Running Process

Lower value = higher priority: -20 (highest), 19 (lowest)

Process Details & Memory/CPU Stats

     - ps aux --sort=-%mem | head # Check Memory Usage
     - ps aux --sort=-%cpu | head # Check CPU Usage

Process Management Summary

Command                     Purpose
ps -ef                      List all processes
top / htop                  Live process monitor
kill, pkill, killall        Stop processes
jobs, fg, bg                Manage background/foreground jobs
nice, renice                Adjust process priority
pgrep, pstree               Search or view hierarchy
lsof, strace                Debug processes/files
```

<sub>Source: linux devops; linux/linux </sub>

## 183. User Access – Full Admin vs Limited Access

```text
Scenario Overview

Linux for DevOps – Complete Study Guide                            AwaisUmarHayat

Assume you're a DevOps/Linux admin and need to: Add a new user, Give them
either full sudo (admin) access or limited command access (e.g., restart Apache
only)

Step-by-Step: Create and Manage Linux User Access

Step 1: Create a New User

     - sudo adduser john

This creates a new user john with a home directory.

Step 2: Set a Password for the User

     - sudo passwd john

Step 3: Give Full Admin (sudo) Access

     - sudo usermod -aG sudo john # Option 1: Ubuntu/Debian
     - sudo usermod -aG wheel john # Option 2: CentOS/RHEL

This gives full root-equivalent access via sudo.

Step 4: Allow Specific Command via sudoers

     - sudo visudo
     - john ALL=(ALL) NOPASSWD: /bin/systemctl restart apache2

Allow Multiple Commands

     - john ALL=(ALL) NOPASSWD: /sbin/ifconfig, /usr/bin/apt-get update

Additional User Access Controls

- which <command>  # Find Command Full Paths

- sudo usermod -s /usr/sbin/nologin john # Restrict Shell Access

- groups john      # Check Group of a User

- sudo deluser john sudo # Remove Sudo Access (Ubuntu/Debian)

- sudo gpasswd -d john wheel # Remove Sudo Access (RHEL/CentOS)

User Access Summary Table

Task                Command
Add user            sudo adduser john
Set password        sudo passwd john
Full admin          sudo usermod -aG sudo john
Partial access      sudo visudo → add custom rule
Check access        sudo -l -U john

Linux for DevOps – Complete Study Guide                   AwaisUmarHayat
```

<sub>Source: linux devops; linux/linux </sub>

## 184. What is Linux?

```text
Linux is an Operating System (OS) — like Windows or macOS. But unlike them,
Linux is open-source, meaning it's free and its code is publicly available.
Linux is used in servers, cloud computing, mobile (Android), embedded systems,
and DevOps tools.

Basic Components of Linux OS

Component    Explanation
Kernel
             The core part of Linux that talks to hardware (like CPU,
Shell        RAM, disks).
File System
             A program that lets you interact with the OS via commands.
GUI
             Organizes and stores data. Everything in Linux is treated as
             a file (even devices).

             Optional — Linux can have graphical interfaces like
             GNOME or KDE, but often used via terminal.
```

<sub>Source: devops over all/200 Linux Interview Q&A - Cheat Sheet; linux devops; linux////Linux Interview Question///; linux/linux </sub>

## 185. User and Permissions

```text
Linux is multi-user. Every file and folder has permissions and ownership.

Users

    • root: Superuser (admin)
    • Normal users: Limited access

Permission Types

Each file has 3 types of permissions for:
    • Owner
    • Group

Linux for DevOps – Complete Study Guide                AwaisUmarHayat

    • Others

Permission types:
    • r → read
    • w → write
    • x → execute

Example Output

         -rwxr-xr-- 1 user group 1234 Jul 1 file.sh

Breakdown: -rwxr-xr--

Part          Meaning
rwx (owner)   Full permission: read, write, execute
r-x (group)   Read & execute only
r-- (others)  Read only
```

<sub>Source: linux devops; linux/inux interview q; linux/linux </sub>

## 186. Linux Directory Structure

```text
Linux starts with root (/) directory. Below it, there are folders with fixed purposes:

Directory    Purpose
/            Root of the file system
/home        User folders (like C:\Users)
/bin         Essential command binaries (like ls, cp, mv)
/etc         System config files
/var         Variable files (like logs)

Linux for DevOps – Complete Study Guide            AwaisUmarHayat

/tmp     Temporary files
/usr     User programs and libraries
/root    Home directory of the root (admin) user
/dev     Device files (like USB, hard disks)
/proc    System and process info (virtual folder)
```

<sub>Source: linux devops; linux/linux </sub>

## 187. Important Concepts

```text
Concept       Meaning
Shell Script  A file with commands you can execute like a program (.sh)
Cron Job      Schedule a task to run automatically
Log files     Located in /var/log, useful for troubleshooting
SSH           Remote login to a Linux machine (ssh user@ip)
Sudo          Temporarily run commands as root user (sudo <command>)
```

<sub>Source: linux devops; linux/linux </sub>

## 188. Basic Linux Commands

```text
Command  Use
pwd      Show current directory
ls       List files and folders
cd       Change directory
mkdir    Make a directory
touch    Create an empty file
cp       Copy files/folders
mv       Move or rename files
rm       Delete files
cat      Show file contents
clear    Clear the terminal
exit     Close the terminal or shell
```

<sub>Source: linux devops; linux/linux </sub>

## 189. Processes and System Monitoring

```text
Command       Description
ps            Show running processes
top           Live view of system usage (CPU, memory)
kill          Stop a process
htop          Better version of top (if installed)
```

<sub>Source: linux devops; linux/linux </sub>

## 190. File Compression and Archiving

```text
Command       Description
tar -cvf      Create archive
tar -xvf      Extract archive
gzip, gunzip  Compress and decompress files

Linux for DevOps – Complete Study Guide  AwaisUmarHayat
```

<sub>Source: linux devops; linux/linux </sub>

## 191. How Linux Helps in DevOps

```text
Linux is the foundation of:
    • Cloud servers (AWS EC2, GCP, Azure)
    • CI/CD pipelines
    • Docker & Kubernetes
    • Automation tools like Ansible, Terraform
```

<sub>Source: linux devops; linux/linux </sub>

## 192. Package Management (Installing Software)

```text
• Ubuntu/Debian-based: apt-get install <package-name>
• Red Hat/CentOS: yum install <package-name> or dnf install
• Others: May use pacman, zypper, snap, flatpak
```

<sub>Source: linux devops; linux/linux </sub>

## 193. What is the purpose of the `/etc/passwd` file in Linux?

```text
The `/etc/passwd` file is a crucial system file in Linux that stores user account information. Each
line in the file represents a user account and contains several fields separated by colons (":"). The fields
typically include the username, encrypted password (historically stored in this file, but now usually
found in the `/etc/shadow` file for security reasons), user ID (UID), group ID (GID), user's full name or a
comment field, home directory, and the default shell.

For example, a typical entry in the `/etc/passwd` file looks like this:

john:x:1000:1000:John Doe:/home/john:/bin/bash

- `john`: Username
- `x`: Placeholder for the encrypted password (stored in `/etc/shadow`)
- `1000`: User ID (UID)
- `1000`: Primary group ID (GID)
- `John Doe`: User's full name or comment
- `/home/john`: User's home directory
- `/bin/bash`: User's default shell

The `/etc/passwd` file plays a vital role in authenticating users during login and is used by various
system utilities and commands to associate user information with processes, files, and permissions.
However, it's important to note that the `/etc/passwd` file should only be readable by privileged users
(root) for security reasons.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 194. How do you check the available disk space on a Linux system?

```text
To check the available disk space on a Linux system, you can use the `df` command (disk free).
By default, the `df` command displays disk space usage for all mounted filesystems in human-readable
format. Here's how you can use it:

df -h

The `-h` option displays sizes in a human-readable format (e.g., MB, GB), making it easier to
understand. The output will show various columns, including "Filesystem," "Size," "Used," "Available,"
"Use%", and "Mounted on."

For example, the output might look like this:

Filesystem  Size Used Avail Use% Mounted on
/dev/sda1   50G 20G 28G 42% /
/dev/sdb1   100G 50G 50G 50% /home

In this example, the system's root filesystem ("/dev/sda1") has a total size of 50GB, with 20GB used,
28GB available, and it's 42% full. The "/home" filesystem ("/dev/sdb1") has a total size of 100GB, with
50GB used, and 50GB available, making it 50% full.

The `df` command is handy for monitoring disk usage and ensuring you have enough free space on your
Linux system. It's a helpful tool for administrators to manage storage efficiently.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 195. How do you find the number of lines in a file without opening it in Linux?

```text
To find the number of lines in a file without opening it, you can use the `wc` command. The
`wc` command is used to count lines, words, and characters in a file. To count only the number of lines,
you can use the `-l` option. Here's how you can do it:

wc -l filename.txt

For example, if you have a file called "data.txt" with the following contents:

Line 1
Line 2
Line 3

Running the command `wc -l data.txt` will output:

3 data.txt

The number "3" indicates that there are three lines in the "data.txt" file.

The `wc` command is a powerful tool for analyzing text files and can provide useful information about
file contents without the need to open the file manually. It's often used in combination with other
commands and scripts to perform various tasks in Linux.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 196. How do you change the permissions of a file in Linux?

```text
To change the permissions of a file, you can use the `chmod` command. The `chmod`
command allows you to modify the read, write, and execute permissions for the owner, group, and
others. For example, to give the owner read and write permissions on a file called "myfile.txt," you
would use:

chmod u+rw myfile.txt

Here, `u` represents the owner, `+` adds the specified permissions, and `rw` stands for read and write.
Similarly, you can use `g` for the group and `o` for others in the `chmod` command.

These are some common Linux interview questions along with their answers. Make sure to familiarize
yourself with various Linux commands, concepts, and system administration tasks to perform well in
your interview. Good luck!:
```

<sub>Source: devops over all/200 Linux Interview Q&A - Cheat Sheet; linux////Linux Interview Question///</sub>

## 197. How can you terminate a running process in Linux?

```text
To terminate a running process, you can use the `kill` command. The `kill` command sends a
signal to a process, asking it to terminate. The most common signal is SIGTERM (signal 15), which
gracefully asks the process to stop. To terminate a process with a specific PID (Process ID), you would
use:

kill PID

Replace "PID" with the actual Process ID of the process you want to terminate. If you encounter a
stubborn process that refuses to terminate gracefully, you can use the `kill` command with the SIGKILL
signal (signal 9) to force termination:

kill -9 PID
```

<sub>Source: linux////Linux Interview Question///; linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 198. How do you find all files with a specific extension in a directory and its subdirectories?

```text
To find all files with a specific extension, you can use the `find` command along with the `-
name` option. For example, to find all the ".txt" files in the current directory and its subdirectories, you
would use:

find . -name "*.txt"

The `.` represents the current directory, and `"*.txt"` is the pattern for files with the ".txt" extension.
The `find` command will recursively search all subdirectories and display the matching files.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 199. What is the purpose of the `grep` command?

```text
The `grep` command is used to search for a specific pattern or string in a file or multiple files. It
stands for "Global Regular Expression Print." By default, `grep` prints the lines that contain the matched
pattern. For example, to search for the word "error" in a file called "logfile.txt," you would use:

grep "error" logfile.txt

The command will display all lines in "logfile.txt" that contain the word "error."
```

<sub>Source: devops over all/200 Linux Interview Q&A - Cheat Sheet; linux////Linux Interview Question///</sub>

## 200. How do you check the contents of a file without opening it?

```text
To check the contents of a file without opening it, you can use the `cat` command. For
example, to view the contents of a file called "example.txt," you would use:

cat example.txt

`cat` stands for "concatenate," and it displays the content of the file on the terminal. For larger files, you
may prefer using the `more` or `less` command, which allows you to scroll through the content one
screen at a time.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 201. How do you create a compressed tarball of a directory while excluding specific files or directories in Linux using the `tar` command?

```text
You can use the `--exclude` option with `tar` to exclude specific files or directories while creating the
tarball:
  tar -czvf archive.tar.gz --exclude="file_to_exclude" --exclude="directory_to_exclude"
/path/to/directory
```

<sub>Source: linux////Linux Interview Question///</sub>

## 202. How do you set the "read," "write," and "execute" permissions for a file in numeric notation?

```text
In numeric notation, read (r) is represented by 4, write (w) by 2, and execute (x) by 1. To give all

permissions to the owner, read and execute to the group, and only read to others, you would use:

  chmod 754 filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 203. How do you remove a directory in Linux?

```text
You can use the `rmdir` command to remove an empty directory:

  rmdir directory_name

  If the directory is not empty, you can use the `rm` command with the `-r` option to recursively remove
it:

  rm -r directory_name
```

<sub>Source: linux////Linux Interview Question///</sub>

## 204. How do you install software packages in Linux?

```text
The command to install software packages depends on the package manager used in your Linux

distribution. For example, on Debian/Ubuntu, you can use `apt-get`:

  sudo apt-get install package_name
```

<sub>Source: linux////Linux Interview Question///</sub>

## 205. How can you search for a specific word or pattern in multiple files in Linux using the `grep` command?

```text
You can use the `grep` command with the `-r` option to recursively search for a word in multiple files:
grep -r "pattern" /path/to/directory

Sure, here are more Linux interview questions:
```

<sub>Source: linux////Linux Interview Question///</sub>

## 206. How can you find the total number of words in multiple text files in Linux using the `wc` command and `xargs` command?

```text
You can use the `find` command to find multiple files and then use `xargs` to pass the filenames to
`wc -w` to count the words:

  find /path/to/directory -type f -print0 | xargs -0 wc -w
```

<sub>Source: linux////Linux Interview Question///</sub>

## 207. How do you find and kill all processes using a specific port in Linux using the `lsof` and `kill` commands?

```text
You can use the `lsof` command to find the processes using the specific port and then use the `kill`
command to terminate those processes:

  lsof -i :port_number
  kill -9 PID1 PID2 ...
```

<sub>Source: linux////Linux Interview Question///</sub>

## 208. How can you create and extract a zip archive in Linux using the `zip` command?

```text
You can use the `zip` command to create a zip archive:
zip archive.zip file1 file2 directory

To extract the contents of a zip archive, use the `unzip` command:
unzip archive.zip
```

<sub>Source: linux////Linux Interview Question///</sub>

## 209. How can you schedule a task to run repeatedly at specific intervals using the `cron` daemon?

```text
You can use the `crontab -e` command to edit the user's crontab file and set the schedule for the task.
For example, to run a task every 5 minutes:
  */5 * * * * /path/to/command
```

<sub>Source: linux////Linux Interview Question///</sub>

## 210. How can you set an environment variable permanently in Linux using the `export` command?

```text
To set an environment variable permanently, you can add the `export` command to your shell's
configuration file (e.g., `~/.bashrc` for Bash):
  export VARIABLE_NAME=value
```

<sub>Source: linux////Linux Interview Question///</sub>

## 211. How do you remove software packages in Linux?

```text
To remove software packages, you can use the package manager's remove command. For example,

on Debian/Ubuntu, you can use `apt-get`:

  sudo apt-get remove package_name
```

<sub>Source: linux////Linux Interview Question///</sub>

## 212. How do you manage services in Linux?

```text
You can use the `systemctl` command to manage services. For example, to start and enable a service:
sudo systemctl start service_name
sudo systemctl enable service_name
```

<sub>Source: linux////Linux Interview Question///</sub>

## 213. How can you display the current date and time in a specific timezone in Linux using the `date` command?

```text
You can use the `TZ` environment variable with the `date` command to display the date and time in a
specific timezone. For example, to display in UTC:

  TZ=UTC date
```

<sub>Source: linux////Linux Interview Question///</sub>

## 214. How can you check the permissions of a file or directory in Linux using the `ls` command?

```text
You can use the `ls` command with the `-l` option to display the detailed information, including
permissions, of the file or directory:
  ls -l filename_or_directory
```

<sub>Source: linux////Linux Interview Question///</sub>

## 215. What is the Linux kernel?

```text
The Linux kernel is the core of the Linux operating system, responsible for managing hardware

resources and providing essential services to other parts of the OS.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 216. How do you change the group ownership of a directory and its contents in Linux?

```text
You can use the `chown` command with the `-R` option and `:groupname` to change group ownership
recursively:
  sudo chown -R new_owner:new_group /path/to/directory
```

<sub>Source: linux////Linux Interview Question///</sub>

## 217. How do you check the CPU usage of a running process in Linux using the `top` command?

```text
You can use the `top` command and then press "Shift+P" to sort processes based on CPU usage. The
process consuming the most CPU will be at the top of the list.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 218. How do you force-remove a directory and its contents in Linux using the `rm` command?

```text
You can use the `rm` command with the `-r` (recursive) and `-f` (force) options to remove a directory
and its contents forcefully:
  rm -rf directory_name
```

<sub>Source: linux////Linux Interview Question///</sub>

## 219. How do you find the largest directories in a filesystem in Linux using the `du` command?

```text
You can use the `du` command with the `--max-depth` option and `sort` to list the largest directories:
du -h --max-depth=1 /path/to/directory | sort -hr
```

<sub>Source: linux////Linux Interview Question///</sub>

## 220. How do you check the running time of a process in Linux using the `ps` command?

```text
You can use the `ps` command with the `etimes` option to display the elapsed time (in seconds) since
the process started:

  ps -o pid,cmd,etimes ax
```

<sub>Source: linux////Linux Interview Question///</sub>

## 221. How can you view the first few lines of a text file in Linux using the `head` command?

```text
You can use the `head` command with the `-n` option to specify the number of lines to display from
the beginning of the file:
  head -n 10 filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 222. How do you find the memory usage of a specific process in Linux using the `ps` command?

```text
You can use the `ps` command with the `-o` option to display the memory usage of a specific process:
ps -o pid,cmd,%mem,rsz ax | grep process_name
```

<sub>Source: linux////Linux Interview Question///</sub>

## 223. How can you find the largest files in a directory and its subdirectories in Linux?

```text
You can use the `du` command with the `--max-depth` option and `sort` to list the largest files:
du -h --max-depth=1 /path/to/directory | sort -hr
```

<sub>Source: linux////Linux Interview Question///</sub>

## 224. How can you list all currently running services on a Linux system using `systemctl`?

```text
You can use the `systemctl` command with the `list-units` option and filter by service units:
systemctl list-units --type=service --state=running
```

<sub>Source: linux////Linux Interview Question///</sub>

## 225. How can you display the manual page for a Linux command?

```text
You can use the `man` command followed by the command you want to learn about. For example, to
view the manual for the `ls` command:
  man ls
```

<sub>Source: linux////Linux Interview Question///</sub>

## 226. How can you print the last few lines of a text file in Linux using the `tail` command?

```text
You can use the `tail` command with the `-n` option to specify the number of lines to display from the
end of the file:
  tail -n 10 filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 227. How can you find all files that do not contain a specific word in Linux using the `grep` command?

```text
You can use the `-v` option with `grep` to invert the match and find lines that do not contain the
specified word:

  grep -v "word" filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 228. How can you check the size of a specific file in Linux using the `stat` command?

```text
You can use the `stat` command followed by the filename to display detailed information about the
file, including its size:
  stat filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 229. How do you find and delete empty directories in Linux using the `find` command?

```text
You can use the `find` command with the `-type d` option and the `rmdir` command:
find /path/to/directory -type d -empty -exec rmdir {} \;
```

<sub>Source: linux////Linux Interview Question///</sub>

## 230. What is the purpose of the `/etc/fstab` file in Linux?

```text
The `/etc/fstab` file is used to define how disk partitions, filesystems, or remote file systems should be
mounted during system startup.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 231. How can you display the last modification time of a file in Linux using the `stat` command?

```text
You can use the `stat` command with the `%y` format specifier to display the last modification time of
the file:

  stat -c %y filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 232. How do you find all files that have been modified within the last hour in a directory and its subdirectories in Linux using the `find` command?

```text
You can use the `find` command with the `-mmin` option to find files modified within the last hour:

find /path/to/directory -mmin -60
```

<sub>Source: linux////Linux Interview Question///</sub>

## 233. What is the purpose of the `/etc/apt/sources.list` file?

```text
The `/etc/apt/sources.list` file contains the list of package repositories used by `apt` to download and

install software packages.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 234. How can you display a list of all installed packages on a CentOS/RHEL system?

```text
You can use `yum` to list all installed packages:
  yum list installed

Certainly! Here are more Linux interview questions for you:
```

<sub>Source: linux////Linux Interview Question///</sub>

## 235. How do you check the disk space usage of a specific directory in Linux using the `du` command?

```text
You can use the `du` command with the `-h` option to display disk space usage in human-readable
format:
  du -h /path/to/directory
```

<sub>Source: linux////Linux Interview Question///</sub>

## 236. How do you create a new user with a home directory in Linux using the `useradd` command?

```text
You can use the
`useradd` command with the `-m` option to create a new user with a home directory:
  sudo useradd -m new_username
```

<sub>Source: linux////Linux Interview Question///</sub>

## 237. How do you check the status of all services in Linux using the `systemctl` command?

```text
You can use the `systemctl` command with the `list-units` option and filter by service units:
systemctl list-units --type=service
```

<sub>Source: linux////Linux Interview Question///</sub>

## 238. How do you schedule a one-time task to run at a specific time using the `at` command?

```text
You can use the `at` command followed by the time and date to run a command or script:
echo "echo 'Hello, World!'" | at 12:00 PM
```

<sub>Source: linux////Linux Interview Question///</sub>

## 239. How do you find the process ID of a running process in Linux using the `ps` command?

```text
You can use the `ps` command with the `-C` option to find the process ID of a running process by its
name:
  ps -C process_name
```

<sub>Source: linux////Linux Interview Question///</sub>

## 240. How do you schedule recurring tasks in Linux?

```text
You can use the `cron` daemon to schedule recurring tasks. Edit the crontab file using the `crontab -e`

command:
  crontab -e
```

<sub>Source: linux////Linux Interview Question///</sub>

## 241. How do you restart the network service in Linux?

```text
The command may vary based on your Linux distribution. For example, on Ubuntu, you can use:

sudo systemctl restart networking
```

<sub>Source: linux////Linux Interview Question///</sub>

## 242. What is the `/etc/shadow` file used for?

```text
The `/etc/shadow` file stores the encrypted password of Linux user accounts, replacing the password
field in `/etc/passwd`.
```

<sub>Source: linux////Linux Interview Question///; linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 243. How do you search for a command using keywords in Linux using the `apropos` command?

```text
You can use the `apropos` command followed by keywords to search for commands related to those
keywords:
  apropos keyword
```

<sub>Source: linux////Linux Interview Question///</sub>

## 244. How do you compress a file in Linux using the `gzip` command and keep the original file?

```text
You can use the `gzip` command to compress the file and add the `.gz` extension to the compressed
file:
  gzip -k filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 245. How do you find and replace a specific word in a file using the `sed` command?

```text
You can use the `sed` command with the substitution flag `s/old_word/new_word/g`:
sed -i 's/old_word/new_word/g' filename
```

<sub>Source: linux////Linux Interview Question///; linux/linux commands</sub>

## 246. How do you monitor real-time log files in Linux using the `tail` command?

```text
You can use the `tail` command with the `-f` option to follow changes to a log file in real-time:
tail -f /var/log/syslog
```

<sub>Source: linux////Linux Interview Question///</sub>

## 247. How do you check the open ports on a Linux system using the `nmap` command?

```text
You can use the `nmap` command to scan for open ports on a specific IP address or hostname:
nmap target_ip_or_hostname
```

<sub>Source: linux////Linux Interview Question///</sub>

## 248. How can you kill all processes belonging to a specific user in Linux using the `pkill` command?

```text
You can use the `pkill` command with the `-u` option to kill all processes owned by a specific user:
pkill -u username
```

<sub>Source: linux////Linux Interview Question///</sub>

## 249. How can you find the total number of directories in a directory and its subdirectories in Linux using the `find` and `wc` commands?

```text
You can use the `find` command with the `wc` command to count the directories:
find /path/to/directory -type d | wc -l
```

<sub>Source: linux////Linux Interview Question///</sub>

## 250. How can you check the file system type of a mounted partition in Linux using the `lsblk` command?

```text
You can use the `lsblk` command to display information about block devices and their file system
types:

  lsblk -f
```

<sub>Source: linux////Linux Interview Question///</sub>

## 251. How do you find which process is using a specific port in Linux?

```text
You can use the `lsof` command to find the process ID (PID) associated with a specific port:

lsof -i :port_number
```

<sub>Source: linux////Linux Interview Question///</sub>

## 252. How can you add a static route in Linux?

```text
You can use the `route add` command to add a static route:

sudo route add -net destination_network gw gateway_ip
```

<sub>Source: linux////Linux Interview Question///</sub>

## 253. What does "x" represent in file permissions?

```text
"x" stands for execute permission. It allows a user to execute a file if it is a script or a binary

executable.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 254. How do you terminate a hung or unresponsive process in Linux using the keyboard shortcut?

```text
You can use the keyboard shortcut "Ctrl+C" to terminate a hung or unresponsive process running in
the terminal.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 255. How can you check the available swap space on a Linux system using the `free` command?

```text
You can use the `free` command with the `-h` option to display swap space in human-readable
format:

  free -h
```

<sub>Source: linux////Linux Interview Question///</sub>

## 256. How can you change the priority of a running process in Linux using the `renice` command?

```text
You can use the `renice` command followed by the process ID (PID) and the priority level:
renice -n 10 -p PID
```

<sub>Source: linux////Linux Interview Question///</sub>

## 257. How do you display the total size of a directory and its subdirectories in Linux using the `du` command?

```text
You can use the `du` command with the `-h` and `--max-depth` options:
du -h --max-depth=1 /path/to/directory
```

<sub>Source: linux////Linux Interview Question///</sub>

## 258. How can you check which ports are in use on a Linux system?

```text
You can use the `netstat` command to display active network connections and listening ports:
netstat -tuln
```

<sub>Source: linux////Linux Interview Question///</sub>

## 259. What does the `-h` option do in the `df` command?

```text
The `-h` option in the `df` command displays disk space usage in a human-readable format (e.g., MB,

GB).
```

<sub>Source: linux////Linux Interview Question///</sub>

## 260. How can you change the hostname in Linux?

```text
You can use `hostnamectl set-hostname` to change the hostname:
sudo hostnamectl set-hostname new_hostname
```

<sub>Source: linux////Linux Interview Question///; linux/linux commands</sub>

## 261. How can you see a list of all active services in Linux?

```text
You can use `systemctl` to list all active services:
systemctl list-units --type=service --state=running
```

<sub>Source: linux////Linux Interview Question///</sub>

## 262. What is the purpose of the `ps` command with the `aux` options?

```text
The `ps aux` command displays a detailed list of all running processes, including those of other users.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 263. How can you display the available manual sections in Linux using the `man` command?

```text
You can use the `man` command without any arguments to display a list of available manual sections:
man
```

<sub>Source: linux////Linux Interview Question///</sub>

## 264. How do you check the status of a running service in Linux using the `systemctl` command?

```text
You can use the `systemctl status` command followed by the service name:
systemctl status service_name
```

<sub>Source: linux////Linux Interview Question///</sub>

## 265. How do you check the system's runlevel and identify the default runlevel in Linux using the `runlevel` command?

```text
You can use the `runlevel` command to display the current runlevel and the previous runlevel:
runlevel
```

<sub>Source: linux////Linux Interview Question///</sub>

## 266. How do you flush the DNS cache in Linux?

```text
You can use the `systemd-resolve` command to flush the DNS cache:
sudo systemd-resolve --flush-caches
```

<sub>Source: linux////Linux Interview Question///</sub>

## 267. How can you mount a USB drive in Linux?

```text
You can use the `mount` command followed by the device and mount point:
sudo mount /dev/sdb1 /mnt/usb
```

<sub>Source: linux////Linux Interview Question///</sub>

## 268. How can you rename a file or directory in Linux using the `mv` command?

```text
You can use the `mv` command followed by the current name and the new name:

mv current_name new_name
```

<sub>Source: linux////Linux Interview Question///</sub>

## 269. How do you archive files in Linux?

```text
You can use the `tar` command to create an archive (tarball):
tar -cvf archive.tar files_to_archive
```

<sub>Source: linux////Linux Interview Question///</sub>

## 270. How do you compress a directory in Linux using the `tar` command and gzip compression?

```text
You can use the `tar` command with the `-czvf` options:
tar -czvf archive.tar.gz /path/to/directory
```

<sub>Source: linux////Linux Interview Question///</sub>

## 271. How can you display the contents of a compressed text file in Linux without extracting it using the `zcat` command?

```text
You can use the `zcat` command to display the contents of a compressed text file:

zcat filename.gz
```

<sub>Source: linux////Linux Interview Question///</sub>

## 272. How do you create a new empty file in Linux using the `touch` command?

```text
You can use the `touch` command followed by the filename to create a new empty file:
touch filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 273. What is a shell in Linux?

```text
A shell is a command-line interface that allows users to interact with the Linux operating system.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 274. How do you search for a file using a wildcard character?

```text
You can use the `find` command with wildcard characters:
find /path/to/directory -name "file*.txt"
```

<sub>Source: linux////Linux Interview Question///</sub>

## 275. How can you find a file by its name in Linux?

```text
You can use the `find` command with the `-name` option:
find /path/to/directory -name filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 276. What is the purpose of the `/etc/crontab` file in Linux?

```text
The `/etc/crontab` file contains system-wide cron jobs that are executed by the `cron` daemon.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 277. How do you view the history of commands executed in a terminal session?

```text
You can use the `history` command to display the list of previously executed commands:
history
```

<sub>Source: linux////Linux Interview Question///</sub>

## 278. How can you find all files owned by a specific user in Linux using the `find` command?

```text
You can use the `find` command with the `-user` option:
find /path/to/directory -user username
```

<sub>Source: linux////Linux Interview Question///</sub>

## 279. How do you list the active network interfaces on a Linux system?

```text
You can use the `ifconfig` command (deprecated) or the `ip` command:
ifconfig
or
ip link show
```

<sub>Source: linux////Linux Interview Question///</sub>

## 280. How can you find files larger than a specific size in Linux?

```text
You can use the `find` command with the `-size` option:

find /path/to/directory -size +100M
```

<sub>Source: linux////Linux Interview Question///</sub>

## 281. How do you check the Linux kernel version using the `uname` command?

```text
You can use the `uname` command with the `-r` option to display the kernel version:
uname -r
```

<sub>Source: linux////Linux Interview Question///</sub>

## 282. How do you find and kill a process by its process ID (PID) in Linux using the `kill` command?

```text
You can use the `kill` command followed by the PID of the process to terminate it:
kill PID
```

<sub>Source: linux////Linux Interview Question///</sub>

## 283. How do you display the disk usage statistics of a specific directory and its subdirectories in Linux using the `du` command?

```text
You can use the `du` command with the `-h` and `-d` options:

du -h -d 1 /path/to/directory
```

<sub>Source: linux////Linux Interview Question///</sub>

## 284. How do you find all files modified in the last 24 hours in a directory and its subdirectories?

```text
You can use the `find` command with the `-mtime` option:
find /path/to/directory -mtime -1
```

<sub>Source: linux////Linux Interview Question///</sub>

## 285. How can you append the output of a command to an existing file?

```text
You can use the `>>` symbol to append the output to an existing file:
ls >> file_list.txt
```

<sub>Source: linux////Linux Interview Question///</sub>

## 286. How do you restart a service in Linux?

```text
You can use `systemctl restart` to restart a service:
sudo systemctl restart service_name
```

<sub>Source: linux////Linux Interview Question///</sub>

## 287. How can you create a symbolic link (soft link) to a file or directory in Linux?

```text
You can use the `ln` command with the `-s` option:
ln -s /path/to/source /path/to/symlink
```

<sub>Source: linux////Linux Interview Question///</sub>

## 288. How do you view the contents of a gzipped file in Linux using the `zmore` command?

```text
You can use the `zmore` command to view the contents of a gzipped file:
zmore filename.gz
```

<sub>Source: linux////Linux Interview Question///</sub>

## 289. How do you check the number of currently logged-in users in Linux using the `who` command?

```text
You can use the `who` command to display information about currently logged-in users:
who
```

<sub>Source: linux////Linux Interview Question///</sub>

## 290. How do you search for files and directories in Linux using the `locate` command?

```text
You can use the `locate` command followed by the file or directory name:

locate filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 291. How do you find the process using the most CPU resources in Linux using the `top` command?

```text
You can use the `top` command and press "Shift+P" to sort processes based on CPU usage.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 292. How can you find a specific word within files in a directory and its subdirectories?

```text
You can use the `grep` command with the `-r` option:
grep -r "word" /path/to/directory
```

<sub>Source: linux////Linux Interview Question///</sub>

## 293. How can you repeat the last executed command in the terminal?

```text
You can use the `!!` (double exclamation mark) to repeat the last executed command:
!!
```

<sub>Source: linux////Linux Interview Question///</sub>

## 294. What is the default shell in most Linux distributions?

```text
The default shell in many Linux distributions is the Bash shell (Bourne Again SHell).
```

<sub>Source: linux////Linux Interview Question///</sub>

## 295. How do you redirect the output of a command to a file?

```text
You can use the `>` symbol to redirect standard output to a file:
ls > file_list.txt
```

<sub>Source: linux////Linux Interview Question///</sub>

## 296. How do you create a new directory in Linux using the `mkdir` command?

```text
You can use the `mkdir` command followed by the directory name:
mkdir directory_name
```

<sub>Source: linux////Linux Interview Question///</sub>

## 297. How do you remove software packages using `yum` on CentOS/RHEL?

```text
To remove software packages, you can use `yum remove`:
sudo yum remove package_name
```

<sub>Source: linux////Linux Interview Question///</sub>

## 298. How can you display the contents of a file in hexadecimal format in Linux using the `xxd` command?

```text
You can use the `xxd` command to display a file in hexadecimal format:
xxd filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 299. What does "w" represent in file permissions?

```text
"w" stands for write permission. It allows a user to modify the content of a file.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 300. How do you unmount a mounted filesystem in Linux?

```text
You can use the `umount` command followed by the mount point:
sudo umount /mnt/usb
```

<sub>Source: linux////Linux Interview Question///</sub>

## 301. How do you check the number of running processes in Linux using the `ps` command?

```text
You can use the `ps` command to display a list of running processes:
ps -e | wc -l
```

<sub>Source: linux////Linux Interview Question///</sub>

## 302. How can you remove a directory in Linux using the `rmdir` command?

```text
You can use the `rmdir` command to remove an empty directory:
rmdir directory_name
```

<sub>Source: linux////Linux Interview Question///</sub>

## 303. How can you change file permissions in symbolic notation?

```text
You can use the `chmod` command with symbolic notation:
chmod u+rwx,g+rw,o+r file
```

<sub>Source: linux////Linux Interview Question///</sub>

## 304. How can you check the available wireless networks in Linux?

```text
You can use the `iwlist` command with your wireless interface:

iwlist wlan0 scan
```

<sub>Source: linux////Linux Interview Question///</sub>

## 305. What is the purpose of the `yum.conf` file on CentOS/RHEL?

```text
The `yum.conf` file contains configuration options for the `yum` package manager.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 306. How do you check the running kernel version and release information in Linux using the `uname` command?

```text
You can use the `uname` command with the `-r` and `-v` options:
uname -r
uname -v
```

<sub>Source: linux////Linux Interview Question///</sub>

## 307. What is the difference between `rm` and `rmdir`?

```text
`rm` is used to remove files, while `rmdir` is used to remove empty directories.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 308. How can you list all users on the system?

```text
You can use the `cat` command to display the `/etc/passwd` file:
cat /etc/passwd
```

<sub>Source: linux////Linux Interview Question///</sub>

## 309. How can you decompress a tarball compressed with gzip in Linux?

```text
You can use the `tar` command with the `-xzvf` options:
tar -xzvf archive.tar.gz
```

<sub>Source: linux////Linux Interview Question///</sub>

## 310. What does "r" represent in file permissions?

```text
"r" stands for read permission. It allows a user to view the content of a file.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 311. How can you check the load average of a Linux system using the `uptime` command?

```text
You can use the `uptime` command to view the load average of the system:
uptime
```

<sub>Source: linux////Linux Interview Question///</sub>

## 312. How do you check the total size of a directory in Linux?

```text
You can use the `du` command with the `-h` option:

du -sh /path/to/directory
```

<sub>Source: linux////Linux Interview Question///</sub>

## 313. How can you update the package list and upgrade installed packages on a Debian/Ubuntu system?

```text
You can use the following commands:

sudo apt-get update
sudo apt-get upgrade
```

<sub>Source: linux////Linux Interview Question///</sub>

## 314. How can you find a specific word in a file regardless of its case (case-insensitive search)?

```text
You can use the `grep` command with the `-i` option:
grep -i "word" filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 315. How can you find the number of occurrences of a word in a file using the `grep` command?

```text
You can use the `grep` command with the `-c` option:
grep -c "word" filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 316. How can you change the password for a user in Linux using the `passwd` command?

```text
You can use the `passwd` command followed by the username:
  passwd username
```

<sub>Source: linux////Linux Interview Question///</sub>

## 317. How do you check the current runlevel in Linux using the `runlevel` command?

```text
You can use the `runlevel` command to display the current runlevel:
runlevel
```

<sub>Source: linux////Linux Interview Question///</sub>

## 318. How do you display the current working directory in Linux using the `pwd` command?

```text
You can use the `pwd` command to display the current working directory:
pwd
```

<sub>Source: linux////Linux Interview Question///</sub>

## 319. How can you find the package that provides a specific file in Debian/Ubuntu?

```text
You can use the `dpkg` command with the `-S` option:
dpkg -S /path/to/file
```

<sub>Source: linux////Linux Interview Question///</sub>

## 320. How can you check the available memory (RAM) on a Linux system using the `free` command?

```text
You can use the `free` command to display memory usage statistics:
free -h
```

<sub>Source: linux////Linux Interview Question///</sub>

## 321. How do you display the content of a file in reverse order in Linux using the `rev` command?

```text
You can use the `rev` command to reverse the lines of a file:
rev filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 322. How do you check the number of CPU cores in Linux using the `nproc` command?

```text
You can use the `nproc` command to display the number of CPU cores:
nproc
```

<sub>Source: linux////Linux Interview Question///</sub>

## 323. How do you extract files from a tarball?

```text
You can use the `tar` command with the `-x` option:
tar -xvf archive.tar
```

<sub>Source: linux////Linux Interview Question///</sub>

## 324. What is the purpose of the `/etc/hosts` file in Linux?

```text
The `/etc/hosts` file is used to map IP addresses to hostnames manually.
```

<sub>Source: linux////Linux Interview Question///</sub>

## 325. How can you check the file type of a given file in Linux using the `file` command?

```text
You can use the `file` command to determine the file type:
file filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 326. How can you display the environment variables in Linux using the `env` command?

```text
You can use the `env` command to display the environment variables:
env
```

<sub>Source: linux////Linux Interview Question///</sub>

## 327. How can you display the content of a file on the terminal in real-time?

```text
You can use the `tail` command with the `-f` option:

tail -f filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 328. How do you print the line number along with the matched lines using `grep` in Linux?

```text
You can use the `-n` option with `grep`:
grep -n "pattern" filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 329. How do you add a user to a specific group in Linux?

```text
You can use the `usermod` command:
usermod -aG groupname username
```

<sub>Source: linux////Linux Interview Question///</sub>

## 330. How do you find the number of words in a text file in Linux using the `wc` command?

```text
You can use the `wc` command with the `-w` option:
wc -w filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 331. How can you display the inode number of a file in Linux using the `ls` command?

```text
You can use the `ls` command with the `-i` option:
ls -i filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 332. How do you check the contents of the kernel ring buffer (dmesg) in Linux using the `dmesg` command?

```text
You can use the `dmesg` command to display kernel messages:
dmesg
```

<sub>Source: linux////Linux Interview Question///</sub>

## 333. How can you display the current system time in epoch format in Linux using the `date` command?

```text
You can use the `date` command with the `+%s` option:
date +%s
```

<sub>Source: linux////Linux Interview Question///</sub>

## 334. How can you copy a file in Linux?

```text
You can use the `cp` command:
cp source_file destination_file
```

<sub>Source: linux////Linux Interview Question///</sub>

## 335. How do you move a file in Linux?

```text
You can use the `mv` command:
mv source_file destination_file
```

<sub>Source: linux////Linux Interview Question///</sub>

## 336. How do you search for a package using `apt` in Debian/Ubuntu?

```text
You can use the `apt search` command:
apt search package_name
```

<sub>Source: linux////Linux Interview Question///</sub>

## 337. How can you change the group ownership of a file?

```text
You can use the `chgrp` command:

chgrp new_group filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 338. How do you display a list of all installed packages on a Debian/Ubuntu system?

```text
You can use `dpkg` to list all installed packages:
dpkg -l
```

<sub>Source: linux////Linux Interview Question///</sub>

## 339. How can you check the file system type of a disk partition in Linux?

```text
You can use the `df` command with the `-T` option:
df -T
```

<sub>Source: linux////Linux Interview Question///</sub>

## 340. How can you check the disk usage of all mounted filesystems in Linux using the `df` command?

```text
You can use the `df` command with the `-h` option:
df -h
```

<sub>Source: linux////Linux Interview Question///</sub>

## 341. How do you calculate disk usage of a directory and its subdirectories in Linux?

```text
You can use the `du` command:
du -sh /path/to/directory
```

<sub>Source: linux////Linux Interview Question///</sub>

## 342. How do you create a new directory in Linux?

```text
You can use the `mkdir` command:

mkdir new_directory
```

<sub>Source: linux////Linux Interview Question///</sub>

## 343. How can you check for available updates using `yum` on CentOS/RHEL?

```text
You can use `yum check-update`:
sudo yum check-update
```

<sub>Source: linux////Linux Interview Question///</sub>

## 344. How can you check the Linux distribution and version information?

```text
You can use the `lsb_release` command:
lsb_release -a
```

<sub>Source: linux////Linux Interview Question///</sub>

## 345. How can you decompress a compressed file in Linux?

```text
You can use the `gunzip` command:
gunzip filename.gz
```

<sub>Source: linux////Linux Interview Question///</sub>

## 346. How do you find the process ID (PID) of a specific running process?

```text
You can use the `pgrep` command:
pgrep process_name
```

<sub>Source: linux////Linux Interview Question///</sub>

## 347. How can you check the system information and hostname in Linux?

```text
You can use the `hostnamectl` command:
hostnamectl
```

<sub>Source: linux////Linux Interview Question///</sub>

## 348. How do you set a password for a user in Linux?

```text
You can use the `passwd` command:
passwd username
```

<sub>Source: linux////Linux Interview Question///</sub>

## 349. How can you display the groups a user belongs to?

```text
You can use the `groups` command:
groups username
```

<sub>Source: linux////Linux Interview Question///</sub>

## 350. How do you display the crontab entries for the current user?

```text
You can use the `crontab -l` command:
crontab -l
```

<sub>Source: linux////Linux Interview Question///</sub>

## 351. How can you create an empty file in Linux?

```text
You can use the `touch` command:
touch filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 352. How do you display the file type of a given file in Linux?

```text
You can use the `file` command:

file filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 353. How do you display the contents of a text file from the beginning?

```text
You can use the `head` command:
head filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 354. How do you display the last few lines of a text file?

```text
You can use the `tail` command:
tail filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 355. How do you sort the lines of a text file in Linux?

```text
You can use the `sort` command:
sort filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 356. How do you display the contents of a file in reverse order using the `tac` command?

```text
You can use the `tac` command:
tac filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 357. How do you remove a file in Linux?

```text
You can use the `rm` command:
rm filename
```

<sub>Source: linux////Linux Interview Question///</sub>

## 358. How can you see the process tree (parent-child relationship) in Linux?

```text
You can use the `pstree` command:
pstree
```

<sub>Source: linux////Linux Interview Question///</sub>

## 359. How can you see the list of users currently logged in to the system?

```text
You can use the `who` command:
who
```

<sub>Source: linux////Linux Interview Question///</sub>

## 360. How can you see the contents of a directory in Linux?

```text
You can use the `ls` command:

ls
```

<sub>Source: linux////Linux Interview Question///</sub>

## 361. Missing libraries

```text
Check error message, install required packages, verify ldd output.

48) df shows full after cleanup

Deleted files still open by processes. Check with lsof.

49) Service slow to start

Check logs, dependencies, disk or network delays.

50) Intermittent high CPU usage

Use top, check running processes, logs, and scheduled jobs.

                                           @Ramesh Singh

                                               Flow for more….
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 362. Permission denied while accessing a directory

```text
Check directory permissions (ls -ld), ownership, user/group membership, execute permission
on parent directories, and SELinux context if enabled.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 363. Service not running after reboot

```text
Check service status, enablement, and logs: systemctl status, systemctl is-enabled,
journalctl -u service.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 364. /home disk usage is high

```text
Use df -h to confirm, then du -sh /home/* to identify large directories. Drill down with du -
sh *.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 365. Root password forgotten

```text
Reboot into single-user or rescue mode, remount root as read-write, reset password using
passwd.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 366. Unexpected reboot

```text
Check /var/log/messages, /var/log/syslog, journalctl, and look for kernel panic or
OOM events.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 367. Cron job did not run

```text
Check cron service status, crontab syntax, permissions, environment variables, and cron logs.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 368. Important file deleted

```text
Stop writing to disk immediately. Restore from backup or check recovery options if available.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 369. Slow SSH login

```text
Check DNS resolution, reverse DNS, SSH logs, and /etc/ssh/sshd_config. Test with ssh -
vvv.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 370. Cannot switch user using su

```text
Verify user password, /etc/passwd, /etc/shadow, PAM config, and wheel group membership.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 371. Logs filling disk

```text
Find large logs using du in /var/log. Rotate or truncate logs, verify logrotate config.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 372. Incorrect server time

```text
Check time and timezone with date and timedatectl. Enable NTP or chrony and sync time.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 373. Frequent “command not found”

```text
Check PATH variable, shell profile files, and whether required packages are installed.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 374. System slow after many days

```text
Check CPU, memory, disk, zombie processes, and uptime. A restart may temporarily help.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 375. No space left but disk shows free

```text
Check inode usage with df -i. Also check deleted files held by processes using lsof.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 376. High swap usage

```text
Indicates memory pressure. Check RAM usage, running processes, and swappiness value.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 377. Date mismatch in logs

```text
Timezone mismatch or application using UTC. Verify system and app timezone settings.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 378. Filesystem becomes read-only

```text
Usually due to filesystem errors. Check dmesg, logs, and run fsck after unmounting.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 379. High memory usage by a process

```text
Identify using top or ps aux --sort=-%mem. Restart or stop the process if required.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 380. Service starts manually but not on boot

```text
Service not enabled or dependency issue. Check systemctl enable and unit file.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 381. Application cannot write to /var

```text
Check permissions, disk space, SELinux context, and filesystem mount options.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 382. Home directory missing

```text
Check /etc/passwd, recreate directory, set correct ownership and permissions.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 383. Cannot execute script

```text
Check execute permission, correct shebang, file ownership, and line endings.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 384. Cannot change password

```text
Account locked, password policy, disk full, or /etc/shadow permission issue.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 385. User account locked

```text
Check with passwd -S, unlock using passwd -u, and verify login permissions.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 386. Service fails after config change

```text
Validate config syntax, check logs, and rollback to last working config.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 387. Cannot use sudo

```text
Check /etc/sudoers, group membership, sudo permissions, and file syntax.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 388. Disk size incorrect

```text
Verify using lsblk, fdisk -l, and check partition vs filesystem size.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 389. SSH key login stopped

```text
Check permissions on .ssh directory, authorized_keys, and SSH config.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 390. Process not terminating

```text
Use kill -9 after confirming it is safe. Check if stuck in D state.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 391. High disk I/O wait

```text
Use iostat first to see disk bottlenecks, then identify processes.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 392. Incorrect hostname

```text
Update using hostnamectl and verify /etc/hostname and /etc/hosts.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 393. Slow command response

```text
Check CPU, memory, load average, disk I/O, and network latency.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 394. SSH login fails but ping works

```text
Check SSH service, firewall, port availability, and SSH logs.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 395. Read-only filesystem after reboot

```text
Run filesystem check and repair before remounting read-write.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 396. Cannot reach gateway

```text
Check IP, route table, gateway config, and interface status.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 397. New disk not visible

```text
Run lsblk, fdisk -l, and check kernel messages using dmesg.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 398. Emergency mode on boot

```text
Check failed mounts, /etc/fstab, and logs shown on console.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 399. Slow user login

```text
Check .bashrc, .profile, PAM logs, and authentication logs.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 400. Filesystem errors in logs

```text
Plan filesystem check using fsck during maintenance window.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 401. Cron runs manually but not automatically

```text
Environment variables, PATH issues, or cron permissions.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 402. Filesystem not mounting on reboot

```text
Inspect /etc/fstab for incorrect entries.
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers</sub>

## 403. File & Directory Operations

```text
Command         Description
                  List files with details
ls -l          List hidden files
                  Print working directory
ls -a

pwd

cd <dir>             Change directory
                       Create new directory
mkdir <dir>          Create nested directories
                       Remove empty directory
mkdir -p /path/to/dir  Remove directory recursively
                       Create an empty file
rmdir <dir>          Copy file/directory
                       Move/rename file
rm -r <dir>          Show file metadata
                       Display directory structure (install with apt/yum)
touch <file>

cp <src> <dest>

mv <src> <dest>

stat <file>

tree

Best Practice: Always use -i with rm to avoid accidental deletions.
```

<sub>Source: linux/Linux Cheat Sheet</sub>

## 404. Process Management

```text
Command              Description

ps aux             Show all processes

top               Show real-time process usage

htop              Interactive process manager (install separately)

jobs              Show background jobs

fg %1             Bring job 1 to foreground

bg %1             Resume job 1 in background

kill <pid>         Kill process by PID

kill -9 <pid>      Force kill process

systemctl status <svc> Show service status

systemctl start <svc> Start a service

systemctl stop <svc> Stop a service

systemctl restart <svc> Restart a service

Best Practice: Use systemctl for services instead of manually killing PIDs.
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; cloud_computing/comands; linux/Linux Cheat Sheet; linux/Linux command </sub>

## 405. System Information

```text
Command         Description
                  Show kernel name, version, and system info
uname -a        Display system hostname
                  Show how long the system has been running
Hostname        Show current logged-in user
                  Show user ID and group ID
uptime          Show current system date and time
                  Display current month calendar
whoami          less`

id

date

cal

`dmesg

Best Practice: Use dmesg and uname for debugging hardware and OS-level issues.
```

<sub>Source: cloud_computing/comands; linux/Linux Cheat Sheet</sub>

## 406. User Management

```text
Command         Description
                  Show who is logged in
who            Show logged-in users and activity
                  Add a new user
w              Remove a user
                  Change user password
adduser <user>   Switch to another user
                  Show group membership
Userdel <user>   Add user to sudo group

Passwd <user>

su - <user>

groups <user>

usermod -aG

sudo <user>

Best Practice: Create non-root users for daily operations; restrict root access.
```

<sub>Source: cloud_computing/comands; linux/Linux Cheat Sheet</sub>

## 407. Package Management

```text
Ubuntu/Debian (APT)

Command              Description
apt update           Update package list
apt upgrade          Upgrade all packages
apt install <pkd>     Install package
apt remove <pkg>      Remove package
apt search <pkg>      Search package

CentOS/RHEL (YUM/DNF)

Command              Description
yum install <pkg>     Install package
yum remove <pkg>      Remove package
yum update           Update all packages
dnf search <pkg>      Search package
```

<sub>Source: cloud_computing/comands; linux/Linux Cheat Sheet</sub>

## 408. File Permissions & Ownership

```text
Command              Description

ls -l               View permissions

chmod <file>         755 rwx for owner, r-x for group/others

chmod u+x <file>  Add execute permission to user

chmod g-w <file>  Remove write permission for group

chown user <file>  Change owner

chown user:group <file> Change owner and group

umask                Show default permissions

Best Practice: Restrict permissions to least privilege; avoid 777 unless testing.
```

<sub>Source: linux/Linux Cheat Sheet</sub>

## 409. Disk Management

```text
Command            Description

df -h             Show disk usage

du -sh <dir>       Show size of directory

lsblk             List block devices

mount             Show mounted file systems

umount /mnt        Unmount filesystem

fdisk -l          Show disk partitions

ls -lh /dev/disk/by-uuid/ Show disk UUIDs

blkid             Show block device IDs

Best Practice: Use du -sh * to check which directories are consuming space.
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux Cheat Sheet; linux/Linux command </sub>

## 410. Search & Find

```text
Command              Description

find / -name <file>   Find file by name

find / -type f -size +100M Find files larger than 100MB

grep "text" <file>    Search inside a file

grep -r "text" <dir>  Recursive search in directory

Which <command>       Show command path

whereis <command> Show all command locations

locate <file>        Find file using index

Best Practice: Use grep -i for case-insensitive searches.
```

<sub>Source: linux/Linux Cheat Sheet</sub>

## 411. System Monitoring

```text
Command       Description
                Show memory usage
free -h      Show load average
                Show kernel messages
uptime        CPU and I/O statistics
                Virtual memory statistics
dmesg         Show CPU usage at 1 sec intervals (install sysstat)

iostat

vmstat

sar -u 1 3

Best Practice: Use htop and glances for interactive system monitoring.
```

<sub>Source: linux/Linux Cheat Sheet</sub>

## 412. What is a runlevel in Linux?

```text
A runlevel is a mode of operation in Linux that defines the
state of the machine after boot. Different runlevels are used
for different purposes, such as single-user mode, multi-user
mode, and graphical mode.
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 413. What is the rsync command used for?

```text
rsync is used to sync files and directories between two
locations, either locally or remotely.
For example:
rsync -avz /source/path /destination/path
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 414. How do you view the contents of a file in Linux without opening it?

```text
You can use commands like cat, less, more, or head to view
the contents of a file without opening it in an editor.
For example:
cat filename
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 415. What is the difference between kill and kill -9 in Linux?

```text
• kill sends a TERM signal to terminate the process
   gracefully.

• kill -9 sends a KILL signal, which forcefully kills the
   process.
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 416. What is a symbolic link in Linux?

```text
A symbolic link, or symlink, is a file that points to another file
or directory. It acts as a shortcut to the target file or directory.
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 417. How do you find files containing specific text in Linux?

```text
You can use the grep command to search for files containing
specific text.
For example:
grep -r "text_to_search" /path/to/directory
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 418. What is the /etc/passwd file used for?

```text
The /etc/passwd file contains user account information such
as username, user ID (UID), group ID (GID), home directory,
and shell.
```

<sub>Source: linux////Linux Interview Question///; linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 419. How do you execute a shell script in Linux?

```text
You can run a shell script by making it executable with chmod
and then executing it.
For example:

chmod +x script.sh

./script.sh
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 420. How do you copy files between two remote systems in Linux?

```text
You can use the scp or rsync command to copy files between
remote systems.
For example:
scp file user@remote:/path/to/destination
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 421. What does the ls -l command do in Linux?

```text
The ls -l command lists files and directories in a detailed
format, showing permissions, ownership, size, and
modification time.
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 422. How do you set file permissions recursively in Linux?

```text
You can use the chmod command with the -R flag to set file
permissions recursively.
For example:
chmod -R 755 /directory/path
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 423. How do you update a package in Linux?

```text
You can use apt-get or yum to update a package.
For example:
sudo apt-get update package_name
or
sudo yum update package_name
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 424. How do you schedule a job to run at a specific time in Linux?

```text
You can use the cron scheduler by editing the crontab file:
crontab -e

Then add a job like this:
0 5 * * * /path/to/script
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 425. How do you compress files in Linux?

```text
You can use the gzip, bzip2, or tar command to compress
files.
For example, to compress a file using gzip:
gzip filename
```

<sub>Source: linux////Linux Interview Question///; linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 426. How do you search for a specific word in all files in a directory?

```text
You can use the grep command to search for a word in all files
within a directory:
grep -r "search_word" /directory/path
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 427. How do you create a symbolic link in Linux?

```text
You can use the ln command with the -s flag to create a
symbolic link.
For example:
ln -s /path/to/file /path/to/symlink
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 428. What is SELinux?

```text
SELinux (Security-Enhanced Linux) is a security module that
provides access control security policies for Linux systems.
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions; linux/inux interview q</sub>

## 429. How do you delete a directory in Linux?

```text
You can use the rm command with the -r option to remove a

directory and its contents.
For example:
rm -r directory_name
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 430. What is NFS in Linux?

```text
NFS (Network File System) is a protocol that allows you to
share files and directories between systems over a network.
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 431. How do you compress a file in Linux?

```text
You can use the gzip or zip command to compress a file.
For example:
gzip filename
or
zip compressedfile.zip filename
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 432. How do you check system logs in Linux?

```text
You can use the journalctl command (for systemd) or view log
files in /var/log/.
For example:
cat /var/log/syslog
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 433. How do you list all running services in Linux?

```text
You can use the systemctl list-units command to list all

running services:
systemctl list-units --type=service
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 434. What does the touch command do?

```text
touch is used to create an empty file or update the
timestamp of an existing file.
For example:
touch filename
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions; linux/linux commands</sub>

## 435. What does the nohup command do in Linux?

```text
nohup allows a process to continue running even after you
log out of the session.
For example:
nohup command &
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 436. How do you change the default shell for a user in Linux?

```text
You can use the chsh command to change the default shell

for a user.
For example:
chsh -s /bin/bash username
```

<sub>Source: linux////Linux Interview Question///; linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 437. How do you schedule a task in Linux using cron?

```text
You can use the crontab command to schedule tasks. For
example, to edit the cron jobs for a user:
crontab -e
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 438. How do you list the processes owned by a specific user in Linux?

```text
You can use the ps command with the -u option to list
processes owned by a user.
For example:
ps -u username
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 439. What is the purpose of the /dev directory in Linux?

```text
The /dev directory contains device files that represent
hardware components and virtual devices in Linux.
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 440. How do you find the PID of a running process in Linux?

```text
You can use the pidof or ps command to find the PID of a
running process.
For example:
pidof processname
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 441. How do you count the number of lines in a file in Linux?

```text
You can use the wc command with the -l option to count the
number of lines.
For example:
wc -l filename
```

<sub>Source: linux////Linux Interview Question///; linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 442. How do you change the ownership of a file in Linux?

```text
You can use the chown command to change the ownership of
a file.
For example:
chown user:group filename
```

<sub>Source: linux////Linux Interview Question///; linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 443. How do you set permissions for a directory in Linux?

```text
You can use the chmod command to set permissions for a
directory.
For example:
chmod 755 directory_name
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 444. What does du command do in Linux?

```text
The du command estimates and displays the disk space used
by files and directories.
For example:
du -h
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 445. How do you stop a process in Linux?

```text
You can use the kill command followed by the process ID
(PID) to stop a process.
For example:
kill PID
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 446. What does the mount command do in Linux?

```text
The mount command is used to attach a filesystem to a
specific directory in the filesystem hierarchy.
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 447. What is the purpose of the top command in Linux?

```text
The top command shows real-time system information,
including processes, memory usage, and CPU usage.
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 448. What does the chmod command do?

```text
chmod is used to change the file permissions of a file or
directory.
For example:
chmod 755 filename
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 449. How do you view hidden files in Linux?

```text
You can use the ls -a command to view hidden files (files that
start with a dot).
For example:
ls -a
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 450. How do you search for text within files in Linux?

```text
You can use the grep command to search for text within files.
For example:
grep search_term filename
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 451. How do you find the size of a directory in Linux?

```text
You can use the du command to find the size of a directory.
For example:
du -sh /path/to/directory
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 452. How do you check the status of a service in Linux?

```text
You can use the systemctl command to check the status of a

service:
systemctl status servicename
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 453. How do you display disk partitions in Linux?

```text
You can use the fdisk or lsblk command to display disk
partitions.
For example:
fdisk -l or lsblk
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 454. How do you check the IP address of a Linux system?

```text
You can use the ip command or ifconfig command to check
the IP address.
For example:
ip addr show
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 455. How do you uncompress a .tar.gz file in Linux?

```text
You can use the tar command to uncompress a .tar.gz file.
For example:
tar -xvzf filename.tar.gz
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 456. How do you check system uptime in Linux?

```text
You can use the uptime command to see how long the system
has been running.
For example:
uptime
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 457. What does the chmod 777 command do?

```text
chmod 777 gives full read, write, and execute permissions to
the file owner, group, and others.
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 458. How do you display the last 10 lines of a file in Linux?

```text
You can use the tail command to display the last 10 lines of a
file.
For example:
tail filename
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 459. How do you display a list of all active network connections in Linux?

```text
You can use the netstat command to display active network
connections.
For example:
netstat -an
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 460. How do you display the routing table in Linux?

```text
You can use the route or ip route command to display the

routing table.
For example:
route -n
```

<sub>Source: linux////Linux Interview Question///; linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 461. How do you create an alias in Linux?

```text
You can use the alias command to create a shortcut for a
command.
For example:
alias ll= ls -l
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 462. How do you switch between users in Linux?

```text
You can use the su command followed by the username to
switch users.
For example:
su username
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 463. How do you view the contents of a file in Linux?

```text
You can use the cat, less, or more commands to view file
contents.
For example:
cat filename
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 464. How do you see all environment variables in Linux?

```text
You can use the printenv command to display all environment
variables.
For example:
printenv
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 465. How do you find large files in Linux?

```text
You can use the find command to locate large files.
For example:
find / -type f -size +100M
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 466. How do you monitor real-time system processes in Linux?

```text
You can use the top or htop command to monitor real-time
system processes.
For example:
top
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 467. What is the difference between cron and at?

```text
• cron is used for scheduling recurring tasks.

• at is used for scheduling one-time tasks.
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 468. How do you make a file read-only in Linux?

```text
You can use the chmod command to set read-only
permissions.
For example:
chmod 444 filename
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 469. How do you check the disk usage of a directory in Linux?

```text
You can use the du command to check the disk usage of a
directory:
du -sh /directory/path
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 470. How do you check for open ports in Linux?

```text
You can use the netstat or ss command to check for open
ports.
For example:
netstat -tuln
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 471. How do you create a new user in Linux?

```text
You can use the useradd command to create a new user.
For example:
sudo useradd username
```

<sub>Source: linux////Linux Interview Question///; linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 472. How do you find files in Linux?

```text
You can use the find command to search for files.
For example:
find /path -name filename
```

<sub>Source: linux////Linux Interview Question///; linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 473. What is a shell script in Linux?

```text
A shell script is a file containing a series of commands that
are executed by the shell.
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 474. What is a daemon in Linux?

```text
A daemon is a background process that runs continuously
and usually starts at boot time.
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 475. How do you rename a file in Linux?

```text
You can use the mv command to rename a file.

For example:
mv old_filename new_filename
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 476. How do you check which users are currently logged in to the system?

```text
You can use the who or w command to see the currently
logged-in users.
For example:
who
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions; linux/inux interview q</sub>

## 477. What is the purpose of the df command in Linux?

```text
df displays the amount of disk space available on the file
system.
For example:
df -h
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 478. How do you delete a user in Linux?

```text
You can use the userdel command to delete a user.
For example:
sudo userdel username
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 479. How do you display the current environment variables?

```text
You can display environment variables using the printenv or
env command:
printenv
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 480. How do you list all services in a systemd-based Linux distribution?

```text
You can use the systemctl list-units --type=service command
to list all services.
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 481. What does the alias command do in Linux?

```text
alias allows you to create shortcuts for commands.
For example:
alias ll= ls -la
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 482. What does the df -h command do?

```text
df -h shows the available disk space on your system in a
human-readable format.
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 483. How do you extract a tar.gz file in Linux?

```text
You can extract a tar.gz file using the tar command:
tar -xzvf filename.tar.gz
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 484. What is the ps command used for in Linux?

```text
ps displays the currently running processes on the system.
For example:
ps aux
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 485. How do you kill a process in Linux?

```text
You can use the kill command with the process ID (PID).
For example:
kill PID
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 486. How do you add a new group in Linux?

```text
You can use the groupadd command to add a new group:
sudo groupadd groupname
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 487. How do you check memory usage in Linux?

```text
You can use the free command to check memory usage.
For example:
free -h
```

<sub>Source: linux////Linux Interview Question///; linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 488. How do you check the version of the Linux kernel you re using?

```text
You can use the uname command with the -r option.
For example:
uname -r
```

<sub>Source: linux////Linux Interview Question///; linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 489. What is crontab in Linux?

```text
crontab is used to schedule tasks (cron jobs) to run at specific
times.
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 490. How do you check the disk usage of a filesystem in Linux?

```text
You can use the df command to check disk usage.
For example:
df -h
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 491. How do you find the IP address of your system in Linux?

```text
You can find the IP address using the ip command:
ip addr show
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 492. How do you list all open files in Linux?

```text
You can use the lsof command to list all open files:
lsof
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 493. How do you view disk partitions in Linux?

```text
You can use the fdisk -l command to view disk partitions.
```

<sub>Source: linux/Linux Interview Q&A Handbook – 100 Most Asked Questions</sub>

## 494. SSH Access Denied

```text
Situation: A DevOps user cannot SSH into the server.
Solution (commands):

   id <user>
   ls -ld /home/<user>/.ssh

   ls -l /home/<user>/.ssh/authorized_keys
   sudo tail -n 100 /var/log/auth.log
   sudo tail -n 100 /var/log/secure
   sudo systemctl status sshd
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 495. Log File Analysis

```text
Situation: Application crashed last night.

Solution (commands):

   sudo grep -i "error" /var/log/syslog | tail -20
   sudo journalctl -u nginx --since "yesterday" --no-pager
   sudo journalctl --since "2026-01-01" --until "2026-01-02" --no-pager
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 496. Disk Space Alert

```text
Situation: Jenkins jobs are failing due to low disk space.
Solution (commands):

   df -h
   sudo du -sh /* 2>/dev/null | sort -hr | head -10
   sudo find /var/log -type f -name "*.log" -mtime +7 -delete
   sudo docker system prune -a --volumes
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 497. Systemd Unit Override

```text
Situation: Need custom environment variables for a service.
Solution (commands):

   sudo systemctl edit <svc>
   # add:
   # [Service]
   # Environment="KEY=value"
   sudo systemctl daemon-reload
   sudo systemctl restart <svc>
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 498. File Permission Error

```text
Situation: Jenkins reports “Permission denied”.

Solution (commands):

   ls -l /var/lib/jenkins
   sudo chown -R jenkins:jenkins /var/lib/jenkins
   sudo chmod -R 755 /var/lib/jenkins
   sudo getenforce
   sudo setenforce 0
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 499. Service Fails After Reboot

```text
Situation: Docker doesn’t start automatically.

Solution (commands):

   sudo systemctl enable docker
   sudo systemctl start docker
   sudo systemctl status docker
   sudo journalctl -u docker -n 200 --no-pager
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 500. LVM Volume Out of Space

```text
Situation: / or /var on LVM is full.
Solution (commands):

   lsblk
   sudo vgs
   sudo lvs
   sudo lvextend -L +10G /dev/<vg>/<lv>
   sudo resize2fs /dev/<vg>/<lv>
   # XFS:
   sudo xfs_growfs /
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 501. SSH Key Authentication Not Working

```text
Situation: SSH keeps asking password.
Solution (commands):

   ssh -vvv user@host
   chmod 700 ~/.ssh
   chmod 600 ~/.ssh/authorized_keys
   sudo grep -i pubkey /var/log/auth.log | tail
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 502. Nginx 502 Bad Gateway

```text
Situation: Nginx returns 502.
Solution (commands):

   sudo tail -n 200 /var/log/nginx/error.log
   sudo ss -lntp | grep :<upstream_port>
   curl -v http://127.0.0.1:<upstream_port>
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 503. Copy Files Between Servers

```text
Situation: Copy backup to another node.
Solution (commands):

   scp /backup/db_backup.sql user@10.10.10.2:/data/backups/
   rsync -avz /backup/ user@10.10.10.2:/data/backups/
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 504. Service Starts Then Stops

```text
Situation: Systemd service immediately exits.
Solution (commands):

   sudo systemctl status <svc>
   sudo journalctl -u <svc> -n 200 --no-pager
   sudo systemctl cat <svc>
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 505. Apache Not Serving Pages

```text
Situation: HTTPD runs but pages not loading.
Solution (commands):

   sudo systemctl status httpd
   sudo tail -n 100 /var/log/httpd/error_log
   sudo ss -lntp | grep :80
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 506. Time Drift / NTP Issue

```text
Situation: TLS fails due to wrong time.
Solution (commands):

   timedatectl
   sudo timedatectl set-ntp true
   sudo chronyc sources -v
   sudo systemctl status chronyd
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 507. Inodes Exhausted

```text
Situation: Disk free but cannot create files.
Solution (commands):

   df -i
   sudo find /var -xdev -type f | wc -l
   sudo find /var -xdev -type f -size 0 -delete
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 508. Sudo Without Password

```text
Situation: Allow CI user to run limited commands.
Solution (commands):

   sudo visudo
   # Example:
   # jenkins ALL=(ALL) NOPASSWD:/bin/systemctl restart nginx
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 509. Disk Full on /var

```text
Situation: /var is 100% used.
Solution (commands):

   df -h /var
   sudo du -sh /var/* 2>/dev/null | sort -hr | head -10
   sudo journalctl --vacuum-time=7d
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 510. Identify Large Files

```text
Situation: Need to find huge files quickly.
Solution (commands):

   sudo find / -type f -size +1G 2>/dev/null -exec ls -lh {} \; | sort -k5 -hr |
   head
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 511. Service Dependency Failure

```text
Situation: App fails because DB service not ready.

Solution (commands):

   sudo systemctl list-dependencies <svc>
   sudo systemctl status <dependency>
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 512. Memory Leak Suspected

```text
Situation: RAM usage increases over time.
Solution (commands):

   free -m
   ps -eo pid,comm,%mem --sort=-%mem | head
   sudo pmap -x <PID> | tail -20
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 513. High CPU Usage

```text
Situation: Web server is slow due to CPU hogging.
Solution (commands):

   top
   ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head
   sudo kill -9 <PID>
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 514. Automation with Cron

```text
Situation: Run cleanup script daily.

Solution (commands):

   crontab -e
   # Run at 2 AM daily
   0 2 * * * /usr/local/bin/cleanup.sh
   crontab -l
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 515. Load Average High

```text
Situation: Load average is high but CPU seems normal.
Solution (commands):

   uptime
   top
   ps -eo pid,comm,state,wchan:20 --sort=wchan | head
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 516. Find Recently Modified Files

```text
Situation: Find modified files in last 24h.
Solution (commands):

   sudo find /path/to/dir -type f -mtime -1
   sudo find /etc -type f -mmin -60
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 517. Process Not Found But Port Busy

```text
Situation: Port shows listening but process unclear.
Solution (commands):

   sudo ss -lntp | grep :<port>
   sudo lsof -iTCP:<port> -sTCP:LISTEN
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 518. Filesystem Corruption Suspected

```text
Situation: Errors in dmesg indicate filesystem issues.
Solution (commands):

   sudo dmesg | tail -100
   sudo touch /forcefsck
   sudo reboot
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 519. Bash Script Fails in Cron

```text
Situation: Works manually, fails in cron.
Solution (commands):

   # Use absolute paths and set PATH in script
   which python3
   env | sort
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 520. Deleted Files Still Using Space

```text
Situation: Disk usage stays high after deleting logs.
Solution (commands):

   sudo lsof | grep deleted
   sudo systemctl restart <service>
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 521. SSH Hangs on Connect

```text
Situation: SSH times out.
Solution (commands):

   ping -c 3 <host>
   traceroute <host>
   ssh -vv user@host
   sudo ss -lntp | grep :22
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 522. Swap Thrashing

```text
Situation: System is slow due to heavy swap usage.
Solution (commands):

   swapon --show
   vmstat 1 5
   sudo sysctl vm.swappiness
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 523. Port Conflict

```text
Situation: Port 8080 is busy.
Solution (commands):

   sudo ss -lntp | grep :8080
   sudo lsof -i :8080
   sudo fuser -k 8080/tcp
```

<sub>Source: linux/L1 Scenario-Based Linux Interview Answers; linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 524. Package Installation

```text
Situation: Install jq and git on RHEL.

Solution (commands):

   sudo yum install -y jq git
   # or
   sudo dnf install -y jq git
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 525. Zombie Processes

```text
Situation: Many zombie processes appear.
Solution (commands):

   ps aux | awk '$8 ~ /Z/ {print}'
   ps -o ppid= -p <zombie_pid>
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 526. UFW Allow Port

```text
Situation: Ubuntu firewall blocks service.
Solution (commands):

sudo ufw status verbose
sudo ufw allow 8080/tcp
sudo ufw reload
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 527. Wrong Hostname

```text
Situation: Hostname incorrect after rebuild.
Solution (commands):

   hostnamectl
   sudo hostnamectl set-hostname <newname>
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 528. RAID Degraded

```text
Situation: Software RAID shows degraded state.
Solution (commands):

   cat /proc/mdstat
   sudo mdadm --detail /dev/md0
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 529. Permission Denied on Executable

```text
Situation: Script cannot execute.
Solution (commands):

   ls -l ./script.sh
   chmod +x ./script.sh
   file ./script.sh
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 530. Reset Forgotten Root Password (GRUB)

```text
Situation: Need emergency access.
Solution (commands):

   # Boot into single-user / rescue mode, then:
   passwd
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 531. Nginx Config Test Fails

```text
Situation: Reload fails due to syntax error.
Solution (commands):

   sudo nginx -t
   sudo nginx -T | head
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 532. Check System Uptime

```text
Situation: Check how long system has been up.
Solution (commands):

   uptime
   who -b
   systemd-analyze
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 533. User Locked Out

```text
Situation: User cannot log in.
Solution (commands):

   sudo passwd -S <user>
   sudo usermod -U <user>
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 534. High I/O Wait

```text
Situation: CPU iowait is high.
Solution (commands):

   iostat -xz 1 5
   pidstat -d 1 5
   sudo iotop
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 535. Connect: ssh -i <private-key> ec2-user@<IP>

```text
Default port: 22

Authentication Types:
• What you know: Username + Password
• What you have: Username + Token/OTP
• What you are: Biometrics (fingerprint, retina)

•••••• Package Management              Description

Command                            Install package (newer, Amazon Linux
dnf install <pkg> -y               2023)
                                   Install package (older systems)
yum install <pkg> -y               Remove package
dnf remove <pkg>                   Show installed packages
dnf list installed                 Show available packages
dnf list available                 Update all packages
dnf update                         Search for packages
dnf search <keyword>               Package information
dnf info <pkg>

Note: apt-get is used for Ubuntu/Debian systems

⚙️ Service Management (systemctl)

Command                            Description
                                   Check service status
systemctl status <svc>             Start service
systemctl start <svc>              Stop service
systemctl stop <svc>               Restart service
systemctl restart <svc>            Auto-start on boot
systemctl enable <svc>             Disable auto-start
systemctl disable <svc>            List all active services
systemctl list-units               Check if service is running
systemctl is-active <svc>

Example: Nginx Web Server
1. dnf install nginx -y
2. systemctl start nginx
3. systemctl enable nginx
```

<sub>Source: linux/Linux command cheat sheet</sub>

## 536. Generate keys: ssh-keygen -f <filename>

```text
Creates: <filename>.pub (public) and <filename>.pem (private)
```

<sub>Source: linux/Linux command cheat sheet</sub>

## 537. To quickly check the state of all your RAID arrays

```text
# cat /proc/mdstat

162. userlist_enable vsftpd

Will load a list of usernames from the filename specified by the userlist_file directive when this
option is enabled. And if a user tries to log in using a name in this file, that user will be denied
access before even being prompted for a password. The default value is NO.

163. userlist_deny

This option is examined if the userlist_enable option is active. When its value is set to NO, users
will be denied login, unless they are explicitly listed in the file specified by userlist_file. When
login is denied, the denial is issued before the user is asked for a password; this helps prevent
users from sending clear text across the network. The default value is YES.

163. userlist_file

This option specifies the name of the file to be loaded when the userlist_enable option is active.
The default value is vsftpd.user_list.

164. download_enable

If set to NO, all download requests will be denied permission. The default value is YES.

165. write_enable

This option controls whether any FTP commands that change the file system are allowed.
These commands are used STOR, DELE, RNFR, RNTO, MKD, RMD, APPE, and SITE.
The default value is NO.

166. UserDir

þÿThis directive defines the subdirectory within each user s home directory, where users
can place personal content that they want to make accessible via the web server. This
þÿdirectory is usually named public_html and is usually stored under each user s home
directory. This option is, of course, dependent on the availability of the mod_userdir
module in the web server setup.
A sample usage of this option in the httpd.conf file is
UserDir disable
UserDir public_html

167. ErrorDocument

The ErrorDocuments directive lets you specify what happens when a client asks for a
nonexistent document.
Specifies a file that the server
sends when an error of a specific type occurs. You can also provide a
text message for an error. Here are some examples:
þÿErrorDocument 403 Sorry, you cannot access this
þÿdirectory
ErrorDocument 403 /error/noindex.html
ErrorDocument 404 /cgi-bin/bad_link.pl
ErrorDocument 401 /new_subscriber.htm

     400: Bad Request
     401: Unauthorized
     402: Payment Required
     403: Forbidden
     404: Not Found
     405: Method Not Allowed
     406: Not Acceptable
     407: Proxy Authentication Required

     408: Request Timeout
     409: Conflict
     410: Gone
     411: Length Required
     412: Precondition Failed
     413: Request Entity Too Large
     414: Request-URI Too Long
     415: Unsupported Media Type
     416: Requested Range Not Satisfiable
     417: Expectation Failed
     500: Internal Server Error
     501: Not Implemented
     502: Bad Gateway
     503: Service Unavailable
     504: Gateway Timeout
     505: HTTP Version Not Supported
```

<sub>Source: linux/inux interview q</sub>

## 538. How to connect to a specific share using smbclient, use the following:

```text
# smbclient //<servername>/<sharename> -U <username>

# smbclient //192.168.10.10/data -U edward

# vim /etc/samba/smb.conf

workgroup=WORKGROUP
hosts allow = <IP addresses>
comment
Brief description of the share displayed when browsing for the share.
valid users
List of Samba users allowed access to the share.
invalid users
List of Samba users denied access the share. If a user is listed in the
valid users and the invalid users list, the user is denied access.
public
If set to yes, password authentication is not required. Access is granted
through the guest user with guest privileges. (default=no)
read only
If set to yes, client users can not create, modify, or delete files in the share. (default=yes)
printable
If set to yes, client users can open, write to, and submit spool files on the shared directory.
(default=no)
hosts allow

List of clients allowed access to share. Use the command man 5 hosts_access for details on
valid
IP address formats.
browseable
If set to no, the share will not be visible by a net view or a browse list.
```

<sub>Source: linux/inux interview q</sub>

## 539. Explained BOOT LOADER?

```text
The boot loader is then responsible for loading the kernel
A boot loader finds the kernel image on the disk, loads it into memory, starts it.
Stage 1 boot loader
First stage the primary boot loader is to find and load the secondary boot loader
It will find by looking through the partition table for an active partition
þÿThis is verified methos to the active partition s boot record is read from the device into RAM and
executed.
Stage 2 boot loader
The second-stage, boot loader called the kernel loader.
The first- and second-stage boot loaders combined are calledGRand Unified Bootloader.
With stage 2 loaded, GRUB can display a list of available kernels You can select a kernel
parameters.
```

<sub>Source: linux/inux interview q</sub>

## 540. Special Permissions in linux

```text
þÿSticky bit Only created user and root can able to delete the file
$ chmod o+t tecadmin.txt$ chmod +t tecadmin.txt# chmod 1777 tecadmin.txt# ls -ld
tecadmin.txtdrwxrwxrwt 2 himanshu himanshu 4096 Oct 24 16:19 tecadmin.txt
þÿSUID Ging permission for all users like root
þÿchmod u+s /bin/ls ls can be used for all users as like root
# chmod 4555 [path_to_file]
#ls -l /bin/ls
-rwsr-xr-x-x 1 root user 16384 Jan 12 2014 /bin/ls
þÿSGID SGUID :- chmod g+s /dir > all subdirectories and files created inside will get same group
þÿownership as the main directory, it doesn t matter who is creating.
chmod 2555 [dir]
# ls -l /usr/bin/write

-r-xr-sr-x 1 root tty 11484 Jan 15 17:55 /usr/bin/write
```

<sub>Source: linux/inux interview q</sub>

## 541. Explained Hash Tables?

```text
The bash shell maintains a hash table for each command which has been run. The reason, why it
does so is, making the commands run faster.
Whenever, a user runs a command on the shell, it first has to search the command executable as
to where is it located.
whenever the first time bash shell, finds the location of a command executable, it adds it to a
hash table. The next time, same command is run,
the path is taken from the hash table rather than searched again making the commands run
faster.
$ hash
hitscommand
7 /bin/grep
1 /usr/bin/which
1 /usr/bin/touch
Reset the hash table
$ hash -r
Delete the corresponding entry

$ hash -d myprint
```

<sub>Source: linux/inux interview q</sub>

## 542. Details about Backup?

```text
þÿfull as the name implies, this is a backup of everything
     þÿdifferential this is a backup of everything since the last full backup
     þÿincremental this is a backup of everything since the last _incremental_ backup

# tar -cvf /tmp/home.tar /home
This command will create a backup of /home and put that in the file /tmp/home.tar
# tar -cvf /tmp/system-backup.tar /home /var /root
create a backup of the directories /home /var /root and write that to the file
/tmp/system-backup.tar
The following command makes a backup of /home and writes that to the /dev/mt0 device
# tar -cvf /dev/mt0 /home
```

<sub>Source: linux/inux interview q</sub>

## 543. Main configuration file of Apache server ?

```text
/etc/httpd/conf/httpd.conf

195. Specify number of maximum open files in a single login based on
the amount of system RAM.

þÿ#echo 1599383 > /proc/sys/fs/file-max
This can also be done by using sysctl
sysctl command is used to change Kernel Parameters at run-time
#sysctl -w fs.file-max=1599383
Kernel Parameters can also be changed by making changes in the below file:
/etc/sysctl.conf
Append the below line in the /etc/sysctl.conf file
fs.file-max = 1599383
After making the above change run the below command for changes to reflect, loads the sysctl
settings
#sysctl -p
```

<sub>Source: linux/inux interview q</sub>

## 544. Monitoring and Tuning the Kernel

```text
Using the /proc Directory

Instead of executing utilities such as free and top to determine the status of system resources or
fdisk to view disk partitions, an administrator can gather system information directly from the
kernel through the /proc filesystem.

When you view the contents of files in /proc, you are really asking the kernel what the current
state is for that particular device or subsystem. To view the contents of a special file in /proc, use
the cat, less,or more file viewing utilities.
```

<sub>Source: linux/inux interview q</sub>

## 545. How do I kill zombie process?

```text
þÿps axo ppid,stat | grep Z | awk {print $1} | xargs kill -HUP
þÿkill -HUP $(ps -A -ostat,ppid | grep -e [zZ] | awk { print $2 } )
þÿkill -9 $(ps -A -ostat,ppid | grep -e [zZ] | awk { print $2 } )
To set a password to the boot loader
# grub
grub> md5crypt
Password: ************
Encrypted: $1$3yQFp$MEDEglsxOvuTWzWaztRly.
grub> quit
Next, add this to your grub.conf file like so:
default=1
timeout=10
splashimage=(hd0,0)/grub/splash.xpm.gz
þÿpassword md5 $1$3yQFp$MEDEglsxOvuTWzWaztRly.
```

<sub>Source: linux/inux interview q</sub>

## 546. What is a shell ?

```text
Description of shell is huge, but yes commonly we explain it as the interpreter between the user
and the machine.

þÿ65. Describe the usage of rm r* command in unix and shall we use it
in real time environment ?

þÿrm r* will remove all the file entries in the current directory. It is not advisable to use this
command in real time environment. Specifically in production. Because we have huge files which
are necessary to be accessed by other users.
```

<sub>Source: linux/inux interview q; linux/linux commands</sub>

## 547. How can we increase disk read performance in single commands?

```text
To see the current read performance,
þÿblockdev getra /dev/sdb

$ time dd if=/tmp/disk.iso of=/dev/null bs=256k
2549+1 records in
2549+1 records out
copied, 6,84256 seconds, 97,7 MB/s
real 0m6.845s
user 0m0.004s
sys 0m0.865s
# After test
þÿ$ blockdev setra 1024 /dev/sdb
$ time dd if=/tmp/disk.iso of=/dev/null bs=256k
2435+1 records in
2435+1 records out
copied, 0,364251 seconds, 1,8 GB/s
real 0m0.370s
user 0m0.001s
sys 0m0.370s
```

<sub>Source: linux/inux interview q</sub>

## 548. How can you run a process in the background in Linux?

```text
You can run a process in the background by pressing ctrl+z command.

þÿ209. What is the use of chown command ?

þÿchown stands for change ownership and is used to change the ownership of a file or directory.
Eg: chown username.username <filename>.

þÿ210. What is the use of chmod command?

þÿchmod stands for change mode and is used to change the permissions on files or directories.
Eg: chmod a+w <filename>
```

<sub>Source: linux/inux interview q</sub>

## 549. We are using so many commands and getting output. Have you ever wondered how the commands are executing and getting you the output?

```text
Yes every command in Unix is a C program in the backend. When we type a command and hit
enter the program runs in the backend and gives you the output.

We can view the C program as well as below.

type <Command Name> ->hit enter, it will give you a path where the program the command is
located. You can view the program by doing cat and the path name. it will open a C program file
in decrypted mode.
```

<sub>Source: linux/inux interview q</sub>

## 550. what resize2fs do at back end?

```text
Mounted, Extending

The kernel then begins writing additional filesystem metadata on the newly available storage.
Unmounted,Shrinking
resize2fs makes the filesystem use only the first size bytes of the storage. It does this by moving
both filesystem metadata and your data around.
After the completes, there will be unused storage at the end of the block device, unused by the
filesystem.
```

<sub>Source: linux/inux interview q</sub>

## 551. Determining Filesystem Usage

```text
To determine how much disk space is being used for a given partition, logical volume, or
þÿNFS mount, use the df command.To display the output in human readable format, use the -h
argument to df.
The du command displays the disk usage totals for each subdirectory and finally the total usage
for the
current directory.Values are in kilobytes.
du -hs /etc
du -h /vol1/group1/examplefile
```

<sub>Source: linux/inux interview q</sub>

## 552. Explain the advantages of executing a process in background

```text
þÿWe use & symbol to execute a job in back ground. When we execute a job or process in unix it
þÿstarts executing in the prompt itself and we can t do other stuffs in the command prompt at that
time. So until unless the process gets executed we have to seat idle. So for continuous
interaction with the command prompt we prefer executing the jobs or processes in back ground.
```

<sub>Source: linux/inux interview q</sub>

## 553. Explained about File System Labels?

```text
File system labels are useful where you need to address the file system that is on the device.
The file system label is set, you can use it when mounting the device.
The name replace to device by LABEL=labelname to do this
To add a lable on ext3 filesystems
# mkfs.ext3 -L mylabel /dev/sda2
To add a lable on exitsting filesystems
# tune2fs -L mylabel /dev/sda2
```

<sub>Source: linux/inux interview q</sub>

## 554. How can I save my input and output commands and see them when required?

```text
At the beginning of the session if I will use SCRIPT command then the details of the input and
þÿoutput commands will be saved in a file called typescript and we can view it any time using cat
þÿtypescript command.
This is very useful to track what user is doing what. HISTORY command will not work because it
shows data only for the current session.
```

<sub>Source: linux/inux interview q</sub>

## 555. What is the use of man pages?

```text
Man pages stand for manual pages. It is the documentation about and helps you to understand
the commands and how to use the commands. Eg: man wget.

þÿ219. what does 2> indicate in redirection?

This means that output will be shown on the screen and the errors will be written to a file that you
specify. Eg: ls /etc/test 2> error.txt
```

<sub>Source: linux/inux interview q</sub>

## 556. How to check dependencies of RPM Package on before Installing ?

```text
# rpm -qpR BitTorrent-5.2.2-1-Python2.4.noarch.rpm
/usr/bin/python2.4
python >= 2.3
python(abi) = 2.4
python-crypto >= 2.0
python-psyco
python-twisted >= 2.0
python-zopeinterface
rpmlib(CompressedFileNames) = 2.6
q : Query a package
p : List capabilities this package provides.
R: List capabilities on which this package depends.
```

<sub>Source: linux/inux interview q</sub>

## 557. How can I view hidden files in a system ?

```text
þÿUsing ls a command I can view the hidden files of the sytem

þÿ63. In real time environment many people use ll command instead
þÿof ls. So is there any command called ll exits?

þÿNo there is no such command called ll . It s just the alias of ls command. We can check it by
typing alias command.
```

<sub>Source: linux/inux interview q</sub>

## 558. ServerAdmin : Email address

```text
This is the e-mail address that the server includes in error messages sent to the client.

Defines the e-mail address that is shown when the server generates an error page.

The e-mail address that the Web server provides to clients in case any errors occur.
```

<sub>Source: linux/inux interview q</sub>

## 559. Creating a user along with encrypted password in linux

```text
Encrypt your password using below command
# openssl passwd -crypt mypassw0rd
Warning: truncating password to 8 characters
TuUFdiN1KaCHQ
Now you can use the encrypted the password for your new user
# useradd -p TuUFdiN1KaCHQ Deepak
```

<sub>Source: linux/inux interview q</sub>

## 560. Yum Server in linux

```text
$ cat /etc/yum.conf

[main]

cachedir=/var/cache/yum
keepcache=0
debuglevel=2
logfile=/var/log/yum.log
pkgpolicy=newest
distroverpkg=redhat-release
tolerant=1
exactarch=1
obsoletes=1
gpgcheck=1
plugins=1

metadata_expire=1800
```

<sub>Source: linux/inux interview q</sub>

## 561. Displaying Memory Usage with free

```text
# free -m

The free command tells you about current memory usage.

Two types of system memory exist: physical and virtual. To display the amount of free and used
memory, both physical and virtual (swap), use the free command
```

<sub>Source: linux/inux interview q</sub>

## 562. Reporting Disk Performance

```text
For example, if the access time for a drive suddenly drops, an administrator
must quickly start troubleshooting the problem to determine if it is a software or hardware issue or
simply due to lack of free space on the disk.
```

<sub>Source: linux/inux interview q</sub>

## 563. What are cmp and different command in unix?

```text
cmp command compares the two files byte by byte and gives the output what is not common in
between them. Diff command through the output which is not matching between the two file
immediately rather comparing bit by bit.
```

<sub>Source: linux/inux interview q</sub>

## 564. How can I create multiple directories at a time?

```text
Say I want to

create a directory D1 and inside that D2 and inside that D3. Is it
possible? If yes how ?

Yes creating multiple directories is possible. In this scenario the below command works.

þÿMkdir p D1/D2/D3
```

<sub>Source: linux/inux interview q</sub>

## 565. What will happen in chkconfig?

```text
þÿissuing the command chkconfig sendmail on will create symlinks(softlinks)
/etc/rd1.d/K30sendmail
/etc/rd2.d/S80sendmail
/etc/rd3.d/S80sendmail
/etc/rd4.d/S80sendmail
/etc/rd5.d/S80sendmail
/etc/rd6.d/K30sendmail
```

<sub>Source: linux/inux interview q</sub>

## 566. What is telnet and what does it do?

```text
the telnet command is used to check the connectivity to other servers. It helps you to check
whether you are able to talk to another server or now. Ex: telnet 192.0.0.1 22 where 22 is the port
number.
```

<sub>Source: linux/inux interview q</sub>

## 567. What is the difference between TOP and PS command?

```text
Top command gives the dynamic view of the processes are running in the server and generally
the dynamic change happens in every 3 second. Whereas PS commands gives the static view of
the processes.
```

<sub>Source: linux////Linux Interview Question///; linux/inux interview q</sub>

## 568. Which command is use to extend a logical volume?

```text
þÿlvextend size +<addsize> /dev/<vgname>/<lvname>
resize2fs /dev/<vgname>/<lvname>
lvextend -L +1G /dev/VolGroup/LogVol1
This will extend the partition size by +1 GB
resize2fs /dev/VolGroup/LogVol1
```

<sub>Source: linux/inux interview q</sub>

## 569. How do you list the kerenel modules which is already loaded ?

```text
þÿList Currently Loaded Modules lsmod
þÿ List Available Kernel Modules modprobe -l
Install New
þÿmodules into Linux Kernel modprobe vmhghs
þÿ Remove the Currently Loaded Modul modprobe
-r vmhghs
```

<sub>Source: linux/inux interview q</sub>

## 570. What is SWAP?

```text
Linux uses swap space to increase the amount of virtual memory available to a host. It can use
one or more dedicated swap partitions or a swap file on a regular filesystem or logical volume.
```

<sub>Source: linux/inux interview q</sub>

## 571. To create RAID disk with spare disk

```text
þÿ# mdadm create /dev/md0 -l 1 -n 2 /dev/sda{5,6,} -x 1 /dev/sda7
þÿ# mdadm manage /dev/md0 stop
þÿ# mdadm create /dev/md0 -l 5 -n 3 /dev/sda{5,6,7} -x 1 /dev/sda8
þÿx > spare-devices
```

<sub>Source: linux/inux interview q</sub>

## 572. Explain ntsysv or chkconfig command

```text
Both are similar
wat all services to start in different runlevel
þÿntsysv level <level>
þÿchkconfig list <service name>
chkconfig <service name> on
þÿchkconfig <service name> level 3
```

<sub>Source: linux/inux interview q</sub>

## 573. What is a bastion host?

```text
A bastion host is also known as a jump server. It is used to connect from one machine to another
machine securely. Bastion hosts are used to connecting to private servers securely.
```

<sub>Source: devops interview; linux/inux interview q</sub>

## 574. Lock User Account

```text
# usermod -L babin
babin:!$1$HEWdPIJ.$qX/RbB.TPGcyerAVDlF4g.:12830:0:99999:7:::
you will see a ! added before the encrypted password in /etc/shadow file, means password
disabled.
```

<sub>Source: linux/inux interview q</sub>

## 575. What is the command used to create a soft link?

```text
To create a soft link you can use ln command with -s arguments. Eg: ln -s /var/www/html html,
where /var/www/html is the source file and HTML is the destination of the shortcut.
```

<sub>Source: linux/inux interview q</sub>

## 576. What do you mean by a super user ?

```text
A admin while giving permission to the users usually give normal access permission but few of
the user having special permission then normal user, they are called super user.
```

<sub>Source: linux/inux interview q</sub>

## 577. What is tail command used for ?

```text
tail command is used to view the bottom of the lines of a file. Say if I want to view bottom 5 lines
of a file then I can use the below command.

Cat <filename> | tail -5
```

<sub>Source: linux/inux interview q</sub>

## 578. What is absolute path and relative path in unix ?

```text
Absolute path refers to the path starting from the root directory and the path continues with a
sequence starting from Root. Whereas relative path is the current path.
```

<sub>Source: linux/inux interview q</sub>

## 579. What is INODE and How to Identify?

```text
Its unique identification code for files and directories, its was generate automatically while create
new file and directories
ls -i filename
ls -ldi directoryname
```

<sub>Source: linux/inux interview q</sub>

## 580. How to create a file in Unix?

```text
þÿThere are multiple way to create files in unix, but the simple way to create a file is using cat and
þÿ Touch command

Syntax:

cat > File name

touch file name
```

<sub>Source: linux/inux interview q</sub>

## 581. What is head command used for ?

```text
head command is used to view the top portions of the file. Say if I want to view top 5 lines of a file
then I can use the below command.

Cat <filename> | head -5
```

<sub>Source: linux/inux interview q</sub>

## 582. Disk Failure on RAID

```text
þÿTo simulate a disk failure, we ll use mdadm to tell the kernel that /dev/sdb1 has failed

þÿ# mdadm manage /dev/md0 fail /dev/sda7

# cat /proc/mdstat

sda7 [F]
```

<sub>Source: linux/inux interview q</sub>

## 583. Name some of the text editors that are available in Linux?

```text
Some of the common text editors that are available in Linux are vi/vim, nano, subl, gedit, atom,
emacs. Vi is the default editor that you have in Linux machines.
```

<sub>Source: linux/inux interview q</sub>

## 584. What is the difference between cp and mv command?

```text
cp command stands for copy and is used to copy data from one location to another. mv stands
for the move and is used to move data from one location to another.
```

<sub>Source: linux/inux interview q</sub>

## 585. You used TOP command and without aborting the TOP process I need to kill one process. Is it possible to kill ?

```text
Yes TOP command it self has a command prompt. Type K then it will ask you for the PID of the
process to kill. Hit the PID and enter, it will kill the process.
```

<sub>Source: linux/inux interview q</sub>

## 586. What is LVM

```text
LVM is used to create logical partitions and during run time we can resize particular partition
without data loss.
Empty partitions only can do LVM creation.
```

<sub>Source: linux/inux interview q</sub>

## 587. How to edit and save file using editors?

```text
The following commands are used to exit from vi editors.
1. :wq saves the current work and exits the VI.
2. :q! exits the VI without saving current work.
```

<sub>Source: linux/inux interview q</sub>

## 588. What is SCP in unix ?

```text
Scp stands for secure copy in unix. The files which get copied by using scp command are
decrypted so we need not be worry of hacking of the file system.
```

<sub>Source: linux/inux interview q</sub>

## 589. How Many Run Levels present in Linux?

```text
There are seven run levels, with each having its own properties.

     Halt the system
     Single-user mode
     Multiuser mode without networking(NFS)
```

<sub>Source: linux/inux interview q</sub>

## 590. What command to use see Process list in Hierarchical Structure along with PID?

```text
Pstree -P

þÿ7. What is use of top command and how to sort Memory and User
wise?

Its used to real time monitor hardware utilization of linux machine.
```

<sub>Source: linux/inux interview q</sub>

## 591. What is pipe command ? why it is used for ?

```text
Pipe symbol interlinks two commands. It stores the output of the first command and give it to the
second command as input.

Cat emp.lst | mantu.txt
```

<sub>Source: linux/inux interview q</sub>

## 592. Making Device Backups Using dd

```text
# dd if=/etc/hosts of=/home/somefile
# dd if=/etc/passwd of=/home/file1

# dd if=/dev/sda of=/dev/sdb bs=4096
# dd if=backup.tar.gz of=/dev/mt0
```

<sub>Source: linux/inux interview q</sub>

## 593. How can I number the lines of a file in VI editor?

```text
Open the file using vi <filename>

Then go to command prompt and type set number. The numbers will be set before every line of
the file.
```

<sub>Source: linux/inux interview q</sub>

## 594. What is LDAP

```text
The Lightweight Directory Access Protocol (LDAP) is a set of open protocols used to access
centrally stored information over a network.
```

<sub>Source: linux/inux interview q</sub>

## 595. How can I kill a process in unix?

```text
þÿfirst use PS ef command and get the PID of the process you want to kill.
Then use kill -9 <PID_Number> command to kill the process.
```

<sub>Source: linux/inux interview q</sub>

## 596. What is PATH variable ?

```text
PATH is an environmental variable which contains the path of the command files and we can
change the paths inside the PATH variable.
```

<sub>Source: linux/inux interview q</sub>

## 597. What is the command to create a zip file in linux?

```text
To create a zip file you can use tar command with -cvzf arguments. Eg: tar -cvzf test.tar.gz <file
names to be included in the zip>
```

<sub>Source: linux/inux interview q</sub>

## 598. I have a file Mantu.txt which contains multiple lines and few of the þÿlines has a particular pattern as India . I want to print only those lines. How can I ?

```text
I will ue grep command here. And the syntax will be as below.
þÿGrep -i India Mantu.txt
Grep command is used for pattern earching.
```

<sub>Source: linux/inux interview q</sub>

## 599. To create RAID disk

```text
þÿ# mdadm create /dev/md0 -l 1 -n 3 /dev/sda{5,6,7}
þÿ# mdadm create /dev/md0 -l 1 -n 3 /dev/sda /dev/sdb /dev/sdc -x 2 /dev/sdd
```

<sub>Source: linux/inux interview q</sub>

## 600. What is mv command in unix?

```text
We can move a file or rename a file using this command. General purpose of using mv command
is to use it for reaming purpose.
```

<sub>Source: linux/inux interview q</sub>

## 601. How do you protect file deletion in ext4?

```text
you change any attributes of the file to read only.
The command is:
chattr +i filename
And to

disable it:
chattr -i filename
```

<sub>Source: linux/inux interview q</sub>

## 602. How can I append some lines in an existing file ?

```text
cat >> file name and hit enter. You can append lines below the existing lines of the file. And do a
ctrl D to save and exit.
```

<sub>Source: linux/inux interview q</sub>

## 603. Mount file systems with noatime options?

```text
noatime option means it will not update the file and directory access time.
Main advantage is I/O performance will increase.
```

<sub>Source: linux/inux interview q</sub>

## 604. What is the difference between creating a file in cat and in touch command?

```text
cat command creates a file and we can save some data inside the file but touch command by
default will create a blank file.
```

<sub>Source: linux/inux interview q</sub>

## 605. What is a process group in unix ?

```text
collection of more than one process is called as a process group in unix.the function getpgrp
returns the process group id.
```

<sub>Source: linux/inux interview q</sub>

## 606. How To rebuild Corrupted RPM Database ?

```text
[root@tecmint]# cd /var/lib
[root@tecmint]# rm __db*
þÿ [root@tecmint]# rpm rebuilddb
[root@tecmint]# rpmdb_verify Packages
```

<sub>Source: linux/inux interview q</sub>

## 607. Add a User with Home Directory, Custom Shell, Custom

```text
Comment and UID/GID

þÿ# useradd -m -d /var/www/tarunika -s /bin/zsh -c TecMint Technical Writer -u 1000 -g 1000
tarunika
```

<sub>Source: linux/inux interview q</sub>

## 608. What is command for restart postfix service?

```text
service postfix restart 50.What is command for FTP service on and restart?
chkconfig vsftpd on
service vsftpd restart
```

<sub>Source: linux/inux interview q</sub>

## 609. How do Enable / Disable Ethernet Device

```text
Open and Edit this file #vi /etc/sysconfig/network-scripts/devicename
For enable ONBOOT = yes
For disable ONBOOT =no
```

<sub>Source: linux/inux interview q</sub>

## 610. Following the program will not affected by this shell /sbin/nologin?

```text
FTP clients
mail clients
sudo
many setuid programs
telnet/login
gdm/kdm/xdm (graphical login)
su
ssh/scp/sftp etc
```

<sub>Source: linux/inux interview q</sub>

## 611. To convert ext3 to ext4 filesystem?

```text
umount /dev/sda2
tune2fs -O extents,uninit_bg,dir_index /dev/sda2

e2fsck -pf /dev/sda2
mount /dev/sda2 /home
```

<sub>Source: linux/inux interview q</sub>

## 612. What is a soft link in Linux?

```text
A soft link is used to create a shortcut in Linux. This is similar to creating a shortcut in windows
systems.
```

<sub>Source: linux/inux interview q</sub>

## 613. What files are created/modified when adding a user (useradd) in linux?

```text
/etc/passwd and /etc/shadow

þÿfiles from /etc/skel are typically copied into the new user s home directory
```

<sub>Source: linux/inux interview q</sub>

## 614. Check if any user is using the file system?

```text
Check to the what users are currently using the file system:
# fuser -cu /dev/hdc1
/opt/backup: 2337c(root)
```

<sub>Source: linux/inux interview q</sub>

## 615. What is the use of SCP command in Linux?

```text
SCP command stands for secure copy. It is used to copy/download data from one machine to
another machine.
```

<sub>Source: linux/inux interview q</sub>

## 616. How can I search a pattern in vi editor ?

```text
Open the file with vi. Use /pattern name , then hit enter, it will show you the matching patterns in
VI.
```

<sub>Source: linux/inux interview q</sub>

## 617. What is the command used for copying a file?

```text
Use cp command while copying a file in unix.

cp <sourcepath of the file> <destination path of the file>
```

<sub>Source: linux/inux interview q</sub>

## 618. What is symbolic link ?

```text
þÿThe second name of a file is called a link, it s assigned to create another link to the current file.
```

<sub>Source: linux/inux interview q</sub>

## 619. What is the command to show the contents of a zip file ?

```text
To see the contents of the zip file you can use tar -tvzf arguments. Eg: tar -tvzf test.tar.gz
```

<sub>Source: linux/inux interview q</sub>

## 620. Change User Primary Group

```text
usermod -g babin tecmint_test
set the babin group as a primary group to the user tecmint_test
```

<sub>Source: linux/inux interview q</sub>

## 621. What is the use of whereis command in linux?

```text
Whereis command is used to find the binaries and libraries files of an application in linux.
```

<sub>Source: linux/inux interview q</sub>

## 622. How can I give all permission to a user?

```text
Use the below command to give all read, write and execute permission.
chmod 777 <file name>
```

<sub>Source: linux/inux interview q</sub>

## 623. Password never expire linux?

```text
þÿ# chage -M -1 krishna > set the max passwd age to -1
# passwd -x -1 krishna
chage -m 0 -M
```

<sub>Source: linux/inux interview q</sub>

## 624. How can I check which processes are running in my machine?

```text
To check process which are running in my machine I can use two commands. (a) TOP and (b)
```

<sub>Source: linux/inux interview q</sub>

## 625. What is the command to check all the options and detail information of a command in unix ?

```text
We can use man <command name>. it will show you all the possible way to use the command.
```

<sub>Source: linux/inux interview q</sub>

## 626. Use find command to delete file by inode?

```text
Find and remove file using find command follows:
$ find . -inum 782263 -exec rm -i {} \;
```

<sub>Source: linux/inux interview q</sub>

## 627. To create LVM on RAID 1 disk

```text
# pvcreate /dev/md0
# vgcreate datavg /dev/md0
# lvcreate -L +1G -n /dev/datavg/datalv
```

<sub>Source: linux/inux interview q</sub>

## 628. What is the command to find the IP address of the host machine in linux?

```text
You can use ifconfig/ ipaddr show command to find the IP address of the host machine.
```

<sub>Source: linux/inux interview q</sub>

## 629. How many numbers are used with kill while killing a process ?

```text
there are 64 numbers which can be used with kill command but generaly we use kill -9
```

<sub>Source: linux/inux interview q</sub>

## 630. What is the command to unzip the file in linux?

```text
To unzip a file you can tar command with -xvzf arguments. Eg: tar -xvzf test.tar.gz
```

<sub>Source: linux/inux interview q</sub>

## 631. What is the command to remove the soft link in Linux?

```text
To remove the soft link in Linux you can use unlink command. Eg: unlink <filename>
```

<sub>Source: linux/inux interview q</sub>

## 632. Adding Group to an Existing User

```text
usermod -G tecmint_test0 tecmint
þÿnew group called tecmint_test0 to tecmint user
```

<sub>Source: linux/inux interview q</sub>

## 633. What are the different type of users that you have in Linux?

```text
You have 2 types of users in linux. They are

     root user
     standard users.
```

<sub>Source: linux/inux interview q</sub>

## 634. Unlock User Account

```text
# usermod -U babin
babin:$1$HEWdPIJ.$qX/RbB.TPGcyerAVDlF4g.:12830:0:99999:7:::
```

<sub>Source: linux/inux interview q</sub>

## 635. What does a touch command do apart from creating a blank file?

```text
Touch command is used to change the access and modification time of the file.
```

<sub>Source: linux/inux interview q</sub>

## 636. To convert ext2 to ext4 filesystem?

```text
# tune2fs -O dir_index,has_journal,uninit_bg /dev/hdXX
# e2fsck -pf /dev/hdXX
```

<sub>Source: linux/inux interview q</sub>

## 637. How can I check the memory size of a linux/unix machine ?

```text
þÿUse Free m or free G command to check the memory size of a linux machine.
```

<sub>Source: linux/inux interview q</sub>

## 638. What are different types of files available in unix?

```text
There are multiple type of files available in unix, few of among them are :
```

<sub>Source: linux/inux interview q</sub>

## 639. How do i check which NFS version ?

```text
rpcinfo -p localhost | grep -i nfs
rpm -qa | grep nfs
rpm -qi nfs nfs-utils
```

<sub>Source: linux/inux interview q</sub>

## 640. How can I check if a server is up and running or not ?

```text
þÿyou can use ping t command for this.
þÿPing t <hostname> or <IP address>
```

<sub>Source: linux/inux interview q</sub>

## 641. To create a compressed archive of the directory /home

```text
# tar -zcvf /tmp/home.tar.gz /home
# tar -jcvf /tmp/home.tar.bz2 /home
```

<sub>Source: linux/inux interview q</sub>

## 642. How can I list the directories and the files ?

```text
Using ls command. I can view the directories and files of the system.
```

<sub>Source: linux/inux interview q</sub>

## 643. I want to create D1, under that D2 and D3. Inside D2 I want D4 and inside D3 I want D5 to be created. How is it possible?

```text
The below command will work for it.

þÿmkdir p D1/D2/D4 D1/D3/D5
```

<sub>Source: linux/inux interview q</sub>

## 644. How to check the disk free of all the mount points in unix ?

```text
þÿuse df h command, it will show the disk free of linux machine.
```

<sub>Source: linux/inux interview q</sub>

## 645. What types of Installation Tools in REDHAT?

```text
RPM = Redhat Package Manager

YUM = Yellow Dog Updated Modifier
```

<sub>Source: linux/inux interview q</sub>

## 646. What are the other commands used for pattern searching ?

```text
Grep and sed are the main command used for pattern searching.
```

<sub>Source: linux/inux interview q</sub>

## 647. What is Syntax for LVM Create?

```text
#lvcreate -L partitionsize -n userdefinename volumegroupname
```

<sub>Source: linux/inux interview q</sub>

## 648. What is PV, VG, and LVM

```text
PV = Physical Volume
VG = Volume Group
LVM = Logical Volume
```

<sub>Source: linux/inux interview q</sub>

## 649. How can I check the system IP ?

```text
type hostname command or else you can use ifconfig as well.
```

<sub>Source: linux/inux interview q</sub>

## 650. How can I change the permission of a file?

```text
Using chmod command I can change the permissions of a file.
```

<sub>Source: linux/inux interview q</sub>

## 651. What is MBR in linux?

```text
Its Master Boot Recorder to help booting operating system.
```

<sub>Source: linux/inux interview q</sub>

## 652. How can I delete one line in Vi editor ?

```text
Use dd in command mode to delete one line of a file in vi.
```

<sub>Source: linux/inux interview q; linux/linux commands</sub>

## 653. What are the different zip files formats that are available in linux?

```text
The different zip formats in Linux are zip, gzip and bzip.
```

<sub>Source: linux/inux interview q</sub>

## 654. What is FIFO and LIFO in unix ?

```text
FIFO is first in first out and LIFO is last in last out.
```

<sub>Source: linux/inux interview q</sub>

## 655. How can I check in which directory I am in ?

```text
Use PWD command to check which directory you are in.
```

<sub>Source: linux/inux interview q</sub>

## 656. So how do I find out zombie process?

```text
þÿ# ps aux | awk { print $8 $2 } | grep -w Z
Output:
```

<sub>Source: linux/inux interview q</sub>

## 657. What is command for Zip and Unzip files

```text
1. gzip = Compress File
2. gunzip = Uncompress File
```

<sub>Source: linux/inux interview q</sub>

## 658. Tell me Linux Boot Sequence Floow?

```text
þÿBIOS !’ MBR !’ Boot Loader !’ Kernal !’ Runlevel
```

<sub>Source: linux/inux interview q</sub>

## 659. Extracts the contents of the compressed file

```text
# tar -zxvf /file.tar.gz
# tar -jxvf /file.tar.bz2
```

<sub>Source: linux/inux interview q</sub>

## 660. To check on the status of our RAID device

```text
þÿ# mdadm query detail /dev/md0
# cat /proc/mdstat
```

<sub>Source: linux/inux interview q</sub>

## 661. To save MBR file backup as boot files in tmp directory

```text
# dd if=/dev/sda of=/tmp/bootfiles bs=512 count=1
```

<sub>Source: linux/inux interview q</sub>

## 662. List of Special Permissions and numerical value.

```text
Set User ID = 4
Set Group ID = 2
Stickybit = 1
```

<sub>Source: linux/inux interview q</sub>

## 663. How to check disk utilization of a linux server?

```text
Use du command to check the disk utilization.
```

<sub>Source: linux/inux interview q</sub>

## 664. How do remove failed disk from the RAID array

```text
þÿ# mdadm manage /dev/md0 remove /dev/sda7
```

<sub>Source: linux/inux interview q</sub>

## 665. To add raid device

```text
þÿ# mdadm manage /dev/md0 add /dev/sda9
```

<sub>Source: linux/inux interview q</sub>

## 666. Find using inode number?

```text
find . -inum 27492358 -exec rm -i {} \;
```

<sub>Source: linux/inux interview q</sub>

## 667. Adding Information to User Account

```text
þÿ# usermod -c This is Tecmint tecmint
```

<sub>Source: linux/inux interview q</sub>

## 668. Find Single File Based on User?

```text
# find / -user root -name tecmint.txt
```

<sub>Source: linux/inux interview q</sub>

## 669. To convert ext3 to ext2 filesystem?

```text
# tune2fs -O^has-journal /dev/hda1
```

<sub>Source: linux/inux interview q</sub>

## 670. Change User with noLogin Shell

```text
# useradd -s /sbin/nologin tecmint
```

<sub>Source: linux/inux interview q</sub>

## 671. Change User Login Name

```text
# usermod -l tecmint_admin tecmint
```

<sub>Source: linux/inux interview q</sub>

## 672. Find Last 50-100 Days Modified Files?

```text
þÿ# find / -mtime +50 mtime -100
```

<sub>Source: linux/inux interview q</sub>

## 673. Set User Account Expiry Date

```text
# usermod -e 2015-03-15 tecmint
```

<sub>Source: linux/inux interview q</sub>

## 674. Change User Home Directory

```text
# usermod -d /var/www/ tecmint
```

<sub>Source: linux/inux interview q</sub>

## 675. Find Files Under Home Directory?

```text
# find /home -name tecmint.txt
```

<sub>Source: linux/inux interview q</sub>

## 676. Find all PHP Files in Directory?

```text
þÿ# find . -type f -name *.php
```

<sub>Source: linux/inux interview q</sub>

## 677. File all Hidden Files?

```text
þÿ# find /tmp -type f -name .*
```

<sub>Source: linux/inux interview q</sub>

## 678. Find all Files Based on Group?

```text
# find /home -group developer
```

<sub>Source: linux/inux interview q</sub>

## 679. What is command package re-install using YUM without ask Prompt?

```text
yum reinstall packagename -y
```

<sub>Source: linux/inux interview q</sub>

## 680. Change UID and GID of a User

```text
# usermod -u 666 -g 777 jack
```

<sub>Source: linux/inux interview q</sub>

## 681. Find Files Without 777 Permissions?

```text
# find / -type f ! -perm 777
```

<sub>Source: linux/inux interview q</sub>

## 682. Change User Shell

```text
# usermod -s /bin/sh babin
```

<sub>Source: linux/inux interview q</sub>

## 683. Find Files Using Name in Current Directory?

```text
# find . -name tecmint.txt
```

<sub>Source: linux/inux interview q</sub>

## 684. Find all Empty Files?

```text
# find /tmp -type f -empty
```

<sub>Source: linux/inux interview q</sub>

## 685. Find all Empty Directories?

```text
# find /tmp -type d -empty
```

<sub>Source: linux/inux interview q</sub>

## 686. Find all Files Based on User?

```text
# find /home -user tecmint
```

<sub>Source: linux/inux interview q</sub>

## 687. What is command to refresh NIC ?

```text
Service network restart
```

<sub>Source: linux/inux interview q</sub>

## 688. How to see and get info about RAM in your system

```text
free

cat /proc/meminfo
```

<sub>Source: linux/inux interview q</sub>

## 689. What are common commands used for Physical Volume

```text
pvcreate
pvs
pvdisplay
```

<sub>Source: linux/inux interview q</sub>

## 690. What is command Uninstall package?

```text
yum remove packagename
```

<sub>Source: linux/inux interview q</sub>

## 691. What is command for delete Partition?

```text
#umount
#palimpsest &
```

<sub>Source: linux/inux interview q</sub>

## 692. What is command for restart cron service?

```text
service crond restart
```

<sub>Source: linux/inux interview q</sub>

## 693. What is the syntax to move to a super user?

```text
þÿsudo su <user name>
```

<sub>Source: linux/inux interview q</sub>

## 694. What is command to change Hostname without System Restart

```text
hostname newhostname
```

<sub>Source: linux/inux interview q</sub>

## 695. What is command for to see Particular user Job Schedule ?

```text
crontab -lu username
```

<sub>Source: linux/inux interview q</sub>

## 696. Location of to disable SELinux

```text
/etc/selinux/config
```

<sub>Source: linux/inux interview q</sub>

## 697. To check the contents of a tar file

```text
# tar -tvf file.tgz
```

<sub>Source: linux/inux interview q</sub>

## 698. Find SGID Files with 644 Permissions?

```text
# find / -perm 2644
```

<sub>Source: linux/inux interview q</sub>

## 699. Find Sticky Bit Files with 551 Permissions?

```text
# find / -perm 1551
```

<sub>Source: linux/inux interview q</sub>

## 700. Find SUID Files?

```text
# find / -perm /u=s
```

<sub>Source: linux/inux interview q</sub>

## 701. Find SGID Files?

```text
# find / -perm /g=s
```

<sub>Source: linux/inux interview q</sub>

## 702. Find Read Only Files?

```text
# find / -perm /u=r
```

<sub>Source: linux/inux interview q</sub>

## 703. Find Executable Files?

```text
# find / -perm /a=x
```

<sub>Source: linux/inux interview q</sub>

## 704. Find Last 50 Days Accessed Files?

```text
# find / -atime -50
```

<sub>Source: linux/inux interview q</sub>

## 705. Find Changed Files in Last 1 Hour?

```text
# find / -cmin -60
```

<sub>Source: linux/inux interview q</sub>

## 706. Find 50MB Files?

```text
# find / -size 50M
```

<sub>Source: linux/inux interview q</sub>

## 707. What is command for to force close one particular process

```text
kill -9 Processid
```

<sub>Source: linux/inux interview q</sub>

## 708. What is Two Types of Mount in linux?

```text
Temporary Mount
```

<sub>Source: linux/inux interview q</sub>

## 709. What command use for Error checking and Error Fixing

```text
fsck and e2fsck
```

<sub>Source: linux/inux interview q</sub>

## 710. Location of Cron file in linux?

```text
/var/spool/cron
```

<sub>Source: linux/inux interview q</sub>

## 711. What are the most essential [70+] Linux Commands you NEED to know

```text
No Command  Description                             Example

1 ssh       Connects to a remote        ssh user@hostname connects to the
            machine via SSH.            remote machine hostname as user.

2 ls        Lists directory contents.   ls -l lists files in long format, showing
                                        permissions, owner, size, and
                                        modification date.

3 pwd       Prints the current working pwd displays the full path of the current

            directory.                  directory.

4 cd        Changes the current         cd /home/user changes the directory
            directory.                  to /home/user.

5 touch     Creates an empty file or    touch newfile.txt creates an empty
            updates the timestamp of    file named newfile.txt.
            an existing file.

6 echo      Displays a line of text or a echo "Hello, World!" prints

            variable value.             Hello, World! to the terminal.

7 nano      Open the Nano text editor.  nano file.txt opens file.txt in
                                        the Nano editor.

8 vim       Open the Vim text editor.   vim file.txt opens file.txt in the
                                        Vim editor.

9 cat       Concatenates and               cat file.txt displays the content of
            displays file content.         file.txt.

10 shred    Overwrites a file to hide its  shred -u file.txt overwrites and
            contents and optionally        deletes file.txt.
            deletes it.

11 mkdir    Creates a new directory.       mkdir newdir creates a directory
                                           named newdir.

12 cp       Copies files or directories.   cp file1.txt file2.txt copies
                                           file1.txt to file2.txt.

13 rm       Removes files or               rm file.txt deletes file.txt.
            directories.

14 rmdir    Removes an empty               rmdir olddir removes the empty
            directory.                     directory olddir.

15 ln       Creates hard and symbolic      ln -s target linkname creates a
            links.                         symbolic link named linkname pointing
                                           to target.

16 clear    Clears the terminal screen. clear clears the terminal display.

17 whoami   Displays the current           whoami shows the username of the
            logged-in user.                current user.

18 useradd  Adds a new user.               sudo useradd newuser adds a new
                                           user named newuser.

19 sudo     Executes a command as          sudo apt-get update runs the
            another user, typically the    apt-get update command with
            superuser.                     superuser privileges.

20 adduser  Adds a new user with a       sudo adduser newuser interactively

            more interactive interface. adds a new user named newuser.

21 su       Switch to another user       su - user switches to the user
            account.                     account.

22 exit     Exits the current shell or   exit logs out of the current session.
            session.

23 passwd   Changes a user's             passwd prompts to change the current
            password.                    user's password.

24 apt      Manages packages on          sudo apt install package installs
            Debian-based systems.        the specified package.

25 finger   Displays information         finger user shows details about
            about system users.          user.

26 man      Displays the manual page man ls shows the manual for the ls

            for a command.               command.

27 whatis   Displays a brief             whatis ls provides a short description

            description of a command. of the ls command.

28 curl     Transfers data from or to a  curl -O
            server.
                                         http://example.com/file.txt
                                         downloads file.txt from the specified
                                         URL.

29 zip      Compresses files into a      zip archive.zip file1 file2
            zip archive.                 compresses file1 and file2 into
                                         archive.zip.

30 unzip     Extracts files from a zip     unzip archive.zip extracts files
             archive.                      from archive.zip.

31 less      Views file content one        less file.txt displays file.txt
             screen at a time.             content one screen at a time.

32 head      Displays the first part of a head -n 10 file.txt shows the first

             file.                         10 lines of file.txt.

33 tail      Displays the last part of a tail -n 10 file.txt shows the last

             file.                         10 lines of file.txt.

34 cmp       Compare two files byte by cmp file1 file2 compares file1

             byte.                         and file2.

35 diff      Compares files line by line.  diff file1 file2 shows the
                                           differences between file1 and file2.

36 sort      Sorts lines of text files.    sort file.txt sorts the lines in
                                           file.txt.

37 find      Searches for files in a       find /home -name "*.txt" finds all
             directory hierarchy.          .txt files in the /home directory.

38 chmod     Changes file permissions.     chmod 755 script.sh sets the
                                           permissions of script.sh to
                                           rwxr-xr-x.

39 chown     Changes file owner and        chown user:group file.txt
             group.                        changes the owner and group of
                                           file.txt to user and group.

40 ifconfig  Configures network            ifconfig eth0 displays the
             interfaces.                   configuration of the eth0 interface.

41  ip address  Displays IP addresses and    ip address show shows all IP
                interfaces.                  addresses and network interfaces.

42 grep         Searches for patterns in     grep "pattern" file.txt searches
                files.                       for "pattern" in file.txt.

43 awk          A programming language       awk '{print $1}' file.txt prints
                for pattern scanning and     the first field of each line in file.txt.
                processing.

44  resolvectl Shows the current DNS         resolvectl status displays the DNS
                                             configuration and status.
    status      settings.

45 ping         Sends ICMP                   ping google.com sends ping requests
                ECHO_REQUEST packets         to google.com.
                to network hosts.

46 netstat      Displays network             netstat -tuln shows listening ports
                connections, routing         and their status.
                tables, and interface
                statistics.

                                             ss -tuln shows listening sockets.

47 ss           Displays socket statistics.  ss -l4p displays all listening IPv4
                                             sockets along with the associated
                                             processes

48 iptables     Configures packet filtering sudo iptables -L lists all current

                rules.                       iptables rules.

49 ufw          Manages firewall with        sudo ufw enable enables the firewall.
                Uncomplicated Firewall.

50 uname        Prints system information.   uname -a displays all system
                                             information.

51 neofetch   Displays system          neofetch shows system information in
              information with an      a visually appealing format.
              aesthetic layout.

52 cal        Displays a calendar.     cal shows the current month's calendar.

53 free       Displays memory usage.   free -h shows memory usage in a
                                       human-readable format.

54 df         Displays disk space usage df -h shows disk space usage in a

              of file systems.         human-readable format.

55 ps         Displays information     ps aux shows detailed information
              about active processes.  about all running processes.

56 top        Displays real-time system top shows real-time processes and

              resource usage.          system resource usage.

57 htop       An interactive process   htop provides an interactive view of
              viewer.                  system processes.

58 kill       Terminates a process by  kill 1234 terminates the process with
              PID.                     PID 1234.

59 pkill      Terminates processes by pkill firefox terminates all

              name.                    processes named firefox.

60 systemctl  Manages systemd          systemctl status nginx shows the
              services.                status of the nginx service.

61 history    Displays the command     history shows the list of previously
              history.                 executed commands.

62 reboot       Reboots the system.        sudo reboot restarts the system.

63 shutdown     Shuts down or reboots the sudo shutdown -h now shuts down

                system.                    the system immediately.

64  traceroute  Traces the route packets   traceroute google.com shows the
                take to a network host.    route to google.com.

65 dig          Queries DNS servers.       dig example.com retrieves DNS
                                           information for example.com.

66 host         Performs DNS lookups.      host example.com shows the IP
                                           address of example.com.

67 arp          Displays and modifies the  arp -a shows the current ARP table.
                ARP table.

68 iwconfig     Configures wireless        iwconfig wlan0 shows the
                network interfaces.        configuration of the wlan0 wireless
                                           interface.

69 hostname     Displays or sets the       hostname shows the current hostname.
                system's hostname.

70 whois        Queries the WHOIS          whois example.com retrieves WHOIS
                database for domain        information for example.com.
                information.
```

<sub>Source: linux/linux commands</sub>

## 712. What is an /etc/fstab file and explain each column of this file?

```text
● The `/etc/fstab` file contains information about filesystems and their
    mount points. Each line has six fields:
● 1. **Device**: The block device or remote filesystem.
● 2. **Mount Point**: Directory where the filesystem is mounted.
● 3. **Filesystem Type**: Type of filesystem (e.g., ext4, nfs).
● 4. **Options**: Mount options (e.g., defaults, ro).
● 5. **Dump**: Backup utility flag (0 or 1).
● 6. **Pass**: Filesystem check order at boot (0, 1, or 2).
```

<sub>Source: linux/linux commands</sub>

## 713. What are the different fields in /etc/passwd file?

```text
The `/etc/passwd` file contains the following fields separated by colons (:):

     ● Username: The user's login name.
     ● Password: An 'x' character indicates that the password is stored in the

         `/etc/shadow` file.
     ● UID: User ID number.
     ● GID: Group ID number.
     ● GECOS: User's full name or other information.
     ● Home Directory: The path to the user's home directory.
     ● Shell: The user's default shell.
```

<sub>Source: linux/linux commands</sub>

## 714. What is NTP and briefly explain how it works and where are the config files and related commands of NTP?

```text
● NTP (Network Time Protocol): Used to synchronize the clocks of
    computers over a network.
● How it works: NTP servers provide time information to clients, which
    adjust their clocks accordingly.
● Config files: Located at `/etc/ntp.conf`.
● Related commands**: `ntpd` for the daemon, `ntpq` for querying NTP
    servers.
```

<sub>Source: linux/linux commands</sub>

## 715. What is the difference between memory, virtual memory, and cache?

```text
● Memory (RAM) is the physical hardware inside a computer that
    temporarily stores data.
● Virtual memory is a memory management capability that uses disk space
    as an extension of RAM.
● Cache is a smaller, faster memory component that stores copies of
    frequently accessed data for quick access.
```

<sub>Source: linux/linux commands</sub>

## 716. Please explain about LAN, MAN and WAN?

```text
● LAN (Local Area Network): Covers a small geographic area like a home,
    office, or building.
● MAN (Metropolitan Area Network): Spans a city or a large campus.
● WAN (Wide Area Network): Covers a large geographic area, such as a
    country or continent, connecting multiple LANs.
```

<sub>Source: linux/linux commands</sub>

## 717. Explain the procedure of bonding 2 NICs or interfaces together.

```text
● Use network bonding to combine two or more NICs into a single bonded
    interface for redundancy or increased throughput. This typically involves
    configuring /etc/network/interfaces or
    /etc/sysconfig/network-scripts/ifcfg-bond0 and using the bonding
    kernel module.
```

<sub>Source: linux/linux commands</sub>

## 718. Explain cron job syntax? First is minute, second is..?

```text
● The cron job syntax consists of five fields followed by the command to be
    executed:
         ○ 1. Minute (0-59)
         ○ 2. Hour (0-23)
         ○ 3. Day of the month (1-31)
         ○ 4. Month (1-12 or JAN-DEC)
         ○ 5. Day of the week (0-6 or SUN-SAT).
```

<sub>Source: linux/linux commands</sub>

## 719. What is the difference between “hostname” and “uname” commands?

```text
● hostname: Displays or sets the system's hostname.
● uname: Prints system information, such as the kernel name, version, and

    other details. `uname -n` specifically prints the network node hostname,
    similar to the `hostname` command.
```

<sub>Source: linux/linux commands</sub>

## 720. What is the difference between SAN and NAS?

```text
● SAN (Storage Area Network): Provides block-level storage and is typically
    used in enterprise environments.
● NAS (Network Attached Storage): Provides file-level storage and is often
    used for simpler file sharing.
```

<sub>Source: linux/linux commands</sub>

## 721. What are a few commands you would run if your system is running slow?

```text
● `top`: To view running processes and their resource usage.
● `iostat`: To monitor system input/output device loading.
● `df -h`: To check disk space usage.
● `netstat`: To display network connections and statistics.
```

<sub>Source: linux/linux commands</sub>

## 722. What does the following command do?

```text
● echo "This year the summer will be great" > file1

● It creates a new file named “file1” and writes the text “This year the
    summer will be great” into it. If the file already exists, it will be overwritten.
```

<sub>Source: linux/linux commands</sub>

## 723. What is the difference between “kill” and “kill -9” command?

```text
● kill sends a signal to terminate a process gracefully, allowing it to clean
    up resources. kill -9 sends a SIGKILL signal, forcing the process to
    terminate immediately without cleanup.
```

<sub>Source: linux////Linux Interview Question///; linux/linux commands</sub>

## 724. Explain the difference between relative and absolute path.

```text
● An absolute path starts from the root directory / and specifies the
    complete path to a file or directory. A relative path is based on the current
    directory and does not start with /.
```

<sub>Source: linux/linux commands</sub>

## 725. How to combine 2 files into 1?

```text
E.g., you have 3 lines in file “A” and 5 lines in file
    “B”, which command syntax to use that will combine into one file of 3+5 = 8
    lines?**

          ● cat fileA fileB > combinedfile
```

<sub>Source: linux/linux commands</sub>

## 726. Explain the difference between grep and egrep.

```text
● grep is used for basic regular expression pattern matching, while egrep
    (or grep -E) supports extended regular expressions, which allow more
    complex pattern matching.
```

<sub>Source: linux/linux commands</sub>

## 727. What is the difference between “ifconfig” and “ipconfig” commands?

```text
● ifconfig: Used in Linux to configure and display network interface
    parameters.
● ipconfig: Used in Windows to display all current TCP/IP network
    configuration values.
```

<sub>Source: linux/linux commands</sub>

## 728. What is vCenter server in VMWare?

```text
● vCenter Server is a centralized management tool for managing VMware
    vSphere environments, providing control over virtual machines, ESXi hosts,
    and other components.
```

<sub>Source: linux/linux commands</sub>

## 729. What is the difference between run level 3 and 5?

```text
● Run level 3: Multi-user mode with networking, but without a graphical
    interface.
● Run level 5: Multi-user mode with networking and a graphical interface
    (GUI).
```

<sub>Source: linux/linux commands</sub>

## 730. What is the difference between domain and nameserver?

```text
● Domain: A domain is a human-readable address used to access resources on
     the internet.
● Nameserver: A server that translates domain names into IP addresses.
```

<sub>Source: linux/linux commands</sub>

## 731. What is the difference between the “shutdown” and “halt” command?

```text
● shutdown: Gracefully shutdown the system, allowing processes to
    terminate properly.
● halt: Stops all processes and halts the system without powering it off.
```

<sub>Source: linux/linux commands</sub>

## 732. Explain VMWare?

```text
**
         ● VMWare is a company that provides cloud computing and virtualization
             technology, including products like vSphere, ESXi, and vCenter.
```

<sub>Source: linux/linux commands</sub>

## 733. What does the following command line do?

```text
ps -ef | awk '{print $1}' |

     sort | uniq

         ● Lists the first column of all running processes, sorts them, and removes
             duplicates.
```

<sub>Source: linux/linux commands</sub>

## 734. You noticed that one of the Linux servers has no disk space left, how would you troubleshoot that issue?

```text
● If using LVM, add more disk space and extend the logical volume. If not,
    add a new disk, create a partition, and link it to an existing filesystem.
```

<sub>Source: linux/linux commands</sub>

## 735. You are tasked to examine a log file in order to find out why a particular application keeps crashing. The log file is very lengthy, which command can you use to simplify the log search using a search string?

```text
● Use the `grep` command to search for specific strings like "error",
    "warning", or "failure" in the log file:
● grep "error" /var/log/messages
```

<sub>Source: linux/linux commands</sub>

## 736. What is inode and how to find an inode of a file?

```text
● An inode is a data structure on a filesystem that stores information about
    a file or directory. Use ls -i filename to find the inode number.
```

<sub>Source: linux/linux commands</sub>

## 737. To view your command history, which command is used and how to run a specific command?

```text
● Use history to view the command history.
● To run a specific command, use !n, where `n` is the command number
    from the history list.
```

<sub>Source: linux/linux commands</sub>

## 738. What experience do you have with scripting, explain?

```text
● Experience with scripting includes using control structures like `if-then`,
    `do-while`, `case`, and `for` loops to automate tasks.
```

<sub>Source: linux/linux commands</sub>

## 739. What is the “dmidecode” command used for?

```text
● The `dmidecode` command is used to retrieve system hardware
    information from the DMI (Desktop Management Interface) table.
```

<sub>Source: linux/linux commands</sub>

## 740. What is the difference between telnet and ssh?

```text
● SSH (Secure Shell): Provides encrypted communication and is secure.
● Telnet: Does not provide encryption and is not secure.
```

<sub>Source: linux/linux commands</sub>

## 741. What is the difference between a process and daemon?

```text
● Process: A running instance of a program.
● Daemon: A background process that starts at boot time and runs
    continuously.
```

<sub>Source: linux/linux commands</sub>

## 742. What is the difference between “tail” and “tail -10”?

```text
● tail displays the last 10 lines of a file by default, while tail -10 explicitly
    specifies to display the last 10 lines.
```

<sub>Source: linux/linux commands</sub>

## 743. What is the first line written in a shell script?

```text
● The first line in a shell script is the shebang, which defines the shell to
    interpret the script, e.g., `#!/bin/bash`.
```

<sub>Source: linux/linux commands</sub>

## 744. Why do we use the “last” command?

```text
● The `last` command is used to display a list of the last logged-in users,
    showing both active and logged-off sessions.
```

<sub>Source: linux/linux commands</sub>

## 745. You are notified that your server is down, list the steps you will take to troubleshoot?

```text
● - Check the system physically.
● - Login through the system console.
● - Ping the system.
● - Reboot or boot if possible.
```

<sub>Source: linux/linux commands</sub>

## 746. How to upgrade Linux from 7.3 to 7.4?

```text
● yum update: This command updates all packages to their latest versions,
    including upgrading the distribution version.
```

<sub>Source: linux/linux commands</sub>

## 747. Can you assign one static IP to 2 computers, if not then why?

```text
● No, assigning the same static IP to two computers will create an IP
    conflict, causing network communication issues.
```

<sub>Source: linux/linux commands</sub>

## 748. What is the purpose of the nsswitch.conf file?

```text
● It specifies the sources from which to obtain name-service information in
    a range of categories and in what order.
```

<sub>Source: linux/linux commands</sub>

## 749. There is a command which gives you information about other commands, please explain that command and what is it used for?

```text
● man is used to display the manual pages for other commands, providing
    detailed information on usage and options.
```

<sub>Source: linux/linux commands</sub>

## 750. What is swap space and how to check swap space?

```text
● Swap space is a portion of the hard drive used as an extension of RAM.
    Check swap space using swapon -s or free.
```

<sub>Source: linux/linux commands</sub>

## 751. What is the “ftp” command used for?

```text
● The `ftp` command is used to transfer files between a local system and a
    remote server using the FTP protocol.
```

<sub>Source: linux/linux commands</sub>

## 752. What is the purpose of “uniq” and “sed” commands?

```text
● uniq removes duplicate lines from sorted input, sed is a stream editor for
    filtering and transforming text.
```

<sub>Source: linux/linux commands</sub>

## 753. What is the exact syntax of mounting an NFS share on a client and also how to un-mount?

```text
**
         ● Mount: `mount -t nfs server:/path/to/share /mount/point`
         ● Unmount: `umount /mount/point`
```

<sub>Source: linux/linux commands</sub>

## 754. What is rsyslogd daemon and its purpose?

```text
● rsyslogd is a system utility providing support for message logging. It is an
    enhanced version of syslogd.
```

<sub>Source: linux/linux commands</sub>

## 755. On the file permissions, what are the first 3 bits for and who is it for?

```text
● The first three bits represent the permissions for the file owner: read (r),
    write (w), and execute (x).
```

<sub>Source: linux/linux commands</sub>

## 756. What is the /proc directory used for?

```text
● The /proc directory contains virtual files that provide a view into the
    kernel's view of the system.
```

<sub>Source: linux/linux commands</sub>

## 757. List all byte sizes from smallest to largest.

```text
● Bit, Byte, Kilobyte (KB), Megabyte (MB), Gigabyte (GB), Terabyte (TB),
    Petabyte (PB), Exabyte (EB).
```

<sub>Source: linux/linux commands</sub>

## 758. Why is the “tail –f logfilename” command used most often and what does it do?

```text
● It outputs all incoming logs in real-time, useful for monitoring log files as
    they are updated.
```

<sub>Source: linux/linux commands</sub>

## 759. How to write in vi editor mode?

```text
● - `i` = insert
● - `a` = insert after the cursor
● - `o` = insert a new line below the current line
```

<sub>Source: linux/linux commands</sub>

## 760. How to configure mail server relay for sendmail service?

```text
● Edit the `/etc/mail/sendmail.mc` file and add the `SMART_HOST` entry to
    specify the relay host.
```

<sub>Source: linux/linux commands</sub>

## 761. List 3 different methods of adding a user.

```text
● Methods include using useradd, adduser, or manually editing
    /etc/passwd and /etc/shadow files.
```

<sub>Source: linux/linux commands</sub>

## 762. What is the /bin directory used for?

```text
● The /bin directory contains essential binary executables needed for
    booting and system repair.
```

<sub>Source: linux/linux commands</sub>

## 763. How to write a script to delete messages in a log file older than 30 days automatically?

```text
● You can use the `find` command in a script:
● find /path/to/logs -type f -mtime +30 -exec rm {} \;
```

<sub>Source: linux/linux commands</sub>

## 764. You get a call that when a user goes to www.yourwebsite.com it fails and gets an error, how do you troubleshoot?

```text
● Check user internet connectivity, DNS configuration, server status, and
    web service available
```

<sub>Source: linux/linux commands</sub>

## 765. What is the output of the following command:

```text
● $ tail -10 filename | head -1

● It will show the first line from the last 10 lines of a file.
```

<sub>Source: linux/linux commands</sub>

## 766. How to disable the firewall in Linux?

```text
● To disable the firewall, you can use:
● systemctl stop firewalld
● systemctl disable firewalld
```

<sub>Source: linux/linux commands</sub>

## 767. What is the echo command used for?

```text
● The `echo` command is used to display a line of text or output a string to
    the screen.
```

<sub>Source: linux/linux commands</sub>

## 768. What is the difference between tar, gzip, and gunzip?

```text
● tar is used for archiving files, gzip compresses files, and gunzip
    decompresses files.
```

<sub>Source: linux/linux commands</sub>

## 769. How to schedule jobs?

```text
● You can schedule jobs using crontab for repetitive tasks and at for
    one-time tasks.
```

<sub>Source: linux/linux commands</sub>

## 770. What are terminal control keys, list any 3?

```text
○ Ctrl+C: Interrupt a process.
○ Ctrl+D: End of input (EOF).
○ Ctrl+Z: Suspend a process.
```

<sub>Source: linux/linux commands</sub>

## 771. Which file to modify to allow users to run root commands?

```text
**
         ● Modify the `/etc/sudoers` file, typically using `visudo` for safe editing.
```

<sub>Source: linux/linux commands</sub>

## 772. Which command is used to list the processes?

```text
● ps -ef

    The `ps -ef` command is used to list all the currently running processes.
```

<sub>Source: linux/linux commands</sub>

## 773. What is the location of system logs?

```text
E.g. messages
         ● System logs are typically located in the /var/log directory.
```

<sub>Source: linux/linux commands</sub>

## 774. What is the `mkfs` command used for?

```text
**
         ● The `mkfs` command is used to create a new filesystem on a device.
```

<sub>Source: linux/linux commands</sub>

## 775. How to set up an alias and what is it used for?

```text
● alias aliasname="command"
● It is used to create shortcuts for long commands.
```

<sub>Source: linux/linux commands</sub>

## 776. How to shutdown a system?

```text
**

          ● shutdown now
          ● init 0
          ● systemctl poweroff
```

<sub>Source: linux/linux commands</sub>

## 777. You get a call from a user saying that I cannot write to a file because it says, permission denied. The file is owned by that user, how do you troubleshoot?

```text
● Check the file permissions and ensure the user has write (`w`) permission.
```

<sub>Source: linux/linux commands</sub>

## 778. List any 3 options of ‘df’ command and what they are used for.

```text
● -h: human-readable format, -i: inodes information, -T: file system type.
```

<sub>Source: linux/linux commands</sub>

## 779. Your system crashed and is being restarted, but a message appears indicating that the operating system cannot be found. What is the most likely cause of the problem?

```text
● The `/boot` partition or bootloader is most likely corrupted or missing.
```

<sub>Source: linux/linux commands</sub>

## 780. You are troubleshooting an issue with Redhat support and they have asked you to send the contents of /etc directory. How and which method will you use to transfer the contents?

```text
● Compress the /etc directory using tar and transfer it using ftp or scp.
```

<sub>Source: linux/linux commands</sub>

## 781. You have scheduled a job using crontab but it does not run at the time you specified, what could be the reason and how would you troubleshoot?

```text
● Check system time, crontab entry syntax, and /var/log/cron for errors.
```

<sub>Source: linux/linux commands</sub>

## 782. You have tried to “cd” into a directory but you have been denied. You are not the owner of that directory, what permissions do you need and where?

```text
● You need execute (`x`) permission on the directory to change into it.
```

<sub>Source: linux/linux commands</sub>

## 783. What is the client name used to connect to ESXi or vCenter server?

```text
● The client used to connect to ESXi or vCenter is the vSphere Client.
```

<sub>Source: linux/linux commands</sub>

## 784. What is the latest version of Redhat?

```text
● Search online for the most recent version as it frequently updates.
```

<sub>Source: linux/linux commands</sub>

## 785. Which utility could you use to repair the corrupted file system?

```text
**
         ● Use the `fsck` (File System Consistency Check) utility.
```

<sub>Source: linux/linux commands</sub>

## 786. How many new directories will be created after running the following command mkdir {a..c}{1..3}?

```text
● 9 directories will be created: a1, a2, a3, b1, b2, b3, c1, c2, c3.
```

<sub>Source: linux/linux commands</sub>

## 787. What is the difference between “crontab” and “at” jobs?

```text
● crontab: Schedules repetitive jobs.
● at: Schedules one-time jobs.
```

<sub>Source: linux/linux commands</sub>

## 788. What is the file name where user password information is saved?

```text
● The user password information is saved in the `/etc/shadow` file.
```

<sub>Source: linux/linux commands</sub>

## 789. How to display the first column of a file?

```text
● Use cat filename | awk ‘{print $1}’
● awk '{print $1}' filename.
```

<sub>Source: linux/linux commands</sub>

## 790. How to restart a service?

```text
● systemctl restart servicename
● sudo service servicename restart
```

<sub>Source: linux/linux commands</sub>

## 791. What is the purpose of pipe (|)?

```text
● To pass the output of one command as input to another command.
```

<sub>Source: linux/linux commands</sub>

## 792. What is the 3rd field when setting up crontab?

```text
● The third field in a crontab entry is the "Day of the month".
```

<sub>Source: linux/linux commands</sub>

## 793. If you create a new group, which file does it get created in?

```text
● The new group information is stored in the `/etc/group` file.
```

<sub>Source: linux/linux commands</sub>

## 794. How to delete a file and a directory?

```text
● Use rm filename for files and rmdir dirname for directories.
```

<sub>Source: linux/linux commands</sub>

## 795. What is the command to change file/directory ownership and group?

```text
● Use chown to change ownership and chgrp to change the group.
```

<sub>Source: linux/linux commands</sub>

## 796. How to check system load?

```text
● You can check system load using the top and uptime commands.
```

<sub>Source: linux/linux commands</sub>

## 797. How to run a calculator on Linux and exit out of it?

```text
● Run `bc` to start the calculator and type `quit` to exit.
```

<sub>Source: linux/linux commands</sub>

## 798. You open up a file and it has 3000 lines and it scrolls up really fast, which command will you use to view it one page at a time?

```text
● Use `less` or `more` to view the file one page at a time.
```

<sub>Source: linux/linux commands</sub>

## 799. How to start a new shell. E.g., start a new ksh shell?

```text
● Simply type `ksh` or `bash` to start a new shell session.
```

<sub>Source: linux/linux commands</sub>

## 800. What is the /etc/hosts file used for?

```text
● It is used to resolve hostnames to IP addresses locally.
```

<sub>Source: linux/linux commands</sub>

## 801. If I don’t want others to read my file1, how do I do that?

```text
● Remove read permission for others using chmod o-r file1.
```

<sub>Source: linux/linux commands</sub>

## 802. What is the latest version of VMWare?

```text
● As of 2023, the latest version of VMware vSphere is 8.0.
```

<sub>Source: linux/linux commands</sub>

## 803. What is the name of the VMWare operating system?

```text
**
         ● The VMWare operating system is called ESXi.
```

<sub>Source: linux/linux commands</sub>

## 804. What is the latest version of Windows server?

```text
● The latest version as of 2023 is Windows Server 2022.
```

<sub>Source: linux/linux commands</sub>

## 805. How to check system memory and CPU usage?

```text
● Memory: Use `free`.
● CPU Usage: Use `top` or `htop`.
```

<sub>Source: linux/linux commands</sub>

## 806. What is the name of the firewall daemon in Linux?

```text
● The firewall daemon in Linux is called `firewalld`.
```

<sub>Source: linux/linux commands</sub>

## 807. Which file to edit for kernel tuning?

```text
● Edit /etc/sysctl.conf for kernel parameter tuning.
```

<sub>Source: linux/linux commands</sub>

## 808. How to become a root user from a regular user?

```text
● Use su - or sudo su to switch to the root user.
```

<sub>Source: linux/linux commands</sub>

## 809. What is /etc directory used for?

```text
● It contains configuration files for the system.
```

<sub>Source: linux/linux commands</sub>

## 810. Where is the samba log file located?

```text
● The Samba log file is located at var/log/samba.
```

<sub>Source: linux/linux commands</sub>

## 811. How to save and quit from vi editor?

```text
Press `Shift ZZ` or type `:wq!` and press Enter.
```

<sub>Source: linux/linux commands</sub>

## 812. Which command is used to partition a disk in Linux?

```text
● The fdisk command is used to partition a disk.
```

<sub>Source: linux/linux commands</sub>

## 813. What are the different commands or methods to write to a file?

```text
● echo > filename, vi filename, cat > filename.
```

<sub>Source: linux/linux commands</sub>

## 814. List any 3 IT components.

```text
● Hardware, Operating System, and Applications.
```

<sub>Source: linux/linux commands</sub>

## 815. What is the process or daemon name for NTP?

```text
● The process or daemon name for NTP is `ntpd`.
```

<sub>Source: linux/linux commands</sub>

## 816. How to delete a package in Linux?

```text
● rpm -e packagename

● for RPM-based systems.
```

<sub>Source: linux/linux commands</sub>

## 817. When you login you get a message on the screen. What is the name of that file and where is it located?

```text
● The file is /etc/motd (Message of the Day).
```

<sub>Source: linux/linux commands</sub>

## 818. How do you search for a pattern/word in a file and then replace it in an entire file?

```text
● Use sed for search and replace operations.
```

<sub>Source: linux/linux commands</sub>

## 819. What is the “init #” for system reboot?

```text
● The `init` level for system reboot is `6`.
```

<sub>Source: linux/linux commands</sub>

## 820. What is the command to make a service start at boot?

```text
**

          ● systemctl enable servicename
```

<sub>Source: linux/linux commands</sub>

## 821. What does RHEL Linux stand for?

```text
● RHEL stands for Red Hat Enterprise Linux.
```

<sub>Source: linux/linux commands</sub>

## 822. List any 4 Linux distributions.

```text
● Kali, Red Hat, CentOS, Ubuntu, and SUSE.
```

<sub>Source: linux/linux commands</sub>

## 823. How to check Redhat version release?

```text
● Use cat /etc/redhat-release or uname -a.
```

<sub>Source: linux/linux commands</sub>

## 824. How many megabytes in 1 gigabyte?

```text
● There are 1024 megabytes in 1 gigabyte.
```

<sub>Source: linux/linux commands</sub>

## 825. How to quit out of the “man” command?

```text
● Press q to quit the manual page viewer.
```

<sub>Source: linux/linux commands</sub>

## 826. Correct order of interaction

```text
● a. User>> Operating System >> Hardware
```

<sub>Source: linux/linux commands</sub>

## 827. What are the different ways to install an OS?

```text
● Using a DVD, DVD ISO, or network boot.
```

<sub>Source: linux/linux commands</sub>

## 828. What is the exact command syntax to list the 5th column of a file and cut the first 3 letters?

```text
● awk '{print $5}' filename | cut -c1-3
```

<sub>Source: linux/linux commands</sub>

## 829. What is the root home directory?

```text
● The root home directory is /root.
```

<sub>Source: linux/linux commands</sub>

## 830. How to change a user password?

```text
● Use the command passwd username.
```

<sub>Source: linux/linux commands</sub>

## 831. How to check network interfaces in Linux?

```text
● Use ifconfig or ip addr or ip a
```

<sub>Source: linux/linux commands</sub>

## 832. List any 4 commands to monitor the system?

```text
● top
● df -h
● iostat
● dmesg
```

<sub>Source: linux/linux commands</sub>

## 833. What is the name of the DNS rpm package?

```text
● The package is called bind.
```

<sub>Source: linux/linux commands</sub>

## 834. Give any 3 examples of operating systems.

```text
● Windows, Linux, and macOS.
```

<sub>Source: linux/linux commands</sub>

## 835. What is the command to untar a tarred file?

```text
● Use tar -xvf filename.tar.
```

<sub>Source: linux/linux commands</sub>

## 836. How to check kernel version?

```text
● Use the command uname -a.
```

<sub>Source: linux/linux commands</sub>

## 837. How to check the computer name or hostname in Linux?

```text
● Use the hostname command.
```

<sub>Source: linux/linux commands</sub>

## 838. List 4 different directories in /?

```text
● /etc, /bin, /tmp, /home.
```

<sub>Source: linux/linux commands</sub>

## 839. How to install a package in Redhat Linux?

```text
● yum install packagename
```

<sub>Source: linux/linux commands</sub>

## 840. How to create a directory?

```text
● Use the mkdir command.
```

<sub>Source: linux/linux commands</sub>

## 841. How to log off from the system?

```text
● Use the exit command.
```

<sub>Source: linux/linux commands</sub>

## 842. How to sort a file in reverse order?

```text
● Use sort -r filename.
```

<sub>Source: linux/linux commands</sub>

## 843. How to view the difference between two files?

```text
● Use diff file1 file2.
```

<sub>Source: linux/linux commands</sub>

## 844. How to create a soft link?

```text
● ln -s target linkname
```

<sub>Source: linux/linux commands</sub>

## 845. Which command syntax can you use to list only the 20th line of a file?

```text
● sed -n '20p' filename
```

<sub>Source: linux/linux commands</sub>

## 846. List 4 commands to display or read a file's contents.

```text
● cat, more, less, vi.
```

<sub>Source: linux/linux commands</sub>

## 847. List any 3 types of filesystem.

```text
● ext4, NTFS, and FAT.
```

<sub>Source: linux/linux commands</sub>

## 848. Which directory has all the configuration files?

```text
● The /etc directory.
```

<sub>Source: linux/linux commands</sub>

## 849. How to rename a file or directory?

```text
● Use the mv command.
```

<sub>Source: linux/linux commands</sub>

## 850. How to check your user id and group id?

```text
● Use the id command.
```

<sub>Source: linux/linux commands</sub>

## 851. How to create a new group in Linux?

```text
● groupadd groupname.
```

<sub>Source: linux/linux commands</sub>

## 852. Which service/daemon should be running on the server that allows you to connect remotely?

```text
● sshd (SSH Daemon).
```

<sub>Source: linux/linux commands</sub>

## 853. Which command is used to check if the other computer is online?

```text
● ping othercomputer
```

<sub>Source: linux/linux commands</sub>

## 854. What is the command to send a message to everyone who is logged into the system?

```text
● Use wall command.
```

<sub>Source: linux/linux commands</sub>

## 855. What is the exact command to list only the first 2 lines of history output?

```text
● history | head -2
```

<sub>Source: linux/linux commands</sub>

## 856. List 3 basic commands to navigate the filesystem.

```text
● cd, pwd, and ls.
```

<sub>Source: linux/linux commands</sub>

## 857. What is the command to create a new user?

```text
● useradd username
```

<sub>Source: linux/linux commands</sub>

## 858. Which command is used to read the top 5 lines of a file?

```text
● head -5 filename
```

<sub>Source: linux/linux commands</sub>

## 859. How to check the number of users logged in?

```text
- Use who command.
```

<sub>Source: linux/linux commands</sub>

## 860. How to check system hardware information?

```text
● Use dmidecode.
```

<sub>Source: linux/linux commands</sub>

## 861. Which command(s) you would run if you need to find out how many processes are running on your system?

```text
● ps -ef | wc -l
```

<sub>Source: linux/linux commands</sub>

## 862. How to kill a process?

```text
● kill processID
```

<sub>Source: linux/linux commands</sub>

## 863. How to check the total number of partitions in Linux?

```text
● Use fdisk -l.
```

<sub>Source: linux/linux commands</sub>

## 864. memory: EDAC error detected

```text
DESCRIPTION  The EDAC (Error Detection and Correction) subsystem reports correctable or
ROOT CAUSE   uncorrectable memory errors.
CAUSE
SOLUTION     EDAC hardware monitors ECC RAM for bit errors; single-bit errors are corrected,
             multi-bit are uncorrectable and can panic.

             Failing RAM DIMM, poor seating, or power supply instability.

                 • Check: edac-util -s 4 or /sys/bus/platform/drivers/i7core_edac/
                 • Run memtest86+ to identify failing DIMM slot
                 • Replace failing DIMM
                 • Check kernel: dmesg | grep -i edac

DevOps Shack — Internal Documentation                                                   Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors                 2026 Edition

             Section 9: Storage & RAID Errors (81–90)

Diagram: Storage Stack: From Application to Disk

┌─────────────────────────────────────────────────────────────┐

│ Application (read/write syscalls)                                │

└────────────────────────┬────────────────────────────────────┘

                   │

┌────────────────────────▼────────────────────────────────────┐

│ VFS Layer (ext4 / xfs / btrfs / zfs)                             │◄──errors

└────────────────────────┬────────────────────────────────────┘

                   │

┌────────────────────────▼────────────────────────────────────┐

│ Block Layer (I/O scheduler, bio merging)                         │

└───────┬───────────────────────────────┬───────────────────┬─┘

   │                                   │                        │

┌───────▼───────┐                      ┌──────▼──────┐ ┌───────▼───────┐

│ LVM / mdRAID │                       │ Multipath │ │ NFS / iSCSI │

└───────┬───────┘                      └──────┬──────┘ └───────┬───────┘

   │                                   │                        │

┌───────▼───────────────────────────────▼───────────────────▼───────┐

│            Physical Drive (SCSI / NVMe / SAN)                           │

└────────────────────────────────────────────────────────────────────┘
```

<sub>Source: linux_troubleshoot</sub>

## 865. Timer unit missed activation

```text
DESCRIPTION  A systemd timer unit could not fire at its scheduled time.
ROOT CAUSE
             If the system was off or the timer service failed when the scheduled time passed,
             the activation is missed.

DevOps Shack — Internal Documentation                                                        Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors           2026 Edition

CAUSE     System was powered off, or timer service was disabled.
SOLUTION
              • Enable persistent timers: Persistent=true in timer unit
              • Check timer status: systemctl list-timers
              • Verify: systemctl is-enabled <timer>.timer
              • Review: journalctl -u <timer>.timer

DevOps Shack — Internal Documentation                                    Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors               2026 Edition

             Section 6: Package Management Errors (51–60)

Diagram: Package Manager Resolution Flow (apt/dnf)

User: apt install <package>

│

▼

┌──────────────────┐  miss             ┌────────────────────┐

│ Local DB Cache ├──────────────►│ Repository Server │

└──────┬───────────┘                   └────────┬───────────┘

│ hit                                                  │ package + checksum

▼                                                      ▼

┌──────────────────┐                   ┌────────────────────┐

│ Dependency Solve │                   │ GPG Verification │◄── Key missing?

└──────┬───────────┘                   └────────┬───────────┘

│ all deps ok                                       │ valid

▼                                                   ▼

┌──────────────────┐                   ┌────────────────────┐

│ dpkg/rpm   │◄─────────────┤ Download .deb/ │

│ Install    │                         │ .rpm file           │

└──────────────────┘                   └────────────────────┘
```

<sub>Source: linux_troubleshoot</sub>

## 866. ulimit: max user processes exceeded

```text
DESCRIPTION  A new process cannot be forked because the user has reached their maximum
ROOT CAUSE   process/thread count.
CAUSE
SOLUTION     The OS limits the number of processes per user via nproc to prevent fork bombs
             and resource exhaustion.

             Too many threads/processes spawned by services, or nproc limit too low.

                 • Check: ulimit -u
                 • Increase in /etc/security/limits.conf: * soft nproc 65536
                 • Restart affected services after adjusting limits
                 • Check for runaway thread-spawning in applications

DevOps Shack — Internal Documentation                                                      Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors             2026 Edition

             Section 3: Networking Errors (21–30)

Diagram: TCP/IP Network Connection Lifecycle

CLIENT                                 KERNEL               SERVER

│                                      │                           │

│──── connect() ──────────────►│                                   │

│                                      SYN ├───────────────────────────►│

│                                      │◄───────────────────── SYN-ACK

│                                      ACK ├───────────────────────────►│

│                                      │       ESTABLISHED         │

│──── send() ─────────────────►├───── DATA ────────────────►│

│◄─── recv() ─────────────────┤◄──── DATA ─────────────────┤

│                                      │                           │

Errors:                                │                           │

ECONNREFUSED ◄── RST ───────────┤ (port closed)                 │

ETIMEDOUT ◄── no SYN-ACK ───────┤ (firewall/down)               │

ENETUNREACH ◄─ no route ─────── kernel routing table               │
```

<sub>Source: linux_troubleshoot</sub>

## 867. btrfs: parent transid verify failed

```text
DESCRIPTION  btrfs detected a consistency error in its B-tree during a read operation.
ROOT CAUSE
             btrfs stores generation numbers (transid) to verify tree nodes; a mismatch
CAUSE        indicates that an older version of a node was written (write ordering violation).
SOLUTION
             Disk firmware write caching bug, power loss, or faulty storage controller.

                 • Check btrfs: btrfs check /dev/sdXN (read-only first)
                 • Repair (may lose data): btrfs check --repair /dev/sdXN
                 • Enable metadata redundancy: convert to RAID1 for metadata
                 • Replace storage hardware and restore from backup

DevOps Shack — Internal Documentation                                                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors          2026 Edition

                   Section 10: Security Errors (91–100)

Diagram: Linux Security Layers

┌─────────────────────────────────────────────────────────────────┐

│                  LINUX SECURITY STACK                            │

└─────────────────────────────────────────────────────────────────┘

Application ──► PAM (authentication) ──► /etc/shadow / LDAP / Kerberos

   │

   ▼

Syscall Interface

   │

   ▼

┌──────────────────────────────────────────────────────────────┐

│ LSM (Linux Security Modules)                                  │

│ ├─ SELinux: context:type labels ──► AVC deny in audit.log │

│ ├─ AppArmor: path-based profiles ──► DENIED in syslog         │

│ └─ Seccomp: syscall filter                                    │

└──────────────────────────────────────────────────────────────┘

   │

   ▼

Netfilter (iptables/nftables) ──► DROP/REJECT rules

   │

   ▼

Audit subsystem (auditd) ──► /var/log/audit/audit.log
```

<sub>Source: linux_troubleshoot</sub>

## 868. chroot: failed to run command

```text
DESCRIPTION  A chroot operation fails to execute a command inside the chroot environment.
ROOT CAUSE
             The chroot changes the root directory; if required libraries, the dynamic linker, or
CAUSE        the binary itself are missing inside the chroot, execution fails.
SOLUTION
             Incomplete chroot setup, missing /lib or /lib64, or binary not present inside chroot.

                 • Check binary exists: ls <chroot>/usr/bin/<binary>
                 • Copy required libs: ldd <binary> to find deps
                 • Mount proc/sys/dev: mount --bind /dev <chroot>/dev
                 • Or use schroot/debootstrap for complete chroot environments

DevOps Shack — Internal Documentation                                                        Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors                   2026 Edition

             Section 11: Advanced Networking (101–110)

Diagram: Advanced Network Troubleshooting Path
      Is the issue PHYSICAL?
          ├─ ip link show ──► state DOWN? ──► ip link set <if> up
          └─ ethtool <if> ──► Link detected: no ──► cable/NIC issue
                                │
                       IP LAYER
          ├─ ip addr show ──► IP assigned? ──► dhclient / static config
          └─ ip route show ──► default route? ──► ip route add default via <gw>
                                │
                 TRANSPORT LAYER
          ├─ ping <dst> ──► ICMP passes? ──► no ──► firewall?
          ├─ traceroute ──► where does it stop?
          └─ ss -tlnp ──► service listening on correct port?
                                │
                   APPLICATION LAYER
          ├─ curl -v ──► SSL cert valid? ──► DNS resolving?
          └─ tcpdump -i <if> port <n> ──► packets arriving?
```

<sub>Source: linux_troubleshoot</sub>

## 869. Mount: wrong filesystem type

```text
DESCRIPTION  The mount command failed because the specified filesystem type does not match
ROOT CAUSE   the device.
CAUSE
SOLUTION     The kernel driver for the filesystem type could not interpret the device's on-disk
             format.

             Wrong -t type specified, partition not formatted, or filesystem not supported by
             kernel.

                 • Auto-detect type: mount /dev/sdXN /mnt
                 • Inspect filesystem: file -s /dev/sdXN
                 • Load kernel module: modprobe <fstype>
                 • Format if new disk: mkfs.ext4 /dev/sdXN

DevOps Shack — Internal Documentation                                       Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors     2026 Edition

             Section 2: Process & Memory Errors (11–20)

Diagram: Process Lifecycle & Memory States

┌─────────────────────────────────────────────────────────────┐

│              LINUX PROCESS STATE DIAGRAM                      │

└─────────────────────────────────────────────────────────────┘

   fork()      exec()                  schedule()  exit()

──────► CREATED ──► READY ──────► RUNNING ──────► ZOMBIE

                       ▲                    │              │

                       │ I/O wait ▼                wait() by

                       │               SLEEPING    parent

                       │                    │              ▼

                       └──────────────┘                REAPED

Memory Zones:

┌────────────┬───────────────────┬──────────────┐

│ RAM (RSS) │ Swap (si/so)             │ OOM Killed │

│ < limit │ Used when RAM │ When both │

│            │ exhausted               │ exhausted │

└────────────┴───────────────────┴──────────────┘
```

<sub>Source: linux_troubleshoot</sub>

## 870. wireguard: Handshake did not complete

```text
DESCRIPTION  WireGuard cannot establish an encrypted tunnel because the handshake timed
             out.

DevOps Shack — Internal Documentation                                                    Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

ROOT CAUSE  WireGuard requires UDP connectivity between peers and matching cryptographic
CAUSE       keys for the handshake to succeed.
SOLUTION
            Wrong peer public key, incorrect endpoint IP/port, firewall blocking UDP, or NAT
            issue.

                • Check: wg show and verify keys
                • Test UDP reachability to peer endpoint
                • Check firewall allows WireGuard UDP port
                • Verify AllowedIPs match traffic
                • Enable persistent keepalive for NAT traversal: PersistentKeepalive = 25

DevOps Shack — Internal Documentation                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors      2026 Edition

   Section 12: Programming & Build Errors (111–120)

Diagram: Compilation & Build Error Flow

Source Code (.c/.cpp/.py/.go)

│

Preprocessing

(#include, macros)

│

Compilation ──────────────────────────────► Syntax/Type errors

(source → object file)

│

Assembly

(.o files)

│

Linking ──────────────────────────────────► Undefined symbol

(object + libraries ──► binary)          Missing -l flag

│

Runtime ──────────────────────────────────► ImportError (Python)

(dynamic linking at load time)           ClassNotFoundException (Java)

│                                        Cannot find module (Node)

Execution

│

Program Running ──────────────────────────► Segfault / OOM
```

<sub>Source: linux_troubleshoot</sub>

## 871. containerd: failed to create shim

```text
DESCRIPTION  containerd cannot start the container shim process, preventing container startup.
ROOT CAUSE
CAUSE        The containerd-shim binary cannot be executed due to permission, missing
SOLUTION     binary, or cgroup issues.

             Missing shim binary, incompatible versions between containerd and runc, or
             SELinux denial.

                 • Check containerd logs: journalctl -u containerd
                 • Verify shim binary: which containerd-shim-runc-v2
                 • Check cgroup version compatibility
                 • Reinstall containerd if binary is missing or corrupted

DevOps Shack — Internal Documentation                                             Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors                  2026 Edition

             Section 8: Kernel & Boot Errors (71–80)

Diagram: Linux Boot Sequence & Error Points
      Power On
          │
          ▼
      UEFI/BIOS POST ──────────────────────────────────► Hardware errors
          │
          ▼
      GRUB Bootloader ────────────────────────────────► filesystem/grub errors
          │ (reads /boot/grub/grub.cfg)
          ▼
      Kernel Load (vmlinuz) ──────────────────────────► kernel panic
          │
          ▼
      initramfs ─────────────────────────────────────► device not found
          │ (udev, dracut/mkinitramfs)
          ▼
      Mount root filesystem ──────────────────────────► wrong uuid/fstype
          │
          ▼
      systemd (PID 1) ────────────────────────────────► service failures
          │
          ▼
      Login prompt (getty)
```

<sub>Source: linux_troubleshoot</sub>

## 872. LDAP: Can't contact LDAP server

```text
DESCRIPTION  The LDAP client cannot establish a connection to the configured directory server.
ROOT CAUSE
CAUSE        The TCP connection to the LDAP port (389 or 636) failed or timed out.
SOLUTION
             LDAP server down, wrong URI, firewall blocking, or TLS misconfiguration.

                 • Test: ldapsearch -x -H ldap://<server> -b dc=example,dc=com
                 • Check connectivity: nc -zv <ldap_server> 389
                 • Verify /etc/ldap/ldap.conf or sssd.conf settings
                 • Check TLS certs if using LDAPS
                 • Restart sssd: systemctl restart sssd

DevOps Shack — Internal Documentation                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors            2026 Edition

             Section 5: Systemd & Service Errors (41–50)

Diagram: systemd Service Start Flow

systemctl start <service>

│

▼

┌─────────────────────────────────────────┐

│ 1. Resolve unit file                 │

│ 2. Check dependencies (Requires/After) │◄── Dependency failed?

│ 3. Apply resource limits (cgroup)    │

│ 4. Execute ExecStartPre=             │

│ 5. Execute ExecStart=                │◄── Binary not found?

│ 6. Wait for readiness (Type=notify) │◄── Timeout?

│ 7. Execute ExecStartPost=            │

└──────────────┬──────────────────────────┘

             │

┌────────────┴────────────┐

│ active (running)                     │ or failed → journalctl -u <svc>

└─────────────────────────┘
```

<sub>Source: linux_troubleshoot</sub>

## 873. checksum mismatch during download

```text
DESCRIPTION  The downloaded package file's checksum does not match the expected value
ROOT CAUSE   from the repository metadata.
CAUSE
SOLUTION     The package manager verifies SHA256 checksums against repository metadata; a
             mismatch indicates corruption.

             Network corruption, CDN cache issue, or man-in-the-middle attack.

                 • Re-download: dnf clean packages && dnf install <package>
                 • Try different mirror: dnf --disablerepo=* --enablerepo=<specific> install

                       <package>

                 • Check network for packet corruption
                 • Verify no MITM: compare with official checksum

DevOps Shack — Internal Documentation                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

                Section 7: Docker & Container Errors (61–70)

Diagram: Docker Container Lifecycle

docker run <image>

│

├─► Pull image (if not local) ──────────────────────► Registry

│ (auth check ► layer download ► checksum verify)

│

├─► Create container (overlayfs layers)

│ image layers (read-only) + container layer (read-write)

│

├─► Configure namespaces & cgroups

│ pid / net / mnt / user / uts / ipc

│

├─► OCI runtime (runc) start

│

└─► Container RUNNING

             │      │

   PID exit OOM Kill

             │      │

   exit code exit code 137

   (inspect → docker inspect <id>)
```

<sub>Source: linux_troubleshoot</sub>

## 874. systemd-analyze: Permission denied

```text
DESCRIPTION  systemd-analyze cannot read unit file details due to insufficient permissions.
ROOT CAUSE
             Some systemd-analyze operations require reading protected unit files or kernel
CAUSE        interfaces that are restricted to root.
SOLUTION
             Running as non-root user for a system-level analysis operation.

                 • Run as root: sudo systemd-analyze blame
                 • Or: sudo systemd-analyze critical-chain
                 • For user units, no sudo needed: systemd-analyze --user blame
                 • Install polkit to allow specific unprivileged analyze operations

DevOps Shack — Internal Documentation                                                        Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

                DevOps Shack

Empowering Engineers to Build Better Systems

         For updates, contributions, and feedback:

© 2026 DevOps Shack. All rights reserved.

DevOps Shack — Internal Documentation                           Page
```

<sub>Source: linux_troubleshoot</sub>

## 875. multipath: path failed

```text
DESCRIPTION  Device Mapper Multipath reports that one or more paths to a storage device have
ROOT CAUSE   failed.
CAUSE
SOLUTION     multipathd monitors all paths to a LUN; a path failure triggers failover to surviving
             paths.

             HBA port failure, SAN switch port down, or storage controller path issue.

                 • Check: multipathd show paths

DevOps Shack — Internal Documentation                                                            Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors                             2026 Edition

                               • Check failed path: multipathd show topology
                               • Reinstate: multipathd reinstate path <path>
                               • Fix underlying HBA/SAN issue
                               • Review /etc/multipath.conf for correct failover settings
```

<sub>Source: linux_troubleshoot</sub>

## 876. Too many open files

```text
DESCRIPTION  A process or the system has reached the limit of simultaneously open file
ROOT CAUSE   descriptors.
CAUSE
SOLUTION     The OS enforces limits on open file descriptors per process (ulimit) and system-
             wide. Reaching these limits causes failures.

             File descriptor leak in application code, or limits too low for high-concurrency
             workloads.

                 • Check limits: ulimit -n and cat /proc/sys/fs/file-max
                 • Increase per-process limit: ulimit -n 65536
                 • Set persistently in /etc/security/limits.conf
                 • Increase system limit: sysctl -w fs.file-max=200000
                 • Check leaks with lsof -p <PID> | wc -l

DevOps Shack — Internal Documentation                                                Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps ; linux_troubleshoot</sub>

## 877. Packer: error waiting for SSH

```text
DESCRIPTION  A Packer image build fails because it cannot SSH into the builder instance during
             provisioning.

DevOps Shack — Internal Documentation                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

ROOT CAUSE   Packer starts a VM/cloud instance and waits for SSH to become available to run
CAUSE        provisioners; timeout means SSH never became reachable.
SOLUTION
             Security group/firewall blocking SSH, wrong SSH key, instance boot failure, or
             timeout too short.

                 • Check cloud security group allows SSH from Packer host
                 • Increase ssh_timeout in template
                 • Verify ssh_username matches AMI user
                 • Check cloud instance console for boot errors
                 • Add debug logging: PACKER_LOG=1 packer build
```

<sub>Source: linux_troubleshoot</sub>

## 878. RabbitMQ: Channel closed with error

```text
DESCRIPTION  A RabbitMQ channel is closed by the broker with an error, interrupting message
             flow.

DevOps Shack — Internal Documentation                                                         Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

ROOT CAUSE   RabbitMQ closes channels when protocol violations occur, such as declaring a
CAUSE        queue with wrong parameters or exceeding channel limits.
SOLUTION
             Queue property mismatch (durable/exclusive), channel limit exceeded, or
             resource alarm.

                 • Check RabbitMQ logs: /var/log/rabbitmq/
                 • Verify queue declaration parameters match existing queue
                 • Increase channel limit: channel_max in rabbitmq.conf
                 • Check memory/disk alarms: rabbitmqctl status | grep alarms
```

<sub>Source: linux_troubleshoot</sub>

## 879. rkhunter: Warning: suspicious file found

```text
DESCRIPTION  rkhunter detected a file that matches its database of known rootkits or suspicious
ROOT CAUSE   file properties.

             rkhunter compares file hashes, SUID bits, hidden files, and known rootkit
             signatures against its database.

DevOps Shack — Internal Documentation                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

CAUSE        Rootkit infection, false positive from legitimate software change, or outdated
SOLUTION     rkhunter database.

                 • Review: rkhunter --report-warnings-only
                 • Update database: rkhunter --update
                 • Whitelist false positive in /etc/rkhunter.conf
                 • If true positive: isolate system, restore from known-good backup
                 • Forensic analysis with chkrootkit too
```

<sub>Source: linux_troubleshoot</sub>

## 880. AppArmor: operation not permitted

```text
DESCRIPTION  AppArmor denied an operation because no rule in the active profile allows it.
ROOT CAUSE
             AppArmor profiles define an allow-list; any operation not listed is denied when in
             enforce mode.

DevOps Shack — Internal Documentation                                   Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

CAUSE        Application attempting to access path/syscall not in profile, or profile in wrong
SOLUTION     mode.

                 • Check: dmesg | grep apparmor or /var/log/syslog | grep DENIED
                 • Set to complain mode: aa-complain /etc/apparmor.d/<profile>
                 • Generate additions: aa-logprof
                 • Edit profile: /etc/apparmor.d/<profile>
                 • Reload: apparmor_parser -r /etc/apparmor.d/<profile>
```

<sub>Source: linux_troubleshoot</sub>

## 881. Segmentation fault (SIGSEGV)

```text
DESCRIPTION    A process accessed memory outside its allowed address space and was
ROOT CAUSE     terminated by the kernel.
CAUSE
               The CPU's MMU triggered a protection fault when the process attempted to
               read/write an unmapped or protected page.

               Bug in application code: null pointer dereference, buffer overflow, or use-after-
               free.

DevOps Shack — Internal Documentation                                                             Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

SOLUTION     • Enable core dump: ulimit -c unlimited
             • Analyze with gdb: gdb <binary> core
             • Run under valgrind for memory errors
             • Check for updates or patches to the software
             • Review recent code changes
```

<sub>Source: linux_troubleshoot</sub>

## 882. cmake: Could NOT find package

```text
DESCRIPTION  CMake cannot locate a required dependency package during the configuration
ROOT CAUSE   phase.
CAUSE
SOLUTION     CMake's find_package() searches standard and custom paths; if the package is
             not installed or not in the search path, it fails.

             Package not installed, dev headers missing, or non-standard install prefix.

                 • Install dev package: apt install lib<name>-dev

DevOps Shack — Internal Documentation                                   Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors                         2026 Edition

                               • Set hint: cmake -D<Name>_ROOT=/opt/mylib ..
                               • Install to standard prefix
                               • Check CMakeLists.txt for exact package name required
```

<sub>Source: linux_troubleshoot</sub>

## 883. GPG key verification failed

```text
DESCRIPTION  Package manager refuses to install a package because GPG signature
             verification failed.

DevOps Shack — Internal Documentation                                            Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

ROOT CAUSE   The package's cryptographic signature does not match the signing key in the
             keyring, indicating possible tampering.
CAUSE
SOLUTION     Key not imported, expired key, or package from unofficial source.

                 • Import key: apt-key add <keyfile> or rpm --import <keyfile>
                 • For apt: curl -fsSL <key_url> | gpg --dearmor | tee

                       /etc/apt/keyrings/<name>.gpg

                 • Verify key fingerprint from official source
                 • Check key expiry: apt-key list
```

<sub>Source: linux_troubleshoot</sub>

## 884. Connection timed out (ETIMEDOUT)

```text
DESCRIPTION  A network connection attempt did not receive a response within the timeout
ROOT CAUSE   period.
CAUSE
SOLUTION     TCP SYN packets were sent but no SYN-ACK was received, causing the
             connection to expire after retransmit attempts.

             Firewall silently dropping packets, incorrect routing, host down, or network
             congestion.

                 • Test reachability: ping <host>
                 • Trace route: traceroute <host>
                 • Check firewall rules on both ends
                 • Verify routing table: ip route
                 • Use tcpdump to confirm SYN packets leaving interface

DevOps Shack — Internal Documentation                                                      Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition
```

<sub>Source: linux_troubleshoot</sub>

## 885. Load average too high

```text
DESCRIPTION  System load average significantly exceeds the number of CPU cores, indicating
ROOT CAUSE   saturation.

             Load average counts processes in R (running) and D (uninterruptible sleep) state;
             high values mean queuing.

DevOps Shack — Internal Documentation                                                            Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

CAUSE        CPU-bound workloads, I/O wait from slow storage, or process count explosion.
SOLUTION
                 • Inspect: top or htop
                 • Check I/O wait: iostat -x 1
                 • Identify D-state processes: ps aux | awk "$8 == "D""
                 • Scale horizontally or vertically
                 • Tune I/O scheduler: cat /sys/block/sda/queue/scheduler
```

<sub>Source: linux_troubleshoot</sub>

## 886. Job for service failed because a timeout was exceeded

```text
DevOps Shack — Internal Documentation                                     Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

DESCRIPTION  systemd killed a service start/stop operation because it did not complete within the
ROOT CAUSE   configured timeout.
CAUSE
SOLUTION     systemd sends SIGTERM then SIGKILL if a service does not transition state
             within TimeoutStartSec or TimeoutStopSec.

             Service hung during initialization, slow disk, network dependency, or inadequate
             timeout.

                 • Increase timeout in unit file: TimeoutStartSec=120
                 • Check why service hangs: strace -p <PID>
                 • Review service logs: journalctl -u <service>
                 • Ensure network dependencies are met before start
```

<sub>Source: linux_troubleshoot</sub>

## 887. Resource temporarily unavailable (EAGAIN)

```text
DESCRIPTION  A non-blocking I/O operation or resource acquisition failed because the resource
ROOT CAUSE   is temporarily busy.
CAUSE
SOLUTION     The kernel returned EAGAIN to indicate the caller should retry later, as the
             resource is not immediately available.

             File lock contention, pipe full, or socket buffer full in non-blocking mode.

                 • Implement retry logic with exponential backoff
                 • Check file locks: lsof | grep LOCK
                 • Increase kernel socket buffer: sysctl -w net.core.rmem_max=26214400
                 • Review application's non-blocking I/O handling

DevOps Shack — Internal Documentation                                                     Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition
```

<sub>Source: linux_troubleshoot</sub>

## 888. mdadm: ARRAY failed to assemble

```text
DESCRIPTION  A software RAID array cannot be assembled because required member disks are
ROOT CAUSE   missing or degraded.
CAUSE
SOLUTION     mdadm requires a minimum number of disks to assemble an array; below that, it
             refuses to assemble to avoid data corruption.

             Failed disk, wrong device node, or UUID mismatch in mdadm.conf.

                 • Scan arrays: mdadm --examine --scan

DevOps Shack — Internal Documentation                                          Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

             • Force assemble (degraded): mdadm --assemble --force /dev/md0

                  /dev/sd[bcde]

             • Check array status: cat /proc/mdstat
             • Replace failed disk and add: mdadm /dev/md0 --add /dev/sdX
```

<sub>Source: linux_troubleshoot</sub>

## 889. sqlite: database is locked

```text
DESCRIPTION  An SQLite operation fails because another process has a write lock on the
ROOT CAUSE   database file.
CAUSE
SOLUTION     SQLite uses file-level locking; concurrent writes are serialized, and a writer blocks
             other writers.

             Long-running transaction, application crash leaving lock, or concurrent processes
             using same DB file.

                 • Set busy timeout: PRAGMA busy_timeout = 5000
                 • Check for processes: fuser <db_file>
                 • Remove stale lock: rm <db_file>-journal (only if no writers)
                 • Use WAL mode: PRAGMA journal_mode=WAL for better concurrency

DevOps Shack — Internal Documentation                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition
```

<sub>Source: linux_troubleshoot</sub>

## 890. rpm: failed dependencies

```text
DESCRIPTION  RPM refuses to install a package because required dependencies are not present.
ROOT CAUSE
             RPM's dependency resolver requires all Requires: entries to be satisfied before
CAUSE        installation.
SOLUTION
             Missing dependency, wrong architecture, or repository not enabled.

                 • Use dnf which auto-resolves: dnf install <package>
                 • Enable required repo: dnf config-manager --enable <repo>
                 • Force without deps (risky): rpm --nodeps -i <package>.rpm
                 • Check: rpm -qpR <package>.rpm for requirements

DevOps Shack — Internal Documentation                                                         Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors                   2026 Edition
```

<sub>Source: linux_troubleshoot</sub>

## 891. bash: command not found

```text
DESCRIPTION  The shell cannot find the specified command in any directory listed in PATH.
ROOT CAUSE
             The shell searches each directory in PATH for an executable matching the
CAUSE        command name.
SOLUTION
             Package not installed, PATH not including install directory, or typo.

                 • Check PATH: echo $PATH
                 • Find command: which <command> or type <command>
                 • Install package providing command
                 • Add to PATH: export PATH=$PATH:/new/dir

DevOps Shack — Internal Documentation                                                      Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

             • Check if command needs execution permission: chmod +x /path/to/cmd
```

<sub>Source: linux_troubleshoot</sub>

## 892. iostat: device not found in /proc/diskstats

```text
DESCRIPTION  iostat cannot report statistics for a specified device because it is not in the kernel's
             diskstats.

DevOps Shack — Internal Documentation                                                      Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

ROOT CAUSE   iostat reads /proc/diskstats which lists block devices the kernel knows about;
             unknown names produce no data.
CAUSE
SOLUTION     Wrong device name, device not mounted, or device mapper name not used.

                 • List devices: lsblk or cat /proc/diskstats
                 • Use correct device name (e.g., dm-0 for LVM)
                 • Verify device is accessible: ls /dev/<device>
                 • For dm devices, map to name: dmsetup ls
```

<sub>Source: linux_troubleshoot</sub>

## 893. GRUB: error: unknown filesystem

```text
DESCRIPTION  GRUB fails to read the boot partition and cannot load the kernel.
ROOT CAUSE
             GRUB modules attempt to read the filesystem where /boot resides; an
CAUSE        unrecognized or corrupted filesystem causes failure.

             Filesystem corruption, GRUB modules missing, or wrong root device specified.

DevOps Shack — Internal Documentation                                                      Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

SOLUTION     • Boot GRUB rescue mode
             • Set root: set root=(hd0,1)
             • Load modules: insmod ext2
             • Boot: linux /boot/vmlinuz root=/dev/sda1; initrd /boot/initrd.img; boot
             • After boot: grub-install /dev/sda && update-grub
```

<sub>Source: linux_troubleshoot</sub>

## 894. strace: attach: ptrace(PTRACE_SEIZE): Operation not

```text
permitted

DESCRIPTION  strace cannot attach to a running process to trace its system calls.
ROOT CAUSE
             ptrace requires either root or matching UID AND the process must not have a
             no_ptrace LSM restriction.

DevOps Shack — Internal Documentation                                                       Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

CAUSE        Process owned by different user, Yama ptrace_scope set to 1+, or LSM
SOLUTION     restriction.

                 • Run as root: sudo strace -p <PID>
                 • Reduce Yama scope temporarily: sysctl kernel.yama.ptrace_scope=0
                 • Or use same UID as target process
                 • Check AppArmor/SELinux ptrace restrictions
```

<sub>Source: linux_troubleshoot</sub>

## 895. Filesystem corruption (fsck)

```text
DESCRIPTION  The filesystem has structural inconsistencies detected by fsck or during mount.
ROOT CAUSE   Power loss during writes, kernel bug, or hardware failure left the filesystem in an
             inconsistent state.
CAUSE        Abrupt shutdown without sync, bad blocks, or journaling failure.
SOLUTION
                 • Boot to recovery mode

DevOps Shack — Internal Documentation                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors              2026 Edition

                               • Unmount the partition
                               • Run: fsck -y /dev/sdXN
                               • Review fsck output for repaired issues
                               • Restore from backup if fsck cannot repair
```

<sub>Source: linux_troubleshoot</sub>

## 896. kernel: NMI watchdog: BUG: soft lockup

```text
DESCRIPTION  The NMI watchdog detected a CPU stuck in kernel code for more than 20
ROOT CAUSE   seconds.
CAUSE
SOLUTION     The NMI watchdog fires a hardware interrupt every 20s; if a CPU does not
             respond (held by spinlock or IRQ disabled), a soft lockup BUG is recorded.

             Kernel bug, driver hanging with IRQs disabled, or extreme CPU saturation.

                 • Check dmesg for lockup trace
                 • Identify module from stack trace
                 • Update kernel and affected driver
                 • File upstream kernel bug report with trace

DevOps Shack — Internal Documentation                                                       Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition
```

<sub>Source: linux_troubleshoot</sub>

## 897. Address already in use (EADDRINUSE)

```text
DESCRIPTION  A service cannot bind to a network address/port because another process already
ROOT CAUSE   owns it.

             TCP/UDP socket bind fails if the exact address:port combination is already in use.

DevOps Shack — Internal Documentation                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

CAUSE        Previous instance of service not fully stopped, TIME_WAIT state, or port conflict.
SOLUTION
                 • Find owner: ss -tlnp | grep <port> or lsof -i :<port>
                 • Kill conflicting process
                 • Set SO_REUSEADDR in application
                 • Wait for TIME_WAIT to expire (typically 60s)
                 • Change service port if conflict is persistent
```

<sub>Source: linux_troubleshoot</sub>

## 898. Read-only file system

```text
DESCRIPTION  Attempts to write to the filesystem fail because it has been remounted read-only.
ROOT CAUSE
             The kernel detected filesystem corruption or disk errors and remounted it read-
CAUSE        only to prevent further damage.
SOLUTION
             Disk I/O errors, sudden power loss, or filesystem corruption.

                 • Check dmesg for hardware errors
                 • Run fsck /dev/sdXN after unmounting

DevOps Shack — Internal Documentation                                                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

             • Check /etc/fstab for errors=remount-ro option
             • Replace failing hardware if SMART errors exist: smartctl -a /dev/sdX
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps ; linux_troubleshoot</sub>

## 899. Group does not exist

```text
DESCRIPTION  A command references a group name that is not present in /etc/group.
ROOT CAUSE
             The group database (/etc/group and optionally LDAP/NIS) has no entry matching
             the given group name.

DevOps Shack — Internal Documentation                                                     Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors                   2026 Edition

CAUSE        Typo in group name, group was deleted, or LDAP connectivity issue.
SOLUTION
                 • List groups: getent group | grep <groupname>
                 • Create group: groupadd <groupname>
                 • Check LDAP connectivity if using directory services
                 • Verify nsswitch.conf group lookup order
```

<sub>Source: linux_troubleshoot</sub>

## 900. make: No rule to make target

```text
DevOps Shack — Internal Documentation                                                         Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

DESCRIPTION  GNU make cannot find a rule to build the specified target.
ROOT CAUSE
             make searches the Makefile for a rule matching the target; if absent and no
CAUSE        implicit rule applies, it fails.
SOLUTION
             Typo in target name, missing Makefile, or target not defined.

                 • List available targets: make help or grep "^[a-z]" Makefile
                 • Check spelling of target
                 • Ensure you are in the correct directory with Makefile
                 • Generate Makefile if using autotools: ./configure
```

<sub>Source: linux_troubleshoot</sub>

## 901. ZFS: pool is faulted Page

```text
DevOps Shack — Internal Documentation

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

DESCRIPTION  A ZFS storage pool entered the FAULTED state and is offline.
ROOT CAUSE
             ZFS fault management marks a pool faulted when too many vdevs are unavailable
CAUSE        to maintain the redundancy level.
SOLUTION
             Multiple disk failures exceeding RAID-Z redundancy, or VDEV corruption.

                 • Check: zpool status
                 • Clear errors if hardware replaced: zpool clear <pool>
                 • Replace disk: zpool replace <pool> <old> <new>
                 • Import from cache: zpool import -f <pool>
                 • Restore from backup if pool is unrecoverable
```

<sub>Source: linux_troubleshoot</sub>

## 902. kernel: SCSI error: return code = 0x08000002

```text
DESCRIPTION The kernel SCSI subsystem reports a device error for a storage device command.

DevOps Shack — Internal Documentation                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

ROOT CAUSE   SCSI mid-layer received an error from the HBA or device; 0x08000002 often
             indicates DID_TRANSPORT_DISRUPTED.
CAUSE
SOLUTION     Failing HBA, loose SAS/SATA cable, enclosure issue, or SAN path failure.

                 • Check: dmesg | grep -i scsi
                 • Run storage diagnostics: smartctl -a /dev/sdX
                 • Check SAN/storage array event logs
                 • Reseat cables and HBA
                 • Enable multipath if not already configured
```

<sub>Source: linux_troubleshoot</sub>

## 903. socket: Too many open sockets

```text
DESCRIPTION  A service cannot create a new socket because the per-process or system socket
ROOT CAUSE   limit is reached.
CAUSE
SOLUTION     Sockets consume file descriptors; hitting the fd limit also prevents new socket
             creation.

             Socket leak in application, too many concurrent connections, or fd limit too low.

                 • Check: ss -s for socket summary
                 • Increase fd limit: ulimit -n 65536
                 • Check for socket leaks: lsof -p <PID> | grep socket | wc -l
                 • Fix application to properly close sockets

DevOps Shack — Internal Documentation                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition
```

<sub>Source: linux_troubleshoot</sub>

## 904. sudo: user not in sudoers

```text
DESCRIPTION  A user attempted to run sudo but is not authorized in the sudoers configuration.
ROOT CAUSE
             sudo checks /etc/sudoers and drop-in files; if the user is not listed, the command
CAUSE        is denied and logged.
SOLUTION
             User was not added to sudo group or sudoers file.

                 • Add to sudo group (as root): usermod -aG sudo <username>
                 • Or edit sudoers safely: visudo
                 • Add entry: username ALL=(ALL:ALL) ALL
                 • Log off and back on for group to take effect

DevOps Shack — Internal Documentation                                                     Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition
```

<sub>Source: linux_troubleshoot</sub>

## 905. Kerberos: kinit failed

```text
DESCRIPTION  Kerberos ticket initialization failed, preventing SSO authentication.
ROOT CAUSE
             The KDC rejected the authentication request or the client configuration is
CAUSE        incorrect.
SOLUTION
             Wrong password, clock skew >5 minutes, unreachable KDC, or wrong realm.

                 • Check time sync: timedatectl and chronyc tracking
                 • Verify KDC reachability: nc -zv <kdc_host> 88
                 • Check /etc/krb5.conf realm and KDC settings
                 • Verify username and realm spelling

DevOps Shack — Internal Documentation                                                        Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition
```

<sub>Source: linux_troubleshoot</sub>

## 906. Cannot allocate memory (ENOMEM)

```text
DESCRIPTION    The kernel refused a memory allocation request because available memory is
ROOT CAUSE     exhausted.
CAUSE
SOLUTION       Physical RAM and swap space are both fully committed, leaving no headroom for
               additional allocations.

               Memory leak in application, insufficient swap, or overcommit limits reached.

                   • Check memory: free -h and vmstat -s
                   • Identify top consumers: ps aux --sort=-%mem | head
                   • Kill leaking process: kill -9 <PID>
                   • Add swap: fallocate -l 4G /swapfile && mkswap /swapfile && swapon

                         /swapfile

                   • Tune vm.overcommit_memory in /etc/sysctl.conf
```

<sub>Source: linux_troubleshoot</sub>

## 907. SELinux: avc: denied

```text
DESCRIPTION  SELinux blocked an operation because the security policy did not permit it.
ROOT CAUSE
CAUSE        SELinux's mandatory access control evaluated the source context, target context,
SOLUTION     and object class against the policy and returned a denial.

             Incorrect file context, new application not covered by policy, or policy not updated
             after change.

                 • Check: ausearch -m AVC -ts recent
                 • Generate policy module: audit2allow -M mypol < /var/log/audit/audit.log
                 • Load module: semodule -i mypol.pp
                 • Fix file context: chcon -t <correct_type> /path/to/file
                 • Or restore: restorecon -Rv /path/
```

<sub>Source: linux_troubleshoot</sub>

## 908. Network interface not found

```text
DESCRIPTION  A network management command references an interface name that does not
             exist.
ROOT CAUSE
CAUSE        The kernel's network subsystem has no registered interface with the given name.
SOLUTION
             Interface renamed by udev, driver not loaded, or VM NIC not attached.

                 • List interfaces: ip link show
                 • Check driver: lspci | grep Ethernet then modprobe <driver>
                 • Check udev naming rules in /etc/udev/rules.d/
                 • For VMs, verify NIC attached in hypervisor

DevOps Shack — Internal Documentation                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition
```

<sub>Source: linux_troubleshoot</sub>

## 909. Service: ExecStart not found

```text
DESCRIPTION  systemd cannot start a service because the specified executable does not exist.
ROOT CAUSE
CAUSE        The ExecStart= path in the unit file does not resolve to an existing executable.
SOLUTION
             Software not installed, wrong path in unit file, or binary removed.

                 • Check path: which <binary> or ls -la <path>
                 • Install missing package
                 • Correct ExecStart= path in unit file

DevOps Shack — Internal Documentation                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors                   2026 Edition
                               • Run systemctl daemon-reload after editing unit
```

<sub>Source: linux_troubleshoot</sub>

## 910. inode: No space left

```text
DESCRIPTION  The filesystem has run out of inodes even though disk space may remain.
ROOT CAUSE
             Each file consumes one inode; millions of tiny files can exhaust the inode table
CAUSE        before disk bytes are consumed.
SOLUTION
             Mail spools, session files, or cache directories accumulating millions of small files.

                 • Check with df -i to see inode usage
                 • Find directories with many files: find /tmp -maxdepth 1 -type d | xargs -I{}

                       sh -c "echo {} $(ls {} | wc -l)"

                 • Clean mail queues, tmp dirs, or cache stores
                 • Consider reformatting with more inodes if persistent
```

<sub>Source: linux_troubleshoot</sub>

## 911. OCI runtime: permission denied

```text
DESCRIPTION  Docker or containerd cannot start a container due to a permission error in the OCI
ROOT CAUSE   runtime.
CAUSE
SOLUTION     The container runtime (runc) encounters a permission denial when setting up
             namespaces, cgroups, or filesystem mounts.

             SELinux/AppArmor policy, wrong user namespace configuration, or missing kernel
             capabilities.

                 • Check: docker logs <container>
                 • Inspect SELinux: ausearch -m AVC | tail
                 • Add SELinux label: docker run --security-opt label=disable
                 • Check if user namespaces are enabled: sysctl

                       user.max_user_namespaces
```

<sub>Source: linux_troubleshoot</sub>

## 912. EFI: boot entry not found

```text
DESCRIPTION  The UEFI firmware cannot find the configured boot entry and falls back to
ROOT CAUSE   removable media or fails.
CAUSE
SOLUTION     UEFI boot entries stored in NVRAM reference EFI applications on the ESP
             partition; missing/corrupt entries cause boot failure.

             Boot entry deleted, NVRAM reset, ESP corruption, or bootloader removed.

                 • Boot from USB recovery
                 • List entries: efibootmgr -v
                 • Reinstall bootloader: grub-install --target=x86_64-efi
                 • Create entry: efibootmgr --create --disk /dev/sda --part 1 --label Linux --

                       loader /EFI/ubuntu/grubx64.efi
```

<sub>Source: linux_troubleshoot</sub>

## 913. nftables: Error: no such file or directory

```text
DevOps Shack — Internal Documentation                                            Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

DESCRIPTION  nftables ruleset loading fails because a referenced file (for sets or include) does
             not exist.
ROOT CAUSE
CAUSE        nft processes include directives; missing files cause a parse/load error.
SOLUTION
             Ruleset file deleted, wrong path in nft config, or first-run without baseline file.

                 • Check nft file paths: nft -c -f /etc/nftables.conf
                 • Create missing file with appropriate content
                 • List current ruleset: nft list ruleset
```

<sub>Source: linux_troubleshoot</sub>

## 914. Permission denied

```text
DESCRIPTION  A user or process attempted to access a file or directory without the required
ROOT CAUSE   permissions.
CAUSE
SOLUTION     UNIX permission model denied the action because the process UID/GID does not
             match the required permissions.

             Incorrect file permissions, wrong ownership, or SELinux/AppArmor policy denial.

                 • Check permissions: ls -la <file>
                 • Fix ownership: chown user:group <file>
                 • Fix permissions: chmod 644 <file> or chmod 755 <dir>
                 • Check SELinux denials: audit2why < /var/log/audit/audit.log
                 • Use sudo if elevated privileges are needed
```

<sub>Source: linux_troubleshoot</sub>

## 915. gdb: No symbol table loaded

```text
DESCRIPTION  gdb cannot display function names or variable information because the binary
ROOT CAUSE   lacks debug symbols.
CAUSE
SOLUTION     Debug symbols (DWARF data) map binary addresses to source code; stripped
             binaries have no symbol table.

             Binary compiled without -g flag, or strip run after compilation.

                 • Recompile with debug symbols: gcc -g -O0 -o binary source.c
                 • Or install debug package: apt install <package>-dbg
                 • Use debuginfod: export

                       DEBUGINFOD_URLS=https://debuginfod.elfutils.org/

                 • Load symbols manually: symbol-file /path/to/symbols
```

<sub>Source: linux_troubleshoot</sub>

## 916. Zombie process

```text
DESCRIPTION  A dead process remains in the process table because its parent has not yet called
ROOT CAUSE   wait() to collect its exit status.
CAUSE
SOLUTION     The kernel retains process table entries for dead processes until the parent reads
             the exit status.

             Bug in parent process not handling SIGCHLD, or parent is also stuck.

                 • Identify zombies: ps aux | grep Z
                 • Find parent: ps -o ppid= -p <zombie_pid>
                 • Send SIGCHLD to parent: kill -CHLD <parent_pid>
                 • Kill parent if it does not handle children properly
                 • Fix application to call wait() on child exit
```

<sub>Source: devops interview; linux/linux commands; linux_troubleshoot</sub>

## 917. BGP: hold timer expired

```text
DESCRIPTION  A BGP session went down because the hold timer expired without receiving a
ROOT CAUSE   KEEPALIVE or UPDATE.
CAUSE
SOLUTION     BGP peers exchange KEEPALIVE messages; if none arrive within the hold time,
             the session is torn down.

             Network outage, high CPU on router, authentication mismatch, or firewall blocking
             BGP port 179.

                 • Check BGP session: vtysh -c "show bgp summary"
                 • Verify TCP 179 connectivity between peers
                 • Check authentication (MD5 password) match
                 • Review router CPU: top in router shell
                 • Tune keepalive/hold timers
```

<sub>Source: linux_troubleshoot</sub>

## 918. iSCSI: connection closed

```text
DESCRIPTION  An iSCSI initiator lost its connection to the target, causing storage I/O to fail.
ROOT CAUSE
             The TCP connection between the initiator and target was interrupted; iSCSI
CAUSE        session recovery depends on timers and configuration.
SOLUTION
             Network outage, target service restart, firewall change, or iSCSI target crash.

                 • Restart iSCSI initiator: systemctl restart iscsid
                 • Reconnect session: iscsiadm -m session --rescan
                 • Check network path to iSCSI target
                 • Review /var/log/messages for iSCSI errors
                 • Tune recovery timers in iscsid.conf
```

<sub>Source: linux_troubleshoot</sub>

## 919. Connection refused (ECONNREFUSED)

```text
DESCRIPTION  A TCP connection attempt was rejected by the remote host because no service is
ROOT CAUSE   listening on the specified port.
CAUSE
SOLUTION     The remote kernel sent a TCP RST because the destination port has no socket in
             LISTEN state.

             Service not started, wrong port, firewall RST rule, or service crashed.

                 • Check service status: systemctl status <service>
                 • Verify listening ports: ss -tlnp | grep <port>
                 • Check firewall: iptables -L or ufw status
                 • Start service: systemctl start <service>
                 • Verify correct host/port in client config
```

<sub>Source: linux_troubleshoot</sub>

## 920. valgrind: Mismatched free/delete/delete[]

```text
DESCRIPTION  Valgrind reports a memory error where memory was allocated with one allocator
ROOT CAUSE   but freed with another.
CAUSE
SOLUTION     Valgrind's memcheck tracks allocations and their type; freeing with a mismatched
             function is undefined behavior.

             Using free() on new[] allocated memory, or delete on malloc() allocated memory.

                 • Match allocation and deallocation: malloc/free, new/delete, new[]/delete[]
                 • Review code for mixed C/C++ allocation styles
                 • Run valgrind with --leak-check=full for full report
                 • Fix all mismatches to prevent heap corruption
```

<sub>Source: linux_troubleshoot</sub>

## 921. LUKS: Failed to open the device

```text
DESCRIPTION  A LUKS-encrypted device cannot be unlocked and opened.
ROOT CAUSE
             cryptsetup verify the passphrase/keyfile against the LUKS header; failure indicates
CAUSE        wrong key or corrupted header.
SOLUTION
             Wrong passphrase, corrupted LUKS header, keyfile missing, or slot erased.

                 • Try all passphrases: cryptsetup open /dev/sdX cryptname
                 • Check slots: cryptsetup luksDump /dev/sdX
                 • Restore header from backup: cryptsetup luksHeaderRestore
                 • Ensure keyfile is present and correct: cryptsetup --key-file=/path/to/key

                       open
```

<sub>Source: linux_troubleshoot</sub>

## 922. ext4: journal commit I/O error

```text
DESCRIPTION  The ext4 filesystem's journal cannot commit a transaction due to an I/O error.
ROOT CAUSE
             ext4 uses a journal (journal area on disk) for crash consistency; I/O errors writing
CAUSE        to the journal cause filesystem to enter read-only or error state.
SOLUTION
             Failing disk, bad sectors in journal area, or storage timeout.

                 • Check dmesg: dmesg | grep -i ext4
                 • Check disk health: smartctl -a /dev/sdX
                 • Force fsck: fsck -f /dev/sdXN
                 • Disable journaling temporarily (test only): tune2fs -O ^has_journal

                       /dev/sdXN
```

<sub>Source: linux_troubleshoot</sub>

## 923. Account is locked

```text
DESCRIPTION  Login attempts fail because the account has been administratively locked or auto-
ROOT CAUSE   locked after failed attempts.
CAUSE
SOLUTION     PAM pam_tally2/pam_faillock increments failure counters and locks accounts after
             threshold is exceeded.

             Too many failed login attempts, or administrator manually locked the account.

                 • Unlock with pam_tally2: pam_tally2 --reset --user <username>
                 • Or pam_faillock: faillock --reset --user <username>
                 • Or usermod: usermod -U <username>
                 • Review /var/log/auth.log for source of failures
```

<sub>Source: linux_troubleshoot</sub>

## 924. SSH: Too many authentication failures

```text
DESCRIPTION  SSH client disconnects after trying too many keys, triggering the server's
ROOT CAUSE   MaxAuthTries limit.
CAUSE
SOLUTION     sshd counts each authentication method attempt; exceeding MaxAuthTries
             causes disconnection.

             SSH agent has too many keys loaded, or client retries with multiple methods
             before password.

                 • Specify key: ssh -i ~/.ssh/specific_key user@host
                 • Limit agent keys: ssh-add -D then add only needed key
                 • Use IdentitiesOnly yes in ~/.ssh/config
                 • Increase MaxAuthTries in sshd_config (temporary)
```

<sub>Source: linux_troubleshoot</sub>

## 925. modprobe: Module not found

```text
DESCRIPTION  The kernel module loader cannot find the specified module in the module search
ROOT CAUSE   paths.
CAUSE
SOLUTION     modprobe searches /lib/modules/$(uname -r)/ for the module; if absent, it fails.

             Module not installed for current kernel, misspelled module name, or kernel
             upgrade without matching modules.

                 • Verify kernel version: uname -r
                 • Check module: find /lib/modules/$(uname -r) -name "*<module>*"
                 • Install kernel modules: apt install linux-modules-extra-$(uname -r)
                 • Run: depmod -a to rebuild module dependency db
```

<sub>Source: linux_troubleshoot</sub>

## 926. dracut: Cannot find device (root)

```text
DESCRIPTION  The dracut-based initramfs cannot locate the root block device during boot.
ROOT CAUSE
CAUSE        dracut's udev rules and device discovery cannot find the expected root device by
SOLUTION     UUID, label, or path.

             UUID changed after disk replacement, missing storage driver, or corrupted udev
             rules.

                 • Boot to dracut emergency shell
                 • Manually mount root: mount /dev/sda1 /sysroot
                 • Check /etc/fstab for correct UUID
                 • Rebuild initramfs: dracut --force /boot/initramfs-$(uname -r).img $(uname -

                       r)
```

<sub>Source: linux_troubleshoot</sub>

## 927. GPG: No public key

```text
DESCRIPTION  A GPG decryption or verification operation fails because the required public key is
ROOT CAUSE   not in the keyring.
CAUSE
SOLUTION     GPG looks up the key ID specified in the encrypted/signed data; if absent from the
             keyring, it cannot proceed.

             Key not imported, wrong keyring, or key server unreachable.

                 • Import from keyserver: gpg --keyserver keys.openpgp.org --recv-keys

                       <keyid>

                 • Import from file: gpg --import public.key
                 • List keyring: gpg --list-keys
                 • Verify key fingerprint after import
```

<sub>Source: linux_troubleshoot</sub>

## 928. PAM: system error

```text
DESCRIPTION  A PAM module encountered an unexpected system-level error during
ROOT CAUSE   authentication.
CAUSE
SOLUTION     A PAM module failed due to missing library, misconfiguration, or system call
             failure.

             Corrupted PAM config, missing PAM module file, or broken library dependencies.

                 • Review /etc/pam.d/ for syntax errors
                 • Check module exists: ls /lib/security/pam_*.so
                 • Run: pamtester <service> <user> authenticate
                 • Review /var/log/auth.log for specific error
                 • Reinstall pam package if module is missing
```

<sub>Source: linux_troubleshoot</sub>

## 929. su: must be run from a terminal

```text
DESCRIPTION  The su command was invoked without a controlling terminal, which PAM requires
ROOT CAUSE   for interactive authentication.
CAUSE
SOLUTION     PAM's pam_securetty module or tty check requires a proper TTY for the su
             authentication flow.

             Running su inside scripts, cron jobs, or non-interactive shells without TTY
             allocation.

                 • Use sudo -i instead of su
                 • Allocate PTY in SSH: ssh -t user@host su -
                 • Use PAM configuration that allows non-TTY su
                 • Configure passwordless sudo for the specific command needed
```

<sub>Source: linux_troubleshoot</sub>

## 930. CPU soft lockup detected

```text
DESCRIPTION  The kernel watchdog detected that a CPU has been spinning in kernel code for
ROOT CAUSE   more than 20 seconds.
CAUSE
SOLUTION     A kernel thread or interrupt handler held a lock or spun in a tight loop, starving
             other work on that CPU.

             Kernel bug, driver issue, or misconfigured interrupt affinity.

                 • Review: dmesg | grep "soft lockup"
                 • Update kernel to latest stable version
                 • Check for known driver bugs
                 • Reboot to clear (data may be at risk)
                 • File bug with kernel version and lockup trace
```

<sub>Source: linux_troubleshoot</sub>

## 931. SSH: Host key verification failed

```text
DESCRIPTION  The SSH client refuses to connect because the server's host key does not match
ROOT CAUSE   the stored known_hosts entry.
CAUSE
SOLUTION     SSH clients store server fingerprints; a changed fingerprint could indicate a man-
             in-the-middle attack.

             Server OS reinstalled (new host key), server IP reused, or actual MITM attack.

                 • Verify change is expected (server rebuild)
                 • Remove old entry: ssh-keygen -R <hostname>
                 • Or: sed -i "/<hostname>/d" ~/.ssh/known_hosts
                 • Reconnect and verify new fingerprint out-of-band
```

<sub>Source: linux_troubleshoot</sub>

## 932. fail2ban: Already banned

```text
DESCRIPTION  fail2ban logs show an IP is already in the ban list but the ban command is
ROOT CAUSE   attempted again.
CAUSE
SOLUTION     fail2ban tracks banned IPs in its database; log parsing may trigger a second ban
             attempt if already present.

             High log event rate causing duplicate matches, or database inconsistency.

                 • Check ban status: fail2ban-client status <jail>
                 • Check DB: fail2ban-client get <jail> banip
                 • Unban if needed: fail2ban-client set <jail> unbanip <ip>
                 • Review filter regex to prevent duplicate matches
```

<sub>Source: linux_troubleshoot</sub>

## 933. OOM Killer: process killed

```text
DESCRIPTION  The Out-Of-Memory killer terminated a process to reclaim memory and prevent
ROOT CAUSE   system panic.
CAUSE
SOLUTION     The kernel OOM killer activates when memory is critically low and selects a
             process to kill based on OOM score.

             Memory overcommit, no swap, or a runaway memory-consuming process.

                 • Review: dmesg | grep -i "oom"
                 • Identify which process was killed and why
                 • Protect critical services: echo -17 > /proc/<PID>/oom_adj
                 • Add more RAM or swap
                 • Fix memory leaks in application
```

<sub>Source: linux_troubleshoot</sub>

## 934. SSH: Connection reset by peer

```text
DESCRIPTION  An established SSH connection was unexpectedly terminated by the remote side.
ROOT CAUSE
             The TCP connection was closed with RST rather than FIN, indicating an abrupt
CAUSE        termination.
SOLUTION
             SSH server crash, firewall idle timeout, network interruption, or fail2ban blocking.

                 • Check sshd status: systemctl status sshd
                 • Review /var/log/auth.log for errors
                 • Set ClientAliveInterval in sshd_config
                 • Check fail2ban: fail2ban-client status sshd
                 • Verify firewall idle timeout settings
```

<sub>Source: linux_troubleshoot</sub>

## 935. gcc: undefined reference to symbol

```text
DESCRIPTION  The linker cannot resolve a symbol referenced in the object files during
ROOT CAUSE   compilation.
CAUSE
SOLUTION     The linker searches specified libraries for symbols; if a library providing the symbol
             is not linked, the reference remains unresolved.

             Missing -l flag, wrong library order, or library not installed.

                 • Add missing library: gcc ... -lpthread -lm
                 • Check library order (dependencies after dependents)
                 • Find library: ldconfig -p | grep libname
                 • Install dev package: apt install libname-dev
```

<sub>Source: linux_troubleshoot</sub>

## 936. Broken pipe (EPIPE)

```text
DESCRIPTION  A write to a pipe or socket failed because the reading end has been closed.
ROOT CAUSE
CAUSE        The kernel delivers SIGPIPE (or returns EPIPE) when a process writes to a pipe
SOLUTION     with no readers.

             Pipeline commands where a downstream process exits before upstream finishes
             writing.

                 • Ignore SIGPIPE in long-running services: signal(SIGPIPE, SIG_IGN)
                 • Check that downstream pipeline commands are running
                 • Handle EPIPE return code gracefully in code
                 • Review log for which process exited early
```

<sub>Source: linux_troubleshoot</sub>

## 937. Authentication failure

```text
DESCRIPTION  A login attempt failed because the provided credentials do not match stored
ROOT CAUSE   records.
CAUSE
SOLUTION     PAM compared the provided password hash against /etc/shadow and found no
             match, denying access.

             Wrong password, account locked, expired password, or PAM misconfiguration.

                 • Reset password: passwd <username>
                 • Check account status: chage -l <username>
                 • Unlock account: usermod -U <username>
                 • Review PAM config: /etc/pam.d/sshd
                 • Check /var/log/auth.log for details
```

<sub>Source: linux_troubleshoot</sub>

## 938. apt: Unable to lock the administration directory

```text
DESCRIPTION  The apt/dpkg lock file is held by another process, preventing concurrent package
ROOT CAUSE   operations.
CAUSE
SOLUTION     dpkg uses /var/lib/dpkg/lock-frontend to prevent concurrent modifications to the
             package database.

             Another apt/dpkg process running (including unattended-upgrades), or stale lock.

                 • Check for running process: ps aux | grep -E "apt|dpkg"
                 • Wait for completion, or kill if stale
                 • Remove stale lock (only if no apt running): rm /var/lib/dpkg/lock*
                 • Run: dpkg --configure -a
```

<sub>Source: linux_troubleshoot</sub>

## 939. sar: Cannot open /var/log/sa/saXX

```text
DESCRIPTION  The sar command cannot find historical data for the requested day.
ROOT CAUSE
             sar reads from daily sa files written by the sadc collector; if collection was not
CAUSE        running or data rotated, files are absent.
SOLUTION
             sysstat service not running, data not collected on that day, or rotation deleted files.

                 • Enable collection: systemctl enable --now sysstat
                 • Check service: systemctl status sysstat
                 • View available files: ls /var/log/sa/
                 • Adjust HISTORY setting in /etc/sysstat/sysstat
```

<sub>Source: linux_troubleshoot</sub>

## 940. java: ClassNotFoundException

```text
DESCRIPTION  Java cannot find the specified class at runtime, causing the JVM to throw an
ROOT CAUSE   exception.
CAUSE
SOLUTION     The Java ClassLoader searches the classpath; if the class's JAR or directory is
             absent, loading fails.

             JAR not in classpath, wrong package name, or conflicting class versions.

                 • Set classpath: java -cp /path/to/jar:. MainClass
                 • Or use: export CLASSPATH=/path/to/jar:$CLASSPATH
                 • Check dependency in build tool (Maven/Gradle)
                 • Verify class name spelling including package
```

<sub>Source: linux_troubleshoot</sub>

## 941. systemd: Unit failed to start

```text
DESCRIPTION  A systemd service unit entered the failed state and could not start.
ROOT CAUSE
CAUSE        The service's main process exited with a non-zero code or could not be executed.
SOLUTION
             Missing executable, configuration error, dependency not met, or resource limit hit.

                 • Check status: systemctl status <service>
                 • View logs: journalctl -u <service> -n 50
                 • Test config: <binary> --configtest
                 • Check dependencies: systemctl list-dependencies <service>
                 • Run ExecStart manually to see errors
```

<sub>Source: linux_troubleshoot</sub>

## 942. Disk quota exceeded

```text
DESCRIPTION  A user or group has reached their assigned disk quota and cannot write more
ROOT CAUSE   data.
CAUSE
SOLUTION     The quota subsystem tracks disk usage per user/group and enforces hard limits
             set by the administrator.

             User data growth exceeding configured quota limits.

                 • Check quota: quota -vs <username>
                 • View all quotas: repquota -a
                 • Increase quota: edquota -u <username>
                 • Help user clean up: ncdu <home_dir>
                 • Disable quota temporarily if urgent: quotaoff /partition
```

<sub>Source: linux_troubleshoot</sub>

## 943. NFS: stale file handle

```text
DESCRIPTION  An operation on an NFS-mounted file returns a stale file handle error.
ROOT CAUSE
CAUSE        The file handle stored by the NFS client refers to an inode that no longer exists on
SOLUTION     the server (deleted or server reboot).

             Server rebooted, export changed, or file deleted on server while client held it
             open.

                 • Unmount and remount NFS share
                 • Remount: umount -f /mnt/nfs && mount /mnt/nfs
                 • Check NFS server: showmount -e <server>
                 • Use soft,intr mount options for better recovery
```

<sub>Source: linux_troubleshoot</sub>

## 944. node: Cannot find module

```text
DESCRIPTION  Node.js cannot resolve and load the specified module during require/import.
ROOT CAUSE
             Node's module resolution algorithm searches node_modules directories up the
CAUSE        directory tree; missing modules cause failure.
SOLUTION
             npm/yarn install not run, node_modules deleted, or wrong module name.

                 • Install dependencies: npm install or yarn
                 • Check node_modules: ls node_modules/<module>
                 • Reinstall: rm -rf node_modules && npm install
                 • Verify module name in package.json dependencies
```

<sub>Source: linux_troubleshoot</sub>

## 945. Kernel panic: not syncing

```text
DESCRIPTION  The kernel encountered an unrecoverable error and halted the system.
ROOT CAUSE
             A kernel panic occurs when the kernel cannot continue safely. It dumps state and
CAUSE        stops.
SOLUTION
             Corrupted kernel, missing initramfs, hardware failure, or critical driver bug.

                 • Boot from rescue disk
                 • Check boot logs for panic message
                 • Reinstall kernel: dnf reinstall kernel
                 • Rebuild initramfs: dracut --force or update-initramfs -u
                 • Check hardware for failures: memtest86+
```

<sub>Source: linux_troubleshoot</sub>

## 946. LVM: Couldn't find device with uuid

```text
DESCRIPTION  LVM cannot find a Physical Volume by its stored UUID, preventing Volume Group
ROOT CAUSE   activation.
CAUSE
SOLUTION     LVM scans configured devices for PV labels; if the device is missing or renamed,
             the VG cannot be fully assembled.

             Disk removed, device renamed after udev rule change, or disk failure.

                 • Scan for PVs: pvs and pvdisplay
                 • Check device availability: lsblk
                 • Update device path in LVM config if renamed
                 • Remove missing PV (data loss): vgreduce --removemissing <vg>
```

<sub>Source: linux_troubleshoot</sub>

## 947. Input/output error

```text
DESCRIPTION  A low-level I/O error occurred when reading from or writing to a device.
ROOT CAUSE
CAUSE        The storage hardware reported an error, causing the kernel to fail the I/O request.
SOLUTION
             Failing disk, bad sectors, faulty cables, or RAID degradation.

                 • Check SMART data: smartctl -H /dev/sdX
                 • Review kernel errors: dmesg | grep -i "error\|ata\|sda"
                 • Run badblocks: badblocks -sv /dev/sdX (read-only)
                 • Replace drive if errors persist
                 • Check cable connections and controller
```

<sub>Source: linux_troubleshoot</sub>

## 948. systemd: Dependency failed

```text
DESCRIPTION  A service failed to start because one of its required dependencies could not start.
ROOT CAUSE
             systemd's dependency graph propagates failures; if a Requires= unit fails,
CAUSE        dependents are also failed.
SOLUTION
             A dependent service (database, network, mount) failed to start.

                 • Check: systemctl list-dependencies --failed <service>
                 • Fix the failing dependency first
                 • Use After= instead of Requires= for optional deps
                 • Check journalctl -u <dependency> for root cause
```

<sub>Source: linux_troubleshoot</sub>

## 949. ACPI: Warning: Unsupported BusWidth

```text
DESCRIPTION  The kernel ACPI subsystem logs warnings about unsupported bus width in ACPI
ROOT CAUSE   tables.
CAUSE
SOLUTION     The ACPI firmware tables define hardware resources; inconsistencies trigger
             kernel warnings.

             BIOS/UEFI firmware bug, or running newer kernel on hardware with outdated
             firmware.

                 • Update BIOS/UEFI firmware
                 • Add kernel parameter to suppress: acpi=off (test only)
                 • Check if upstream kernel has fix for your hardware
                 • File bug with firmware vendor
```

<sub>Source: linux_troubleshoot</sub>

## 950. auditd: backlog limit exceeded

```text
DESCRIPTION  The kernel audit subsystem dropped audit events because the backlog queue
ROOT CAUSE   overflowed.
CAUSE
SOLUTION     auditd has a configurable backlog limit; if the kernel generates events faster than
             auditd reads them, overflow occurs.

             Very high syscall rate, audit rules too broad, or auditd disk I/O slow.

                 • Increase backlog: auditctl -b 8192
                 • Set in /etc/audit/auditd.conf: tcp_listen_queue=100
                 • Narrow audit rules to reduce event volume
                 • Speed up audit log storage
```

<sub>Source: linux_troubleshoot</sub>

## 951. Reached target shutdown but service still running

```text
DESCRIPTION  During shutdown, one or more services did not stop cleanly within the timeout.
ROOT CAUSE
             systemd sends SIGTERM during shutdown and waits DefaultTimeoutStopSec;
CAUSE        unresponsive services get SIGKILL.
SOLUTION
             Service not handling SIGTERM, deadlock, or waiting on I/O.

                 • Identify stuck service: journalctl -b -1 | grep "Stopping\|Timeout"
                 • Fix SIGTERM handling in application
                 • Reduce TimeoutStopSec in unit file
                 • Pre-stop hook to gracefully drain connections
```

<sub>Source: linux_troubleshoot</sub>

## 952. cgroup: Resource limit exceeded

```text
DESCRIPTION  A process in a cgroup was killed or throttled because it exceeded the cgroup
ROOT CAUSE   resource limit.
CAUSE
SOLUTION     cgroup v1/v2 enforces memory, CPU, and I/O limits; violations result in OOM kill
             or throttling.

             MemoryMax or MemoryLimit in systemd unit too restrictive for workload.

                 • Check limit: systemctl show <service> | grep Memory
                 • Adjust in unit file: MemoryMax=2G
                 • Override without editing unit: systemctl edit <service>
                 • Monitor: systemd-cgtop
```

<sub>Source: linux_troubleshoot</sub>

## 953. journald: No space left for journal

```text
DESCRIPTION  systemd-journald cannot write new log entries because the journal disk quota is
             reached.
ROOT CAUSE
CAUSE        journald enforces SystemMaxUse and SystemKeepFree limits on journal storage.
SOLUTION
             Excessive logging, long retention, or misconfigured journal size limits.

                 • Check journal size: journalctl --disk-usage
                 • Vacuum by time: journalctl --vacuum-time=7d
                 • Vacuum by size: journalctl --vacuum-size=1G
                 • Adjust /etc/systemd/journald.conf: SystemMaxUse=500M
```

<sub>Source: linux_troubleshoot</sub>

## 954. perf: Permission denied (kernel.perf_event_paranoid)

```text
DESCRIPTION  The perf profiling tool is denied access to kernel performance counters.
ROOT CAUSE
             The kernel parameter perf_event_paranoid controls access to perf events; high
CAUSE        values restrict non-root profiling.
SOLUTION
             Default paranoid setting restricts perf to root only.

                 • Temporarily allow: sysctl -w kernel.perf_event_paranoid=1
                 • Set permanently in /etc/sysctl.conf
                 • Or run as root: sudo perf stat <command>
                 • Use -1 to allow full access (security tradeoff)
```

<sub>Source: linux_troubleshoot</sub>

## 955. Failed to enable unit: File exists

```text
DESCRIPTION  systemctl enable failed because the symlink target already exists.
ROOT CAUSE
             An existing file or symlink at the expected symlink path conflicts with the enable
CAUSE        operation.
SOLUTION
             Leftover symlink from previous install, or unit enabled through alternate method.

                 • Check: ls -la /etc/systemd/system/multi-user.target.wants/ | grep <unit>
                 • Remove stale symlink manually
                 • Use systemctl --force enable <unit>
                 • Run systemctl daemon-reload after fixing
```

<sub>Source: linux_troubleshoot</sub>

## 956. yum/dnf: No package available

```text
DESCRIPTION  The package manager cannot find the requested package in any enabled
ROOT CAUSE   repository.
CAUSE
SOLUTION     No repository in the enabled set has metadata for the requested package name.

             Typo in package name, package in disabled repo, or EPEL/third-party repo
             needed.

                 • Search: dnf search <keyword>
                 • Enable EPEL: dnf install epel-release
                 • Check all repos: dnf repolist all
                 • Add third-party repo if needed
                 • Verify package name and arch
```

<sub>Source: linux_troubleshoot</sub>

## 957. Process not found (no such process)

```text
DESCRIPTION  An attempt to signal or interact with a PID that does not exist in the process table.
ROOT CAUSE
CAUSE        The target process has already exited, was never started, or the PID was
SOLUTION     recycled.

             Race condition, script using stale PID file, or process crashed before signal was
             sent.

                 • Verify process: ps aux | grep <name>
                 • Check PID files for staleness
                 • Use process name instead: pkill -f <name>
                 • Implement proper PID file management in scripts
```

<sub>Source: linux_troubleshoot</sub>

## 958. Failed to mount tmpfs

```text
DESCRIPTION  A tmpfs (RAM-backed) filesystem could not be mounted, preventing /tmp or
ROOT CAUSE   similar from initializing.
CAUSE
SOLUTION     The kernel could not allocate the requested size from available memory for the
             tmpfs mount.

             Insufficient free memory, or size= option exceeds available RAM+swap.

                 • Check available memory: free -h
                 • Reduce tmpfs size: mount -o remount,size=512M /tmp
                 • Add swap if memory is insufficient
                 • Review /etc/fstab tmpfs size options
```

<sub>Source: linux_troubleshoot</sub>

## 959. XFS: metadata I/O error

```text
DESCRIPTION  XFS logged a metadata I/O error, indicating it cannot read or write filesystem
ROOT CAUSE   structures.
CAUSE
SOLUTION     XFS encountered a read or write error on a metadata block, which can lead to
             filesystem shutdown.

             Failing disk, storage controller error, or bad block.

                 • Check dmesg for underlying I/O errors
                 • Run SMART check: smartctl -a /dev/sdX
                 • Repair (unmounted): xfs_repair /dev/sdXN
                 • Mount with nobarrier as temp workaround on good hardware
```

<sub>Source: linux_troubleshoot</sub>

## 960. File not found (ENOENT)

```text
DESCRIPTION  A process attempted to access a file or directory that does not exist at the given
             path.
ROOT CAUSE
CAUSE        The VFS layer could not resolve the path to an existing inode in the filesystem.
SOLUTION
             Wrong path, deleted file, unmounted filesystem, or broken symlink.

                 • Verify path: ls -la <path>
                 • Check symlinks: readlink -f <path>
                 • Ensure filesystem is mounted: mount | grep <mount_point>
                 • Check if file was deleted while in use: lsof | grep deleted
```

<sub>Source: linux_troubleshoot</sub>

## 961. dpkg: dependency problems prevent configuration

```text
DESCRIPTION  A Debian package cannot be configured because its dependencies are not
ROOT CAUSE   satisfied.
CAUSE
SOLUTION     dpkg's post-installation configuration scripts require dependencies to be fully
             installed first.

             Interrupted install, manually removed dependency, or version conflict.

                 • Fix with apt: apt-get -f install
                 • Check broken packages: dpkg --audit
                 • Force configure: dpkg --configure -a
                 • Reinstall problematic package: apt reinstall <package>
```

<sub>Source: linux_troubleshoot</sub>

## 962. ruby: Gem not found

```text
DESCRIPTION  A Ruby gem required by the application is not installed or not available in the load
ROOT CAUSE   path.
CAUSE
SOLUTION     Bundler and Ruby's require mechanism search GEM_PATH for the gem; absence
             causes LoadError.

             gem not installed, wrong Ruby version, or bundle install not run.

                 • Install gem: gem install <gemname>
                 • With Bundler: bundle install
                 • Check Ruby version: ruby -v and rbenv/rvm status
                 • Use bundle exec <command> to use correct gem set
```

<sub>Source: linux_troubleshoot</sub>

## 963. initramfs: Unable to find a medium containing a live

```text
file system

DESCRIPTION  The initramfs cannot find and mount the root filesystem during early boot.
ROOT CAUSE
             The initial ramdisk cannot resolve the root= parameter to an accessible block
CAUSE        device.
SOLUTION
             Wrong root= in GRUB, UUID mismatch, missing storage driver in initramfs.

                 • Verify UUID: blkid | grep <root_partition>
                 • Compare with /etc/fstab UUID
                 • Update /etc/default/grub with correct root
                 • Rebuild initramfs with correct modules
```

<sub>Source: linux_troubleshoot</sub>

## 964. Repository metadata outdated

```text
DESCRIPTION  Package manager reports that cached repository metadata is stale or corrupt.
ROOT CAUSE
             The local metadata cache does not match what the repository server has, causing
CAUSE        inconsistency.
SOLUTION
             Network failure during metadata sync, or repository was updated since last sync.

                 • Update cache: apt update or dnf makecache
                 • Clean cache first: dnf clean all && dnf makecache
                 • Check repo URLs in /etc/yum.repos.d/ or /etc/apt/sources.list
```

<sub>Source: linux_troubleshoot</sub>

## 965. Killed (signal 9)

```text
DESCRIPTION  A process received SIGKILL and was immediately terminated without cleanup.
ROOT CAUSE
             SIGKILL cannot be caught or ignored; it directly instructs the kernel to destroy the
CAUSE        process.
SOLUTION
             OOM killer, manual kill -9, or watchdog timeout.

                 • Determine why kill -9 was needed vs graceful kill -15
                 • Check OOM events in dmesg
                 • Investigate why graceful shutdown failed
                 • Ensure application handles SIGTERM properly
```

<sub>Source: linux_troubleshoot</sub>

## 966. User does not exist

```text
DESCRIPTION  A command references a username that has no entry in the user database.
ROOT CAUSE
             The user database (/etc/passwd or directory service) returns no result for the
CAUSE        given username.
SOLUTION
             User not created, typo, deleted account, or LDAP unreachable.

                 • Check: id <username> or getent passwd <username>
                 • Create user: useradd -m <username>
                 • Check LDAP/SSSD connectivity
                 • Verify /etc/nsswitch.conf passwd entry
```

<sub>Source: linux_troubleshoot</sub>

## 967. tc: Cannot find device

```text
DESCRIPTION  The tc (traffic control) command cannot find the specified network interface.
ROOT CAUSE
             tc operates on kernel network interfaces by name; the specified interface does not
CAUSE        exist.
SOLUTION
             Interface down, renamed, or not yet created (virtual interface).

                 • List interfaces: ip link show
                 • Check interface state: ip link show <iface>
                 • Ensure virtual interface is created first (for tunnels/veth)
```

<sub>Source: linux_troubleshoot</sub>

## 968. snap: snap is already installed

```text
DESCRIPTION  A snap installation fails because the snap is already present in the system.
ROOT CAUSE
CAUSE        snapd tracks installed snaps and rejects duplicate installs.
SOLUTION
             Attempting to install an already installed snap without using refresh.

                 • Update instead: snap refresh <snapname>
                 • Check installed: snap list
                 • Remove first if needed: snap remove <snapname>
```

<sub>Source: linux_troubleshoot</sub>

## 969. Linux & Bash

```text
The commands that run underneath everything else

df -h                                  BASIC
free -m
top / htop                            Check disk space usage across all mounted filesystems
ps aux | grep <name>                  View memory usage in megabytes
tail -f /var/log/syslog               Real-time view of running processes and resource usage
                                      Find a running process by name
                                      Live-tail a log file as new lines are written

journalctl -u <service> -f            INTERMEDIATE
systemctl restart <service>
du -sh * | sort -rh | head -10             Follow live logs for a systemd-managed service
ss -tulnp                                  Restart a service and check its status
lsof -i :8080                              Find the largest directories eating disk space
                                           List listening ports and the process that owns each one
                                           Find which process is bound to a specific port

strace -p <pid>                       EXPERT
tcpdump -i eth0 port 443 -w cap.pcap
iostat -xz 1                          Trace live syscalls of a running process to debug a hang
dmesg -T | tail -50                   Capture network traffic on the wire for later analysis
nsenter --target <pid> -n -u -i -p    Diagnose disk I/O bottlenecks in real time
                                      Check kernel-level errors, e.g. OOM killer activity
                                      Enter a container's namespaces directly when docker exec fails

Muhammad Tayyab · DevOps                                                                              Page 2

REAL-TIME DEVOPS COMMANDS                                                   PRODUCTION REFERENCE
```

<sub>Source: real time devops commands</sub>

