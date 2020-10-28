# Installation

## gstreamer v1.18 part

```bash
pip install meson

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
