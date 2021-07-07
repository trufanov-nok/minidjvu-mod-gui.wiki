#Linux

```
cd /tmp
sudo apt-get install qtbase5-dev
git clone https://github.com/trufanov-nok/minidjvu-mod-gui.git
cd minidjvu-mod-gui
mkdir build
cd build
qmake ..
make
sudo make install
```