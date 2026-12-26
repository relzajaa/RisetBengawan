# Dokumentasi Instalasi, Konfigurasi, dan Verifikasi ArduPilot SITL + ROS 2 (DDS) + Gazebo

Dokumentasi ini disusun berdasarkan [catatan.md](catatan.md), [logs/sesi-2026-12-26-ringkas.txt](logs/sesi-2026-12-26-ringkas.txt), [logs/sesi-gazebo-ringkas.txt](logs/sesi-gazebo-ringkas.txt), dan [logs/gz_launch.log](logs/gz_launch.log). Dokumen di folder `docs/` ([docs/02-setup-docker.md](docs/02-setup-docker.md) dan [docs/07-gazebo-with-sitl.md](docs/07-gazebo-with-sitl.md)) hanya digunakan sebagai referensi alur. Seluruh hasil, keluaran, dan pesan galat pada dokumen ini diambil dari `logs/` dan `catatan.md`.

> **Catatan keamanan dan sensor data:** Sesuai aturan pada [AGENTS.md](AGENTS.md), seluruh token, kata sandi, alamat email, dan alamat IP pada dokumen ini telah disensor menggunakan penanda seperti `<IP_TUJUAN>`, `<IP_DNS>`, dan `<IP_LOKAL>`. Informasi yang tidak tercatat secara lengkap dalam log ditandai dengan keterangan **belum pasti / tidak tercatat**.

---

## 1. Spesifikasi

| Komponen | Nilai | Sumber / Status |
| --- | --- | --- |
| Perangkat | HP EliteBook 845 G8 (`Relz-HP-EliteBook-845-G8-Notebook-PC`) | `catatan.md`, `logs/` |
| Sistem Operasi Host | Ubuntu `noble` (24.04), `amd64` (dualboot) | `noble`/`amd64` tercatat pada `README.md` sebelumnya / `logs/`; keterangan dualboot dari `catatan.md` *(belum diverifikasi pada log ringkas)* |
| CPU / RAM / GPU / Disk | Driver `amdgpu` terdeteksi di log Gazebo; detail model CPU, RAM, GPU, dan kapasitas disk tidak tercatat | **Belum pasti / tidak tercatat** |
| Antarmuka Jaringan Default | `wlp1s0` | `README.md` sebelumnya *(hasil `echo $IF` tidak tampil di log ringkas)* |
| Docker Engine (`docker-ce`) | `5:29.10.2-1~ubuntu.24.04~noble` | `README.md` sebelumnya *(belum tampil di log ringkas)* |
| Docker CLI (`docker-ce-cli`) | `5:29.10.2-1~ubuntu.24.04~noble` | `README.md` sebelumnya *(belum tampil di log ringkas)* |
| `containerd.io` | `2.4.3-1~ubuntu.24.04~noble` | `README.md` sebelumnya *(belum tampil di log ringkas)* |
| `docker-buildx-plugin` | `0.39.1-1~ubuntu.24.04~noble` | `README.md` sebelumnya *(belum tampil di log ringkas)* |
| `docker-compose-plugin` | `5.8.1-1~ubuntu.24.04~noble` | `README.md` sebelumnya *(belum tampil di log ringkas)* |
| Sistem Operasi Container | Ubuntu `jammy` (22.04), `amd64`, Python `3.10` (`cp310`) | `logs/sesi-2026-12-26-ringkas.txt` |
| Distribusi ROS 2 | ROS 2 Humble (`/opt/ros/humble/setup.bash`) | `logs/sesi-2026-12-26-ringkas.txt`, `logs/sesi-gazebo-ringkas.txt` |
| Image Docker Dasar | `ardupilot/ardupilot-dev-ros` (`Dockerfile_dev-ros`) | `catatan.md`, `logs/sesi-2026-12-26-ringkas.txt` |
| Image Docker Snapshot 1 | `ardupilot/ardupilot-dev-ros:with-msgs` | `catatan.md`, `logs/sesi-2026-12-26-ringkas.txt` |
| Image Docker Snapshot 2 | `ardupilot/ardupilot-dev-ros:with-gz` | `logs/sesi-gazebo-ringkas.txt` |
| Nama Container | `ardupilot-dds` (`--network host`, workspace `~/ardu_ws` → `/ardu_ws`) | `catatan.md`, `logs/` |
| `MAVProxy` | Dipasang via `pip install -U MAVProxy` *(versi spesifik tidak tampil di log ringkas)* | `logs/sesi-2026-12-26-ringkas.txt` |
| `pymavlink` / `dronecan` | `pymavlink-2.4.50`, `dronecan-1.0.27` | `logs/sesi-2026-12-26-ringkas.txt` |
| `micro_ros_agent` | Branch `humble` | `catatan.md` |
| ArduCopter SITL | `V4.8.0-dev (1aa0c9c3)` (`Frame: QUAD/X`) | `logs/gz_launch.log` |
| Gazebo Sim | Server & GUI `v8.16.0` (`GZ_VERSION=harmonic`, `--force-version 8`) | `logs/gz_launch.log`, `logs/sesi-gazebo-ringkas.txt` |
| Engine Fisika Gazebo | `gz::physics::dartsim::Plugin` (`gz-physics-7`) | `logs/gz_launch.log` |
| Renderer Gazebo / RViz2 | `gz-rendering-ogre2`, OpenGL `4.6 (GLSL 4.6)` | `logs/gz_launch.log` |
| Model & World Simulasi | `iris` (`iris_with_standoffs` + `gimbal_small_3d`), `runway.sdf` | `logs/gz_launch.log` |

