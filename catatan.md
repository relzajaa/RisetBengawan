
## Catatan: micro_ros_agent tidak muncul di node list
Verifikasi agent dengan:
- `ps aux | grep [m]icro_ros_agent`
- `ros2 topic echo /ap/time --once`

Hasil: proses berjalan di UDP port 2019 dan /ap/time mengirim data.

# Progres instalasi (2026-12-26)
Laptop: HP EliteBook 845 G8, Ubuntu dualboot

## Langkah
1. Buat folder proyek, git init, AGENTS.md
2. Pasang Docker Engine dari repositori resmi, uji `docker run hello-world`
3. Clone ArduPilot/ardupilot_dev_docker di home, lalu build:
   `docker build -t ardupilot/ardupilot-dev-ros -f Dockerfile_dev-ros .`
4. Buat container `ardupilot-dds` (network host, workspace ~/ardu_ws -> /ardu_ws)
5. Di container: pasang MAVProxy dan ros-humble-micro-ros-msgs
6. `docker commit` menjadi image tag `with-msgs`
7. Clone micro_ros_agent (humble) dan ardupilot di /ardu_ws/src
8. Build: `./waf configure --board sitl --enable-DDS`, `./waf copter`, `colcon build`
9. Jalankan `ros2 launch ardupilot_sitl sitl_dds_udp.launch.py ...`
10. Verifikasi: node /ap, topik /ap/*, /ap/time mengirim data

## Troubleshooting
- `permission denied ... docker.sock`: grup docker belum aktif. Cek `groups`, lalu reboot.
- Ping dari container 100% packet loss: perbaikan yang disarankan adalah aturan TTL
  `sudo iptables -t mangle -A PREROUTING -i <interface> -j TTL --ttl-set 64`
  (perlu dicek: apakah aturan ini benar dipakai)
- Node list kosong dan /ap/time tidak ada: SITL sedang tidak jalan. Jalankan launch lagi.

## Belum dikerjakan
- Gazebo

## SITL dengan peta
- Jalankan: `./Tools/autotest/sim_vehicle.py -v ArduCopter -N --console --map`
- Peta tidak muncul: jalankan `xhost +local:docker` di host dan cek library GUI (wx, opencv) di container.
