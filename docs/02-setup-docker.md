# 02 — Setup Docker + ROS 2 (SITL)

[« Daftar Isi](../README.md) · [01 Jaringan](01-jaringan-docker.md) · [03 Penggunaan](03-penggunaan.md) · [04 Troubleshooting](04-troubleshooting.md) · [05 Health Check](05-healthcheck.md) · [06 Flight Controller](06-flight-controller.md) · [07 Gazebo with SITL](07-gazebo-with-sitl.md)

Panduan instalasi ArduPilot DDS dengan Docker: gabungan dokumentasi resmi ArduPilot, tutorial EEEManchester, dan pengalaman sesi (host CachyOS). Urutan langkah di bawah sudah disusun agar masalah yang dulu muncul belakangan tidak terjadi sejak awal.

**Sumber utama:**
1. **Dokumentasi Resmi ArduPilot:**
   - [Install ROS 2](https://ardupilot.org/dev/docs/ros2-install.html): instalasi Ubuntu dan Docker
   - [ROS 2 with SITL](https://ardupilot.org/dev/docs/ros2-sitl.html): menjalankan SITL dan ROS 2 CLI
   - [ROS 2 Interfaces](https://ardupilot.org/dev/docs/ros2-interfaces.html): daftar topik dan service
2. **Tutorial EEEManchester (Drone Build Tutorial):**
   - [EEEManchester / drone_build_tutorial (2_docker_ardupilot_ros2.md)](https://github.com/EEEManchester/drone_build_tutorial/blob/main/2_docker_ardupilot_ros2.md): panduan praktis integrasi ArduPilot SITL + ROS 2 Humble di lingkungan Docker, solusi error build SITL, dan konfigurasi DDS.
3. **Hasil Troubleshooting Sesi Ini (Host CachyOS, Wi-Fi TTL=1, Perizinan Root Docker, All-in-One Build):**
   - Mengatasi kendala koneksi bridge Docker di CachyOS/Wi-Fi dengan TTL mangle.
   - Menggabungkan clone `micro_ros_agent` dan `ardupilot` di awal sebelum tahap build sehingga seluruh workspace ROS 2 dapat di-build sekaligus tanpa ada paket yang tertinggal.
   - Menghindari kegagalan skrip Ubuntu prereqs yang menolak dieksekusi oleh user root di Docker.

Dokumen terkait: [01 Jaringan Docker](01-jaringan-docker.md) (root cause masalah TTL) · [03 Penggunaan](03-penggunaan.md) (SITL harian & ROS 2 CLI) · [04 Troubleshooting](04-troubleshooting.md) · [05 Health Check](05-healthcheck.md) · [06 Flight Controller](06-flight-controller.md) (hardware CUAV X7) · [07 Gazebo with SITL](07-gazebo-with-sitl.md) (simulasi 3D).

**Konvensi:**
- **[host]** dijalankan di terminal CachyOS. **[container]** dijalankan di dalam container `ardupilot-dds`.
- Lokasi workspace di container: **/ardu_ws** (di-mount dari `$HOME/ardu_ws` di host). **PENTING:** jangan pakai `~/ardu_ws` di dalam container — tilde merujuk ke `/root/ardu_ws` yang tidak tersimpan di host.
- Distribusi ROS 2 yang didukung: **ROS 2 Humble**.

---

## Langkah 0: Prasyarat di Host (CachyOS)
> **Sumber:** [ArduPilot Docker Docs](https://ardupilot.org/dev/docs/ros2-install.html#docker) + [Arch Wiki Docker](https://wiki.archlinux.org/title/Docker)

Pasang Docker, Buildx, dan Git di CachyOS:
```bash
sudo pacman -S docker docker-buildx git
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```
Logout lalu login kembali agar grup `docker` aktif.

**Validasi Output:**
```console
$ docker version
Client:
 Version:           ...
Server: Docker Engine - Community
 Engine:
  Version:          ...
```

---

## Langkah 1: Pastikan Container Bisa Mengakses Internet & Fix TTL Jaringan
> **Sumber:** *Pengalaman Sesi Ini (Troubleshooting Host CachyOS / Jaringan Wi-Fi TTL=1)*

Uji koneksi dari dalam container bridge:
```bash
docker run --rm busybox nslookup archive.ubuntu.com
docker run --rm busybox ping -c 2 8.8.8.8
```

Jika ping menghasilkan *100% packet loss* atau time exceeded akibat router Wi-Fi membatasi TTL paket masuk menjadi 1:
```bash
sudo iptables -t mangle -A PREROUTING -i wlan0 -j TTL --ttl-set 64
```

**Validasi Output (Koneksi Normal):**
```console
$ docker run --rm busybox ping -c 2 8.8.8.8
PING 8.8.8.8 (8.8.8.8): 56 data bytes
64 bytes from 8.8.8.8: seq=0 ttl=63 time=... ms
64 bytes from 8.8.8.8: seq=1 ttl=63 time=... ms

--- 8.8.8.8 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
```

---

## Langkah 2: Clone Repo Docker ArduPilot & Build Image
> **Sumber:** [ArduPilot/ardupilot_dev_docker](https://github.com/ArduPilot/ardupilot_dev_docker)

```bash
git clone https://github.com/ArduPilot/ardupilot_dev_docker.git
cd ardupilot_dev_docker/docker
docker build -t ardupilot/ardupilot-dev-ros -f Dockerfile_dev-ros .
```

**Validasi Output:**
```console
Successfully built b52f31fc52bd
Successfully tagged ardupilot/ardupilot-dev-ros:latest
```

---

## Langkah 3: Jalankan Container (network, device serial, GUI, mount)
> **Sumber:** [ArduPilot Docker Docs](https://ardupilot.org/dev/docs/ros2-install.html#docker) + *Pengalaman Sesi Ini (persistent storage, X11, akses serial FC)*

Container pertama dibuat **sekali** dengan semua yang dibutuhkan, termasuk akses serial FC. Ini mencegah pembuatan ulang container nanti saat pindah dari SITL ke hardware.

```bash
mkdir -p ~/ardu_ws
xhost +local:docker

docker run -dit --name ardupilot-dds \
  --restart unless-stopped \
  --network host \
  --device-cgroup-rule='c 166:* rmw' --device-cgroup-rule='c 188:* rmw' \
  -v /dev:/dev \
  -v "$HOME/ardu_ws":/ardu_ws -w /ardu_ws \
  -e DISPLAY="$DISPLAY" -v /tmp/.X11-unix:/tmp/.X11-unix \
  ardupilot/ardupilot-dev-ros bash
```

| Opsi | Fungsi |
| --- | --- |
| `--network host` | Namespace jaringan sama dengan host: menghindari masalah TTL/bridge dan membuat discovery DDS antar-container berfungsi |
| `--device-cgroup-rule='c 166:* rmw'` | Mengizinkan seluruh `ttyACM*` (FC USB CDC), termasuk yang dicolok belakangan |
| `--device-cgroup-rule='c 188:* rmw'` | Mengizinkan seluruh `ttyUSB*` (adapter FTDI/CP210x) |
| `-v /dev:/dev` | Node device baru langsung terlihat di container (hotplug) |
| `-v "$HOME/ardu_ws":/ardu_ws` | Workspace tersimpan di host, selamat walau container dihapus |
| `DISPLAY` + `/tmp/.X11-unix` | Meneruskan layar untuk MAVProxy `--map`/`--console` |

Masuk ke terminal container:
```bash
docker container exec -it ardupilot-dds /bin/bash
```

**Validasi Output:**
```console
$ docker ps --filter name=ardupilot-dds
CONTAINER ID   IMAGE                         STATUS         NAMES
9f7174143e41   ardupilot/ardupilot-dev-ros   Up ...         ardupilot-dds
```
Prompt container akan tampil: `root@PORTOLAS:/ardu_ws#`.

**Simpan nama port FC yang stabil** (kalau FC belum dicolok, lewati dulu — lihat [06 Flight Controller](06-flight-controller.md)):
```bash
ls -l /dev/serial/by-id/
export MAV=/dev/serial/by-id/usb-ArduPilot_CUAV-X7_190037001151333037373836-if00   # console/MAVLink
export DDS=/dev/serial/by-id/usb-ArduPilot_CUAV-X7_190037001151333037373836-if02   # OTG2/SERIAL7, untuk DDS
```
Jangan pakai `/dev/ttyACM0`/`/dev/ttyACM1` — nomornya berubah setiap FC reboot.

---

## Langkah 4: Pasang Paket Manual & Snapshot Image
> **Sumber:** *Pengalaman Sesi Ini (paket hilang saat container dibuat ulang)*

Image `ardupilot/ardupilot-dev-ros` **tidak** memuat MAVProxy dan `micro_ros_msgs`. Keduanya dipasang di sini, lalu container di-*commit* menjadi image baru supaya tidak hilang saat `docker rm`.

**\[container\] pasang paket yang kurang:**
```bash
pip install -U MAVProxy
apt update && apt install -y ros-humble-micro-ros-msgs
```

**\[container\] source ROS 2 otomatis untuk setiap shell baru:**
```bash
echo 'source /opt/ros/humble/setup.bash' >> ~/.bashrc
echo '[ -f /ardu_ws/install/setup.bash ] && source /ardu_ws/install/setup.bash' >> ~/.bashrc
```

**\[host\] snapshot image:**
```bash
docker commit ardupilot-dds ardupilot/ardupilot-dev-ros:with-msgs
```
Selanjutnya selalu jalankan container dari tag `:with-msgs`, bukan `:latest`.

**Validasi Output:**
```console
$ which mavproxy.py
/usr/local/bin/mavproxy.py

$ dpkg -l | grep -c micro-ros-msgs
1
```

⚠️ Kalau langkah ini dilewati dan container dibuat ulang, `micro_ros_agent` akan gagal dengan `error while loading shared libraries: libmicro_ros_msgs__rosidl_typesupport_cpp.so` — lihat [04 Troubleshooting](04-troubleshooting.md).

---

## Langkah 5: Clone Semua Repositori di `/ardu_ws/src` (Sekaligus Sebelum Build)
> **Sumber:** [EEEManchester Step 1.1 & Step 1.2](https://github.com/EEEManchester/drone_build_tutorial/blob/main/2_docker_ardupilot_ros2.md#1-setup-ardupilot-with-ros2) + [ArduPilot ROS 2 Guide](https://ardupilot.org/dev/docs/ros2-install.html)

Agar proses kompilasi nantinya langsung membangun semua paket sekaligus dalam satu tahap tanpa ada paket DDS yang tertinggal, **clone kedua repositori ini bersamaan di `/ardu_ws/src` [container]**:

```bash
# 1. Pastikan berada di direktori mount yang benar
cd /ardu_ws
mkdir -p src
cd /ardu_ws/src

# 2. Clone Micro-ROS Agent (jembatan DDS ke ROS 2 Humble)
git clone --recursive -b humble https://github.com/micro-ROS/micro-ROS-Agent.git micro_ros_agent

# 3. Clone ArduPilot beserta semua submodulnya
git clone --recurse-submodules https://github.com/ArduPilot/ardupilot.git
cd /ardu_ws/src/ardupilot && git submodule update --init --recursive
```

**Validasi Output:**
```console
root@PORTOLAS:/ardu_ws/src# ls -la
total 0
drwxr-xr-x 1 root root  54 Nov  5 15:43 .
drwxr-xr-x 1 root root  36 Nov  5 15:36 ..
drwxr-xr-x 1 root root 856 Nov  5 15:38 ardupilot
drwxr-xr-x 1 root root 198 Nov  5 15:27 micro_ros_agent
```

---

## Langkah 6: Catatan Toolchain & Peringatan Skrip Root
> **Sumber:** *ArduPilot Dev Docker Image + Pengalaman Sesi Ini*

⚠️ **PENTING: JANGAN jalankan `install-prereqs-ubuntu.sh` di dalam container ini!**
Jika Anda mencoba menjalankan skrip tersebut:
```console
root@PORTOLAS:/ardu_ws# ./src/ardupilot/Tools/environment_install/install-prereqs-ubuntu.sh -y
Please do not run this script as root; don't sudo it!
```
Skrip tersebut sengaja menolak berjalan sebagai user `root`. Image Docker `ardupilot/ardupilot-dev-ros` **sudah memiliki seluruh dependensi compiler**:
* `arm-none-eabi-gcc` dan `ccache` sudah siap.
* Generator DDS `microxrceddsgen` sudah terpasang di `/dds-gen/scripts/microxrceddsgen`.
* `pymavlink` sudah terpasang, tetapi **MAVProxy TIDAK ada di image** — sudah dipasang di [Langkah 4](#langkah-4-pasang-paket-manual--snapshot-image).

**Validasi Ketersediaan Toolchain di Container:**
```bash
which microxrceddsgen mavproxy.py arm-none-eabi-gcc
```
**Validasi Output:**
```console
/dds-gen/scripts/microxrceddsgen
/usr/local/bin/mavproxy.py
/usr/lib/ccache/arm-none-eabi-gcc
```

---

## Langkah 7: Pre-build Biner SITL ArduCopter via Waf (Kunci Solusi)
> **Sumber:** [EEEManchester Step 1.2 (Step 3)](https://github.com/EEEManchester/drone_build_tutorial/blob/main/2_docker_ardupilot_ros2.md#step-3-build-ardupilot-for-stl-only-arducopter-is-needed-here)

Sebelum menjalankan `colcon build`, biner SITL copter **wajib dikompilasi terlebih dahulu menggunakan Waf** dengan flag `--enable-DDS`. Jika langkah ini dilewati, `colcon build` pada paket `ardupilot_sitl` akan gagal (*Error 2*):

```bash
cd /ardu_ws/src/ardupilot
./waf distclean
./waf configure --board sitl --enable-DDS
./waf copter
```

**Validasi Output (Build Summary Waf):**
```console
BUILD SUMMARY
Build directory: /ardu_ws/src/ardupilot/build/sitl
Target          Text (B)  Data (B)  BSS (B)  Total Flash Used (B)  Free Flash (B)  External Flash Used (B)
----------------------------------------------------------------------------------------------------------
bin/arducopter   5022437    219797   301448               5242234  Not Applicable  Not Applicable         

Build commands will be stored in build/sitl/compile_commands.json
'copter' finished successfully (2m44.532s)
```

---

## Langkah 8: Kompilasi Seluruh Workspace ROS 2 (`colcon build`)
> **Sumber:** [EEEManchester Step 1.2 (Step 4)](https://github.com/EEEManchester/drone_build_tutorial/blob/main/2_docker_ardupilot_ros2.md#step-4-build-ros2-pkgs-for-ardupilot) + *Pengalaman Sesi Ini*

⚠️ **Wajib melakukan `source /opt/ros/humble/setup.bash` terlebih dahulu** sebelum memanggil `colcon build` (sudah otomatis dari `~/.bashrc` bila mengikuti [Langkah 4](#langkah-4-pasang-paket-manual--snapshot-image)). Tanpa ini, CMake akan gagal menemukan paket `ament_cmake`:

```bash
cd /ardu_ws
source /opt/ros/humble/setup.bash
colcon build
```

**Validasi Output (Semua 4 Paket Selesai Dibangun):**
```console
Starting >>> ardupilot_msgs
Finished <<< ardupilot_msgs [11.9s]
Starting >>> micro_ros_agent
Finished <<< micro_ros_agent [15.2s]
Starting >>> ardupilot_sitl
Finished <<< ardupilot_sitl [2min 2s]
Starting >>> ardupilot_dds_tests
--- stderr: ardupilot_dds_tests
warning: build_py: byte-compiling is disabled, skipping.
warning: install_lib: byte-compiling is disabled, skipping.
---
Finished <<< ardupilot_dds_tests [2.86s]

Summary: 4 packages finished [2min 35s]
  1 package had stderr output: ardupilot_dds_tests
```
*(Catatan: warning byte-compiling Python pada stderr adalah normal).*

---

## Langkah 9: Peluncuran Simulasi SITL + DDS UDP
> **Sumber:** [Dokumentasi Resmi ArduPilot (ROS 2 with SITL)](https://ardupilot.org/dev/docs/ros2-sitl.html) + [EEEManchester Step 1.2](https://github.com/EEEManchester/drone_build_tutorial/blob/main/2_docker_ardupilot_ros2.md#step-4-build-ros2-pkgs-for-ardupilot)

Buka terminal **T1** di dalam container, lakukan source workspace, dan jalankan launch file:

```bash
cd /ardu_ws
source install/setup.bash

ros2 launch ardupilot_sitl sitl_dds_udp.launch.py \
    transport:=udp4 \
    synthetic_clock:=True \
    wipe:=False \
    model:=quad \
    speedup:=1 \
    slave:=0 \
    instance:=0 \
    defaults:=$(ros2 pkg prefix ardupilot_sitl)/share/ardupilot_sitl/config/default_params/copter.parm,$(ros2 pkg prefix ardupilot_sitl)/share/ardupilot_sitl/config/default_params/dds_udp.parm \
    sim_address:=127.0.0.1 \
    master:=tcp:127.0.0.1:5760 \
    sitl:=127.0.0.1:5501
```

**Validasi Output Launch SITL + DDS:**
```console
[INFO] [launch]: Default logging verbosity is set to INFO
namespace:        
transport:        udp4
middleware:       dds
[INFO] [micro_ros_agent-1]: process started with pid [25878]
[INFO] [dds_udp.parm --synthetic-clock -2]: process started with pid [25880]
[INFO] [mavproxy.py -3]: process started with pid [25883]
[micro_ros_agent-1] info | UDPv4AgentLinux.cpp | init | running... | port: 2019
[mavproxy.py -3] Connect tcp:127.0.0.1:5760 source_system=255
[mavproxy.py -3] AP: ArduCopter V4.7.0-dev
[mavproxy.py -3] AP: ArduPilot Ready
[mavproxy.py -3] AP: DDS: initializing...
[mavproxy.py -3] AP: DDS: Init complete
[micro_ros_agent-1] info | Root.cpp | create_client | create | client_key: 0xAAAABBBB
[mavproxy.py -3] AP: DDS: Topic/Pub/Writer session pass for index '0'
```

---

## Langkah 10: Konfigurasi Parameter DDS (`DDS_ENABLE=1`)
> **Sumber:** [EEEManchester Step 1.3](https://github.com/EEEManchester/drone_build_tutorial/blob/main/2_docker_ardupilot_ros2.md#13-tune-ardupilot-parameters-to-enable-dds-communication) + [ArduPilot ROS 2 Interfaces](https://ardupilot.org/dev/docs/ros2-interfaces.html)

Pastikan komunikasi DDS aktif di ArduPilot dengan memeriksa dua parameter berikut:
* `DDS_ENABLE = 1`
* `DDS_DOMAIN_ID = 0` (atau disesuaikan dengan `ROS_DOMAIN_ID`)

**Pengaturan via QGroundControl:**
Buka QGroundControl di host, hubungkan ke SITL (`udp:127.0.0.1:14550`), masuk ke menu **Vehicle Setup > Parameters**, cari dan pastikan parameter DDS sesuai gambar:

![QGroundControl DDS Parameter Setup](https://raw.githubusercontent.com/EEEManchester/drone_build_tutorial/main/2_Simulation_ROS2_Ardupilot/ardupilot_sim_DDS.png)

**Pengaturan Alternatif via Konsol MAVProxy:**
Jika menggunakan prompt MAVProxy, Anda cukup mengetikkan:
```console
STABILIZE> param show DDS_ENABLE
DDS_ENABLE       1.000000
STABILIZE> param show DDS_DOMAIN_ID
DDS_DOMAIN_ID    0.000000
```
*(Jika belum bernilai 1, ketik `param set DDS_ENABLE 1` lalu restart launch SITL).*

---

## Langkah 11: Verifikasi Topik & Service ROS 2
> **Sumber:** [Dokumentasi Resmi ArduPilot (ROS 2 Interfaces)](https://ardupilot.org/dev/docs/ros2-interfaces.html)

Buka terminal kedua (**T2**) di host, masuk ke container, dan verifikasi graph ROS 2:
```bash
docker container exec -it ardupilot-dds /bin/bash
source /opt/ros/humble/setup.bash
source /ardu_ws/install/setup.bash

# Cek daftar node
ros2 node list

# Cek daftar topik yang dipublikasikan oleh ArduPilot
ros2 topic list
```

**Validasi Output:**
```console
root@PORTOLAS:/ardu_ws# ros2 node list
/ap
/micro_ros_agent

root@PORTOLAS:/ardu_ws# ros2 topic list | grep "/ap"
/ap/airspeed
/ap/battery
/ap/clock
/ap/cmd_gps_pose
/ap/cmd_vel
/ap/geopose/filtered
/ap/gps_global_origin/filtered
/ap/imu/experimental/data
/ap/joy
/ap/navsat/navsat0
/ap/pose/filtered
/ap/tf
/ap/tf_static
/ap/time
/ap/twist/filtered
```
Jika node `/ap` dan topik-topik di atas muncul, **integrasi ArduPilot DDS + ROS 2 Humble telah sukses 100%!**

