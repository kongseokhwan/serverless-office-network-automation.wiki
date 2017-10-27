## NaaCS Openwhisk Module 
---
## 1. Testbed informations

NaaCS Server : 35.187.147.69

Key : kongseokhwan.ppk

Folder : /home/kongseokhwan/openwhisk/naacs

Kafka Server (DB + Kafka + ML) : 35.201.232.113

Key : seokhwan_kong.ppk

Folder : /home/seokhwan_kong/naacs


## 2. NaaCS Openwhisk 초기화 작업

- API Host 설정 및 SSL 인증 관련 초기화 작업이 필요함


		./bin/wsk property set --apihost 172.17.0.1
	
		./bin/wsk property set --auth `cat ansible/files/auth.guest`
		
		cat ansible/files/auth.guest output 은 다음과 같음 
		
		23bc46b1-71f6-4ed5-8c54-816aa4f8c502:123zO3xZCLrMN6v2BKK1dXYFpXlPkccOFqm12CdAsMgRU4VrNZ9lyGVCGuMDGIwP
		
		23bc46b1-71f6-4ed5-8c54-816aa4f8c502 ==> USERNAME
		
		123zO3xZCLrMN6v2BKK1dXYFpXlPkccOFqm12CdAsMgRU4VrNZ9lyGVCGuMDGIwP ==> PASSWORD

## 3. NaaCS Openwhsk Action 모듈 생성

#### 3.1 Slack 모듈 action 생성
----

- Docker 기반 Slack action 모듈 컴파일 & 패키징


		 /home/kongseokhwan/openwhisk/naacs/actions/kulcloud/py-slack

		 docker run --rm -v "$PWD:/tmp" openwhisk/python2action sh -c "cd tmp; virtualenv virtualenv; source virtualenv/bin/activate; pip install -r requirements.txt;"

		 zip -r slack.zip virtualenv __main__.py


- Openwhisk Slack action 모듈 registration

		wsk -i action create slack --kind python:2 --main slack slack.zip

- Openwhisk Slack action 모듈 실행

		wsk -i action invoke slack --blocking --result --param token "xoxb-172489925216-BNFydvGBHzqkzMsDfrGgvwiJ" --param channel "#alert" --param message "ddos attack detection"

	현재 Slack action 모듈은 **token**, **channel**, **message** 를 argument 로 가짐.

	token 의 경우 https://kulcloud-alert.slack.com/services/B53UQLRUP 에서 확인하 수 있음 (https://kulcloud-alert.slack.com 채널)


#### 3.2 Mail 모듈 action 생성

- Docker 기반 Mail action 모듈 컴파일 & 패키징

		 /home/kongseokhwan/openwhisk/naacs/actions/kulcloud/py-mail

		 docker run --rm -v "$PWD:/tmp" openwhisk/python2action sh -c "cd tmp; virtualenv virtualenv; source virtualenv/bin/activate; pip install -r requirements.txt;"

		 zip -r mail.zip virtualenv __main__.py


- Openwhisk Mail action 모듈 registration

		wsk -i action create mail --kind python:2 --main mail mail.zip

- Openwhisk Mail action 모듈 실행

		wsk -i action invoke mail --blocking --result --param user_mail " kongseokhwan@gmail.com" --param message "ddos attack detection"

	현재 Mail action 모듈은 **user_mail**, **message** 를 argument 로 가짐.

	현재 sender 는 **alert@kulcloud.net** 으로 되어 있음.


#### 3.3 beem 모듈 action 생성

- Docker 기반 Mail action 모듈 컴파일 & 패키징

		 /home/kongseokhwan/openwhisk/naacs/actions/kulcloud/py-beem

		 docker run --rm -v "$PWD:/tmp" openwhisk/python2action sh -c "cd tmp; virtualenv virtualenv; source virtualenv/bin/activate; pip install -r requirements.txt;"

		 zip -r beem.zip virtualenv __main__.py


- Openwhisk BEEM action 모듈 registration

		wsk -i action create beem --kind python:2 --main beem beem.zip

- Openwhisk BEEM action 모듈 실행

		wsk -i action invoke beem --blocking --result --param device_name "se_prism"  --param controller "203.255.254.106:7171" --param acl_number "11" --param match_order "deny" --param src_host "1.0.0.11" --param src_mask "0.0.0.255" --param protocol "ip" --param dst_host "" --param dst_mask ""

