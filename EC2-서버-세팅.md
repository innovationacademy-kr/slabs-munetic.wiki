## 설치 프로그램
nvm 설치하여 node 16.13.1버전 설치 (npm 8.1.2)

## SSL 인증
https://eff-certbot.readthedocs.io/en/stable/install.html#running-with-docker  
```shell
sudo docker run -it --rm --name certbot \
            -v "/etc/letsencrypt:/etc/letsencrypt" \
            -v "/var/lib/letsencrypt:/var/lib/letsencrypt" \
            certbot/certbot certonly
```
해당 명령어를 통해 인증서 발급 성공  
https://hoing.io/archives/4491  
해당 사이트를 통해 nginx 설정함.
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