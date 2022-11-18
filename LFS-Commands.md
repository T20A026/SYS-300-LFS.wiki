## Commands:
-   VMWare Workstation 16

-   Linux Mint 21 Cinnamon

-   6 Cores

-   16Gb RAM

-   1 30GB Disk (HOST)

-   1 20GB Disk(Target)

-   /etc/fstab for Automount

-   IF Drive is sda not sdb reboot

-   Make sure to define superblocks

-   mkfs.ext2 /dev/sdb2 -L LFSBOOT

-   mkfs.ext4 /dev/sdb3 -L LFSROOT

-   mkfs.ext4 /dev/sdb4 -L LFSHOME

-   mkswap /dev/sdb5

* * * * *

Make the build and set config

mkdir -v build

cd build

../configure --prefix=$LFS/tools

             --with-sysroot=$LFS

             --target=$LFS_TGT

             --disable-nls

             --enable-gprofng=no

             --disable-werror

make

make install

* * * * *

Extract Dependencies

tar -xf ../mpfr-4.1.0.tar.xz

mv -v mpfr-4.1.0 mpfr

tar -xf ../gmp-6.2.1.tar.xz

mv -v gmp-6.2.1 gmp

tar -xf ../mpc-1.2.1.tar.gz

mv -v mpc-1.2.1 mpc

* * * * *

Setting default directory to lib

-   case $(uname -m) in

-   x86_64)

-   sed -e '/m64=/s/lib64/lib/'

-   -i.orig gcc/config/i386/t-linux64

-   ;;

-   esac

* * * * *

Prep GCC

../configure

    --target=$LFS_TGT

    --prefix=$LFS/tools

    --with-glibc-version=2.36

    --with-sysroot=$LFS

    --with-newlib

    --without-headers

    --disable-nls

    --disable-shared

    --disable-multilib

    --disable-decimal-float

    --disable-threads

    --disable-libatomic

    --disable-libgomp

    --disable-libquadmath

    --disable-libssp

    --disable-libvtv

    --disable-libstdcxx

    --enable-languages=c,c++

* * * * *

Make and install GCC

make

make install

cd ..

cat gcc/limitx.h gcc/glimits.h gcc/limity.h >

  `dirname $($LFS_TGT-gcc -print-libgcc-file-name)`/install-tools/include/limits.h

* * * * *

Compiling and setting up supporting libraries

make mrproper

make headers

find usr/include -type f ! -name '*.h' -delete

cp -rv usr/include $LFS/usr

* * * * *

Configuring and compiling Glibc

case $(uname -m) in

    i?86)   ln -sfv ld-linux.so.2 $LFS/lib/ld-lsb.so.3

    ;;

    x86_64) ln -sfv ../lib/ld-linux-x86-64.so.2 $LFS/lib64

            ln -sfv ../lib/ld-linux-x86-64.so.2 $LFS/lib64/ld-lsb-x86-64.so.3

    ;;

esac

patch -Np1 -i ../glibc-2.36-fhs-1.patch

mkdir -v build

cd       build

echo "rootsbindir=/usr/sbin" > configparms

../configure

      --prefix=/usr

      --host=$LFS_TGT

      --build=$(../scripts/config.guess)

      --enable-kernel=3.2

      --with-headers=$LFS/usr/include

      libc_cv_slibdir=/usr/lib

make

make DESTDIR=$LFS install

sed '/RTLDLIST=/s@/usr@@g' -i $LFS/usr/bin/ldd

$LFS/tools/libexec/gcc/$LFS_TGT/12.2.0/install-tools/mkheaders

* * * * *

Libstdc++

mkdir -v build

cd       build

../libstdc++-v3/configure

    --host=$LFS_TGT

    --build=$(../config.guess)

    --prefix=/usr

    --disable-multilib

    --disable-nls

    --disable-libstdcxx-pch

    --with-gxx-include-dir=/tools/$LFS_TGT/include/c++/12.2.0

make

make DESTDIR=$LFS install

rm -v $LFS/usr/lib/lib{stdc++,stdc++fs,supc++}.la

* * * * *

M4 Installation

./configure --prefix=/usr

            --host=$LFS_TGT

            --build=$(build-aux/config.guess)

Make

make DESTDIR=$LFS install

* * * * *

Ncurses

sed -i s/mawk// configure

mkdir build

pushd build

../configure

make -C include

make -C progs tic

popd

./configure --prefix=/usr

            --host=$LFS_TGT

            --build=$(./config.guess)

            --mandir=/usr/share/man

            --with-manpage-format=normal

            --with-shared

            --without-normal

            --with-cxx-shared

            --without-debug

            --without-ada

            --disable-stripping

            --enable-widec

Make

make DESTDIR=$LFS TIC_PATH=$(pwd)/build/progs/tic install

echo "INPUT(-lncursesw)" > $LFS/usr/lib/libncurses.so

* * * * *

Bash install