---

## 2. Instalasi Docker

> Referensi alur: [docs/02-setup-docker.md](docs/02-setup-docker.md). Hasil dan perintah di bawah dirangkum dari `catatan.md` dan `logs/sesi-2026-12-26-ringkas.txt`.

### 2.1 Inisialisasi Proyek
Berdasarkan `catatan.md`:
1. Membuat direktori proyek (`~/ardupilot-sitl-gazebo` pada log sesi awal, selanjutnya menggunakan `~/RisetBengawan` pada sesi Gazebo).
2. Menjalankan `git init`.
3. Membuat berkas `AGENTS.md`.

*(Belum pasti: keluaran perintah inisialisasi direktori proyek dan `git init` tidak terekam pada log ringkas.)*

### 2.2 Pemasangan Docker Engine pada Host
Docker Engine dipasang dari repositori resmi Docker, diikuti penambahan pengguna ke grup `docker` dan `reboot` agar keanggotaan grup aktif.

```bash
sudo apt install -y ca-certificates curl
sudo usermod -aG docker $USER
# lakukan reboot agar grup docker aktif
```

*(Belum pasti: perintah lengkap penambahan kunci GPG dan berkas repositori APT Docker tidak tampil pada `logs/sesi-2026-12-26-ringkas.txt` karena terpotong oleh proses pemadatan log. Pengujian `docker run hello-world` sebelum reboot menghasilkan galat izin pada `docker.sock`; setelah `reboot`, keluaran menunjukkan `Hello from Docker!`.)*

### 2.3 Pengujian Jaringan Container Bridge dan Aturan TTL
Pengujian awal konektivitas dari container bridge menghasilkan kehilangan paket total:
```bash
docker run --rm busybox ping -c 2 <IP_TUJUAN>
```
Keluaran (`logs/sesi-2026-12-26-ringkas.txt`):
```text
2 packets transmitted, 0 packets received, 100% packet loss
```
Sementara itu, pengujian langsung dari host (`ping -c 2 <IP_TUJUAN>`) berhasil dengan `0% packet loss`.

