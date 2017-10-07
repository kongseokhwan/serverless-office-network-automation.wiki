## NaaCS Openwhisk Module 
---
## 1. Testbed informations

Server : 35.187.147.69

Key : kongseokhwan.ppk

Folder : /home/kongseokhwan/openwhisk/naacs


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

