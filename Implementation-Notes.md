### Script shebang and interpreter handling

Consider a script file `hello.sh`:

```sh
#!/bin/sh
echo 'Hello world!'
```

Running `sh ./hello.sh` will lead to a `execve("/bin/sh")` syscall, while running it as `./hello.sh` will lead to a `execve("./hello.sh")` syscall.  However, in both cases, the executable image that is activated in the process is actually the Bourne shell interpreter:

```
90199 ttys004    0:00.00 /bin/sh ./script.sh
```

| xnumon |
|:---|
| For consistency, xnumon always shows the actually loaded Mach-O executable as `image` object in image exec events, subject image and ancestry, in this case the interpreter `/bin/sh`.  For script executions, where the kernel gets to see the script in the syscall and loads the interpreter from the shebang, xnumon will additionally show the script file as `script` object in image exec events, subject image and ancestry. |

### Reparenting (ppid at exec != pid at fork)

Consider `ppid.c`:

```c
int main() {
    printf("parent pid at fork: %i\n", getpid());
    if (fork() == 0) {
        sleep(1);
        printf("child ppid at exec: %i\n", getppid());
        execl("/bin/sh", "sh", "-c", "# malicious script", 0);
    }
}
```

Running this will reveal that the parent's pid at fork is not the same as the child's ppid at exec:

```sh
% ./ppid
parent pid at fork: 12345
child ppid at exec: 1
```

The reason for this is reparenting.  The parent exits before the child calls exec, therefore the child is reparented by the kernel to pid 1, which is launchd.

| xnumon |
|:---|
| In order to provide accurate executable image relationship information, xnumon therefore tracks `fork(2)` and `exec(2)` syscalls and only resorts to using the ppid for processes whose exec was missed or happened before xnumon started.  Process information acquired from the live system is marked in image exec events with a `"reconstructed": true` field. |
