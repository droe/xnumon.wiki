### Shebang handling

Consider a script file with the shebang magic bytes `#!`:

```sh
#!/bin/sh
echo 'Hello world!'
```

Running `sh ./hello.sh` will lead to a `execve("/bin/sh")` syscall, while running it as `./hello.sh` will lead to a `execve("./hello.sh")` syscall.  However, in both cases, the executable image that is activated in the process is actually the Bourne shell interpreter:

```
90199 ttys004    0:00.00 /bin/sh ./script.sh
```

For consistency, xnumon always shows the actually loaded Mach-O executable as `image` object in image exec events, subject image and ancestry.  In this case the interpreter `/bin/sh`.  For script executions, where the kernel gets to see the script in the syscall and loads the interpreter from the shebang, xnumon will additionally show the script file as `script` object in image exec events, subject image and ancestry.