#### 3.4 reboot 모듈 action 생성

- Docker 기반 reboot action 모듈 컴파일 & 패키징

		 /home/kongseokhwan/openwhisk/naacs/actions/kulcloud/py-beem-reboot

		 docker run --rm -v "$PWD:/tmp" openwhisk/python2action sh -c "cd tmp; virtualenv virtualenv; source virtualenv/bin/activate; pip install -r requirements.txt;"

		 zip -r reboot.zip virtualenv __main__.py


- Openwhisk reboot action 모듈 registration

		wsk -i action create reboot --kind python:2 --main reboot reboot.zip

- Openwhisk reboot action 모듈 실행

		wsk -i action invoke reboot --blocking --result --param controller "203.255.254.106:7171" --param  device_name "se_prism"

## 4. NaaCS Openwhsk REST API calls

- **중요**. 기본적으로 namespace 는 **guest** 를 사용

- X.509 를 bypass 시키기 위해, admin/password 와 10001 포트의 proxy 서버를 활용

#### 4.1 Trigger

	curl -u $USERNAME:$PASSWORD http://172.17.0.1:10001/api/v1/namespaces/guest/triggers | python -m json.tool

**Output**

	[
    {
        "annotations": [],
        "name": "DdosAttackDetection",
        "namespace": "guest",
        "publish": false,
        "version": "0.0.1"
    },
    {
        "annotations": [],
        "name": "SwitchErrorDetection",
        "namespace": "guest",
        "publish": false,
        "version": "0.0.1"
    }	
	]

#### 4.2 Action

	curl -u $USERNAME:$PASSWORD http://172.17.0.1:10001/api/v1/namespaces/guest/actions | python -m json.tool

**Output**

	[
    {
        "annotations": [
            {
                "key": "exec",
                "value": "python:2"
            }
        ],
        "name": "mail",
        "namespace": "guest",
        "publish": false,
        "version": "0.0.1"
    },
    {
        "annotations": [
            {
                "key": "exec",
                "value": "python:2"
            }
        ],
        "name": "slack",
        "namespace": "guest",
        "publish": false,
        "version": "0.0.1"
    }
	]


#### 4.3 Rule

	curl -u $USERNAME:$PASSWORD http://172.17.0.1:10001/api/v1/namespaces/guest/rules | python -m json.tool

**Output**

	[
    {
        "annotations": [],
        "name": "DdosAttackRule",
        "namespace": "guest",
        "publish": false,
        "version": "0.0.1"
    },
    {
        "annotations": [],
        "name": "SwitchErrorRule",
        "namespace": "guest",
        "publish": false,
        "version": "0.0.1"
    }
	]

## 5. NaaCS Kafka 초기화 작업

- NaaCS kafka 는 zookeeper / kafka / kafka connector / postgresql 로 구성됨.

- Naacs kafka 는 postgresql 에 저장된 정보를 producing 하고 consumer app 에게 전달됨.

#### 5.1 Kafka installation

http://debezium.io/docs/tutorial 참고

java installation (Confluent Kafka 설치를 위해 필수 설치 필요)

	sudo add-apt-repository ppa:webupd8team/java
	
	sudo apt-get update
	
	sudo apt-get install oracle-java8-installer
	
	sudo update-alternatives --config java
	
	


#### 5.2 Kafka start

(1) Confluent 사용 시 (Recommended)

https://docs.confluent.io/current/quickstart.html

(1-1) 모든 프로세스 사용 하는 경우

	$ confluent start

(1-2) Kafka connect 사용 하는 경우

	$ confluent start schema-registry
	
	$ connect-standalone /etc/schema-registry/connect-avro-standalone.properties /etc/kafka-connect-jdbc/source-quickstart-sqlite.properties
	
* https://docs.confluent.io/current/connect/connect-jdbc/docs/source_connector.html#quickstart 참고

(1-3) Kafka Postgresql Connect 설정 파일 (/etc/kafka-connect-jdbc/source-quickstart-postgres.properties)
	
	name=test-source-postgres-jdbc-autoincrement
	connector.class=io.confluent.connect.jdbc.JdbcSourceConnector
	tasks.max=10
	connection.url=jdbc:postgresql://127.0.0.1:5432/postgres?user=postgres&password=postgres
	mode=incrementing
	incrementing.column.name=equip_id
	topic.prefix=test-postgres-jdbc-
	
