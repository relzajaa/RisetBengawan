# Dokumentasi Instalasi, Konfigurasi, dan Verifikasi ArduPilot SITL + ROS 2 (DDS) + Gazebo

Dokumentasi ini disusun dalam bahasa Indonesia formal untuk memandu proses instalasi, konfigurasi, menjalankan simulasi, verifikasi, dan penanganan kendala ArduPilot SITL, ROS 2 Humble (DDS), serta Gazebo Harmonic di dalam container Docker.

---

## 1. Spesifikasi

| Komponen | Nilai |
| --- | --- |
| Perangkat | HP EliteBook 845 G8 (`Relz-HP-EliteBook-845-G8-Notebook-PC`) |
| Sistem Operasi Host | Ubuntu `noble` (24.04), `amd64` (dualboot) |
| GPU | AMD Renoir (`amdgpu`) |
| Antarmuka Jaringan Default | `wlp1s0` |
| Docker Engine (`docker-ce`) | `5:29.10.2-1~ubuntu.24.04~noble` |
| Docker CLI (`docker-ce-cli`) | `5:29.10.2-1~ubuntu.24.04~noble` |
| `containerd.io` | `2.4.3-1~ubuntu.24.04~noble` |
| `docker-buildx-plugin` | `0.39.1-1~ubuntu.24.04~noble` |
| `docker-compose-plugin` | `5.8.1-1~ubuntu.24.04~noble` |
| Sistem Operasi Container | Ubuntu `jammy` (22.04), `amd64`, Python `3.10` (`cp310`) |
| Distribusi ROS 2 | ROS 2 Humble (`/opt/ros/humble/setup.bash`) |
| Image Docker Dasar | `ardupilot/ardupilot-dev-ros` (`Dockerfile_dev-ros`) |
| Image Docker Snapshot 1 | `ardupilot/ardupilot-dev-ros:with-msgs` |
| Image Docker Snapshot 2 | `ardupilot/ardupilot-dev-ros:with-gz` |
| Nama Container | `ardupilot-dds` (`--network host`, workspace `~/ardu_ws` → `/ardu_ws`) |
| `pymavlink` / `dronecan` | `pymavlink-2.4.50`, `dronecan-1.0.27` |
| `micro_ros_agent` | Branch `humble` |
| ArduCopter SITL | `V4.8.0-dev (1aa0c9c3)` (`Frame: QUAD/X`) |
| Gazebo Sim | Server & GUI `v8.16.0` (`GZ_VERSION=harmonic`, `--force-version 8`) |
| Engine Fisika Gazebo | `gz::physics::dartsim::Plugin` (`gz-physics-7`) |
| Renderer Gazebo / RViz2 | `gz-rendering-ogre2`, OpenGL `4.6 (GLSL 4.6)` |
| Model & World Simulasi | `iris` (`iris_with_standoffs` + `gimbal_small_3d`), `runway.sdf` |

---

## 2. Instalasi Docker

> Seluruh perintah pada bagian ini menggunakan repositori resmi Docker untuk **Ubuntu**.

### 2.1 Inisialisasi Proyek
1. Buat direktori proyek dan masuk ke dalamnya.
2. Jalankan `git init`.
3. Buat berkas `AGENTS.md`.

### 2.2 Pemasangan Docker Engine pada Host (Ubuntu)
```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker $USER
```
Lakukan `reboot` agar keanggotaan grup `docker` aktif, kemudian uji instalasi:
```bash
docker run hello-world
```
Hasil: menampilkan `Hello from Docker!`.

### 2.3 Pengujian Jaringan Container Bridge dan Aturan TTL
Uji konektivitas dari container bridge:
```bash
docker run --rm busybox ping -c 2 8.8.8.8
```
Pada pengujian awal diperoleh `2 packets transmitted, 0 packets received, 100% packet loss`, sedangkan `ping -c 2 8.8.8.8` dari host berhasil dengan `0% packet loss`.

Pengambilan antarmuka default dan penerapan aturan TTL:
```bash
IF=$(ip route show default | awk '{print $5; exit}')
sudo iptables -t mangle -A PREROUTING -i $IF -j TTL --ttl-set 64
```
Pengujian ulang `docker run --rm busybox ping -c 2 8.8.8.8` berhasil dengan `2 packets transmitted, 2 packets received, 0% packet loss`.

