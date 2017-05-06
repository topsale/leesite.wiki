# LeeSite 1.0.0 Release Notes

第一个发行版本，已经过大量测试，可以放心上生产

## Disruptor

### Maven

```xml
<dependency>
	<groupId>com.lmax</groupId>
	<artifactId>disruptor</artifactId>
	<version>${disruptor.version}</version>
</dependency>
```

### 开发步骤

#### 定义事件

```java
package com.lmax.disruptor.demo;

/**
 * 1.定义事件
 * Created by Lusifer on 2017/5/4.
 */
public class InParkingDataEvent {
   private String carLicense;

   public String getCarLicense() {
      return carLicense;
   }

   public void setCarLicense(String carLicense) {
      this.carLicense = carLicense;
   }
}
```

#### 定义事件工厂

```java
package com.lmax.disruptor.demo;

import com.lmax.disruptor.EventFactory;

/**
 * 2.定义事件工厂
 * Created by Lusifer on 2017/5/4.
 */
public class InParkingDataEventFactory implements EventFactory<InParkingDataEvent> {
   @Override
   public InParkingDataEvent newInstance() {
      return new InParkingDataEvent();
   }
}
```

#### 定义事件处理的具体实现

```java
package com.lmax.disruptor.demo;

import com.lmax.disruptor.EventHandler;

/**
 * 3.定义事件处理的具体实现，这里是模拟 Kafka 操作（对应 TestP1C1C2C3 中的 C1）
 * Created by Lusifer on 2017/5/4.
 */
public class InParkingDataEventKafkaHandler implements EventHandler<InParkingDataEvent> {
   @Override
   public void onEvent(InParkingDataEvent event, long sequence, boolean endOfBatch) throws Exception {
      long threadId = Thread.currentThread().getId();
      String carLicense = event.getCarLicense();
      System.out.println(String.format("Thread ID %s send %s in plaza message to kafka ...", threadId, carLicense));
   }
}
```

```java
package com.lmax.disruptor.demo;

import com.lmax.disruptor.EventHandler;
import com.lmax.disruptor.WorkHandler;

/**
 * 3.定义事件处理的具体实现，这里是模拟数据库操作（对应 TestP1C1C2C3 中的 C2）
 * Created by Lusifer on 2017/5/4.
 */
public class InParkingDataEventDbHandler implements EventHandler<InParkingDataEvent>, WorkHandler<InParkingDataEvent> {
   @Override
   public void onEvent(InParkingDataEvent event) throws Exception {
      long threadId = Thread.currentThread().getId();
      String carLicense = event.getCarLicense();
      System.out.println(String.format("Thread ID %s save %s into db ...", threadId, carLicense));
   }

   @Override
   public void onEvent(InParkingDataEvent event, long sequence, boolean endOfBatch) throws Exception {
      this.onEvent(event);
   }
}
```

```java
package com.lmax.disruptor.demo;


import com.lmax.disruptor.EventHandler;

/**
 * 3.定义事件处理的具体实现，这里是模拟短信操作（对应 TestP1C1C2C3 中的 C3）
 * Created by Lusifer on 2017/5/4.
 */
public class InParkingDataEventSmsHandler implements EventHandler<InParkingDataEvent> {
   @Override
   public void onEvent(InParkingDataEvent event, long sequence, boolean endOfBatch) throws Exception {
      long threadId = Thread.currentThread().getId();
      String carLicense = event.getCarLicense();
      System.out.println(String.format("Thread ID %s send %s in plaza sms to user ...", threadId, carLicense));
   }
}
```

#### 发布事件类实现

```java
package com.lmax.disruptor.demo;

import java.nio.ByteBuffer;

import com.lmax.disruptor.EventTranslatorOneArg;
import com.lmax.disruptor.RingBuffer;

/**
 * 4.发布事件类实现（生产者，对应 TestP1C1C2C3 中的 P1）
 * Disruptor 要求 RingBuffer.publish 必须得到调用，如果发生异常也一样要调用publish ，
 * 那么，很显然这个时候需要调用者在事件处理的实现上来判断事件携带的数据是否是正确的或者完整的
 * Created by Lusifer on 2017/5/4.
 */
public class InParkingDataEventPublisher {
   private final RingBuffer<InParkingDataEvent> ringBuffer;

   public InParkingDataEventPublisher(RingBuffer<InParkingDataEvent> ringBuffer) {
      this.ringBuffer = ringBuffer;
   }

   private static final EventTranslatorOneArg<InParkingDataEvent, ByteBuffer> TRANSLATOR = new EventTranslatorOneArg<InParkingDataEvent, ByteBuffer>() {
      @Override
      public void translateTo(InParkingDataEvent event, long sequence, ByteBuffer byteBuffer) {
         event.setCarLicense(byteBuffer.asCharBuffer().toString());
         System.out.println("Thread ID " + Thread.currentThread().getId() + " 写完一个 Event");
      }
   };

   public void onData(ByteBuffer byteBuffer) {
      ringBuffer.publishEvent(TRANSLATOR, byteBuffer);
   }
}
```

