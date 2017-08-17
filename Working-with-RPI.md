# 

## on the RPI
e.g. Ardupilot:
```bash
sudo ./ardurover -A udp:192.168.1.11:14550
```

## on GSC
```bash
mavproxy.py --out=udpin:localhost:14550 --out=localhost:14553 --out=udp:192.168.1.4:14551
```


