# 문제 발생

그라파나 모니터링 도중 그라파나에 모든 지표가 먹통이 되는 상황이 발생하였습니다.

<img width="900" height="180" alt="image" src="https://github.com/user-attachments/assets/7860160a-cb53-468d-b7b8-e8cb41f36ac3" />

모니터링 서버에 접속하여, CPU 사용량, 메모리 사용량, 디스크 사용량을 확인해보았습니다.

```
df -h

Filesystem  Size  Used  Avail  Use%  Mounted on
/dev/root    11G   11G      0  100%  /

df -i

Filesystem       Inodes  IUsed   IFree IUse% Mounted on
/dev/root       1441792 146883 1294909   11% /
```

위와 같이 사용 가능한 디스크 용량이 0이었습니다.

# 문제 분석

사용 가능한 디스크 용량이 없을 경우는 두 가지 경우로 나뉠 수 있습니다. 

1. 작은 파일들이 너무 많아, inode가 고갈된 경우
2. 파일은 많지 않지만, 파일 용량으로 인해 디스크 자원 자체가 고갈된 경우

위에 보이는 것과 같이 inode의 사용량은 11% 밖에 되지 않았기 때문에, 큰 몇 개의 파일이 존재할 것이라 생각했습니다.

```
sudo du -h --max-depth=1 /var

/var      7.4G
/var/lib  7.0G
...
...
```

du 명령어를 통해 루트 디렉토리부터 큰 디렉토리를 찾아보니, `/var/lib`이 7.0G로 대부분의 용량을 차지하는 것을 확인하였습니다.

```
/var/lib/docker      4.7G
/var/lib/containerd  1.7G
```

그중 docker + container에서만 6.4G를 사용하고 있음을 확인하였습니다.

```
ubuntu@ip-10-0-1-181:~$ docker system df
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          6         5         1.734GB   13.01MB (0%)
Containers      5         4         57.34kB   8.192kB (14%)
Local Volumes   7         5         1.948GB   0B (0%)
Build Cache     0         0         0B        0B
```

위처럼 회수 가능한 이미지/볼륨은 그다지 많지 않았습니다.

```
/var/lib/docker/containers/.../payment-loki-json.log  2.8G
```

그 중 가장 눈에 띄는 파일은 loki-json.log였습니다.

도커에는 2가지의 로그 종류를 출력할 수 있습니다.

구분 | 무엇을 저장? | 어디에 저장?
-- | -- | --
Docker json-file 로그 | Loki 컨테이너 자신이 콘솔에 출력한 실행 로그 | /var/lib/docker/containers/.../*-json.log
Loki 저장소/볼륨 | Loki가 다른 컨테이너/앱에서 수집한 로그 데이터 | Loki 설정의 storage 경로 또는 Docker volume

즉, Doker json-file은 Grafan의 지표를 보기 위한 수집된 데이터가 아닌, 도커 스스로 수행하며 콘솔에 출력한 데이터였습니다.

이러한 파일은 장애 시 원인 파악으로 사용될 수 있기에, 완전히 비활성화 시켜주기에는 문제가 있었습니다.

# 해결 방법
 
먼저, 실행 중인 Loki 컨테이너의 로그 파일을 즉시 truncate 하였습니다.

그 후, docker-compose.yml에 공통 로그 rotation 설정을 추가하였습니다.

```
x-default-logging: &default-logging
  driver: json-file
  options:
    max-size: "20m"
    max-file: "3"
```

# 결과

```
Filesystem  Size  Used  Avail  Use%  Mounted on
/dev/root    11G  7.5G   3.2G   71%  /
```

최종적으로 df -h를 통해 디스크 사용량을 보자, 해당 파일 시스템의 사용률은 100%->70%로 감소한 것을 볼 수 있었습니다.