./configure --prefix=/usr

            --build=$(support/config.guess)

            --host=$LFS_TGT

            --without-bash-malloc

Make

make DESTDIR=$LFS install

* * * * *

Core Utils install

./configure --prefix=/usr

            --host=$LFS_TGT

            --build=$(build-aux/config.guess)

            --enable-install-program=hostname

            --enable-no-install-program=kill,uptime

Make

make DESTDIR=$LFS install

mv -v $LFS/usr/bin/chroot              $LFS/usr/sbin

mkdir -pv $LFS/usr/share/man/man8

mv -v $LFS/usr/share/man/man1/chroot.1 $LFS/usr/share/man/man8/chroot.8

sed -i 's/"1"/"8"/'                    $LFS/usr/share/man/man8/chroot.8

* * * * *

Diff Utils, Install

./configure --prefix=/usr --host=$LFS_TGT

Make

make DESTDIR=$LFS install

* * * * *

File

mkdir build

pushd build

  ../configure --disable-bzlib

               --disable-libseccomp

               --disable-xzlib

               --disable-zlib

  make

popd

./configure --prefix=/usr --host=$LFS_TGT --build=$(./config.guess)

make FILE_COMPILE=$(pwd)/build/src/file

make DESTDIR=$LFS install

rm -v $LFS/usr/lib/libmagic.la

* * * * *

Findutils

./configure --prefix=/usr

            --localstatedir=/var/lib/locate

            --host=$LFS_TGT

            --build=$(build-aux/config.guess)

make

make DESTDIR=$LFS install

* * * * *

Gawk

sed -i 's/extras//' Makefile.in

./configure --prefix=/usr

            --host=$LFS_TGT

            --build=$(build-aux/config.guess)

Make

make DESTDIR=$LFS install

* * * * *

Grep

./configure --prefix=/usr

            --host=$LFS_TGT

Make

make DESTDIR=$LFS install

* * * * *

Gzip

./configure --prefix=/usr --host=$LFS_TGT

Make

make DESTDIR=$LFS install

* * * * *

Make

./configure --prefix=/usr

            --without-guile

            --host=$LFS_TGT

            --build=$(build-aux/config.guess)

Make

make DESTDIR=$LFS install

* * * * *

Patch 2.7.6

./configure --prefix=/usr

            --host=$LFS_TGT

            --build=$(build-aux/config.guess)

Make

make DESTDIR=$LFS install

* * * * *

Sed

./configure --prefix=/usr

            --host=$LFS_TGT

Make

make DESTDIR=$LFS install

* * * * *

Tar

./configure --prefix=/usr

            --host=$LFS_TGT

            --build=$(build-aux/config.guess)

Make\
make DESTDIR=$LFS install

* * * * *

Xz

./configure --prefix=/usr

            --host=$LFS_TGT

            --build=$(build-aux/config.guess)

            --disable-static

            --docdir=/usr/share/doc/xz-5.2.6

Make

make DESTDIR=$LFS install

rm -v $LFS/usr/lib/liblzma.la

* * * * *

Binutils

mkdir -v build

cd       build

../configure

    --prefix=/usr

    --build=$(../config.guess)

    --host=$LFS_TGT

    --disable-nls

    --enable-shared

    --enable-gprofng=no

    --disable-werror

    --enable-64-bit-bfd

Make

make DESTDIR=$LFS install

rm -v $LFS/usr/lib/lib{bfd,ctf,ctf-nobfd,opcodes}.{a,la}

* * * * *

GCC

tar -xf ../mpfr-4.1.0.tar.xz

mv -v mpfr-4.1.0 mpfr

tar -xf ../gmp-6.2.1.tar.xz

mv -v gmp-6.2.1 gmp

tar -xf ../mpc-1.2.1.tar.gz

mv -v mpc-1.2.1 mpc

case $(uname -m) in

  x86_64)

    sed -e '/m64=/s/lib64/lib/' -i.orig gcc/config/i386/t-linux64

  ;;

esac

sed '/thread_header =/s/@.*@/gthr-posix.h/'

    -i libgcc/Makefile.in libstdc++-v3/include/Makefile.in

mkdir -v build

cd       build

../configure

    --build=$(../config.guess)

    --host=$LFS_TGT

    --target=$LFS_TGT

    LDFLAGS_FOR_TARGET=-L$PWD/$LFS_TGT/libgcc

    --prefix=/usr

    --with-build-sysroot=$LFS

    --enable-initfini-array

    --disable-nls

    --disable-multilib

    --disable-decimal-float

    --disable-libatomic

    --disable-libgomp

    --disable-libquadmath

    --disable-libssp

    --disable-libvtv

    --enable-languages=c,c++

Make

make DESTDIR=$LFS install

ln -sv gcc $LFS/usr/bin/cc

* * * * *

Prepping Kernel

mkdir -pv $LFS/{dev,proc,sys,run}

mount -v --bind /dev $LFS/dev

mount -v --bind /dev/pts $LFS/dev/pts

