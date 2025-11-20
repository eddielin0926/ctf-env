# CTF Environment

**Compile i386 executable**
```sh
gcc -m32 -g vuln.c -o vuln
```

**Pwntools template**
```sh
pwn template vuln > exploit.py
```

**Add some settings**
```python
# Set up pwntools for the terminal
context.terminal = ['tmux', 'splitw', '-h']

gdbscript = '''
set sysroot /
tbreak main
continue
'''.format(**locals())
```

**GDB**
```sh
tmux
./exploit.py GDB
```

**Checks**
```sh
show architecture
info proc mappings
info files
info registes
```

