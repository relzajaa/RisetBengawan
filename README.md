# Dokumentasi Instalasi & Verifikasi ArduPilot SITL + ROS 2 (DDS)

Dokumentasi ini disusun berdasarkan [catatan.md](catatan.md) dan log sesi [logs/sesi-2026-12-26.log](logs/sesi-2026-12-26.log). File di [docs/02-setup-docker.md](docs/02-setup-docker.md) hanya digunakan sebagai referensi alur.

> **Catatan keamanan & sensor data:** Sesuai aturan di [AGENTS.md](AGENTS.md), seluruh token, password, email, dan alamat IP pada dokumen ini disensor (diganti placeholder seperti `<IP_TUJUAN>`, `<IP_DNS>`, `<IP_LOKAL>`).

---

## 1. Spesifikasi

| Komponen | Nilai (dari `logs/` & `catatan.md`) | Sumber / Status |
| --- | --- | --- |
| Perangkat | HP EliteBook 845 G8 (`Relz-HP-EliteBook-845-G8-Notebook-PC`) | `catatan.md` & `logs/` |
| Sistem Operasi Host | Ubuntu `noble` (24.04), `amd64` (dualboot) | `noble`/`amd64` dari `logs/`; keterangan dualboot dari `catatan.md` *(belum diverifikasi di log)* |
| Spesifikasi Hardware Detail | *(CPU, RAM, GPU, ukuran disk tidak tercatat)* | **Belum pasti / tidak tercatat** |
| Interface Jaringan Default | `wlp1s0` | `logs/` |
| Docker Engine (`docker-ce`) | `5:29.10.2-1~ubuntu.24.04~noble` | `logs/` |
| Docker CLI (`docker-ce-cli`) | `5:29.10.2-1~ubuntu.24.04~noble` | `logs/` |
| `containerd.io` | `2.4.3-1~ubuntu.24.04~noble` | `logs/` |
| `docker-buildx-plugin` | `0.39.1-1~ubuntu.24.04~noble` | `logs/` |
| `docker-compose-plugin` | `5.8.1-1~ubuntu.24.04~noble` | `logs/` |
| OS di dalam Container | Ubuntu `jammy` (22.04), `amd64`, Python `3.10.12`, `g++ 11.4.0` | `logs/` |
| Distribusi ROS 2 | ROS 2 Humble (`/opt/ros/humble/setup.bash`) | `logs/` |
| Image Docker Dasar | `ardupilot/ardupilot-dev-ros:latest` (ID `72d2d76d7cc3`, disk usage `2.79GB`) | `logs/` |
| Image Docker Snapshot | `ardupilot/ardupilot-dev-ros:with-msgs` (ID `e056983ec691`, disk usage `5.04GB`) | `logs/` |
| Container | `ardupilot-dds` (ID `90f979a5391a`, `--network host`) | `logs/` |
| `MAVProxy` | `1.8.75` (`/usr/local/bin/mavproxy.py`) | `logs/` |
| `ros-humble-micro-ros-msgs` | `1.0.0-3jammy.20261105.194152` | `logs/` |
| `micro_ros_agent` / `xrceagent` | Branch `humble`, `xrceagent` tag `Release v2.4.2` (`57d0862`) | `logs/` |
| ArduCopter SITL | `V4.8.0-dev (1aa0c9c3)` | `logs/` |
| Toolchain di Container | `microxrceddsgen` (`/dds-gen/scripts/microxrceddsgen`), `arm-none-eabi-gcc` (`/usr/lib/ccache/arm-none-eabi-gcc`) | `logs/` |

---

## 2. Langkah Instalasi

> Referensi alur langkah: [docs/02-setup-docker.md](docs/02-setup-docker.md). Seluruh perintah dan hasil di bawah diambil dari `logs/sesi-2026-12-26.log` dan `catatan.md`.

### 2.1 Inisialisasi Folder Proyek
Menurut `catatan.md`:
1. Buat folder proyek (`~/ardupilot-sitl-gazebo`).
2. Jalankan `git init`.
3. Buat file `AGENTS.md`.

