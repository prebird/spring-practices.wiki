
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
  - Consumer 1에 도달한 요청은 실패한다. 실패한 메세지는 다시 큐로 들어간다. (`ConditionalRejectingErrorHandler` 의 로직에 따라 동작한다.)
  - 큐는 Round Robin 방식으로 순차적으로 분배한다. (에러 발생한 컨슈며인지, 재발행된 메세지 인지는 상관쓰지 않는다.)

<img width="649" alt="image" src="https://github.com/prebird/spring-practices/assets/78974381/eba7aa49-c656-481f-b2f8-5d622b47cd39">


## 2. Pub/Sub
- 연결된 모든 Subscriber 에게 동일한 메세지를 전달한다.
- Fanout exchange를 사용한다.
- 큐는 익명 큐(Anonymous Queue)를 사용하여 새로 Consumer 가 추가되면 자동으로 새 큐가 생기도록 한다.

## 3. Topic
- 메세지의 토픽 패턴에 따라 적당한 큐로 라우팅 된다.
- Topic Exchange 를 사용한다.
- Binding 에 규칙을 명시하고, 규칙에 해당한 메세지가 exchange에 도달하면 큐로 메세지를 전달한다.
- *(한 단어), #(이후 전체 단어) 와 같은 와일드카드가 제공되어 direct, fanout Exchange를 흉내낼 수 있다.
- 와일드카드로 인한 확장성 덕분에 가장 많이 사용된다. (추천됨)

# 추가
## RabbitTemplate
- `RabbitTemplate.convertAndSend()` : java 객체를 메세지로 변환한 후, default exchange 와 default routing key 로 전송


## WorkQueue라도 도착순서가 보장되지 않는다?
<img width="791" alt="image" src="https://github.com/prebird/spring-practices/assets/78974381/28d445ae-5696-40cb-8af0-226eb040212f">

## 메세지큐 컨슈머에서 예외가 발생한다면?
- 컨슈머 성공시: 컨슈머가 성공적으로 처리된다면 컨슈머는 `channel.basicAck` 를 메세지큐에 보내어 메세지가 성공적으로 처리되었음을 알립니다. (이때 확인은 메시지가 전달된 동일한 채널에서 이루어져야 하며, 다른 채널을 사용하려고 하면 프로토콜 예외가 발생합니다.)

- 컨슈머에서 예외 발생시: 컨슈머에서 예외가 발생한다면, 메세지큐에 `channel.basicReject`를 보내어 메세지의 소비가 제대로 되지 않았음을 알립니다.

-  메시지 재큐잉(Requeuing): 기본적으로 리스너가 예외를 던지면 해당 메시지는 다시 큐에 넣어집니다. 이는 기본 설정이며, defaultRequeueRejected=false로 설정하거나 AmqpRejectAndDontRequeueException 예외를 던질 경우 메시지가 재큐잉되지 않습니다. `channel.basicReject(deliveryTag, requeue)` 에서 requeue 는 실패한 메세지를 다시 큐에 집어넣을지 설정하는 값입니다. 이 값을 프레임워크에서 세팅하여 반환합니다.

## 만약, 예외가 난게 아니라 어플리케이션이 다운된다면?
예외가 발생한 경우라면, 어플리케이션은 basicReject를 호출하여 메세지가 처리되지 않았음을 MQ에 알린다. 하지만, 어플리케이션이 다운된 경우라면 명시적으로 basicReject 를 호출할 수 없는데 이는 어떻게 되는 걸까?

아래는 예상 
- QoS가 1로 설정되어 있는 경우, 메세지 ACK 가 오지 않으므로, 해당 어플리케이션으로는 다음 메세지가 전달되지 않는다.
- 메세지 ACK가 오지 않았으므로, 메세지 큐에서는 해당 메세지를 삭제하지 않는다. (ACK 가 올 일이 없으므로 계속 삭제되지 않은 상태로 남아있는다.)

확인 결과
- Ack 가 오지 않고 다운된 경우 확인하기 
  - 다른 구독자에게 전달되는지? 아니면 소비되지 않은 채로 남아있는지?
  - Ack 오지 않고, 특정 시간이 지나면 Reject 로 판단하고 다른 컨슈머로 재 전달 하는지?
- 예상과 동일하게, ACK 가 오지 않은 메세지는 계속 삭제되지 않고 메모리에 남아 있어서 메모리 부족을 야기할 수 있다.

