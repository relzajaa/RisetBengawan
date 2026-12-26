# 07 — Gazebo with SITL (Gazebo Harmonic + ROS 2 Humble)

[« Daftar Isi](../README.md) · [01 Jaringan](01-jaringan-docker.md) · [02 Setup](02-setup-docker.md) · [03 Penggunaan](03-penggunaan.md) · [04 Troubleshooting](04-troubleshooting.md) · [05 Health Check](05-healthcheck.md) · [06 Flight Controller](06-flight-controller.md)

Panduan menambahkan simulasi 3D **Gazebo Harmonic** ke ArduPilot **SITL** yang sudah berjalan dengan ROS 2 Humble + DDS. Semua langkah dilakukan di container `ardupilot-dds` yang sama dengan [02 Setup](02-setup-docker.md), jadi verifikasi akhirnya tetap node `/ap` dan topik `/ap/*` muncul sambil Gazebo merender drone.

**Sumber:**
- [ArduPilot ROS 2 with Gazebo](https://ardupilot.org/dev/docs/ros2-gazebo.html)
- [ArduPilot `ardupilot_gz`](https://github.com/ArduPilot/ardupilot_gz) dan [`ros2_gz.repos`](https://raw.githubusercontent.com/ArduPilot/ardupilot_gz/main/ros2_gz.repos)
- [ArduPilot `ardupilot_gazebo`](https://github.com/ArduPilot/ardupilot_gazebo) (plugin Gazebo untuk SITL)
- [Gazebo Harmonic installation](https://gazebosim.org/docs/harmonic/install)
- [OSRF `00-gazebo.list` untuk rosdep](https://raw.githubusercontent.com/osrf/osrf-rosdep/master/gz/00-gazebo.list)
- Pengalaman troubleshooting sesi ini: header Python (`Python.h`) hilang, GUI X11 tidak tampil, dan error build dependensi Gazebo.

**Prasyarat:** [02 Setup Docker](02-setup-docker.md) selesai dan [11 Verifikasi](02-setup-docker.md#langkah-11-verifikasi-topik--service-ros-2) menunjukkan `/ap` + topik `/ap/*` pada SITL tanpa Gazebo.

**Konvensi:**
- **[host]** dijalankan di terminal CachyOS. **[container]** dijalankan di dalam container `ardupilot-dds` sebagai `root`.
- Workspace selalu **`/ardu_ws`** (bukan `~/ardu_ws` di dalam container).
- Setiap shell container perlu `source /opt/ros/humble/setup.bash` dan `source /ardu_ws/install/setup.bash` (atau andalkan `~/.bashrc` dari [Langkah 4 Setup](02-setup-docker.md#langkah-4-pasang-paket-manual--snapshot-image)).
- Gazebo yang dipakai: **Harmonic** (`GZ_VERSION=harmonic`, `gz-sim8`) — pasangan non-default untuk ROS 2 Humble, jadi `ros_gz` dibangun dari branch `humble`.

> **Catatan awal GUI (WAJIB):** jalankan `xhost +local:docker` di **host** sebelum container dijalankan/dijalankan ulang. Tanpa ini Gazebo dan RViz bisa gagal membuka jendela (`cannot open display`). Container dari [Langkah 3 Setup](02-setup-docker.md#langkah-3-jalankan-container-network-device-serial-gui-mount) sudah dibuat dengan `-e DISPLAY="$DISPLAY"` dan `-v /tmp/.X11-unix:/tmp/.X11-unix`; jadi tidak perlu membuat ulang container hanya untuk X11. Aturan `xhost` hilang setiap reboot/login sesi desktop baru dan harus dijalankan lagi.

---

## Langkah 0: Siapkan GUI di Host Sebelum Menjalankan Container
> **Sumber:** *Pengalaman Sesi Ini + [05 Health Check](05-healthcheck.md)*

Di terminal desktop host (bukan SSH tanpa X11):

```bash
echo "DISPLAY=$DISPLAY"
xhost +local:docker
```

**Validasi Output:**
```console
$ echo "DISPLAY=$DISPLAY"
DISPLAY=:0

$ xhost +local:docker
access control enabled, only authorized clients can connect
```

Jika `DISPLAY` kosong, buka terminal dari sesi desktop atau set `DISPLAY` yang benar sebelum membuat/menjalankan container. Jika container belum ada atau perlu dibuat ulang, ikuti [Langkah 3 Setup](02-setup-docker.md#langkah-3-jalankan-container-network-device-serial-gui-mount); pastikan opsi `-e DISPLAY="$DISPLAY"` dan `-v /tmp/.X11-unix:/tmp/.X11-unix` ikut.

Setelah itu jalankan/masuk ke container:

```bash
docker start ardupilot-dds 2>/dev/null || true
docker container exec -it ardupilot-dds /bin/bash
```

**Validasi Output:**
```console
$ docker ps --filter name=ardupilot-dds
CONTAINER ID   IMAGE                         STATUS         NAMES
9f7174143e41   ardupilot/ardupilot-dev-ros   Up ...         ardupilot-dds
```

**Opsional — cek akselerasi OpenGL:** Gazebo akan sangat lambat dengan software rendering. Di host, cek node GPU:

```bash
ls -l /dev/dri 2>/dev/null || echo "tidak ada /dev/dri di host"
```

Jika `/dev/dri` ada tetapi Gazebo lambat/blank, lihat bagian [GPU & OpenGL](#gpu--opengl) di Troubleshooting. Container dari Setup sudah me-mount `-v /dev:/dev`, sehingga node GPU terlihat; bila akses tetap ditolak, container perlu dibuat ulang dengan `--device /dev/dri` (AMD/Intel) atau `--gpus all` (NVIDIA + nvidia-container-toolkit).

---

## Langkah 1: Verifikasi Baseline SITL + ROS 2
> **Sumber:** [02 Setup](02-setup-docker.md) + [03 Penggunaan](03-penggunaan.md)

Pastikan workspace lama masih lengkap sebelum menambah paket Gazebo:

```bash
# [container]
source /opt/ros/humble/setup.bash
source /ardu_ws/install/setup.bash
ros2 pkg prefix ardupilot_sitl ardupilot_msgs micro_ros_agent
ls /ardu_ws/src
```

**Validasi Output:**
```console
$ ros2 pkg prefix ardupilot_sitl ardupilot_msgs micro_ros_agent
/ardu_ws/install/ardupilot_sitl
/ardu_ws/install/ardupilot_msgs
/ardu_ws/install/micro_ros_agent

$ ls /ardu_ws/src
ardupilot  micro_ros_agent
```

Jika salah satu paket belum ada, selesaikan [02 Setup](02-setup-docker.md) dahulu. Gazebo memakai ulang `ardupilot_sitl` dan `micro_ros_agent` yang sama.

---

## Langkah 2: Pasang Gazebo Harmonic
> **Sumber:** [ArduPilot ROS 2 with Gazebo](https://ardupilot.org/dev/docs/ros2-gazebo.html#install-gazebo) + [Gazebo Harmonic installation](https://gazebosim.org/docs/harmonic/install)

Di dalam container:

```bash
export DEBIAN_FRONTEND=noninteractive
apt update
apt install -y wget lsb-release gnupg ca-certificates

wget https://packages.osrfoundation.org/gazebo.gpg -O /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null
apt update
apt install -y gz-harmonic

echo 'export GZ_VERSION=harmonic' >> ~/.bashrc
export GZ_VERSION=harmonic
```

**Validasi Output:**
```console
$ gz sim --versions
8.9.0

$ echo "$GZ_VERSION"
harmonic
```

**Penting:** jangan mencampur Gazebo Fortress/`ignition-*` atau `gz-garden` dengan Harmonic. Jika container sebelumnya sudah pernah memasang paket Gazebo lain, lihat [Versi Gazebo bentrok](#versi-gazebo-bentrok) di Troubleshooting sebelum build.

---

## Langkah 3: Import Paket Gazebo ke `/ardu_ws/src`
> **Sumber:** [ArduPilot ROS 2 with Gazebo](https://ardupilot.org/dev/docs/ros2-gazebo.html#install-gazebo) + [`ros2_gz.repos`](https://raw.githubusercontent.com/ArduPilot/ardupilot_gz/main/ros2_gz.repos)

Pasang `vcstool` dan `rosdep`, lalu import repo Gazebo. `--skip-existing` membuat repo yang sudah ada (`ardupilot`, `micro_ros_agent`) tetap di branch-nya sekarang (hanya di-fetch), sementara repo baru di-clone.

```bash
apt install -y python3-vcstool python3-rosdep
cd /ardu_ws
export GZ_VERSION=harmonic

vcs import --input https://raw.githubusercontent.com/ArduPilot/ardupilot_gz/main/ros2_gz.repos --recursive --skip-existing src
```

**Validasi Output:**
```console
$ ls /ardu_ws/src
ardupilot
ardupilot_gazebo
ardupilot_gz
ardupilot_sitl_models
micro_ros_agent
ros_gz
sdformat_urdf
```

Repo baru yang penting:
- `ardupilot_gazebo` — plugin Gazebo untuk ArduPilot SITL (`branch ros2`)
- `ardupilot_gz` — launch, world, model, dan bridge ROS 2 (`branch main`)
- `ardupilot_sitl_models` — model/world tambahan
- `ros_gz` — bridge ROS 2 ↔ Gazebo (`branch humble`)
- `sdformat_urdf` — konversi SDFormat ke URDF (`branch humble`)

Pastikan `ros_gz` benar-benar di branch `humble`:

```bash
git -C /ardu_ws/src/ros_gz branch --show-current
```

**Validasi Output:**
```console
humble
```

---

## Langkah 4: Dependensi Gazebo + rosdep
> **Sumber:** [ArduPilot ROS 2 with Gazebo](https://ardupilot.org/dev/docs/ros2-gazebo.html#install-gazebo) + [OSRF rosdep list](https://raw.githubusercontent.com/osrf/osrf-rosdep/master/gz/00-gazebo.list) + `ardupilot_gazebo/package.xml`

Tambahkan definisi rosdep untuk pasangan non-default **ROS 2 Humble + Gazebo Harmonic**, lalu pasang dependensi:

```bash
mkdir -p /etc/ros/rosdep/sources.list.d
wget https://raw.githubusercontent.com/osrf/osrf-rosdep/master/gz/00-gazebo.list -O /etc/ros/rosdep/sources.list.d/00-gazebo.list

apt update
rosdep update

cd /ardu_ws
source /opt/ros/humble/setup.bash
export GZ_VERSION=harmonic
rosdep install --from-paths src --ignore-src -y
```

Pasang juga dependensi build yang dipakai `ardupilot_gazebo` dan tool Python (sering belum ada di image):

```bash
apt install -y \
  python3-dev python3-numpy python3-pip python3-setuptools \
  libopencv-dev rapidjson-dev \
  libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev \
  gstreamer1.0-plugins-bad gstreamer1.0-libav gstreamer1.0-gl
```

**Validasi Output:**
```console
$ dpkg -l gz-harmonic | tail -n 1
ii  gz-harmonic ... amd64 ... Gazebo Harmonic (metapackage)

$ dpkg -l python3-dev | tail -n 1
ii  python3-dev ... amd64 ... Header files and a static library for Python
```

Jika `rosdep` mengeluh belum diinisialisasi, jalankan `rosdep init` lalu `rosdep update`. Jika ada peringatan `Cannot locate rosdep definition for [gz-sim8]`/`[gz-transport13]`, lihat [Rosdep tidak menemukan kunci Gazebo](#rosdep-tidak-menemukan-kunci-gazebo).

---

## Langkah 5: Perbaiki Header Python Sebelum Build
> **Sumber:** *Pengalaman Sesi Ini (error `Python.h` saat build Gazebo)*

Saat setup awal Gazebo, `colcon build` bisa gagal dengan error seperti:

```console
fatal error: Python.h: No such file or directory
 #include <Python.h>
          ^~~~~~~~~~
compilation terminated.
```

atau CMake:

```console
Could NOT find Python3 (missing: Python3_INCLUDE_DIRS Python3_Development ...)
```

Penyebabnya: image container punya Python runtime (3.10) tetapi **header development** (`python3-dev`) belum terpasang, atau CMake/colcon menemukan interpreter Python lain (virtualenv/conda). Perbaiki sebelum build:

```bash
apt update
apt install -y python3-dev python3-numpy
```

**Validasi Output:**
```console
$ ls -l /usr/include/python3.10/Python.h
-rw-r--r-- 1 root root ... /usr/include/python3.10/Python.h

$ python3-config --includes
-I/usr/include/python3.10

$ which python3
/usr/bin/python3
```

Pastikan shell tidak memakai virtualenv/conda di dalam container (jika ada, `deactivate` atau `unset VIRTUAL_ENV CONDA_PREFIX`). Jika header sudah ada tetapi compiler masih tidak menemukannya, tambahkan `CPATH`:

```bash
export CPATH=/usr/include/python3.10${CPATH:+:$CPATH}
```

Jika `colcon build` pernah gagal sebelumnya, bersihkan build paket yang gagal sebelum mengulang:

```bash
rm -rf /ardu_ws/build/<paket-yang-gagal>
```

---

## Langkah 6: Build Paket Gazebo dengan Colcon
> **Sumber:** [ArduPilot ROS 2 with Gazebo](https://ardupilot.org/dev/docs/ros2-gazebo.html#build-and-run-tests) + *Pengalaman Sesi Ini (arg Python eksplisit)*

```bash
cd /ardu_ws
source /opt/ros/humble/setup.bash
export GZ_VERSION=harmonic

colcon build --packages-up-to ardupilot_gz_bringup \
  --cmake-args -DPython3_EXECUTABLE=/usr/bin/python3
```

**Validasi Output (ringkas):**
```console
Starting >>> ros_gz_interfaces
Starting >>> ardupilot_gazebo
...
Finished <<< ardupilot_gz_bringup [...]

Summary: ... packages finished [...]
```

Cek paket hasil build dan source workspace:

```bash
source /ardu_ws/install/setup.bash
ros2 pkg prefix ardupilot_gz_bringup ardupilot_gazebo ros_gz_sim
```

**Validasi Output:**
```console
/ardu_ws/install/ardupilot_gz_bringup
/ardu_ws/install/ardupilot_gazebo
/ardu_ws/install/ros_gz_sim
```

Jika build gagal di tengah jalan, lihat [Troubleshooting](#troubleshooting-gazebo--sitl) di bawah sebelum mengulang. Selalu jalankan ulang `source /opt/ros/humble/setup.bash` dan `export GZ_VERSION=harmonic` di shell yang sama.

---

## Langkah 7: Jalankan Simulasi Gazebo + SITL + ROS 2
> **Sumber:** [ArduPilot ROS 2 with Gazebo](https://ardupilot.org/dev/docs/ros2-gazebo.html#run-the-simulation) + [`ardupilot_gz` README](https://github.com/ArduPilot/ardupilot_gz#usage)

Di **host**, pastikan akses GUI masih aktif (ulangi setelah reboot/login):

```bash
xhost +local:docker
```

Buka terminal **T1** di dalam container, lalu launch Iris di runway:

```bash
# [container] T1
source /opt/ros/humble/setup.bash
source /ardu_ws/install/setup.bash
export GZ_VERSION=harmonic

ros2 launch ardupilot_gz_bringup iris_runway.launch.py rviz:=true use_gz_tf:=true
```

Yang diharapkan muncul: jendela **Gazebo** dengan world runway + drone Iris, jendela **RViz**, proses SITL ArduCopter, `micro_ros_agent`, dan `robot_state_publisher`. Biarkan T1 tetap berjalan.

Verifikasi dari terminal **T2**:

```bash
# [host] buka shell kedua
docker container exec -it ardupilot-dds /bin/bash
```

```bash
# [container] T2
source /opt/ros/humble/setup.bash
source /ardu_ws/install/setup.bash

ros2 node list
ros2 topic list | grep -E '^/ap/'
ros2 topic list | grep -E '^/(clock|tf|tf_static)'
ros2 topic echo /ap/clock --once
```

**Validasi Output (contoh):**
```console
$ ros2 node list
/ap
/micro_ros_agent
/robot_state_publisher

$ ros2 topic list | grep -E '^/ap/'
/ap/battery/battery0
/ap/clock
/ap/navsat/navsat0
/ap/tf_static

$ ros2 topic echo /clock --once
clock:
  sec: ...
  nanosec: ...
---
```

Jika `/ap` dan minimal topik `/ap/clock` muncul sambil Gazebo menampilkan drone, **integrasi SITL + DDS + ROS 2 + Gazebo sudah berhasil**.

Opsional — buka GCS MAVProxy dari terminal host/container (GUI map butuh `xhost`):

```bash
mavproxy.py --master udp:127.0.0.1:14550 --console --map
```

### Variasi simulasi
Dari `ardupilot_gz_bringup`:

| Simulasi | Perintah |
| --- | --- |
| Iris Maze (copter + lidar 2D) | `ros2 launch ardupilot_gz_bringup iris_maze.launch.py rviz:=true use_gz_tf:=true` |
| Wild Thumper playpen (rover) | `ros2 launch ardupilot_gz_bringup wildthumper_playpen.launch.py rviz:=true use_gz_tf:=true` |
| Iris Warehouse (mecanum) | `ros2 launch ardupilot_gz_bringup iris_warehouse.launch.py rviz:=true use_gz_tf:=true` |
| Alti-Transition runway (quadplane) | `ros2 launch ardupilot_gz_bringup alti_transition_runway.launch.py rviz:=true use_gz_tf:=true` |
| Multiagent (copter + rover) | `ros2 launch ardupilot_gz_bringup multiagent.launch.py rviz:=true use_gz_tf:=true` |

Hentikan launch dengan `Ctrl+C` di T1 sebelum menjalankan simulasi lain agar port Gazebo/SITL tidak bentrok. Jika RViz terlalu berat, jalankan dengan `rviz:=false`.

---

## Langkah 8: Simpan Perubahan Container ke Image Snapshot
> **Sumber:** [Langkah 4 Setup](02-setup-docker.md#langkah-4-pasang-paket-manual--snapshot-image) + *Pengalaman Sesi Ini*

Paket apt Gazebo, paket Python, dan perubahan lain di container akan hilang jika container dihapus/dibuat ulang. Commit ke tag baru:

```bash
# [host]
docker commit ardupilot-dds ardupilot/ardupilot-dev-ros:with-gz
```

**Validasi Output:**
```console
$ docker images ardupilot/ardupilot-dev-ros
REPOSITORY                    TAG         IMAGE ID       CREATED         SIZE
ardupilot/ardupilot-dev-ros   with-gz     ...            ...             ...
ardupilot/ardupilot-dev-ros   with-msgs   ...            ...             ...
```

Untuk membuat container baru dari snapshot ini, ganti argumen image di [Langkah 3 Setup](02-setup-docker.md#langkah-3-jalankan-container-network-device-serial-gui-mount) menjadi `ardupilot/ardupilot-dev-ros:with-gz`. Source code workspace tetap aman di `~/ardu_ws` host karena di-mount ke `/ardu_ws`.

---

## Troubleshooting Gazebo + SITL

Tabel gejala → penyebab → solusi. Untuk error bootstrap di luar Gazebo, lihat juga [04 Troubleshooting](04-troubleshooting.md).

| Gejala | Kemungkinan penyebab | Solusi |
| --- | --- | --- |
| `fatal error: Python.h: No such file or directory` / `Could NOT find Python3 ... Development` | `python3-dev` belum terpasang, atau CMake memakai Python dari venv/conda | `apt install -y python3-dev python3-numpy`; pastikan `which python3` = `/usr/bin/python3`; build dengan `--cmake-args -DPython3_EXECUTABLE=/usr/bin/python3`; fallback `export CPATH=/usr/include/python3.10`; hapus `build/<paket>` lalu ulang ([Langkah 5–6](#langkah-5-perbaiki-header-python-sebelum-build)) |
| `cannot open display`, `Gtk-WARNING ... cannot open display`, jendela Gazebo/RViz tidak muncul | `xhost +local:docker` belum dijalankan, atau `DISPLAY` container beda setelah reboot | Jalankan `xhost +local:docker` di host sebelum launch/container; cek `echo $DISPLAY` host dan `docker exec ardupilot-dds env \| grep DISPLAY`; bila beda, buat ulang container dengan `-e DISPLAY="$DISPLAY"` ([Langkah 0](#langkah-0-siapkan-gui-di-host-sebelum-menjalankan-container)) |
| `xhost: unable to open display` di host | Perintah dijalankan dari SSH/non-GUI atau `DISPLAY` kosong | Jalankan di terminal sesi desktop, cek `echo $DISPLAY` |
| Gazebo blank/hitam, crash, atau sangat lambat | Tidak ada akselerasi OpenGL / GPU container tidak bisa diakses | Lihat [GPU & OpenGL](#gpu--opengl); sementara `export LIBGL_ALWAYS_SOFTWARE=1` dan `rviz:=false` |
| `ERROR: ... rosdep keys ... gz-sim8` / `gz-transport13` / `sdformat14` | `00-gazebo.list` belum ditambah, `rosdep update` belum jalan, atau `GZ_VERSION` kosong | Tambah `00-gazebo.list`, `rosdep update`, `export GZ_VERSION=harmonic`, ulangi `rosdep install` ([Langkah 4](#langkah-4-dependensi-gazebo--rosdep)) |
| `Could not find a package configuration file provided by "gz-sim8"` / `gz-cmake3` | `GZ_VERSION` tidak di-export saat build, atau Gazebo versi lain terpasang | `export GZ_VERSION=harmonic` di shell yang sama; pasang hanya `gz-harmonic`; bersihkan `build install log` paket terkait lalu build ulang |
| CMake error `FindIgnProtobuf` / `ignition-transport11` | Sisa Gazebo Fortress (`ignition-*`) terpasang | Hapus paket `ignition-*`/`gz-garden` yang bentrok, instalasi ulang `gz-harmonic`, lalu clean build ([Versi Gazebo bentrok](#versi-gazebo-bentrok)) |
| Build `ardupilot_gazebo` gagal `FindPkgConfig: A required package was not found` | Dependensi GStreamer/OpenCV/rapidjson belum terpasang | `apt install -y libopencv-dev rapidjson-dev libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev gstreamer1.0-plugins-bad gstreamer1.0-libav gstreamer1.0-gl` lalu build ulang |
| Build `ros_gz_bridge`/`ros_gz_image` gagal `gps_msgs` tidak ditemukan | Paket `gps_msgs` belum ada | Coba `apt install -y ros-humble-gps-msgs`; jika tidak tersedia, clone `https://github.com/swri-robotics/gps_umd.git -b ros2-devel /ardu_ws/src/gps_umd` lalu `touch /ardu_ws/src/gps_umd/gpsd_client/COLCON_IGNORE` dan build ulang |
| `ModuleNotFoundError: No module named 'rosidl_pycommon'` saat build `ros_gz` | `ros_gz` salah branch (mis. branch Jazzy di Humble) | Pastikan `git -C /ardu_ws/src/ros_gz checkout humble`; hapus `build/ros_gz*` dan `install/ros_gz*` lalu build ulang |
| `colcon build` OOM/dibunuh atau mesin hang | Build paralel terlalu berat | `colcon build --packages-up-to ardupilot_gz_bringup --parallel-workers 2 ...` atau `--executor sequential` |
| `Package 'ardupilot_gz_bringup' not found` | Build belum selesai/gagal, atau shell belum di-source | Cek `Summary` build; `source /ardu_ws/install/setup.bash` di T1/T2 |
| `gz: command not found` atau `libgz-sim8.so: cannot open shared object` | Instalasi `gz-harmonic` tidak lengkap atau container dibuat ulang dari image tanpa snapshot | `apt install -y gz-harmonic`, `ldconfig`, commit ulang image ([Langkah 8](#langkah-8-simpan-perubahan-container-ke-image-snapshot)) |
| Gazebo jalan tetapi model tidak spawn / world kosong | Build `ardupilot_gazebo`/`ardupilot_sitl_models` gagal atau repo import belum lengkap | Cek `ls /ardu_ws/src`; build ulang paket; source `install/setup.bash`; lihat log error di T1 |
| `/ap` tidak muncul di `ros2 node list` saat Gazebo jalan | Workspace belum di-source, DDS belum aktif, SITL belum siap, atau agent crash | Source kedua setup; tunggu beberapa detik; cek `ros2 topic echo /clock --once`; cek log `micro_ros_agent`; validasi `DDS_ENABLE=1` sesuai [Langkah 10 Setup](02-setup-docker.md#langkah-10-konfigurasi-parameter-dds-dds_enable1) |
| `Address already in use` / port 2019, 11345, 14550 bentrok | SITL/Gazebo/agent lama masih berjalan | Di container: `pkill -f gz; pkill -f arducopter; pkill -f micro_ros_agent` lalu launch ulang T1 |
| MAVProxy `Connection refused` ke `udp:127.0.0.1:14550` | SITL belum selesai start atau port beda | Tunggu heartbeat di T1; jalankan `mavproxy.py --master udp:127.0.0.1:14550 --console --map`; cek proses SITL aktif |
| Setelah reboot Gazebo tidak bisa dibuka | `xhost` reset dan container belum disiapkan ulang | Jalankan `xhost +local:docker` di host; jalankan container; launch ulang dari T1 ([05 Health Check](05-healthcheck.md)) |

### Python header (`Python.h`)
Jika error muncul walau `python3-dev` sudah terpasang, periksa interpreter yang dipilih CMake:

```bash
# [container]
which python3
python3 --version
ls -l /usr/include/python3.10/Python.h
python3 -c "import sysconfig; print(sysconfig.get_paths()['include'])"
```

Jika path include berbeda dari `/usr/include/python3.10`, jangan mengedit CMakeLists paket. Pass argumen CMake:

```bash
cd /ardu_ws
rm -rf build/<paket-yang-gagal>
colcon build --packages-up-to ardupilot_gz_bringup \
  --cmake-args -DPython3_EXECUTABLE=/usr/bin/python3 \
               -DPython3_INCLUDE_DIR=/usr/include/python3.10
```

Jika masih gagal, export `CPATH=/usr/include/python3.10` sebelum build, lalu ulangi. Error ini murni build-time, bukan runtime; setelah berhasil, jangan lupa commit image ([Langkah 8](#langkah-8-simpan-perubahan-container-ke-image-snapshot)).

### GPU & OpenGL
Gazebo membutuhkan akselerasi OpenGL agar layak dipakai. Cek di dalam container:

```bash
apt install -y mesa-utils
glxinfo -B 2>/dev/null | grep -E "OpenGL renderer|direct rendering"
```

Jika renderer `llvmpipe`/software atau `direct rendering: No`:
- **AMD/Intel:** container perlu akses `/dev/dri`. Commit dulu perubahan container, lalu buat ulang container dengan menambahkan `--device /dev/dri` pada perintah `docker run` di [Langkah 3 Setup](02-setup-docker.md#langkah-3-jalankan-container-network-device-serial-gui-mount). Jangan gunakan `--device /dev/dri` bersamaan dengan `-v /dev:/dev` jika muncul konflik; `--device-cgroup-rule='c 226:* rmw'` dapat ditambahkan sebagai alternatif.
- **NVIDIA:** pasang `nvidia-container-toolkit` di host, lalu jalankan container dengan `--gpus all` dan driver NVIDIA yang sesuai.
- Jika tidak ada GPU yang bisa diteruskan (mis. VM), gunakan `export LIBGL_ALWAYS_SOFTWARE=1` dan `rviz:=false`; Gazebo tetap jalan tetapi lambat.

### Rosdep tidak menemukan kunci Gazebo
Pastikan file rosdep Gazebo ada dan berisi:

```bash
ls -l /etc/ros/rosdep/sources.list.d/00-gazebo.list
head -n 5 /etc/ros/rosdep/sources.list.d/00-gazebo.list
rosdep update
```

Jika `00-gazebo.list` kosong/gagal diunduh (masalah internet container), ulangi `wget` dan cek koneksi sesuai [01 Jaringan](01-jaringan-docker.md). Setelah `rosdep update`, `rosdep install --from-paths /ardu_ws/src --ignore-src -y` seharusnya menemukan `gz-sim8`, `gz-cmake3`, `gz-transport13`, dan `sdformat14`.

### Versi Gazebo bentrok
Cek paket yang terpasang:

```bash
dpkg -l | grep -E 'ignition|gz-(garden|fortress|harmonic)'
```

Hanya `gz-harmonic` (keluarga `gz-sim8`) yang boleh dipakai untuk panduan ini. Jika ada `ignition-*` atau `gz-garden`/`gz-fortress`, hapus paket yang bentrok, lalu:

```bash
apt update
apt install -y gz-harmonic
export GZ_VERSION=harmonic
rm -rf /ardu_ws/build /ardu_ws/install /ardu_ws/log
```

Build ulang mulai [Langkah 6](#langkah-6-build-paket-gazebo-dengan-colcon) setelah `colcon`/ROS di-source. Jangan menjalankan `colcon build` di dalam `/ardu_ws/src`; selalu dari `/ardu_ws`.