*(Belum pasti: perintah dan output langkah ini tidak terekam di `logs/sesi-2026-12-26.log` karena log dimulai langsung dari instalasi Docker.)*

### 2.2 Instalasi Docker Engine (Host)
```bash
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker $USER
```

Uji instalasi setelah reboot:
```bash
docker run hello-world
```
Hasil dari `logs/`:
- `Hello from Docker!` (`Status: Downloaded newer image for hello-world:latest`, `exit code` sukses setelah reboot; lihat bagian Troubleshooting untuk error awal `permission denied`).

### 2.3 Uji Koneksi Container Bridge & Aturan TTL (Host)
Uji awal koneksi dari container bridge:
```bash
docker run --rm busybox ping -c 2 <IP_TUJUAN>
docker run --rm busybox nslookup archive.ubuntu.com
```
Hasil awal (`logs/`): `2 packets transmitted, 0 packets received, 100% packet loss` dan `;; connection timed out; no servers could be reached`.

Setelah dicek dari host (`ping -c 2 <IP_TUJUAN>` dan `docker run --rm --network host busybox ping -c 2 <IP_TUJUAN>`), balasan menunjukkan `ttl=1` (`0% packet loss`).

Perbaikan yang dijalankan di log:
```bash
IF=$(ip route show default | awk '{print $5; exit}')
echo $IF
sudo iptables -t mangle -A PREROUTING -i $IF -j TTL --ttl-set 64
```
`echo $IF` menghasilkan `wlp1s0`. Setelah aturan diterapkan, pengujian ulang menunjukkan:
- `docker run --rm busybox ping -c 2 <IP_TUJUAN>`: `ttl=63`, `2 packets transmitted, 2 packets received, 0% packet loss` (`round-trip min/avg/max = 42.492/43.603/44.715 ms`).
- `docker run --rm busybox nslookup archive.ubuntu.com`: berhasil resolve dari DNS `<IP_DNS>`.

*(Catatan: di `catatan.md` tertulis "(perlu dicek: apakah aturan ini benar dipakai)". Di `logs/sesi-2026-12-26.log` terbukti aturan ini **benar dijalankan**. Namun persistensi aturan `iptables` setelah reboot **belum pasti / tidak tercatat**.)*

### 2.4 Clone `ardupilot_dev_docker` & Build Image (Host)
```bash
cd
git clone https://github.com/ArduPilot/ardupilot_dev_docker.git
cd ~/ardupilot_dev_docker/docker
docker build -t ardupilot/ardupilot-dev-ros -f Dockerfile_dev-ros .
```
Hasil dari `logs/`:
- `docker images` menampilkan `ardupilot/ardupilot-dev-ros:latest` (ID `72d2d76d7cc3`, disk usage `2.79GB`, content size `632MB`).

