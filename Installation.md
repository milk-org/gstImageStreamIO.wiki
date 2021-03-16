# Installation

## gstreamer v1.18 part

for centos

```bash
dnf install libtheora-devel libvorbis-devel wavpack-devel speex-devel libjpeg-devel libdv-devel cairo-devel opencv opencv-devel nasm
```

for ubuntu

```bash
# gstreamer
sudo apt-get install automake unzip python3-pip
sudo apt-get install cmake git autoconf autopoint
sudo apt-get install  gtk-doc-tools glib-2.0
sudo apt-get install bison flex libglib2.0-dev
sudo apt-get install libunwind-dev libdw-dev libgtk-3-dev
sudo apt-get install libx11-dev xorg-dev libglu1-mesa-dev freeglut3-dev libglew1.5 libglew1.5-dev libglu1-mesa libglu1-mesa-dev libgl1-mesa-glx libgl1-mesa-dev libtool libreadline-dev

# gst-plugins-base
# theora
sudo apt-get install libtheora-bin libtheora-dev libtheora-doc
# vorbis
sudo apt-get install libvorbis-dev
# cdparanoia
sudo apt-get install libcdparanoia-dev alsa-base alsa-tools libasound2-dev libopus-dev libvisual-0.4-dev libpango1.0-dev

# gst-plugins-good
sudo apt-get install libwavpack-dev libspeex-dev qt libjack-sdk libjpeg-dev libdv-dev libsoup2.4-dev qtdeclarative5-dev libcairo-dev

# gst-plugins-bad
sudo apt-get install x265 x264
```

```bash
pip install meson # pip install --upgrade meson if meson<0.54)

git clone https://gitlab.freedesktop.org/gstreamer/gst-build.git
cd gst-build/

meson --prefix /opt/gstreamer -Dpython=disabled build 
git apply ../gstcvclahe.patch

cd build/; ninja
sudo ninja install
```

## janus part

https://github.com/meetecho/janus-gateway#dependencies

for centos

```bash
dnf install libmicrohttpd-devel jansson-devel \
   openssl-devel libsrtp-devel sofia-sip-devel glib2-devel \
   opus-devel libogg-devel libcurl-devel pkgconfig gengetopt \
   libconfig-devel libtool autoconf automake
```

for ubuntu

```bash
aptitude install libmicrohttpd-dev libjansson-dev \
	libssl-dev libsrtp-dev libsofia-sip-ua-dev libglib2.0-dev \
	libopus-dev libogg-dev libcurl4-openssl-dev liblua5.3-dev \
	libconfig-dev pkg-config gengetopt libtool automake
```

## gstImageSteamIO

```bash
git clone -b develop https://github.com/milk-org/gstImageStreamIO.git

export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/opt/gstreamer/lib64/pkgconfig/
export PATH=$PATH:/opt/gstreamer/bin

cd gstImageStreamIO
mkdir build ; cd build; cmake ..; make

sudo cp libgstimageStreamIO.so /opt/gstreamer/lib64/gstreamer-1.0/ # for centos 
sudo cp libgstimageStreamIO.so /opt/gstreamer/lib/x86_64-linux-gnu/gstreamer-1.0/ # for ubuntu
```

## gst pipeline

VP8 encoder:

```bash
gst-launch-1.0 imageStreamIOsrc shm-name=... ! videoconvert ! cvclahe clip-limit=2000 tiles-x=8 tiles-y=8 ! videoflip method=horizontal-flip ! videoconvert ! clockoverlay font-desc="Sans 12" ! videoscale method=1 ! video/x-raw,width=400,height=400 ! videoconvert  ! vp8enc threads=4 min-quantizer=4 max-quantizer=32 ! rtpvp8pay ! udpsink host=127.0.0.1 port=5004
```

## configure and launch janus

in `/opt/janus/etc/janus/janus.plugin.streaming.jcfg` add the stream definition

```jason
rtp-5004: {
	type = "rtp"
	id = 1
	description = "SH raw pixels"
	metadata = "You can use this metadata section to put any info you want!"
	audio = false
	video = true
	videoport = 5004
	videopt = 100
	videortpmap = "VP8/90000"
	secret = "adminpwd"
}
```

now, you could start janus : `/opt/janus/bin/janus` and open the `/var/www/html/demos/streamingtest.html` sample then "it should work"