Pada `logs/sesi-2026-12-26-ringkas.txt` tercatat pengambilan antarmuka default:
```bash
IF=$(ip route show default | awk '{print $5; exit}')
```
*(Belum pasti: perintah `sudo iptables -t mangle -A PREROUTING -i $IF -j TTL --ttl-set 64` disarankan di `catatan.md` dengan catatan perlu dicek apakah benar dipakai; perintah tersebut tidak tampil secara utuh pada log ringkas, namun pengujian ulang `docker run --rm busybox ping -c 2 <IP_TUJUAN>` segera setelahnya berhasil dengan `2 packets transmitted, 2 packets received, 0% packet loss`. Persistensi aturan `iptables` setelah `reboot` juga belum pasti / tidak tercatat.)*

### 2.4 Pembuatan Image dan Container `ardupilot-dds`
1. Clone repositori `ArduPilot/ardupilot_dev_docker` di direktori home dan bangun image:
   ```bash
   cd
   git clone https://github.com/ArduPilot/ardupilot_dev_docker.git
   cd ~/ardupilot_dev_docker/docker
   docker build -t ardupilot/ardupilot-dev-ros -f Dockerfile_dev-ros .
   ```
   *(Catatan: pada `logs/sesi-2026-12-26-ringkas.txt` terlihat proses unduhan paket Ubuntu `jammy`, Gradle `BUILD SUCCESSFUL in 1m 13s`, serta instalasi dependensi Python termasuk `pymavlink-2.4.50` dan `dronecan-1.0.27`.)*
2. Buat direktori workspace host (`mkdir -p ~/ardu_ws`), aktifkan akses X11 (`xhost +local:docker`), lalu buat container `ardupilot-dds` dengan mode `--network host` dan pemetaan volume `~/ardu_ws` ke `/ardu_ws` (`catatan.md`).
3. Masuk ke container dan pasang paket tambahan yang belum tersedia pada image dasar:
   ```bash
   docker exec -it ardupilot-dds bash
   pip install -U MAVProxy
   apt update && apt install -y ros-humble-micro-ros-msgs
   ```
   *(Catatan: pada `logs/sesi-2026-12-26-ringkas.txt` tercatat peringatan `WARNING: Running pip as the 'root' user...`.)*
4. Dari host, simpan perubahan container ke image snapshot:
   ```bash
   docker commit ardupilot-dds ardupilot/ardupilot-dev-ros:with-msgs
   docker images
   docker ps -a
   ```

---

## 3. ArduPilot SITL

> Referensi alur: [docs/02-setup-docker.md](docs/02-setup-docker.md). Hasil build di bawah berasal dari `catatan.md` dan `logs/sesi-2026-12-26-ringkas.txt`.

### 3.1 Clone Repositori di dalam Container
Berdasarkan `catatan.md`, di dalam container `ardupilot-dds`:
```bash
mkdir -p /ardu_ws/src
cd /ardu_ws/src
git clone --recursive -b humble https://github.com/micro-ROS/micro-ROS-Agent.git micro_ros_agent
git clone --recurse-submodules https://github.com/ArduPilot/ardupilot.git
cd /ardu_ws/src/ardupilot && git submodule update --init --recursive
```
*(Belum pasti: baris perintah `git clone` untuk `micro_ros_agent` dan `ardupilot` tidak tampil utuh pada log ringkas, namun keberadaan direktori `/ardu_ws/src/ardupilot` terkonfirmasi pada prompt log.)*

### 3.2 Kompilasi ArduCopter SITL dengan Waf
Di dalam `/ardu_ws/src/ardupilot`:
```bash
./waf distclean
./waf configure --board sitl --enable-DDS
./waf copter
```
Hasil dari `logs/sesi-2026-12-26-ringkas.txt`:
- `'distclean' finished successfully (0.000s)`
- `'configure' finished successfully (3.588s)` (dengan `Enabling -Werror : yes`)
- `'copter' finished successfully (3m18.347s)` (hingga target `1526`)

Pengecekan ketersediaan toolchain dijalankan di log:
```bash
which microxrceddsgen mavproxy.py arm-none-eabi-gcc
```
*(Belum pasti: keluaran path dari perintah `which` tidak tersimpan pada versi ringkas log.)*