mount -vt proc proc $LFS/proc

mount -vt sysfs sysfs $LFS/sys

mount -vt tmpfs tmpfs $LFS/run

if [ -h $LFS/dev/shm ]; then

  mkdir -pv $LFS/$(readlink $LFS/dev/shm)

Fi

* * * * *

Entering chroot

chroot "$LFS" /usr/bin/env -i

 HOME=/root

 TERM="$TERM"

 PS1='(lfs chroot) \u:\w\$ '

 PATH=/usr/bin:/usr/sbin

 /bin/bash --login

* * * * *

Creating Directories

mkdir -pv /etc/{opt,sysconfig}

mkdir -pv /lib/firmware

mkdir -pv /media/{floppy,cdrom}

mkdir -pv /usr/{,local/}{include,src}

mkdir -pv /usr/local/{bin,lib,sbin}

mkdir -pv /usr/{,local/}share/{color,dict,doc,info,locale,man}

mkdir -pv /usr/{,local/}share/{misc,terminfo,zoneinfo}

mkdir -pv /usr/{,local/}share/man/man{1..8}

mkdir -pv /var/{cache,local,log,mail,opt,spool}

mkdir -pv /var/lib/{color,misc,locate}

ln -sfv /run /var/run

ln -sfv /run/lock /var/lock

install -dv -m 0750 /root

install -dv -m 1777 /tmp /var/tmp

* * * * *

Symlinks

ln -sv /proc/self/mounts /etc/mtab

cat > /etc/hosts << EOF

127.0.0.1  localhost $(hostname)

::1  localhost

EOF

cat > /etc/passwd << "EOF"

root:x:0:0:root:/root:/bin/bash

bin:x:1:1:bin:/dev/null:/usr/bin/false

daemon:x:6:6:Daemon User:/dev/null:/usr/bin/false

messagebus:x:18:18:D-Bus Message Daemon User:/run/dbus:/usr/bin/false

uuidd:x:80:80:UUID Generation Daemon User:/dev/null:/usr/bin/false

nobody:x:65534:65534:Unprivileged User:/dev/null:/usr/bin/false

EOF

cat > /etc/group << "EOF"

root:x:0:

bin:x:1:daemon

sys:x:2:

kmem:x:3:

tape:x:4:

tty:x:5:

daemon:x:6:

floppy:x:7:

disk:x:8:

lp:x:9:

dialout:x:10:

audio:x:11:

video:x:12:

utmp:x:13:

usb:x:14:

cdrom:x:15:

adm:x:16:

messagebus:x:18:

input:x:24:

mail:x:34:

kvm:x:61:

uuidd:x:80:

wheel:x:97:

users:x:999:

nogroup:x:65534:

EOF

echo "tester:x:101:101::/home/tester:/bin/bash" >> /etc/passwd

echo "tester:x:101:" >> /etc/group

install -o tester -d /home/tester

exec /usr/bin/bash --login

touch /var/log/{btmp,lastlog,faillog,wtmp}

chgrp -v utmp /var/log/lastlog

chmod -v 664  /var/log/lastlog

chmod -v 600  /var/log/btmp

* * * * *

Configuring Gettext (from chroot)

Cd sources

Tar -xf gettext

./configure --disable-shared

make

cp -v gettext-tools/src/{msgfmt,msgmerge,xgettext} /usr/bin

* * * * *

Bison 3.8.2

./configure --prefix=/usr

            --docdir=/usr/share/doc/bison-3.8.2

Make

Make install

* * * * *

Perl

sh Configure -des

             -Dprefix=/usr

             -Dvendorprefix=/usr

             -Dprivlib=/usr/lib/perl5/5.36/core_perl

             -Darchlib=/usr/lib/perl5/5.36/core_perl

             -Dsitelib=/usr/lib/perl5/5.36/site_perl

             -Dsitearch=/usr/lib/perl5/5.36/site_perl

             -Dvendorlib=/usr/lib/perl5/5.36/vendor_perl

             -Dvendorarch=/usr/lib/perl5/5.36/vendor_perl

Make

Make install

* * * * *

Python

./configure --prefix=/usr

            --enable-shared

            --without-ensurepip

Make

Make install

* * * * *

Textinfo

./configure --prefix=/usr

Make

Make install

* * * * *

Util-linux

mkdir -pv /var/lib/hwclock

./configure ADJTIME_PATH=/var/lib/hwclock/adjtime

            --libdir=/usr/lib

            --docdir=/usr/share/doc/util-linux-2.38.1

            --disable-chfn-chsh

            --disable-login

            --disable-nologin

            --disable-su

            --disable-setpriv

            --disable-runuser

            --disable-pylibmount

            --disable-static

            --without-python

            runstatedir=/run

Make

Make install

* * * * *

Clean Up

rm -rf /usr/share/{info,man,doc}/*

find /usr/{lib,libexec} -name \*.la -delete

rm -rf /tools

