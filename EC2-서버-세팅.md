## 설치 프로그램
nvm 설치하여 node 16버전 설치

## SSL 인증
https://eff-certbot.readthedocs.io/en/stable/install.html#running-with-docker  
```shell
sudo docker run -it --rm --name certbot \
            -v "/etc/letsencrypt:/etc/letsencrypt" \
            -v "/var/lib/letsencrypt:/var/lib/letsencrypt" \
            certbot/certbot certonly
```
Running with Docker 탭에 나와있는 해당 명령어를 통해 인증서 발급 성공  
https://hoing.io/archives/4491  
해당 사이트를 통해 nginx 설정함.
```
0 0 * * * docker run --rm -it --name certbot -v "/etc/letsencrypt:/etc/letsencrypt" -v "/var/lib/letsencrypt:/var/lib/letsencrypt" certbot/dns-route53 renew --dns-route53 --agree-tos
```
해당 명령어를 crontab에 등록하여 자동화 시도