### 3.3 Kompilasi Workspace ROS 2 dengan `colcon`
```bash
cd /ardu_ws
source /opt/ros/humble/setup.bash
colcon build
```
Hasil dari `logs/sesi-2026-12-26-ringkas.txt`:
- `Summary: 4 packages finished [3min 13s]`
- Muncul peringatan non-fatal pada stderr: `CMake Warning (dev)` (`FindPackageHandleStandardArgs.cmake`) serta `warning: build_py: byte-compiling is disabled, skipping.` dan `warning: install_lib: byte-compiling is disabled, skipping.`

---

## 4. Gazebo

> Referensi alur: [docs/07-gazebo-with-sitl.md](docs/07-gazebo-with-sitl.md). Seluruh hasil dan galat di bawah berasal dari `catatan.md`, `logs/sesi-gazebo-ringkas.txt`, dan `logs/gz_launch.log`.

### 4.1 Persiapan GUI dan Pemasangan Gazebo Harmonic
1. Di host, aktifkan akses tampilan X11 sebelum menjalankan container atau simulasi:
   ```bash
   xhost +local:docker
   ```
2. Masuk ke container `ardupilot-dds`, perbarui daftar paket (`apt update`), dan pasang Gazebo Harmonic (`gz-harmonic`).
3. Pengujian awal instalasi Gazebo dilakukan dengan:
   ```bash
   gz sim --versions
   gz sim -v4 shapes.sdf
   ```
   *(Catatan: keluaran versi spesifik dari `gz sim --versions` tidak tampil pada log ringkas, tetapi `logs/gz_launch.log` mencatat `Gazebo Sim Server v8.16.0` dan `Gazebo Sim GUI v8.16.0`.)*

### 4.2 Import Paket, Dependensi, dan `rosdep`
Di dalam container `ardupilot-dds`:
1. Memasang `python3-vcstool` dan `python3-rosdep`:
   ```bash
   apt install -y python3-vcstool python3-rosdep
   ```
2. Membuat direktori `/etc/ros/rosdep/sources.list.d` dan menjalankan `rosdep update` (muncul peringatan: `Warning: running 'rosdep update' as root is not recommended.`).
3. Memasang dependensi pengembangan Python dan multimedia (`apt install -y python3-dev python3-numpy python3-pip python3-setuptools ...`). Pada sesi ini, laptop sempat mengalami *crash* saat `apt install`; setelah container dijalankan ulang (`docker start ardupilot-dds`), status paket dipulihkan dengan:
   ```bash
   dpkg --configure -a
   ```
   kemudian perintah `apt install` dilanjutkan hingga selesai.
4. Mengatur variabel lingkungan dan memasang dependensi workspace:
   ```bash
   source /opt/ros/humble/setup.bash
   export GZ_VERSION=harmonic
   rosdep update
   rosdep install --from-paths src --ignore-src -y
   ```

