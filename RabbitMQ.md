
## 1. Work Queue
<img width="275" alt="image" src="https://github.com/prebird/spring-practices/assets/78974381/8398a0fa-9645-4f2b-a7a6-da47392fcd82">

### 사용목적
- 시간이 많이걸리는 작업을 백그라운드에서 순차적으로 수행하기 위함
- 작업을 메세지로 만들어서 큐에 넣어두고, 스케줄링에 맞춰 꺼내져 수행되게됨
- HTTP 커넥션 시간이 정해져 있는 웹 어플리케이션에서 주로 사용될 수 있다.

### 동작 프로세스
- 상황
  - Consumer가 2개
  - Producer가 book1,2,3,4를 보냈을때
  - Consumer 별 처리시간이 동일할때
- 결과
  - 아래와 같이 consumer들에게 번갈아 처리가됩니다.

<img width="470" alt="image" src="https://github.com/prebird/spring-practices/assets/78974381/7de96580-8150-4dbc-b704-21a8519b6439">




### 에러 발생시 프로세스
- 상황
  - Consumer 2개, 1번 Consumer 장애 상황
  - Producer가 Book 1,2,3,4를 보냈을 때
- 결과
  - Consumer 1에 도달한 요청은 실패한다. 실패한 메세지는 다시 큐로 들어간다.
  - 큐는 Round Robin 방식으로 순차적으로 분배한다. (에러 발생한 컨슈며인지, 재발행된 메세지 인지는 상관쓰지 않는다.)

<img width="649" alt="image" src="https://github.com/prebird/spring-practices/assets/78974381/eba7aa49-c656-481f-b2f8-5d622b47cd39">


## 2. Pub/Sub



## RabbitTemplate
- `RabbitTemplate.convertAndSend()` : java 객체를 메세지로 변환한 후, default exchange 와 default routing key 로 전송


## 도착순서가 보장되지 않는다?
<img width="791" alt="image" src="https://github.com/prebird/spring-practices/assets/78974381/28d445ae-5696-40cb-8af0-226eb040212f">