### 2.5 Buat & Masuk ke Container `ardupilot-dds` (Host)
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
docker exec -it ardupilot-dds bash
```
Hasil dari `logs/`:
- `non-network local connections being added to access control list`
- Container terbuat dengan ID `90f979a5391ad1ad84fcaefbb4820b481a31d960ea70ee759739bca4d69a732e`.

### 2.6 Pasang `MAVProxy`, `ros-humble-micro-ros-msgs`, & Snapshot Image
Di dalam **container**:
```bash
pip install -U MAVProxy
apt update && apt install -y ros-humble-micro-ros-msgs
echo 'source /opt/ros/humble/setup.bash' >> ~/.bashrc
echo '[ -f /ardu_ws/install/setup.bash ] && source /ardu_ws/install/setup.bash' >> ~/.bashrc
which mavproxy.py
exit
```
Hasil dari `logs/`:
- `MAVProxy-1.8.75` terpasang di `/usr/local/bin/mavproxy.py`.
- `ros-humble-micro-ros-msgs` (`1.0.0-3jammy.20261105.194152`) terpasang.

Di **host**, commit container ke image tag `:with-msgs`:
```bash
docker commit ardupilot-dds ardupilot/ardupilot-dev-ros:with-msgs
docker images
docker ps -a
```
Hasil dari `logs/`:
- Image `ardupilot/ardupilot-dev-ros:with-msgs` dibuat (`sha256:e056983ec691f71e4394ceb53c46659c01662b29db2bc1cfdb70e6c88000e48a`, disk usage `5.04GB`, content size `1.3GB`).
- *(Catatan belum pasti: setelah commit, sesi tetap menggunakan container `ardupilot-dds` yang dibuat dari `:latest` lewat `docker exec -it ardupilot-dds bash`. Pembuatan ulang container dari tag `:with-msgs` tidak tercatat di log.)*

### 2.7 Clone `micro_ros_agent` & `ardupilot` (Container)
```bash
docker exec -it ardupilot-dds bash
mkdir -p /ardu_ws/src
cd /ardu_ws/src
git clone --recursive -b humble https://github.com/micro-ROS/micro-ROS-Agent.git micro_ros_agent
git clone --recurse-submodules https://github.com/ArduPilot/ardupilot.git
cd ardupilot && git submodule update --init --recursive
ls /ardu_ws/src
```

### 2.8 Build ArduCopter SITL dengan Waf (Container)
```bash
cd /ardu_ws/src/ardupilot
./waf distclean
./waf configure --board sitl --enable-DDS
./waf copter
```
Hasil dari `logs/`:
- `'distclean' finished successfully (0.000s)`
- `'configure' finished successfully (3.588s)` dengan `Enabled DDS : yes`, `microxrceddsgen : /dds-gen/scripts/microxrceddsgen`, dan catatan `Checking for program 'rsync' : not found`.
- `'copter' finished successfully (3m18.347s)` (`[1526/1526]`).
- Build summary: `bin/arducopter` Text `4982326` B, Data `221013` B, BSS `301800` B, Total Flash Used `5203339` B.

Pengecekan toolchain di log:
```bash
which microxrceddsgen mavproxy.py arm-none-eabi-gcc
```
Output:
```text
/dds-gen/scripts/microxrceddsgen
/usr/local/bin/mavproxy.py
/usr/lib/ccache/arm-none-eabi-gcc
```

### 2.9 Build Workspace ROS 2 dengan `colcon` (Container)
```bash
cd /ardu_ws
source /opt/ros/humble/setup.bash
colcon build
```
Hasil dari `logs/`:
```text
Finished <<< ardupilot_msgs [21.1s]
Finished <<< micro_ros_agent [39.1s]
Finished <<< ardupilot_sitl [2min 31s]
Finished <<< ardupilot_dds_tests [1.75s]

Summary: 4 packages finished [3min 13s]
  2 packages had stderr output: ardupilot_dds_tests micro_ros_agent