*(Belum pasti: perintah `vcs import` dan daftar lengkap paket pada `apt install` di atas tidak tercatat secara utuh di `logs/sesi-gazebo-ringkas.txt` karena terpotong oleh baris lanjutan `\`, sehingga hanya merujuk pada alur di [docs/07-gazebo-with-sitl.md](docs/07-gazebo-with-sitl.md).)*

### 4.3 Kompilasi Paket Gazebo dengan `colcon`
```bash
cd /ardu_ws
colcon build
source /ardu_ws/install/setup.bash
```
Hasil dari `logs/sesi-gazebo-ringkas.txt`:
- `Summary: 13 packages finished [3min 22s]`
- Muncul peringatan non-fatal:
  - `CMake Warning at /opt/ros/humble/share/ament_cmake_pclint/cmake/ament_pclint.cmake:117`
  - Peringatan *deprecated* pada `/ardu_ws/src/sdformat_urdf/sdformat_urdf/src/sdformat_urdf.cpp` terkait `sdf::v14::Joint::ChildLinkName()` dan `ParentLinkName()`.

*(Catatan pengecekan paket: menjalankan `ros2 pkg prefix` dengan beberapa argumen sekaligus menghasilkan galat `ros2: error: unrecognized arguments: ardupilot_gazebo ros_gz_sim`.)*

### 4.4 Konfigurasi Path Resource Model dan Snapshot Image
Berdasarkan `catatan.md`, agar model Iris beserta gimbal dapat ditemukan oleh `sdformat_urdf` dan Gazebo, direktori `share` milik `ardupilot_gazebo` harus ditambahkan ke `GZ_SIM_RESOURCE_PATH`, kemudian `SDF_PATH` disamakan dengan `GZ_SIM_RESOURCE_PATH`:
```bash
export GZ_SIM_RESOURCE_PATH="${GZ_SIM_RESOURCE_PATH}:/ardu_ws/install/ardupilot_gazebo/share"
export SDF_PATH="$GZ_SIM_RESOURCE_PATH"
```
*(Belum pasti: pada `logs/sesi-gazebo-ringkas.txt` terlihat perintah `docker exec ardupilot-dds bash -c 'cat >> ~/.bashrc << "EOF"'` untuk menyimpan konfigurasi secara permanen, namun isi lengkap baris yang ditulis ke `~/.bashrc` tidak terekam pada log ringkas.)*

Setelah instalasi dan build berhasil, container di-commit ke image baru dari host:
```bash
docker commit ardupilot-dds ardupilot/ardupilot-dev-ros:with-gz
```

---

## 5. Cara Menjalankan

### 5.1 Menjalankan SITL + ROS 2 DDS (Tanpa Gazebo)
Di dalam container `ardupilot-dds` (`logs/sesi-2026-12-26-ringkas.txt`):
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
    sim_address:=<IP_LOKAL> \
    master:=tcp:<IP_LOKAL>:5760 \
    sitl:=<IP_LOKAL>:5501
```

### 5.2 Menjalankan SITL dengan Peta dan Konsol MAVProxy
Berdasarkan `catatan.md`:
```bash
./Tools/autotest/sim_vehicle.py -v ArduCopter -N --console --map
```
*(Belum pasti: direktori kerja dan keluaran eksekusi perintah ini tidak terekam pada log ringkas. Jika peta tidak tampil, lihat bagian Kendala–Penyebab–Solusi.)*

### 5.3 Menjalankan Simulasi Gazebo + ArduPilot SITL + ROS 2 (DDS)
1. Di **host**, pastikan izin tampilan X11 aktif:
   ```bash
   xhost +local:docker
   ```
2. Di dalam **container** `ardupilot-dds`, pastikan `GZ_VERSION`, `GZ_SIM_RESOURCE_PATH`, dan `SDF_PATH` telah diatur serta workspace telah di-source, lalu jalankan:
   ```bash
   source /opt/ros/humble/setup.bash
   source /ardu_ws/install/setup.bash
   ros2 launch ardupilot_gz_bringup iris_runway.launch.py rviz:=true use_gz_tf:=true
   ```
Berdasarkan `logs/gz_launch.log`, peluncuran ini menjalankan komponen berikut:
- `gz sim` (server & GUI `v8.16.0`) memuat world `runway.sdf` dengan plugin `dartsim` dan `ogre2`.
- `robot_state_publisher` dan `create` (`ros_gz_sim`) untuk melakukan *spawn* entitas `iris` (`OK creation of entity.`).
- `parameter_bridge` (`ros_gz_bridge`) yang menjembatani `/clock`, `joint_states`, `odometry`, `gz/tf`, `gz/tf_static`, `camera/image`, `camera/camera_info`, `air_pressure`, `imu`, `magnetometer`, `navsat`, `gpsfix`, dan `battery`.
- `micro_ros_agent` (`udp4`, `dds`, port `2019`, namespace `/iris`).
- `arducopter` (model `json`, antarmuka kontrol `<IP_LOKAL>:9002`, `SERIAL0` TCP `5760`, `SERIAL1` TCP `5762`, `SERIAL2` TCP `5763`, `Irlock` port `9005`, `sysid=1`).
- `mavproxy.py` (`master tcp:<IP_LOKAL>:5760`, `sitl <IP_LOKAL>:5501`, `out <IP_LOKAL>:14550`, `out <IP_LOKAL>:14551`).
- `rviz2` dan `relay`.
- `GstCameraPlugin` mengalirkan video kamera ke `<IP_LOKAL>:5600`.

### 5.4 Membersihkan Proses Sisa Simulasi
Apabila proses simulasi sebelumnya masih tertahan setelah gagal atau dihentikan, bersihkan di dalam container (`logs/sesi-gazebo-ringkas.txt`):
```bash
pkill -9 -f "gz sim"; pkill -9 -f arducopter; pkill -9 -f micro_ros_agent; pkill -9 -f ros_gz
```

---

## 6. Verifikasi

| Pemeriksaan | Perintah / Metode | Hasil yang Tercatat | Sumber / Status |
| --- | --- | --- | --- |
| Docker berjalan | `docker run hello-world` | `Hello from Docker!` (setelah `reboot`) | `logs/sesi-2026-12-26-ringkas.txt` |
| Konektivitas container bridge | `docker run --rm busybox ping -c 2 <IP_TUJUAN>` | `2 packets transmitted, 2 packets received, 0% packet loss` | `logs/sesi-2026-12-26-ringkas.txt` |
| Kompilasi ArduCopter SITL | `./waf configure --board sitl --enable-DDS` & `./waf copter` | `configure` sukses (`3.588s`), `copter` sukses (`3m18.347s`) | `logs/sesi-2026-12-26-ringkas.txt` |
| Kompilasi workspace SITL + DDS | `colcon build` | `Summary: 4 packages finished [3min 13s]` | `logs/sesi-2026-12-26-ringkas.txt` |
| Node ROS 2 (SITL tanpa Gazebo) | `ros2 node list` | Menampilkan `/ap` (`micro_ros_agent` tidak tampil di daftar node) | `catatan.md` *(keluaran mentah tidak ada di log ringkas)* |
| Proses `micro_ros_agent` | `ps aux \| grep [m]icro_ros_agent` | Proses berjalan pada UDP port `2019` | `catatan.md` *(keluaran mentah tidak ada di log ringkas)* |
| Topik `/ap/*` dan `/ap/time` | `ros2 topic list` & `ros2 topic echo /ap/time --once` | Topik `/ap/*` muncul dan `/ap/time` mengirim data | `catatan.md` *(keluaran mentah tidak ada di log ringkas)* |
| Kompilasi paket Gazebo | `colcon build` | `Summary: 13 packages finished [3min 22s]` | `logs/sesi-gazebo-ringkas.txt` |
| Spawn model `iris` di Gazebo | `ros2 launch ardupilot_gz_bringup iris_runway.launch.py ...` | `OK creation of entity.`, `create-8: process has finished cleanly` | `logs/gz_launch.log`, `logs/sesi-gazebo-ringkas.txt` |
| Inisialisasi DDS & ArduCopter (Gazebo) | Log `gz_launch.log` | `AP: ArduCopter V4.8.0-dev (1aa0c9c3)`, `AP: ArduPilot Ready`, `session established` (`client_key: 0xAD000001`), `AP: DDS: Initialization passed`, `Received 1447 parameters`, `Saved 1437 parameters to mav.parm`, `EKF3 IMU0/IMU1 is using GPS` | `logs/gz_launch.log` |
| Respons kendali & penerbangan (Gazebo) | Log `gz_launch.log` & `catatan.md` | Mode `GUIDED` (`ACCEPTED`), `ARMED`, `NAV_TAKEOFF: ACCEPTED`, mencapai `height 15`, mode `RTL` (`ACCEPTED`), turun ke `height 5`, `DISARMED`; status akhir: *Gazebo + SITL berjalan, drone bergerak* | `logs/gz_launch.log`, `catatan.md` |

> **Belum pasti:** Pemeriksaan eksplisit `ros2 node list` dan `ros2 topic list` pada saat simulasi Gazebo berjalan, serta nilai parameter `DDS_ENABLE` dan `DDS_DOMAIN_ID`, tidak tercatat dalam log ringkas maupun `logs/gz_launch.log`.

---

## 7. Troubleshooting (Kendala, Penyebab, dan Solusi)

| No. | Kendala / Gejala (dari `logs/` & `catatan.md`) | Penyebab | Solusi | Status / Catatan |
| --- | --- | --- | --- | --- |
| 1 | `permission denied while trying to connect to the docker API at unix:///var/run/docker.sock` | Keanggotaan grup `docker` belum aktif pada sesi pengguna saat itu (`catatan.md`). | Jalankan `sudo usermod -aG docker $USER`, periksa dengan `groups` atau `getent group docker`, lalu lakukan `reboot`. | Terverifikasi: `docker run hello-world` berhasil setelah `reboot`. |
| 2 | `docker run --rm busybox ping -c 2 <IP_TUJUAN>` menghasilkan `2 packets transmitted, 0 packets received, 100% packet loss`. | Pembatasan TTL jaringan pada host/jaringan lokal (*belum pasti* apakah nilai `ttl=1` tertulis di log ringkas; tercatat di `README.md` sebelumnya dan `docs/`). | Disarankan menerapkan aturan TTL pada `iptables`: `sudo iptables -t mangle -A PREROUTING -i <interface> -j TTL --ttl-set 64`. | **Perlu diverifikasi:** `catatan.md` mencatat perlunya pengecekan apakah aturan ini benar dijalankan; setelah langkah pengambilan `IF`, ping kembali `0% packet loss`. Persistensi setelah `reboot` belum tercatat. |
| 3 | `micro_ros_agent` tidak muncul pada keluaran `ros2 node list` (hanya `/ap` yang tampil). | Perilaku node agent sehingga tidak tercantum sebagai node ROS 2 biasa dalam keluaran `ros2 node list`. | Verifikasi menggunakan `ps aux \| grep [m]icro_ros_agent` dan `ros2 topic echo /ap/time --once`. | Terverifikasi (`catatan.md`): agent berjalan di UDP port `2019` dan `/ap/time` mengirim data. |
| 4 | Daftar `ros2 node list` kosong dan topik `/ap/time` tidak tersedia. | Proses ArduPilot SITL sedang tidak berjalan (`catatan.md`). | Jalankan kembali perintah peluncuran SITL (`ros2 launch ardupilot_sitl sitl_dds_udp.launch.py ...`). | Terdokumentasi pada `catatan.md`. |
| 5 | Peta (`--map`) tidak muncul saat menjalankan `./Tools/autotest/sim_vehicle.py -v ArduCopter -N --console --map`. | Akses tampilan GUI X11 dari container belum diizinkan atau pustaka GUI belum lengkap (`catatan.md`). | Jalankan `xhost +local:docker` pada **host** dan periksa ketersediaan pustaka GUI (`wx`, `opencv`) di dalam **container**. | **Belum pasti:** hasil pengujian ulang setelah perbaikan serta ketersediaan pustaka `wx` tidak tercatat di log. |
| 6 | Laptop mengalami *crash* saat menjalankan `apt install` paket dependensi Gazebo di dalam container. | Gangguan sistem pada host ketika instalasi paket sedang berlangsung (`catatan.md` & `logs/sesi-gazebo-ringkas.txt`). | Jalankan kembali container (`docker start ardupilot-dds`), lalu jalankan `dpkg --configure -a` sebelum mengulangi `apt install`. | Terverifikasi pada `logs/sesi-gazebo-ringkas.txt`. |
| 7 | `ros2: error: unrecognized arguments: ardupilot_gazebo ros_gz_sim` saat menjalankan `ros2 pkg prefix`. | Perintah `ros2 pkg prefix` hanya menerima satu nama paket pada setiap pemanggilan (`catatan.md`). | Jalankan `ros2 pkg prefix` secara terpisah untuk masing-masing paket. | Terverifikasi pada `catatan.md` dan `logs/sesi-gazebo-ringkas.txt`. |
| 8 | Model Iris tidak muncul di Gazebo; `robot_state_publisher` gagal (`exit code -6`) dengan galat `Unable to find uri[package://ardupilot_gazebo/models/iris_with_standoffs]` dan `gimbal_small_3d`, `sdf::findFile()` callback kosong, serta `create-8` gagal (`exit code 255`: `Failed to get XML from topic [robot_description]`). | Penetapan `SDF_PATH` saja tidak mencukupi untuk menyelesaikan URI model `package://ardupilot_gazebo/...` (`catatan.md`). | Tambahkan direktori `share` milik `ardupilot_gazebo` (`/ardu_ws/install/ardupilot_gazebo/share`) ke `GZ_SIM_RESOURCE_PATH`, lalu tetapkan `SDF_PATH=$GZ_SIM_RESOURCE_PATH`. | Terverifikasi pada `catatan.md` dan `logs/gz_launch.log` (`OK creation of entity.`). |
| 9 | Muncul `Got COMMAND_ACK: DO_LAND_START: FAILED`, `AP: Unable to start landing sequence`, dan `AP: Mode change to AUTO RTL failed: No landing sequence found`, serta beberapa `NAV_TAKEOFF: FAILED`. | **Belum pasti / tidak tercatat** (kemungkinan terkait ketiadaan misi *landing sequence* atau urutan perintah mode; tidak dikonfirmasi pada `catatan.md`). | Gunakan perintah mode `RTL` langsung (pada log berikutnya `DO_SET_MODE` ke `RTL` dan `NAV_TAKEOFF` selanjutnya berstatus `ACCEPTED` hingga `DISARMED`). | Tercatat pada `logs/gz_launch.log`. |
| 10 | Galat penghentian (`process has died [exit code -2]` pada `arducopter`, `micro_ros_agent`, `gz sim`, serta `exit code 1` pada `mavproxy.py`). | Terjadi ketika proses peluncuran dihentikan secara manual (`Ctrl+C`) atau akibat kegagalan `robot_state_publisher`. | Jika masih terdapat proses sisa, bersihkan dengan `pkill -9 -f "gz sim"; pkill -9 -f arducopter; pkill -9 -f micro_ros_agent; pkill -9 -f ros_gz`. | Tercatat pada `logs/sesi-2026-12-26-ringkas.txt` dan `logs/sesi-gazebo-ringkas.txt`. |
| 11 | Peringatan non-fatal pada log build dan runtime: `Failed to download /SRTM3/filelist_python`, `XML Element[gz_frame_id] ... not defined in SDF`, `SDFormat link ... has a <sensor>`, `kdl_parser` root link inertia, `amdgpu: os_same_file_description`, `QStandardPaths: XDG_RUNTIME_DIR not set`, `ArduPilot controller has reset`, `paramftp: bad count 1437 should be 1427`, serta peringatan `deprecated` pada `sdformat_urdf.cpp`. | Peringatan kompatibilitas bawaan pustaka, lingkungan `root` container, dan parser SDF/URDF; tidak menghentikan simulasi. | Tidak memerlukan tindakan perbaikan khusus selama entitas `iris` berhasil di-*spawn*, DDS terinisialisasi, dan drone merespons perintah. | Tercatat pada `logs/sesi-2026-12-26-ringkas.txt`, `logs/sesi-gazebo-ringkas.txt`, dan `logs/gz_launch.log`. |