(1-4) Kafka Postgresql connect example

Kafka side start:

	$ confluent start schema-registry
	
	$ connect-standalone /etc/schema-registry/connect-avro-standalone.properties /etc/kafka-connect-jdbc/source-quickstart-postgres.properties
	
Kafka consumer side start:
	
	$ kafka-avro-console-consumer --new-consumer --bootstrap-server localhost:9092 --topic test-postgres-jdbc-playground --from-beginning

## 6. NaaCS ML Start

	$ cd /home/seokhwan_kong/naacs/ml/venv/skt_core

	$ python main.py -a timeseries --byte-mM=0.0,0.8 -l portscan helperfunc/flow_2017-09-21.csv out

	$ cd result_timeseries

	$ python -m SimpleHTTPServer 8182

- Web 을 통해 결과 값을 pdf 형태로 개시

#### 5.1 Kafka installation

(*) FAQs

* Postgres 설치 시 설정 문제

/etc/postgresql/9.5/main/pg_hba.conf 에서 다음 설정 필요

	local   all             all                                     trust

* Postgres 접속 시 기본 패스워드가 설정되어 있지 않아서 안되는 경우가 있음

		sudo -u postgres psql postgres
		
		# \password postgres

		Enter new password: 


/etc/postgres


(2) Debezium 사용 시

http://debezium.io/docs/tutorial

(1) Start Zookeeper

	$ docker run -it --rm --name zookeeper -p 2181:2181 -p 2888:2888 -p 3888:3888 debezium/zookeeper:0.6
	
(2) Start Kafka

	$ docker run -it --rm --name kafka -p 9092:9092 --link zookeeper:zookeeper debezium/kafka:0.6
	
(3) Start Database (MySQL)

	$ docker run -it --rm --name mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=debezium -e MYSQL_USER=mysqluser -e MYSQL_PASSWORD=mysqlpw debezium/example-mysql:0.6
	
(4) Start Kafka Connect

	$ docker run -it --rm --name connect -p 8083:8083 -e GROUP_ID=1 -e CONFIG_STORAGE_TOPIC=my_connect_configs -e OFFSET_STORAGE_TOPIC=my_connect_offsets --link zookeeper:zookeeper --link kafka:kafka --link mysql:mysql debezium/connect:0.6



#### 5.2 Kafka python client module installation

https://github.com/confluentinc/confluent-kafka-python 참고

confluent-kafka-python 의 dependency 모듈 설치를 위해 하단 링크 참고. 다음 링크를 참고해서 APT Repo 가 업데이트 되어야만 상기 python 모듈이 설치됨. 

librdkafka >= 0.9.1 이 문제가 되는 경우가 많음.

https://docs.confluent.io/current/installation.html#installation-apt 


kafka python client example (test_con.py)

	!/usr/bin/python

	from confluent_kafka import Consumer, KafkaError

	c = Consumer({'bootstrap.servers': '172.17.0.3:9092', 'group.id': 'kong',
              'default.topic.config': {'auto.offset.reset': 'smallest'}})
	c.subscribe(['dbserver1.inventory.customers'])
	running = True
	while running:
	    msg = c.poll()
    		if not msg.error():
        		print('Received message: %s' % msg.value().decode('utf-8'))
		elif msg.error().code() != KafkaError._PARTITION_EOF:
        	print(msg.error())
        	running = False
		c.close()

- bootstrap.servers : kafka server IP + Port

- group.id : 아무 unique 한 이름 이면 됨

- dbserver1.inventory.custmers : 관심 있는 topic 이름

---

#### * Reference sites

- nodejs ip-address IPv4/6 parsing module

https://github.com/beaugunderson/ip-address

https://github.com/whitequark/ipaddr.js

https://github.com/rs/node-netmask

https://github.com/arminhammer/node-cidr#IPv4+reverse

- nodejs Validator

https://www.npmjs.com/package/validator

- nodejs basic authorization

https://www.haykranen.nl/2011/06/21/basic-http-authentication-in-node-js-using-the-request-module/

- Kafka & postgresql pipeline opensource

http://debezium.io/docs/tutorial/

