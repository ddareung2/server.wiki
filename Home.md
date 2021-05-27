# 따릉따릉따릉이 Wiki
## 1. EC2에 배포하기
> AWS EC2 Ubuntu Linux 환경을 이용하였습니다. 
1. jdk 8 다운로드
```bash
$ sudo apt-get update
$ suto apt-get install openjdk-8-jdk
```

2. 빌드
```bash
$ sudo chmod 777 ~/ddareung2/server/gradlew
$ sudo ~/ddareung2/server/gradlew build --exclude-task test
```

3. 백그라운드로 실행
```bash
$ nohup java -jar ~/ddareung2/server/build/libs/server-0.1.1-SNAPSHOT.jar &
```