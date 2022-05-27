## aws가 용량이 초과되어 자동배포 불가 할 때 (no space : err)
- asw에 "docker systemp df"를 사용하여 용량이 부족한 영역을 확인한다.
- "docker container prune"이나 "docker image prune" 같이 특정 영역을 더미 파일을 삭제하여 최적화 할 수 있다.