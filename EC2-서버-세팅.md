## 설치 프로그램
nvm 설치하여 node 16.13.1버전 설치 (npm 8.1.2)

## SSL 인증
https://eff-certbot.readthedocs.io/en/stable/install.html#running-with-docker
위의 항목 참고하여 docker의 certbot/certbot 이미지로 인증을 받으려했으나 nginx를 위한 설정은 되어 있지 않아 nginx 플러그인을 사용하였습니다. 이를 위하여 아래의 Dockerfile과 명령어를 사용하였습니다.
```Dockerfile
FROM debian:bullseye-slim
RUN apt update
RUN apt install -y certbot python3-certbot-nginx
ENTRYPOINT [ "certbot" ]
```
```shell
docker build -t certbot/nginx ~/certbot
docker run -it --rm --name certbot \
            -v "/etc/letsencrypt:/etc/letsencrypt" \
            -v "/var/lib/letsencrypt:/var/lib/letsencrypt" \
            -p 80:80 -p 443:443 \
            certbot/nginx certonly --nginx
```

https://hoing.io/archives/4491  
해당 사이트를 통해 nginx 설정했습니다.

```
0 0 * * * docker run --rm -it --name certbot -v "/etc/letsencrypt:/etc/letsencrypt" -v "/var/lib/letsencrypt:/var/lib/letsencrypt" certbot/dns-route53 renew --dns-route53 --agree-tos
```
해당 명령어를 crontab에 등록하여 자동화 시도

## build.sh... 파일들

```shell
#!/bin/bash
cd develop
sudo /usr/local/bin/docker-compose down
git pull origin develop
cp ../dev.env .env
cd ~/develop/munetic_admin
~/.nvm/versions/node/v17.2.0/bin/npm i
cd ~/develop/munetic_app
~/.nvm/versions/node/v17.2.0/bin/npm i
cd ~/develop/munetic_express
~/.nvm/versions/node/v17.2.0/bin/npm i
cd ..
sudo /usr/local/bin/docker-compose up -d --build
```
dev는 루트에 dev.env를 두고 .env로 복사하여 돌립니다.
package-lock.json파일이 없으면 에러가 나기 때문에 npm을 한 번 해주고 돌립니다.