### 2.4 Build Image dan Pembuatan Container `ardupilot-dds`
1. **\[host\]** Clone repositori `ArduPilot/ardupilot_dev_docker` dan bangun image:
   ```bash
   cd
   git clone https://github.com/ArduPilot/ardupilot_dev_docker.git
   cd ~/ardupilot_dev_docker/docker
   docker build -t ardupilot/ardupilot-dev-ros -f Dockerfile_dev-ros .
   ```
2. **\[host\]** Buat direktori workspace, izinkan akses X11, dan buat container:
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
3. **\[container\]** Masuk ke container, pasang paket yang belum tersedia di image dasar, dan atur auto-source ROS 2:
   ```bash
   docker exec -it ardupilot-dds bash
   pip install -U MAVProxy
   apt update && apt install -y ros-humble-micro-ros-msgs
   echo 'source /opt/ros/humble/setup.bash' >> ~/.bashrc
   echo '[ -f /ardu_ws/install/setup.bash ] && source /ardu_ws/install/setup.bash' >> ~/.bashrc
   ```
4. **\[host\]** Simpan perubahan container ke image snapshot:
   ```bash
   docker commit ardupilot-dds ardupilot/ardupilot-dev-ros:with-msgs
   docker images
   docker ps -a
   ```

---

## 3. ArduPilot SITL

### 3.1 Clone Repositori di dalam Container
**\[container\]** Clone `micro_ros_agent` (branch `humble`) dan `ardupilot` beserta submodulnya di `/ardu_ws/src`:
```bash
cd /ardu_ws
mkdir -p src
cd /ardu_ws/src
git clone --recursive -b humble https://github.com/micro-ROS/micro-ROS-Agent.git micro_ros_agent
git clone --recurse-submodules https://github.com/ArduPilot/ardupilot.git
cd /ardu_ws/src/ardupilot && git submodule update --init --recursive
```

> **Catatan:** Jangan menjalankan `install-prereqs-ubuntu.sh` di dalam container sebagai `root`. Seluruh toolchain dasar (`arm-none-eabi-gcc`, `microxrceddsgen`, dan lainnya) sudah tersedia pada image.

### 3.2 Kompilasi ArduCopter SITL dengan Waf
**\[container\]**
```bash
cd /ardu_ws/src/ardupilot
./waf distclean
./waf configure --board sitl --enable-DDS
./waf copter
```
Hasil:
- `'distclean' finished successfully (0.000s)`
- `'configure' finished successfully (3.588s)` (`Enabling -Werror : yes`)
- `'copter' finished successfully (3m18.347s)`

### 3.3 Kompilasi Workspace ROS 2 dengan `colcon`
**\[container\]**
```bash
cd /ardu_ws
source /opt/ros/humble/setup.bash
colcon build
```
Hasil: `Summary: 4 packages finished [3min 13s]`. Terdapat peringatan non-fatal pada stderr berupa `CMake Warning (dev)` serta peringatan *byte-compiling* Python yang dinonaktifkan.

---

## 4. Gazebo

### 4.1 Persiapan GUI dan Pemasangan Gazebo Harmonic
1. **\[host\]** Aktifkan izin tampilan X11 (ulangi setiap setelah `reboot` atau sesi desktop baru):
   ```bash
   xhost +local:docker
   ```
2. **\[container\]** Pasang `gz-harmonic` dari repositori resmi OSRF dan tetapkan `GZ_VERSION=harmonic`:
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
3. **\[container\]** Uji instalasi awal Gazebo:
   ```bash
   gz sim --versions
   gz sim -v4 shapes.sdf
   ```

### 4.2 Import Repositori Gazebo
**\[container\]**
```bash
apt install -y python3-vcstool python3-rosdep
cd /ardu_ws
export GZ_VERSION=harmonic

vcs import --input https://raw.githubusercontent.com/ArduPilot/ardupilot_gz/main/ros2_gz.repos --recursive --skip-existing src
```

### 4.3 Konfigurasi `00-gazebo.list`, `rosdep`, dan Paket Dependensi
**\[container\]**
```bash
mkdir -p /etc/ros/rosdep/sources.list.d
wget https://raw.githubusercontent.com/osrf/osrf-rosdep/master/gz/00-gazebo.list -O /etc/ros/rosdep/sources.list.d/00-gazebo.list

apt update
rosdep update

cd /ardu_ws
source /opt/ros/humble/setup.bash
export GZ_VERSION=harmonic
rosdep install --from-paths src --ignore-src -y

apt install -y \
  python3-dev python3-numpy python3-pip python3-setuptools \
  libopencv-dev rapidjson-dev \
  libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev \
  gstreamer1.0-plugins-bad gstreamer1.0-libav gstreamer1.0-gl
```

