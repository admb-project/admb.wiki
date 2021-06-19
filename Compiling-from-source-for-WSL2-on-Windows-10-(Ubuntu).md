You can compile from source on Ubuntu WSL2 with modifications.

1. In the terminal , in your home directory (~), clone the source:
```
git clone https://github.com/admb-project/admb
```
2. Add the following to your `~/.bashrc` file:
```
export ADMB_HOME=~/admb/build/admb
export PATH=$ADMB_HOME/bin:$PATH
```

3. The admb, adlink, and adcomp files have Windows line endings which need to be removed. There are several ways to do this, here is how in Emacs. They are located in `~/admb/scripts/admb`
```
  a. Open each file in Emacs
  b. Press Ctrl-x RET r
  c. Type in the file encoding you want to view the file in: utf-8-unix
  d. If there are ^M at the end of the lines, you need to replace them:
  e. Press Alt-x replace-string Ctrl-q Ctrl-m RET
  f. Once all ^M are replaced, save the file and close
  g. Make sure you did all three files
```