#### 定义用于事件处理的线程池, 指定等待策略, 启动 Disruptor，执行完毕后关闭Disruptor

```java
package com.lmax.disruptor.demo;

import java.nio.ByteBuffer;
import java.nio.charset.StandardCharsets;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

import com.lmax.disruptor.RingBuffer;
import com.lmax.disruptor.YieldingWaitStrategy;
import com.lmax.disruptor.dsl.Disruptor;
import com.lmax.disruptor.dsl.EventHandlerGroup;
import com.lmax.disruptor.dsl.ProducerType;

/**
 * 定义用于事件处理的线程池, 指定等待策略, 启动 Disruptor,执行完毕后关闭Disruptor
 * Created by Lusifer on 2017/5/4.
 */
public class TestP1C1C2C3 {
   private static final int LOOP = 10; // 模拟10辆车入场
   // private static final int LOOP = 10000; // 模拟10000辆车入场

   public static void main(String[] args) throws InterruptedException {
      //    example1();
      example2();
   }

   private static void example1() {
      long beginTime = System.currentTimeMillis();

      // Executor that will be used to construct new threads for consumers
      ExecutorService executor = Executors.newCachedThreadPool();

      // The factory for the event
      InParkingDataEventFactory factory = new InParkingDataEventFactory();

      // Specify the size of the ring buffer, must be power of 2.
      int bufferSize = 1024;

      // Construct the Disruptor
      Disruptor<InParkingDataEvent> disruptor = new Disruptor<>(factory, bufferSize, executor);

      // Connect the handler
      disruptor.handleEventsWith(new InParkingDataEventKafkaHandler());

      // Start the Disruptor, starts all threads running
      disruptor.start();

      // Get the ring buffer from the Disruptor to be used for publishing.
      RingBuffer<InParkingDataEvent> ringBuffer = disruptor.getRingBuffer();

      // Get the ring buffer from the Disruptor to be used for publishing.
      InParkingDataEventPublisher publisher = new InParkingDataEventPublisher(ringBuffer);
      for (int i = 0; i < LOOP; i++) {
         int num = (int) (Math.random() * 8000);
         num = num + 1000;
         String sendString = "粤B" + num;
         ByteBuffer sendBuffer = ByteBuffer.wrap(sendString.getBytes(StandardCharsets.UTF_16));
         publisher.onData(sendBuffer);

         try {
            Thread.sleep(1000L);
         } catch (InterruptedException e) {
            e.printStackTrace();
         }
      }

      disruptor.shutdown();
      executor.shutdown();
      System.out.println("总耗时：" + (System.currentTimeMillis() - beginTime));
   }

   private static void example2() {
      long beginTime = System.currentTimeMillis();

      int bufferSize = 1024;
      // Disruptor 交给线程池来处理，共计 p1, c1, c2, c3 四个线程
      ExecutorService executor = Executors.newFixedThreadPool(4);

      // 构造缓冲区与事件生成
      InParkingDataEventFactory factory = new InParkingDataEventFactory();
      // ProducerType.SINGLE 单生产者
      // YieldingWaitStrategy 在多次循环尝试不成功后，选择让出CPU，等待下次调。平衡了延迟和CPU资源占用，但延迟也比较均匀。
      Disruptor<InParkingDataEvent> disruptor = new Disruptor<>(factory, bufferSize, executor, ProducerType.SINGLE, new YieldingWaitStrategy());

      // 使用 Disruptor 创建消费者组
      EventHandlerGroup<InParkingDataEvent> handlerGroup = disruptor.handleEventsWith(new InParkingDataEventKafkaHandler(), new InParkingDataEventDbHandler());

      InParkingDataEventSmsHandler smsHandler = new InParkingDataEventSmsHandler();
      // 声明在C1,C2完事之后发送短信消息，也就是流程走到C3
      handlerGroup.then(smsHandler);

      disruptor.start(); // 启动

      RingBuffer<InParkingDataEvent> ringBuffer = disruptor.getRingBuffer();
      // 生产者准备
      InParkingDataEventPublisher publisher = new InParkingDataEventPublisher(ringBuffer);
      for (int i = 0; i < LOOP; i++) {
         int num = (int) (Math.random() * 8000);
         num = num + 1000;
         String sendString = "粤B" + num;
         ByteBuffer sendBuffer = ByteBuffer.wrap(sendString.getBytes(StandardCharsets.UTF_16));
         publisher.onData(sendBuffer);

         try {
            Thread.sleep(1000L);
         } catch (InterruptedException e) {
            e.printStackTrace();
         }
      }

      disruptor.shutdown();
      executor.shutdown();

      System.out.println("总耗时：" + (System.currentTimeMillis() - beginTime));
   }
}
```