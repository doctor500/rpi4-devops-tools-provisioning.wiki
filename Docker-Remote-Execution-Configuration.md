Use following command to create docker context (Remote docker execution from your docker client to RPi4 docker)
```
docker context create remote ‐‐docker "host=ssh://pi@rpi4_local_address"
```
- change `rpi4_local_address` to your RPi4 local addres
- you can also change context name `remote` to anything 

here's the example
```
docker context create remote ‐‐docker "host=ssh://pi@192.168.0.100"
```

docker context example usage
```
docker ‐‐context remote ps
```