Run this bash script in Ubuntu terminal from Windows 10. It will download the latest source, and install ADMB from source.

```
#!/bin/bash

cd ~
git clone https://github.com/admb-project/admb
cd admb

# Add semicolons to the end of all lines in all sedflex files,
# and then remove ^M's which were added by the adding of semicolons step
sed -i '/[^;] *$/s/$/;/' src/df1b2-separable/sedflex
sed -i 's/\r//' src/df1b2-separable/sedflex

sed -i '/[^;] *$/s/$/;/' src/nh99/sedflex
sed -i 's/\r//' src/nh99/sedflex

sed -i '/[^;] *$/s/$/;/' tests/xml/sedflex
sed -i 's/\r//' tests/xml/sedflex

# Remove ^M's from admb, adcomp, and adlink script
sed -i 's/\r//' scripts/admb/adcomp
sed -i 's/\r//' scripts/admb/adlink
sed -i 's/\r//' scripts/admb/admb

make -j 8

# This link is required for the examples to build
ln -s build/admb/bin/admb admb || true

# Contrib libraries need to be renamed, use symbolic links instead
cwd=$(pwd)
cd build/admb/lib

ln -s libadmb-x86_64-linux-g++9.a libadmb.a || true
ln -s libadmbo-x86_64-linux-g++9.a libadmbo.a || true

ln -s libadmb-contrib-x86_64-linux-g++9.a libadmb-contrib.a || true
ln -s libadmb-contribo-x86_64-linux-g++9.a libadmb-contribo.a || true

cd $cwd
```