아래 명령어로 ack 되지 않은 메세지 목록을 확인할 수 있다.
- `sudo rabbitmqctl list_queues name messages_ready messages_unacknowledged`

## 메세지의 영속성
메세지 영속성
- 메세지의 영속성은 MQ가 다운되더라도 메모리에 있는 메세지가 삭제되지 않도록 하는 성질입니다. 즉, MQ가 다운되더라도 재기동 하면 메세지는 살아납니다.
- 메세지의 영속성 보장을 위해서는 MessagePostProcessor 를 설정해야합니다. MessagePostProcessor는 메세지 보내기 전, 헤더나 페이로드 등을 설정하는데 사용되고, RabbitTemplate#convertAndSend 의 파라메터로 넘겨줄 수 있습니다.
- 메세지 영속성은 메세지의 DeliveryMode를 PERSISTENCE 로 하는 설정으로, 메세지 별로 설정합니다.

큐 내구성
- 큐의 내구성(Durable) 설정은 큐를 설정(queue.Declare)할 때 durable을 true로 주면서 가능하고, 큐에 대한 모든 메세지에 적용되는 설정입니다.

그럼에도 존재하는 유실 가능성
- 내구성/영속성 설정을 하더라도, 유실가능성은 존재합니다.
- 메세지 받기 -> 운영체제의 캐시에 전달 -> 디스크에 저장 과정을 통해 저장되는데, 이 과정에서 시스템이 다운되면 메세지 유실이 발생하는 것이다.
- 해당 상황이 발생할 확률은 거의 없지만, 이러한 유실도 방지해야한다면, 발행자 확인 (Publisher Confirm) 을 사용할 수 있다. 즉, 메세지 발행이 안전하게 저장될때 까지 Block 되는 것이다.(https://www.rabbitmq.com/docs/confirms)

## 메세지 분배방식 (Round Robin vs Fair Dispatch)
- 두 설정은 Basic.QoS의 Prefetch Size를 조절하면서 가능합니다.
- Prefetch Size 는 확인 처리하지 않은 메세지를 몇개나 미리 가져올 수 있을지를 결정하는 값입니다.
- Round Robin 방식은 Prefetch Size 를 0으로 (무한대로) 설정하여, Publish 되는대로 Round Robin 되어 메세지를 받습니다. 해당 설정은 메세지의 처리 시간을 고려하지 않은 방법일 수 있습니다.
- Fair Dispatch는 Prefetch Size를 1 이상으로 설정하는 것으로, Consumer 에서 처리하는 속도에 맞춰 메세지를 전달 받기 때문에, 한 어플리케이션의 처리량을 일정하게 유지할 수 있습니다.
- 기본 Prefetch Size 는 250 입니다. 이 값을 1로 설정하면 Ack를 전달 하기 전까지는 메세지를 다시 받지 않기 때문에 일정하게 유지할 수 있지만, 처리량이 매우 감소하기 때문에 보수적인 접근 방법입니다. **어플리케이션에 따라 적당히 조절하는 것이 중요하다.**

## Spring AMQP 에서 데이터를 받는 방법 (@RabbitListener 는 어떻게 메세지를 소비하는가)
- SimpleRabbitListenerContainerFactory 를 통해 SimpleMessageListenerContainer 를 설정할 수 있음 (팩토리 패턴)
- SimpleMessageListenerContainer 에 메세지를 소비하는 로직이 있음
- doReceiveAndExecute 에서 배치 사이즈만큼 반복문을 돌면서 메세지를 가져옴 (해당 메서드의 파라메터인 BlockingQueueConsumer 는 무엇인지 알아볼것)
- 가져온 메서드를 List<Message> 타입의 리스트에 담아서 한꺼번에 executeListener 를 호출함
- excuteListener 메서드는 AbstractMessageListenerContainer 에 존재하고, 메트릭 수집을 위한 Observation 로직을 호출함
- 이후, executeListenerAndHandleException -> doExecuteListener 를 호출하고, 
- doExecuteListener에는 등록된 MessagePostProcessor (메세지를 후처리)들을 호출함
- 후처리된 메세지 리스트를 invokeListener 로 넘기는데, proxy 객체를 통해 호출하는지 이후의 로직이 없음;; 
- AOP/프록시가 스프링에서 어떻게 동작하는지 공부한 다음 로직을 파악해볼 예정
- proxy.invokeListener 는 actualInvokeListener -> doInvokeListener 순으로 호출함
- doInvokeInvokeListener는 ChannelAwareMessageListener 의 onMessage 또는 onMessageBatch 를 호출함 (리스트이면 Batch를 호출함)
  <img width="642" alt="image" src="https://github.com/user-attachments/assets/570e6bdf-858c-4960-a4be-1ab10989bd52">
- ChannelAwareMessageListener 는 MessagingMessageListenerAdapter의 toMessagingMessage 를 호출하여 springframework.amqp.core.Message 타입을 springframework.messaging.Message 타입으로 변경함
- 또한, MessagingMessageListenerAdapter의 invokeHandlerAndProcessResult -> invokeHandler 순으로 호출함
- invokeHandler 는 amqp.rabbit.listener.adapter.HandlerAdapter.invoke() 호출
- HandlerAdapter의 invokerHandlerMethod 에는 @RabbitListener 를 명시한 메서드가 리플렉션되어 있음, invoke 호출시, 해당 메서드가 호출됨
- 호출된 결과는 InvocationResult에 담긴 후 반환됨
- 메서드 호출 후, cleanUpAfterInvoke 가 doInvokeListener메서드의 finally에서 호출됨 
- cleanUpAfterInvoke에서는 releaseResources를 통해 채널, 커넥션을 close 하고, 필요시 rabbitmq 트랜잭션을 commit 함
  <img width="939" alt="image" src="https://github.com/user-attachments/assets/bd26b444-e6f0-46e7-87bb-82e5fb54b93d">
- 이후 BlockingQueueConsumer 의 commitIfNecessary() 에서 AcknowledgeMode 가 Auto (스프링부트에서 자동으로 성공시 Ack 을 응답하는 설정)이면 Basic.Ack를 응답한다.
  <img width="833" alt="image" src="https://github.com/user-attachments/assets/6097e169-01ea-4adf-9dc4-98aa245fc001">
  - 하지만 코드상에는 !this.acknowledgeMode.isAutoAck() 로 적혀있는데, 내부 코드를 보면 NONE을 체크하는 것이다. 즉, isNone로 변경하는 것이 옳겠다.
  <img width="664" alt="image" src="https://github.com/user-attachments/assets/84c0dafe-8774-4cc4-a050-25c5d5b091e6">






## 배치로 메세지를 관리하기
### 배치로 메세지 보내기
- 스프링 AMQP는 배치로 메세지 보내는게 가능하다.(https://docs.spring.io/spring-amqp/reference/amqp/sending-messages.html#template-batching)
- 위 글에 따르면, 배치로 한번에 메세지를 보내는게 가능하고, 메모리에 저장되었다가 한번에 보내진다.
- 메모리에 저장되기 때문에 시스템이 다운되면 유실될 수 있다.

### 배치로 메세지 받기
- 두가지를 지원한다. (1. deBatch, 2. consumer Batch)
- 1. DeBatch 는 배치로 메세지를 publish 했을때 이를 쪼개는 것이다. (header 에 배치로 도착했다는 표시가 있는 듯 하다.)
- 2. consumber Batch : 컨슈머에서 알아서 여러개 모아서 List 로 만들어서 RabbitListener 어노테이션의 파라메터에 넣어준다.
- 해당 설정은 모두 SimpleRabbitListenerContainerFactory 를 통해 가능하다. 

### 배치 Consumer 설정 방법
- SimpleRabbitListenerContainerFactory 설정을 통해 가능하다.
- setDeBatchingEnabled 를 true 로 설정하면 producer에서 생성한 batch를 받을 수 있도록 활성화된다.
- setConsumerBatchEnabled 를 true 로 설정하면, consumer batch 가 활성화된다. 
- setConsumerBatchEnabled를 설정하면, 해당 설정을 하면 setBatchListener 가 자동 활성화된다.
- setBatchSize 를 통해 배치 사이즈를 설정할 수 있다.

### 배치 Consumer 주의 사항 1 : ACK 처리
- 배치는 List로 여러 메세지를 입력받는다. 프레임워크에서는 기본적으로 메세지들이 모두 처리된 후 한꺼번에 해당 메세지들의 ACK 응답을 RabbitMQ로 전송된다.
- 배치로 받은 메세지 중, 에러가 발생하면 전부 Reject 되어 버린다.
- 배치로 받은 메세지 중 일부만 reject 하려면 ACK Mode 를 MANUAL 로 한다음 수동으로 ACK 처리해 주어야한다.
- 수동으로 ACK 처리를 하려는 경우, 메서드에서 Delivery_Tag를 파라메터로 받아야 하며, 이를 위해서는 Message 객체를 통으로 입력 받아야 한다.
  아래는 Annotation기반 Listener (@RabbitListener 기반)을 사용하는 경우 수동 ACK 방법 <br/>
  <img width="878" alt="image" src="https://github.com/user-attachments/assets/801a6c7a-e83b-4d35-a6d6-3202313f97ba">
- 또한, 만약 수동으로 ACK를 할 경우, 프레임워크단에서 수행해주는 ACK 처리의 도움을 받지 못하게 된다. (좋은 방법은 아닌 것으로 판단된다.)

### 배치 Consumer 주의 사항2 : batch size와 prefetch count
- 배치 Consumer 에서는 최대 몇 건을 배치 처리할 지 하는 설정이 두가지가 있다. batch size와 prefetch count 이다.
- batch size는 프레임워크단의 설정이고, prefetch count 는 RabbitMQ에서 ACK 처리 전, 몇건의 메세지를 미리 가져올지에 관한 설정이다.
- batch size > prefetch count 일 경우에 대해 실험해 보았다.

<img width="621" alt="image" src="https://github.com/user-attachments/assets/0f166f5d-44da-471b-b80c-5c4f407d80e3">

- batch size 가 10, prefetch count 를 5로 설정하였을때, 배치 사이즈가 10이라도 5개의 메세지만 가져올 줄 알았는데, 10개의 메세지를 가지고 왔다.
- 아마 batch size 의 설정값이 우선적용 되는 것 같다. 아래 TRACE 로그를 보면, batch size인 10개로 prefetch count 가 설정되었다.
  
  <img width="850" alt="image" src="https://github.com/user-attachments/assets/6f3df855-d5ed-411d-9e12-a19dfa3a420c">

### 배치 Consumer 주의 사항3: 배치 설정시, List 타입 필수
- 배치 설정(정확히는 소비자 배치 설정 - setConsumerBatchEnabled)을 한 후, 메세지를 소비할 때에는 List<> 타입이어야한다. 그렇지 않으면 아래와 같은 에러가 난다.
  <img width="1321" alt="image" src="https://github.com/user-attachments/assets/dcdae296-978c-45e2-a1b8-faf7d4d7a8f7">

### 참고
- https://docs.spring.io/spring-amqp/reference/amqp/receiving-messages/batch.html
- https://docs.spring.io/spring-amqp/reference/amqp/receiving-messages/de-batching.html


## 비동기로 메세지 처리하기
- 스프링 AMQP는 비동기 메세지 처리를 제공한다. 메세지 처리가 다른 스레드에서 실행되므로, 메세지 처리 시간 동안 메세지 소비가 Block 되지 않는다.

### 메세지 소비 속도 조절
- 비동기 Listener 는 요청에 따라 비동기 스레드로 요청을 따로 처리하기 때문에, 메세지 소비 속도를 조절하지 않으면 끊임없이 메세지를 소비해 버린다.
- 메세지 소비 속도 조절은 prefetch size 로 가능하다. 
- prefetch size는 메세지를 ACK 보내기 전에 Consumer 가 미리 가져올 수 있는 메세지의 갯수를 나타내는 것으로, 비동기로 메세지를 처리하더라도 정해진 갯수만큼만 메세지를 가져온다.

### 비동기 Listener에서 예외 처리
- 비동기 Listener 내부에서 발생하는 에러는 java.util.concurrent.CompletionException 로 번역된다.
  <img width="914" alt="image" src="https://github.com/user-attachments/assets/c2840946-3f2b-4742-b205-719e8b6f7b42">
- 별다른 설정을 하지 않으면 실패된 메세지는 Reject, Requeue 되어 재처리된다.


## 회복성(resilience) 및 에러 처리
### 1. Auto Declaration 과 Reconnection
- Spring AMQP 에는 RabbitMQ의 컴포넌트(Queue, Exchange, Binding) 관리를 위해 RabbitAdmin 를 제공한다.
- RabbitAdmin는 '자동 선언'을 제공하여 어플리케이션이 구동될때 (정확히는 첫 RabbitMQ 요청을 전달할때) 자동으로 RabbitMQ 컴포넌트를 선언하고 연결한다.
- 그리고 이는 RabbitMQ와 연결이 끊어지고 (브로커 장애 등) 다시 복구되었을 때 다시 RabbitMQ와 자동으로 연결된다.
- DeclarableCustomizer 를 통해 연결 과정을 커스텀 할 수 있다.

### 2. Retry
- 동기 연결 중 에러가 발생했을때 재시도를 할 수 있다. 재시도는 Spring Retry의 AOP Intercepter 를 통해 이루어진다.
- Spring AMQP 에서는 Spring Retry 를 한번 감싸서 편하게 사용할 수 있는 기능을 제공한다. (with strongly typed callback interfaces 제공)
- `StatelessRetryOperationsInterceptor`와 `StatefulRetryOperationsInterceptor`이다.
- `StatelessRetryOperationsInterceptor`는 Stateless 즉, 트랜잭션이 사용되지 않는 케이스에 적절하다.
- `StatefulRetryOperationsInterceptor`는 트랜잭션 상황에서 실패시 롤백되어야 하는 경우에 사용될 수 있다.
- 트랜잭션 롤백을 위해서는 MessageId가 제공되어야한다. 자세한 내용은 문서 참조(https://docs.spring.io/spring-amqp/reference/amqp/resilience-recovering-from-errors-and-broker-failures.html#exception-classification-for-spring-retry)
- 아래와 같이 설정가능하고, 더 자세한 Retry 로직을 사용하려면 Spring Retry 의 `RetryTemplate`를 빈으로 등록해야한다.
```java
@Bean
public StatefulRetryOperationsInterceptor interceptor() {
    return RetryInterceptorBuilder.stateful()
            .maxAttempts(5)
            .backOffOptions(1000, 2.0, 10000) // initialInterval, multiplier, maxInterval
            .build();
}
```

### 3. 배치 Retry
- 배치의 경우 Retry 가 권장되지 않는다.
- Producer 배치는 그나마 복구가 가능한데 Consumer 배치는 복구가 거의 불가능하다.
- Producer 배치는 메세지가 하나뿐이기 때문에 가능하다.

### 4. 특정 횟수만큼 Retry 후, Reject 하기 (동기 방식)
- 따로 설정을 해주지 않는다면, 소비자에서 에러가 발생하면 Requeue 되어 재시도된다. 실패 발생시, Requeue 하지 않고 바로 Reject 되도록 하는 설정도 있지만, 재시도로 해결된 에러라면 몇번의 재시도를 해주는 것도 좋은 선택이다. 그렇다고 재시도 횟수에 제한을 두지 않으면 문제가 있는 메세지에 대해서는 무한정 재시도 되어버린다. 그래서, 특정 횟수만큼만 재시도 하도록 설정하는 것이 중요하다.
- 스프링 AMQP 에서는 재시도 매커니즘을 위해 Spring Retry 를 사용한다. 재시도를 위해 메세지가 Requeue 되어 RabbitMQ로 들어가서 다시 처리되는것이 아니라 것이 아니라, 어플리케이션 관점에서 Retry가 이루어진다. 즉, Retry 이후에는 해당 메세지가 다시 Requeue 되지 않도록 `setDefaultRequeueRejected(false)`로 설정해 주어야 무한 재시도가 되지 않는다.
- 설정 방법은 RetryInterceptor를 SimpleRabbitListenerContainerFactory의 setAdviceChain을 통해 설정해 주면 된다.
  ```java
    factory.setAdviceChain(RetryInterceptorBuilder.stateless()
        .maxAttempts(3)
        .backOffOptions(Duration.ofSeconds(3L).toMillis(), 2, Duration.ofSeconds(10L).toMillis())
        .build());
  ```

- 위 설정이 의미하는 바는 아래와 같다.
  - 최대 시도 횟수 : 3
  - backOffOptions : 재시도 간격 설정
  - backOffOptions 파라메터1 - 첫 시도 간격
  - backOffOptions 파라메터2 - multiplier (이전 시도 시간에 곱해져서 간격이 늘어남)
  - backOffOptions 파라메터2 - 최대 간격 (간격이 늘어나도 해당 설정을 늘어나지 못하도록 함)
  - 즉, 위 설정은 3초, 6초, 10초(12초 -> 10초) 간격마다 재시도를 한다.

- 내부 로직
  - 아래 캡처는 retry 가 활성화된 상태에서 에러 발생시의 Strack Trace이다. AMQP 로직 사이에 AOP로 Spring Retry 로직이 끼어들어가 있는 것을 확인할 수 있다.
  - 상세히 살펴보면, 원래는 Listener의 로직을 호출하던 AMQP의 AbstractMessageListenerContainer 클래스의 invokeListener 메서드가 Spring Retry의 RetryOperationsInterceptor.invoke() 를 호출하고, 그 다음 AMQP의 Listener를 호출하는 것을 확인할 수 있다.
  <img width="837" alt="image" src="https://github.com/user-attachments/assets/3e56de53-0519-486a-b181-8b053e976a20">


- 위 설정으로 인한 Retry는 동기 방식의 Listener에만 적용되고, 비동기 방식에는 적용되지 않는다.



- 참고
  - https://syaku.tistory.com/391
  - https://velog.io/@dhk22/RabbitMQ-Consumer%EC%97%90%EC%84%9C-%EC%98%88%EC%99%B8%EB%B0%9C%EC%83%9D-%EC%8B%9C-n%EB%B2%88-%EC%9E%AC%EC%8B%9C%EB%8F%84-%ED%9B%84-DLX%EB%A1%9C-%ED%81%90%EC%9E%89%ED%95%98%EA%B8%B0-with-Spring


### 5. 특정 횟수만큼 Retry 후, Reject 하기 (비동기 방식)
- 비동기 방식의 Listener 를 사용하는 경우, 설정을 통한 Retry 방식이 적용되지 않는데, 이는 Spring AMQP에서 Retry를 호출하는 시점이 비동기 작업 시작하기 전에 호출되기 때문이다.
- 아래 그림을 보면, Spring AQMP 에서 Retry 가 활성화된 경우, `AbstractMessageListenerContainer`에서 사용자가 정의한 로직(HandlerAdapter)을 수행하는 있는 `MessagingMessageListenerAdapter`를 호출하기 전에 AOP Intercepter로 Retry 로직을 끼워 넣는다. 만약 동기(sync)방식이라면, 사용자가 정의한 로직이 스레드 하나에 의해 한번만 수행되니 Retry가 적용된다. 하지만, 비동기(async)방식의 Listener의 경우, 여기서 여러개의 스레드가 만들어져서 개별로 사용자가 정의한 로직을 수행되게 되므로, 로직별로 Retry가 적용되지 못하게 된다.

  <img width="823" alt="image" src="https://github.com/user-attachments/assets/78eca931-a3e3-4665-94b3-15ad2b3a7604">

### 6. Asynchronous Listener 에 Retry 가 적용되지 않는 문제를 해결하기 위한 방법
- Spring AMQP 서치 결과 마땅한 자료가 없음
- Spring Kafka에서는 어떻게 해결할까?
  - Spring Kafka에서 이러한 문제를 어떻게 해결했는지 찾아봄
  - Kafka 에서는 Asynchronous Listener 가 존재하지만, 권장하지 않음. 그 이유는 Kafka 에서는 메세지 별로 Ack 처리를 하는 것이 아닌, offset 값을 조정함으로써 메제지의 처리 여부를 조정하기 때문에 순차적으로 메세지를 처리할 수 밖에 없음. 그렇기 때문에 동시에 여러 Consumer 를 두려고 할 때는 파티션을 나누어 Consumer 에게 할당하는 방법으로 동시에 여러 메세지를 처리함
- Spring AMQP에서.. 해당 문제를 해결하는 방법 2가지
#### 1. 비동기 Listener 내부 로직에 Retry 구현하기
  
  <img width="768" alt="image" src="https://github.com/user-attachments/assets/3e52d844-5d47-45c3-8783-19719980a39b">

#### 2. 동기 Listener 인스턴스를 여러개 만들기
  - 하나의 Queue를 구독하는 동기 Listener 를 여러개 만드는 방법
  - 만약 Kafka 를 사용한다면 해당 방법으로 구현될 것으로 예상함 (이 경우 하나의 큐가 아닌, 동일 Consumer 그룹으로 묶임)
  
  <img width="816" alt="image" src="https://github.com/user-attachments/assets/a68435f0-6d1e-440e-82bb-114aa1c3f664">


  




## 데드 레터 큐
- 작업큐를 선언할때, Dead Letter Exchage 와 Dead Letter Routing Key 를 선언하여 만들어야한다. 기존에 만들어진 큐에 DLX 연결은 불가능하며, 삭제 후 다시 만들어야한다.
  <img width="670" alt="image" src="https://github.com/user-attachments/assets/cc64ee6b-822f-4ed6-9004-f618c7d543fa">


