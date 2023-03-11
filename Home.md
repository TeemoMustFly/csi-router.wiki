## ubuntu 16  
install cmd:  
```bash
# default path: ~/Documents/
sudo apt install gawk libncurses5 libncurses5-dev make gcc g++ build-essential gcc-multilib g++-multilib git 

sudo apt-get install git python sed wget cvs subversion git-core coreutils unzip texi2html \
texinfo docbook-utils gawk python-pysqlite2 diffstat help2man make gcc g++ build-essential g++ \
chrpath flex libncurses5 libncurses5-dev zlib1g-dev pkg-config gettext libxml-simple-perl guile-1.8 cmake libssl-dev  \
xsltproc fastjar mercurial pngcrush imagemagick tcl binutils bzip2 perl grep diffutils zlib1g zlib1g-dbg \
zlib1g-dev zlibc zlib-gst ccache distcc gcc-multilib g++-multilib bin86 libtool

git clone git@github.com:xieyaxiongfly/Atheros-CSI-Tool.git

cd Atheros_CSI_tool_OpenWRT_src
./scripts/feeds update -a
./scripts/feeds install -a

make menuconfig
```
