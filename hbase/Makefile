NAME = nichanghao/hbase
VERSION = 2.4.18

# 列出命令目标
.PHONY: build up stop logs

build:
	docker build -t "${NAME}:${VERSION}" .
up:
	docker-compose up -d
stop:
	docker-compose stop
logs:
	docker-compose logs --tail=100 -f