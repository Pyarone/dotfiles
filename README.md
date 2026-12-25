Personal install script including dotfiles for cachyos.

Paste into konsole and hopefully everything will be set up by the end
```bash
bash -c 'bash <(curl -sL https://raw.githubusercontent.com/Pyarone/dotfiles/main/install.sh)'
```

Includes convenient script files in home directory for pushing and pulling.

Example of pushing from a bash shell:
```bash
#!/bin/bash
dotpush "example commit message"
```
This is using a couple different custom things in the .bashrc file.