Apabila proses `apt install` terhenti akibat laptop *crash*, nyalakan ulang container lalu pulihkan konfigurasi paket terlebih dahulu sebelum mengulangi instalasi:
```bash
docker start ardupilot-dds
docker exec -it ardupilot-dds bash
dpkg --configure -a
```

### 4.4 Kompilasi Paket Gazebo dengan `colcon`
**\[container\]**
```bash
cd /ardu_ws
source /opt/ros/humble/setup.bash
export GZ_VERSION=harmonic

colcon build --packages-up-to ardupilot_gz_bringup \
  --cmake-args -DPython3_EXECUTABLE=/usr/bin/python3
source /ardu_ws/install/setup.bash
```
Pada sesi instalasi, kompilasi selesai dengan hasil `Summary: 13 packages finished [3min 22s]`.

### 4.5 Konfigurasi Path Resource Model dan Snapshot Image
**\[container\]** Agar model `iris_with_standoffs` dan `gimbal_small_3d` dapat ditemukan oleh `sdformat_urdf` dan Gazebo, tambahkan direktori `share` milik `ardupilot_gazebo` ke `GZ_SIM_RESOURCE_PATH`, lalu samakan `SDF_PATH`:
```bash
export GZ_SIM_RESOURCE_PATH="${GZ_SIM_RESOURCE_PATH}:/ardu_ws/install/ardupilot_gazebo/share"
export SDF_PATH="$GZ_SIM_RESOURCE_PATH"
```
**\[host\]** Simpan perubahan container ke image snapshot:
```bash
docker commit ardupilot-dds ardupilot/ardupilot-dev-ros:with-gz
```

---

## 5. Cara Menjalankan

### 5.1 SITL + ROS 2 DDS (Tanpa Gazebo)
**\[container\]**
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

### 5.2 SITL dengan Peta dan Konsol MAVProxy
**\[container\]**
```bash
./Tools/autotest/sim_vehicle.py -v ArduCopter -N --console --map
```
Peta MAVProxy telah berhasil ditampilkan pada sesi pengujian.

### 5.3 Gazebo + ArduPilot SITL + ROS 2 (DDS)
1. **\[host\]** Pastikan akses X11 aktif:
   ```bash
   xhost +local:docker
   ```
2. **\[container\]** Jalankan simulasi Iris pada world `runway.sdf`:
   ```bash
   source /opt/ros/humble/setup.bash
   source /ardu_ws/install/setup.bash
   export GZ_VERSION=harmonic
   export GZ_SIM_RESOURCE_PATH="${GZ_SIM_RESOURCE_PATH}:/ardu_ws/install/ardupilot_gazebo/share"
   export SDF_PATH="$GZ_SIM_RESOURCE_PATH"

   ros2 launch ardupilot_gz_bringup iris_runway.launch.py rviz:=true use_gz_tf:=true
   ```
Peluncuran ini menjalankan `gz sim` (server & GUI `v8.16.0`), `robot_state_publisher`, `create` (`ros_gz_sim`), `parameter_bridge` (`ros_gz_bridge`), `micro_ros_agent` (UDP port `2019`, namespace `/iris`), `arducopter` (antarmuka JSON `127.0.0.1:9002`, TCP `5760`/`5762`/`5763`), `mavproxy.py` (`master tcp:127.0.0.1:5760`, `sitl 127.0.0.1:5501`, `out 127.0.0.1:14550`, `out 127.0.0.1:14551`), `rviz2`, dan `relay`. Plugin `GstCameraPlugin` mengalirkan video ke `127.0.0.1:5600`.

### 5.4 Cara Terbang (Pengujian via MAVProxy)
Setelah simulasi Gazebo + SITL siap dan EKF3 terinisialisasi, hubungkan MAVProxy pada terminal lain di dalam container atau host:
```bash
mavproxy.py --master=udp:127.0.0.1:14550
```
Kemudian jalankan urutan perintah berikut pada prompt MAVProxy untuk lepas landas dan mendarat:
```text
mode guided
arm throttle
takeoff 5
mode land
```

### 5.5 Membersihkan Proses Sisa Simulasi
Apabila terdapat proses simulasi yang masih tertahan:
```bash
pkill -9 -f "gz sim"; pkill -9 -f arducopter; pkill -9 -f micro_ros_agent; pkill -9 -f ros_gz
```

