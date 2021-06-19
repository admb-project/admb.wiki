** Tested on Jun 19, 2021 on commit f5bbd3f4**

You can compile from source on Ubuntu WSL2 with modifications. If there are any errors during the `make`, run `make clean` before trying to run `make` again.

1. In the terminal , in your home directory `~`, clone the source:
```
git clone https://github.com/admb-project/admb
```
2. Add the following to your `~/.bashrc` file:
```
export ADMB_HOME=~/admb/build/admb
export PATH=$ADMB_HOME/bin:$PATH
```

3. The `sedflex` files need semicolons at the end of all their lines. Open all three of them and make the edits.
```
~/admb/src/df1b2-separable/sedflex
~/admb/src/nh99/sedflex
~/admb/tests/xml/sedflex
```

4. The `admb`, `adlink`, and `adcomp` files have Windows line endings which need to be removed. There are several ways to do this, here is how in Emacs. They are located in `~/admb/scripts/admb`
```
  a. Open each file in Emacs
  b. Press Ctrl-x RET r
  c. Type in the file encoding you want to view the file in: utf-8-unix
  d. If there are ^M at the end of the lines, you need to replace them:
  e. Press Alt-x replace-string Ctrl-q Ctrl-m RET
  f. Once all ^M are replaced, save the file and close
  g. Make sure you did all three files
```

5. Navigate to `~/admb` and run `make -j 8`. It will fail near the end due to the contrib library file not being found

6. Create a symbolic link for the `contrib` library. Navigate to `~/admb/build/admb/lib`
```
ln -s libadmb-contrib-x86_64-linux-g++9.a libadmb-contrib.a
```

7. Run `make -j 8` again and it should succeed