```
Detail stderr dari `logs/`:
- `micro_ros_agent`: pesan clone `xrceagent` (`HEAD is now at 57d0862 Release v2.4.2`) serta `CMake Warning (dev)` terkait perbedaan kapitalisasi nama paket `tinyxml2` vs `TinyXML2` di `FindTinyXML2.cmake`.
- `ardupilot_dds_tests`: `warning: build_py: byte-compiling is disabled, skipping.` dan `warning: install_lib: byte-compiling is disabled, skipping.`

---

## 3. Cara Menjalankan SITL

### 3.1 SITL + ROS 2 DDS (UDP)

Di dalam **container** `ardupilot-dds`:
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
*(Catatan: pada `logs/` asli, `<IP_LOKAL>` menggunakan alamat loopback lokal.)*

Hasil peluncuran pertama dari `logs/sesi-2026-12-26.log`:
- `micro_ros_agent` berjalan di UDP port `2019` (`discovery: 7400`, `transport: udp4`, `middleware: dds`).
- `AP: ArduCopter V4.8.0-dev (1aa0c9c3)` dan `AP: ArduPilot Ready`.
- `AP: DDS: initializing...`, `AP: DDS: Using UDP`, `AP: DDS: Init complete`.
- `create_client` (`client_key: 0xAD000001`, `session_id: 0x81`) dan `session established`.
- Sesi topik/pub/writer, sub/reader, dan service/replier lulus hingga `AP: DDS: Initialization passed`.
- `Received 1447 parameters`, `Saved 1437 parameters to mav.parm`.
- EKF3 terinisialisasi (`EKF3 IMU0 is using GPS`, `EKF3 IMU1 is using GPS`, `Field Elevation Set: 584m`).
- Peluncuran pertama dihentikan manual dengan `Ctrl+C` (`SIGINT`), menghasilkan exit code `-2` pada `arducopter` dan `micro_ros_agent`, serta exit code `1` pada `mavproxy.py`.

*(Belum pasti: peluncuran kedua di akhir `logs/sesi-2026-12-26.log` terpotong pada baris `[exec -3] AP: EKF3`, sehingga kelanjutan setelah baris tersebut tidak terekam.)*

### 3.2 SITL dengan Peta dan Konsol

Berdasarkan `catatan.md`:
```bash
./Tools/autotest/sim_vehicle.py -v ArduCopter -N --console --map
```
*(Belum pasti: direktori kerja saat menjalankan perintah ini dan output/hasil eksekusinya tidak terekam di `logs/sesi-2026-12-26.log`; jika peta tidak muncul, lihat bagian [5.7 Peta (`--map`) Tidak Muncul](#57-peta---map-tidak-muncul).)*

---

## 4. Verifikasi

| Pemeriksaan | Perintah | Hasil | Sumber / Status |
| --- | --- | --- | --- |
| Docker berjalan | `docker run hello-world` | `Hello from Docker!` | `logs/` |
| Jaringan container bridge (setelah fix TTL) | `docker run --rm busybox ping -c 2 <IP_TUJUAN>` | `0% packet loss`, `ttl=63` | `logs/` |
| DNS container bridge (setelah fix TTL) | `docker run --rm busybox nslookup archive.ubuntu.com` | Berhasil resolve dari `<IP_DNS>` | `logs/` |
| Toolchain container | `which microxrceddsgen mavproxy.py arm-none-eabi-gcc` | Ketiga path ditemukan | `logs/` |
| Build Waf & Colcon | `./waf copter` & `colcon build` | Waf sukses (`3m18.347s`), Colcon 4/4 paket selesai (`3min 13s`) | `logs/` |
| Node ROS 2 | `ros2 node list` | Menampilkan `/ap` | `logs/` |
| Proses `micro_ros_agent` | `ps aux \| grep [m]icro_ros_agent` | Proses berjalan di UDP port `2019` | `catatan.md` *(output mentah tidak ada di `logs/`)* |
| Topik `/ap/*` | `ros2 topic list` | Topik `/ap/*` muncul | `catatan.md` *(daftar lengkap tidak ada di `logs/`)* |
| Data `/ap/time` | `ros2 topic echo /ap/time --once` | `/ap/time` mengirim data | `catatan.md` *(output mentah tidak ada di `logs/`)* |

> **Catatan tentang `micro_ros_agent`:** Berdasarkan `catatan.md` dan `logs/`, `micro_ros_agent` tidak muncul di `ros2 node list` (hanya `/ap` yang tampil). Gunakan `ps aux | grep [m]icro_ros_agent` dan `ros2 topic echo /ap/time --once` untuk memverifikasi agent dan aliran data.
>
> **Belum pasti:** Nilai parameter `DDS_ENABLE` dan `DDS_DOMAIN_ID` tidak diperiksa secara terpisah di `logs/` maupun `catatan.md`.

---

## 5. Troubleshooting

### 5.1 `permission denied` pada `docker.sock`
- **Error (`logs/`):**
  ```text
  permission denied while trying to connect to the docker API at unix:///var/run/docker.sock
  ```
- **Penyebab (`catatan.md`):** Grup `docker` belum aktif pada sesi pengguna saat ini.
- **Solusi (`catatan.md` & `logs/`):** Periksa dengan `groups` (atau `getent group docker`), lalu `reboot` (atau pastikan user sudah masuk grup `docker` dengan `sudo usermod -aG docker $USER`). Setelah reboot, `docker run hello-world` berhasil.

### 5.2 Ping dari Container Bridge `100% packet loss` & DNS Timeout
- **Error (`logs/`):**
  ```text
  2 packets transmitted, 0 packets received, 100% packet loss
  ;; connection timed out; no servers could be reached
  ```
- **Penyebab (`logs/`):** Paket masuk dari jaringan host memiliki `ttl=1`, sehingga tidak dapat diteruskan ke container bridge.
- **Solusi (`logs/` & `catatan.md`):** Jalankan aturan TTL mangle di host menggunakan interface default (`wlp1s0` pada sesi ini):
  ```bash
  IF=$(ip route show default | awk '{print $5; exit}')
  sudo iptables -t mangle -A PREROUTING -i $IF -j TTL --ttl-set 64
  ```
  Setelah itu ping dari container bridge berhasil (`ttl=63`, `0% packet loss`) dan `nslookup` berhasil.
- **Status belum pasti:** Persistensi aturan `iptables` setelah reboot belum diuji/dicatat.

### 5.3 `ros2 node list` Kosong & `/ap/time` Tidak Ada
- **Gejala (`catatan.md`):** Daftar node kosong dan topik `/ap/time` tidak muncul.
- **Penyebab (`catatan.md`):** SITL sedang tidak berjalan.
- **Solusi (`catatan.md`):** Jalankan ulang perintah `ros2 launch ardupilot_sitl sitl_dds_udp.launch.py ...` di bagian [3. Cara Menjalankan SITL](#3-cara-menjalankan-sitl).

### 5.4 `micro_ros_agent` Tidak Muncul di `ros2 node list`
- **Gejala (`catatan.md` & `logs/`):** Saat menjalankan `ros2 node list`, hanya `/ap` yang tampil.
- **Solusi (`catatan.md`):** Verifikasi agent dengan:
  ```bash
  ps aux | grep [m]icro_ros_agent
  ros2 topic echo /ap/time --once
  ```
  Berdasarkan `catatan.md`, proses berjalan di UDP port `2019` dan `/ap/time` mengirim data.

### 5.5 Pesan Error Saat Menghentikan Launch dengan `Ctrl+C`
- **Gejala (`logs/`):** Setelah menekan `Ctrl+C` (`SIGINT`), muncul:
  - `[exec -3] EOF on TCP socket` / `[Errno 111] Connection refused sleeping`
  - `[ERROR] [dds_udp.parm ...] process has died [exit code -2]`
  - `[ERROR] [micro_ros_agent-1]: process has died [exit code -2]`
  - `[ERROR] [exec -3]: process has died [exit code 1]`
- **Keterangan:** Terjadi tepat setelah interupsi manual `^C[WARNING] [launch]: user interrupted with ctrl-c (SIGINT)`.

### 5.6 Warning `colcon build` (`stderr`)
- **Gejala (`logs/`):** `2 packages had stderr output: ardupilot_dds_tests micro_ros_agent` (tetap `Summary: 4 packages finished [3min 13s]`).
- **Detail:** `CMake Warning (dev)` pada `tinyxml2` vs `TinyXML2` di `micro_ros_agent`, serta `warning: build_py/install_lib: byte-compiling is disabled, skipping.` di `ardupilot_dds_tests`. Tidak menggagalkan build.

### 5.7 Peta (`--map`) Tidak Muncul
- **Gejala (`catatan.md`):** Saat menjalankan `./Tools/autotest/sim_vehicle.py -v ArduCopter -N --console --map`, peta tidak muncul.
- **Solusi (`catatan.md`):**
  1. Jalankan `xhost +local:docker` di **host**.
  2. Cek library GUI (`wx`, `opencv`) di **container**.
- **Catatan dari `logs/`:** `opencv-python-5.1.0.95` tercatat ikut terpasang saat `pip install -U MAVProxy`. *(Belum pasti: keberadaan library `wx` di container serta hasil verifikasi ulang setelah perbaikan tidak tercatat di `logs/` maupun `catatan.md`.)*

---

## 6. Yang Belum Dikerjakan (Gazebo)

- Integrasi **Gazebo** belum dikerjakan (tercantum di `catatan.md` sebagai belum dikerjakan, dan tidak ada langkah/log instalasi maupun pengujian Gazebo di `logs/sesi-2026-12-26.log`).
- *(Belum pasti: versi Gazebo, plugin jembatan ArduPilot–Gazebo, dan kebutuhan GPU/display belum dicatat atau ditentukan.)*