---

## 6. Verifikasi

| Pemeriksaan | Perintah / Metode | Hasil |
| --- | --- | --- |
| Docker berjalan | `docker run hello-world` | `Hello from Docker!` |
| Konektivitas container bridge | `docker run --rm busybox ping -c 2 8.8.8.8` | `2 packets transmitted, 2 packets received, 0% packet loss` |
| Kompilasi ArduCopter SITL | `./waf configure --board sitl --enable-DDS` & `./waf copter` | `configure` sukses (`3.588s`), `copter` sukses (`3m18.347s`) |
| Kompilasi workspace SITL + DDS | `colcon build` | `Summary: 4 packages finished [3min 13s]` |
| Node ROS 2 (SITL tanpa Gazebo) | `ros2 node list` | Menampilkan `/ap` (`micro_ros_agent` tidak tampil di daftar node) |
| Proses `micro_ros_agent` | `ps aux \| grep [m]icro_ros_agent` | Proses berjalan pada UDP port `2019` |
| Topik `/ap/*` dan `/ap/time` | `ros2 topic list` & `ros2 topic echo /ap/time --once` | Topik `/ap/*` muncul dan `/ap/time` mengirim data |
| Peta MAVProxy | `sim_vehicle.py -v ArduCopter -N --console --map` | Peta berhasil ditampilkan |
| Kompilasi paket Gazebo | `colcon build` | `Summary: 13 packages finished [3min 22s]` |
| Spawn model `iris` di Gazebo | `ros2 launch ardupilot_gz_bringup iris_runway.launch.py ...` | `OK creation of entity.`, `create-8: process has finished cleanly` |
| Inisialisasi DDS & ArduCopter (Gazebo) | Output launch Gazebo | `AP: ArduCopter V4.8.0-dev (1aa0c9c3)`, `AP: ArduPilot Ready`, `session established` (`client_key: 0xAD000001`), `AP: DDS: Initialization passed`, `Received 1447 parameters`, `Saved 1437 parameters to mav.parm`, `EKF3 IMU0/IMU1 is using GPS` |
| Respons kendali & penerbangan (Gazebo) | Output launch & observasi simulasi | Mode `GUIDED` (`ACCEPTED`), `ARMED`, `NAV_TAKEOFF: ACCEPTED`, mencapai `height 15`, mode `RTL` (`ACCEPTED`), turun ke `height 5`, `DISARMED`; Gazebo + SITL berjalan dan drone bergerak |

---

## 7. Troubleshooting (Kendala, Penyebab, dan Solusi)

