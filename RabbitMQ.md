
## 1. Work Queue
<img width="275" alt="image" src="https://github.com/prebird/spring-practices/assets/78974381/8398a0fa-9645-4f2b-a7a6-da47392fcd82">

### 사용목적
- 시간이 많이걸리는 작업을 백그라운드에서 순차적으로 수행하기 위함
- 작업을 메세지로 만들어서 큐에 넣어두고, 스케줄링에 맞춰 꺼내져 수행되게됨
- HTTP 커넥션 시간이 정해져 있는 웹 어플리케이션에서 주로 사용될 수 있다.

## 2. Pub/Sub



## RabbitTemplate
- `RabbitTemplate.convertAndSend()` : java 객체를 메세지로 변환한 후, default exchange 와 default routing key 로 전송


