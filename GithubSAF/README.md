# Panduan Instalasi ArduPilot SITL, ROS 2 (DDS), dan Gazebo

![Ubuntu 24.04](https://img.shields.io/badge/Host-Ubuntu%2024.04-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![ArduPilot SITL](https://img.shields.io/badge/SITL-%E2%96%B2%20ArduCopter%20V4.8.0--dev-D97706?style=flat-square)
![ROS 2 Humble](https://img.shields.io/badge/ROS%202-Humble-22314E?style=flat-square&logo=ros&logoColor=white)
![Gazebo Harmonic](https://img.shields.io/badge/Gazebo-%E2%AC%A2%20Harmonic-1B72B3?style=flat-square)
![Docker](https://img.shields.io/badge/Runtime-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

Panduan ringkas untuk memasang dan menjalankan simulasi drone ArduPilot SITL dengan ROS 2 Humble dan Gazebo Harmonic di dalam Docker pada Ubuntu.

---

## 1. Spesifikasi

| Komponen | Nilai |
| --- | --- |
| Sistem Operasi Host | Ubuntu 24.04 (`amd64`) |
| GPU | AMD Renoir |
| Sistem Operasi Container | Ubuntu 22.04 (`amd64`) |
| ROS 2 | Humble |
| Gazebo | Harmonic (`gz-sim` 8) |
| Firmware SITL | ArduCopter `V4.8.0-dev` |
| Image Docker | `ardupilot/ardupilot-dev-ros` (`:with-msgs`, `:with-gz`) |
| Nama Container | `ardupilot-dds` (`--network host`, `~/ardu_ws` → `/ardu_ws`) |

---

## 2. Instalasi Docker

`[host]` Siapkan kunci GPG dan repositori resmi Docker untuk Ubuntu.
```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

`[host]` Pasang paket Docker Engine beserta plugin pendukungnya.
```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

`[host]` Tambahkan pengguna ke grup `docker`, lalu lakukan `reboot` agar perubahan aktif.
```bash
sudo usermod -aG docker $USER
sudo reboot
```

`[host]` Uji instalasi Docker setelah komputer menyala kembali.
```bash
docker run hello-world
```

`[host]` Uji koneksi internet dari dalam container bridge.
```bash
docker run --rm busybox ping -c 2 8.8.8.8
```

`[host]` Jika ping mengalami kehilangan paket penuh, terapkan aturan TTL pada antarmuka jaringan default di host.
```bash
IF=$(ip route show default | awk '{print $5; exit}')
sudo iptables -t mangle -A PREROUTING -i $IF -j TTL --ttl-set 64
```

> [!WARNING]
> **Perhatian:** Aturan TTL `iptables` di atas hilang setelah `reboot`. Jalankan ulang perintah tersebut jika ping dari container bridge kembali gagal.

`[host]` Pasang `git` dan `x11-xserver-utils` sebelum melakukan clone dan konfigurasi layar X11.
```bash
sudo apt install -y git x11-xserver-utils
```

`[host]` Clone repositori Docker resmi ArduPilot dan bangun image dasar.
```bash
cd ~
git clone https://github.com/ArduPilot/ardupilot_dev_docker.git
cd ~/ardupilot_dev_docker/docker
docker build -t ardupilot/ardupilot-dev-ros -f Dockerfile_dev-ros .
```

`[host]` Buat folder workspace, izinkan akses layar X11, dan buat container `ardupilot-dds`.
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

`[host]` Masuk ke dalam container `ardupilot-dds`.
```bash
docker exec -it ardupilot-dds bash
```

`[container]` Pasang MAVProxy beserta dependensi GUI-nya dan `ros-humble-micro-ros-msgs`, lalu aktifkan *auto-source* ROS 2.
```bash
apt update && apt install -y python3-wxgtk4.0 python3-opencv python3-matplotlib
pip install -U MAVProxy
apt update && apt install -y ros-humble-micro-ros-msgs
echo 'source /opt/ros/humble/setup.bash' >> ~/.bashrc
echo '[ -f /ardu_ws/install/setup.bash ] && source /ardu_ws/install/setup.bash' >> ~/.bashrc
exit
```

`[host]` Simpan kondisi container ke image snapshot agar paket tambahan tidak hilang.
```bash
docker commit ardupilot-dds ardupilot/ardupilot-dev-ros:with-msgs
```

---

## 3. ArduPilot SITL

`[host]` Masuk kembali ke container `ardupilot-dds`.
```bash
docker exec -it ardupilot-dds bash
```

`[container]` Clone `micro_ros_agent` serta `ardupilot` ke `/ardu_ws/src`.
```bash
mkdir -p /ardu_ws/src
cd /ardu_ws/src
git clone --recursive -b humble https://github.com/micro-ROS/micro-ROS-Agent.git micro_ros_agent
git clone --recurse-submodules https://github.com/ArduPilot/ardupilot.git
cd /ardu_ws/src/ardupilot && git submodule update --init --recursive
```

`[container]` Konfigurasi dan kompilasi firmware ArduCopter SITL dengan dukungan DDS menggunakan Waf.
```bash
cd /ardu_ws/src/ardupilot
./waf distclean
./waf configure --board sitl --enable-DDS
./waf copter
```

`[container]` Bangun seluruh paket workspace ROS 2 dengan `colcon`.
```bash
cd /ardu_ws
source /opt/ros/humble/setup.bash
colcon build
```

---

## 4. Gazebo

`[host]` Izinkan akses layar X11 dari host sebelum menjalankan Gazebo.
```bash
xhost +local:docker
```

`[host]` Masuk ke dalam container `ardupilot-dds`.
```bash
docker exec -it ardupilot-dds bash
```

`[container]` Tambahkan repositori resmi OSRF dan pasang Gazebo Harmonic.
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

`[container]` Pasang `vcstool` serta `rosdep`, lalu impor repositori Gazebo ke `/ardu_ws/src`.
```bash
apt install -y python3-vcstool python3-rosdep
cd /ardu_ws
export GZ_VERSION=harmonic
vcs import --input https://raw.githubusercontent.com/ArduPilot/ardupilot_gz/main/ros2_gz.repos --recursive --skip-existing src
```

`[container]` Tambahkan daftar `rosdep` untuk Gazebo Harmonic dan pasang seluruh dependensi yang diperlukan. Jika `rosdep update` meminta inisialisasi, jalankan `rosdep init` lebih dulu.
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

`[container]` Kompilasi paket Gazebo menggunakan `colcon` dengan menunjuk Python sistem secara eksplisit.
```bash
cd /ardu_ws
source /opt/ros/humble/setup.bash
export GZ_VERSION=harmonic
colcon build --packages-up-to ardupilot_gz_bringup \
  --cmake-args -DPython3_EXECUTABLE=/usr/bin/python3
source /ardu_ws/install/setup.bash
```

> [!IMPORTANT]
> **Konfigurasi model Iris:** Atur `GZ_SIM_RESOURCE_PATH` dengan `/ardu_ws/install/ardupilot_gazebo/share` di posisi depan dan samakan `SDF_PATH` agar Gazebo dapat menemukan model drone Iris.

`[container]` Simpan konfigurasi path resource model ke `~/.bashrc` container dan muat ulang.
```bash
echo 'export GZ_SIM_RESOURCE_PATH="/ardu_ws/install/ardupilot_gazebo/share${GZ_SIM_RESOURCE_PATH:+:$GZ_SIM_RESOURCE_PATH}"' >> ~/.bashrc
echo 'export SDF_PATH="$GZ_SIM_RESOURCE_PATH"' >> ~/.bashrc
source ~/.bashrc
exit
```

`[host]` Simpan kondisi container setelah instalasi Gazebo selesai ke image snapshot baru.
```bash
docker commit ardupilot-dds ardupilot/ardupilot-dev-ros:with-gz
```

---

## 5. Cara Menjalankan

### ◈ SITL + ROS 2 (Tanpa Gazebo)

`[container]` Jalankan simulasi SITL dengan DDS.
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

### ⌖ SITL dengan Peta dan Konsol

`[container]` Pindah ke direktori ArduPilot dan jalankan `sim_vehicle.py` untuk membuka konsol dan peta MAVProxy.
```bash
cd /ardu_ws/src/ardupilot
./Tools/autotest/sim_vehicle.py -v ArduCopter -N --console --map
```

> [!NOTE]
> **Catatan:** Perintah terbang (`mode guided`, `arm throttle`, `takeoff 5`, `mode land`) diketik langsung pada terminal yang sama setelah prompt MAVProxy muncul.

### ⬢ Gazebo + SITL + ROS 2

`[host]` Aktifkan izin layar X11 sebelum menjalankan simulasi.
```bash
xhost +local:docker
```

`[host]` Masuk ke dalam container pada terminal pertama.
```bash
docker exec -it ardupilot-dds bash
```

`[container]` Luncurkan simulasi drone Iris di runway.
```bash
source /opt/ros/humble/setup.bash
source /ardu_ws/install/setup.bash
ros2 launch ardupilot_gz_bringup iris_runway.launch.py rviz:=true use_gz_tf:=true
```

### ✈ Terbang via MAVProxy (Gazebo + SITL ROS 2)

`[host]` Buka terminal baru, lalu masuk ke dalam container `ardupilot-dds`.
```bash
docker exec -it ardupilot-dds bash
```

`[container]` Hubungkan MAVProxy ke simulasi yang sedang berjalan.
```bash
mavproxy.py --master=udp:127.0.0.1:14550
```

Tunggu sampai muncul `EKF3 ... is using GPS`. Ketik `takeoff` segera setelah `arm`, kalau tidak drone akan *disarm* otomatis.

`[container]` Ketik perintah berikut secara berurutan pada prompt MAVProxy untuk lepas landas dan mendarat.
```text
mode guided
arm throttle
takeoff 5
mode land
```

> [!TIP]
> **Info:** Jika simulasi berhenti atau macet, bersihkan seluruh proses sisa sebelum menjalankan ulang.

`[container]` Hentikan seluruh proses simulasi yang masih tertahan.
```bash
pkill -9 -f "gz sim"; pkill -9 -f arducopter; pkill -9 -f micro_ros_agent; pkill -9 -f ros_gz
```

---

## 6. Menyimpan dan Melanjutkan

`[host]` Simpan perubahan container setiap selesai memasang atau mengubah sesuatu.
```bash
docker commit ardupilot-dds ardupilot/ardupilot-dev-ros:with-gz
```

`[host]` Lanjutkan setelah laptop dinyalakan ulang.
```bash
docker start ardupilot-dds
xhost +local:docker
docker exec -it ardupilot-dds bash
```

Jika container terhapus, ulangi perintah `docker run` di bagian 2 dengan image `ardupilot/ardupilot-dev-ros:with-gz`.


---

## 7. Verifikasi

`[container]` Jalankan SITL + ROS 2 (tanpa Gazebo), lalu buka terminal baru dan masuk ke container untuk mengecek.
`[container]` Pastikan node `/ap` muncul, agen `micro_ros_agent` aktif, dan topik `/ap/time` mengirim data saat SITL berjalan.
```bash
ros2 node list
ps aux | grep [m]icro_ros_agent
ros2 topic list | grep /ap
ros2 topic echo /ap/time --once
```

---

## 8. Troubleshooting

| Masalah | Penyebab | Solusi |
| --- | --- | --- |
| Akses `docker.sock` ditolak (`permission denied`). | Keanggotaan grup `docker` belum aktif pada sesi pengguna. | Jalankan `sudo usermod -aG docker $USER`, lalu lakukan `reboot`. |
| Ping ke `8.8.8.8` dari container bridge kehilangan 100% paket. | Paket masuk dari jaringan mengalami pembatasan TTL sehingga tidak diteruskan ke bridge Docker. | Terapkan aturan `sudo iptables -t mangle -A PREROUTING -i <interface> -j TTL --ttl-set 64` di host dan ulangi setelah `reboot`. |
| `micro_ros_agent` tidak tampil di `ros2 node list`. | Agen tidak terdaftar sebagai node ROS 2 biasa dalam keluaran perintah tersebut. | Periksa menggunakan `ps aux \| grep [m]icro_ros_agent` dan `ros2 topic echo /ap/time --once`. |
| `ros2 node list` kosong dan topik `/ap/time` tidak ada. | Simulasi ArduPilot SITL sedang tidak berjalan. | Jalankan ulang perintah peluncuran SITL. |
| Peta MAVProxy (`--map`) tidak muncul. | Izin tampilan X11 belum aktif atau pustaka GUI belum tersedia di container. | Jalankan `xhost +local:docker` di host dan periksa ketersediaan pustaka `wx` serta `opencv` di container. |
| Sistem mengalami kegagalan mendadak saat instalasi paket `apt` berlangsung. | Gangguan sistem pada host memutus proses konfigurasi paket di dalam container. | Jalankan `docker start ardupilot-dds`, masuk ke container, lalu jalankan `dpkg --configure -a` sebelum mengulangi `apt install`. |
| `ros2 pkg prefix` gagal mengenali argumen tambahan. | Perintah `ros2 pkg prefix` hanya menerima satu nama paket per eksekusi. | Panggil `ros2 pkg prefix` secara terpisah untuk masing-masing paket. |
| Model Iris tidak muncul di Gazebo (`Unable to find uri`). | Penetapan `SDF_PATH` saja tidak cukup untuk menyelesaikan lokasi model `ardupilot_gazebo`. | Tambahkan `/ardu_ws/install/ardupilot_gazebo/share` di depan `GZ_SIM_RESOURCE_PATH`, samakan `SDF_PATH=$GZ_SIM_RESOURCE_PATH`, lalu simpan di `~/.bashrc` container. |
| Proses simulasi gagal berhenti atau bertabrakan saat dijalankan ulang. | Proses Gazebo, ArduCopter, atau agen dari sesi sebelumnya masih aktif. | Hentikan proses sisa dengan `pkill -9 -f "gz sim"; pkill -9 -f arducopter; pkill -9 -f micro_ros_agent; pkill -9 -f ros_gz`. |