| No. | Kendala / Gejala | Penyebab | Solusi |
| --- | --- | --- | --- |
| 1 | `permission denied while trying to connect to the docker API at unix:///var/run/docker.sock` | Keanggotaan grup `docker` belum aktif pada sesi pengguna saat itu. | Jalankan `sudo usermod -aG docker $USER`, periksa dengan `groups` atau `getent group docker`, lalu lakukan `reboot`. |
| 2 | `docker run --rm busybox ping -c 2 8.8.8.8` menghasilkan `2 packets transmitted, 0 packets received, 100% packet loss`. | Paket masuk dari jaringan host mengalami pembatasan TTL sehingga gagal diteruskan ke container bridge. | Terapkan aturan TTL pada `iptables` di host: `sudo iptables -t mangle -A PREROUTING -i <interface> -j TTL --ttl-set 64`. |
| 3 | `micro_ros_agent` tidak muncul pada keluaran `ros2 node list` (hanya `/ap` yang tampil). | Node agent tidak tercantum sebagai node ROS 2 biasa pada daftar node. | Verifikasi dengan `ps aux \| grep [m]icro_ros_agent` dan `ros2 topic echo /ap/time --once`. |
| 4 | Daftar `ros2 node list` kosong dan topik `/ap/time` tidak tersedia. | Proses ArduPilot SITL sedang tidak berjalan. | Jalankan kembali perintah peluncuran SITL (`ros2 launch ardupilot_sitl sitl_dds_udp.launch.py ...`). |
| 5 | Peta (`--map`) tidak muncul saat menjalankan `sim_vehicle.py -v ArduCopter -N --console --map`. | Akses tampilan GUI X11 dari container belum diizinkan atau pustaka GUI belum lengkap. | Jalankan `xhost +local:docker` di **host** dan periksa ketersediaan pustaka GUI (`wx`, `opencv`) di dalam **container**. |
| 6 | Laptop mengalami *crash* saat menjalankan `apt install` paket dependensi Gazebo di dalam container. | Gangguan sistem pada host ketika instalasi paket sedang berlangsung. | Jalankan ulang container (`docker start ardupilot-dds`), lalu jalankan `dpkg --configure -a` sebelum melanjutkan `apt install`. |
| 7 | `ros2: error: unrecognized arguments: ardupilot_gazebo ros_gz_sim` saat menjalankan `ros2 pkg prefix`. | Perintah `ros2 pkg prefix` hanya menerima satu nama paket pada setiap pemanggilan. | Jalankan `ros2 pkg prefix` secara terpisah untuk masing-masing paket. |
| 8 | Model Iris tidak muncul di Gazebo; `robot_state_publisher` gagal (`exit code -6`) dengan galat `Unable to find uri[package://ardupilot_gazebo/models/iris_with_standoffs]` dan `gimbal_small_3d`, serta `create-8` gagal (`exit code 255`: `Failed to get XML from topic [robot_description]`). | Penetapan `SDF_PATH` saja tidak mencukupi untuk menyelesaikan URI model `package://ardupilot_gazebo/...`. | Tambahkan `/ardu_ws/install/ardupilot_gazebo/share` ke `GZ_SIM_RESOURCE_PATH`, lalu tetapkan `SDF_PATH=$GZ_SIM_RESOURCE_PATH`. |
| 9 | Muncul `Got COMMAND_ACK: DO_LAND_START: FAILED`, `AP: Unable to start landing sequence`, dan `AP: Mode change to AUTO RTL failed: No landing sequence found`, serta beberapa `NAV_TAKEOFF: FAILED`. | Ketiadaan urutan misi pendaratan otomatis untuk `AUTO RTL` atau waktu perintah belum sesuai kondisi kendaraan. | Gunakan perintah mode `RTL` langsung atau `mode land` melalui MAVProxy setelah kendaraan berada pada mode `GUIDED` dan kondisi siap terbang. |
| 10 | Galat penghentian (`process has died [exit code -2]` pada `arducopter`, `micro_ros_agent`, `gz sim`, serta `exit code 1` pada `mavproxy.py`). | Terjadi ketika peluncuran dihentikan secara manual (`Ctrl+C`) atau akibat kegagalan `robot_state_publisher`. | Bersihkan proses sisa menggunakan `pkill -9 -f "gz sim"; pkill -9 -f arducopter; pkill -9 -f micro_ros_agent; pkill -9 -f ros_gz`. |
| 11 | Peringatan non-fatal saat build dan runtime (`Failed to download /SRTM3/filelist_python`, `XML Element[gz_frame_id] ... not defined in SDF`, `SDFormat link ... has a <sensor>`, `kdl_parser` root link inertia, `amdgpu: os_same_file_description`, `QStandardPaths: XDG_RUNTIME_DIR not set`, `ArduPilot controller has reset`, `paramftp: bad count 1437 should be 1427`, peringatan `deprecated` pada `sdformat_urdf.cpp`, serta peringatan `pip`/`rosdep` sebagai `root`). | Peringatan kompatibilitas bawaan pustaka, lingkungan `root` container, dan parser SDF/URDF; tidak menghentikan simulasi. | Tidak memerlukan tindakan khusus selama entitas `iris` berhasil di-*spawn*, DDS terinisialisasi, dan drone merespons perintah. |

---

## 8. Hal yang Belum Pasti

- Persistensi aturan `iptables` TTL setelah `reboot` belum diuji maupun dicatat; perlu dipastikan pula apakah aturan tersebut masih diperlukan apabila container dijalankan dengan `--network host`.
- Baris lengkap yang ditambahkan ke `~/.bashrc` untuk menyimpan `GZ_SIM_RESOURCE_PATH` dan `SDF_PATH` secara permanen tidak tercatat secara utuh.
- Keluaran `ros2 node list`, `ros2 topic list`, serta nilai parameter `DDS_ENABLE` dan `DDS_DOMAIN_ID` saat simulasi Gazebo berjalan belum dicatat secara eksplisit.
- Detail kapasitas RAM, model CPU, dan ruang penyimpanan disk pada host belum tercatat.
- Penyebab pasti beberapa respons `NAV_TAKEOFF: FAILED` dan `DO_LAND_START: FAILED` sebelum perintah berikutnya diterima belum dikonfirmasi lebih lanjut.
