# Mavproxy and dronekit
Dronekit does not work well with direct serial connection to Pixhawk cube, we choose to use UDP connection:
* run `mavproxy` to forward serial MAVLink to UDP ports:
```bash
mavproxy.py --master=/dev/ttyMFD1,921600 --out=udp:localhost:14550 --out=udp:192.168.1.6:14551
```

* with `dronekit`, connect via UDP:
```
import dronekit as dk
v = dk.connect("localhost:14550", wait_ready=True)
print(v.gps_0)
```