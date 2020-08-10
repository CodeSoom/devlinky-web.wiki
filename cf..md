# Docker - 개발 환경 설정
### 개발용 서버([docker-json-server](https://hub.docker.com/r/clue/json-server)) 실행하기

```bash
docker run -d -p 3000:80 -v $(pwd)/json-server/db.json:/data/db.json clue/json-server
```

