# LeeSite 1.0.4 Release Notes

之前的 Disruptor 使用方式不当，会造成线程阻塞，该版本重新实现了相关代码

## Fix Bugs

1. 重新实现了发送短信验证码的 Disruptor
2. 重新实现了 Disruptor 的案例代码

## Disruptor 的使用步骤

### Setp1 定义事件

```java
package com.lmax.disruptor.demo.publisher;

/**
 * 定义事件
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

### Step2 定义事件工厂

```java
package com.lmax.disruptor.demo.publisher;

import com.lmax.disruptor.EventFactory;

/**
 * 定义事件工厂
 * Created by Lusifer on 2017/5/4.
 */
public class InParkingDataEventFactory implements EventFactory<InParkingDataEvent> {
   @Override
   public InParkingDataEvent newInstance() {
      return new InParkingDataEvent();
   }
}
```

### Step3 定义事件处理的具体实现

#### 模拟数据库操作

```java
package com.lmax.disruptor.demo.consumer;

import com.lmax.disruptor.EventHandler;
import com.lmax.disruptor.WorkHandler;
import com.lmax.disruptor.demo.publisher.InParkingDataEvent;

/**
 * 定义事件处理的具体实现，这里是模拟数据库操作（对应 TestP1C1C2C3 中的 C2）
 * 注意：消费者消费事件处理器，这处需要执行速度足够快。否则，会影响 ringBuffer 后续没空间加入新的数据。因此，不能做业务耗时操作。建议另外开始java 线程池处理消息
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
      System.out.println("value:" + event.getCarLicense() + " sequence:" + sequence + " endOfBatch:" + endOfBatch);
      this.onEvent(event);
   }
}
```

#### 模拟 Kafka 操作

```java
package com.lmax.disruptor.demo.consumer;


import com.lmax.disruptor.EventHandler;
import com.lmax.disruptor.demo.publisher.InParkingDataEvent;

/**
 * 定义事件处理的具体实现，这里是模拟 Kafka 操作（对应 TestP1C1C2C3 中的 C1）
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

#### 模拟短信操作

```java
package com.lmax.disruptor.demo.consumer;


import com.lmax.disruptor.EventHandler;
import com.lmax.disruptor.demo.publisher.InParkingDataEvent;

/**
 * 定义事件处理的具体实现，这里是模拟短信操作（对应 TestP1C1C2C3 中的 C3）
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

### Step4 发布事件类实现

```java
package com.lmax.disruptor.demo.publisher;

import com.lmax.disruptor.EventTranslatorOneArg;
import com.lmax.disruptor.RingBuffer;

/**
 * 发布事件类实现（生产者，对应 TestP1C1C2C3 中的 P1）
 * Disruptor 要求 RingBuffer.publish 必须得到调用，如果发生异常也一样要调用publish ，
 * 那么，很显然这个时候需要调用者在事件处理的实现上来判断事件携带的数据是否是正确的或者完整的
 * Created by Lusifer on 2017/5/4.
 */
public class InParkingDataEventPublisher {
   private final RingBuffer<InParkingDataEvent> ringBuffer;

   public InParkingDataEventPublisher(RingBuffer<InParkingDataEvent> ringBuffer) {
      this.ringBuffer = ringBuffer;
   }

   /**
    * 该方法将 ringBuffer 中的消息，转换成 java 对象格式，方便消费者直接操作 Event 对象
    */
   private static final EventTranslatorOneArg<InParkingDataEvent, String> TRANSLATOR = new EventTranslatorOneArg<InParkingDataEvent, String>() {
      @Override
      public void translateTo(InParkingDataEvent event, long sequence, String carLicense) {
         event.setCarLicense(carLicense);
         System.out.println("Thread ID " + Thread.currentThread().getId() + " 写完一个 Event");
      }
   };

   public void onData(String carLicense) {
      ringBuffer.publishEvent(TRANSLATOR, carLicense);
   }
}
```

### Step5 单线程模式(简单案例，可用于单机执行)

```java
package com.lmax.disruptor.demo;

import java.util.concurrent.Executors;
import java.util.concurrent.ThreadFactory;

import com.lmax.disruptor.BlockingWaitStrategy;
import com.lmax.disruptor.RingBuffer;
import com.lmax.disruptor.demo.consumer.InParkingDataEventDbHandler;
import com.lmax.disruptor.demo.publisher.InParkingDataEvent;
import com.lmax.disruptor.demo.publisher.InParkingDataEventFactory;
import com.lmax.disruptor.demo.publisher.InParkingDataEventPublisher;
import com.lmax.disruptor.dsl.Disruptor;
import com.lmax.disruptor.dsl.ProducerType;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

/**
 * 单线程模式
 * Created by Lusifer on 2017/5/27.
 */
public final class InParkingSingleDisruptor {
   private static Logger logger = LoggerFactory.getLogger(InParkingSingleDisruptor.class);

   // 指定 ringBuffer 字节大小, 必须是 2 的倍数
   private static final int BUFFER_SIZE = 1024;

   private ThreadFactory threadFactory;
   private InParkingDataEventFactory factory;
   private Disruptor<InParkingDataEvent> disruptor;
   private RingBuffer<InParkingDataEvent> ringBuffer;
   private InParkingDataEventPublisher publisher;

   private InParkingSingleDisruptor() {
      // 执行器，用于构造消费者线程
      threadFactory = Executors.defaultThreadFactory();
      threadFactory = Executors.defaultThreadFactory();
      // 指定事件工厂
      factory = new InParkingDataEventFactory();

      // 单线程模式，获取额外的性能
      disruptor = new Disruptor<InParkingDataEvent>(factory, BUFFER_SIZE, threadFactory, ProducerType.SINGLE, new BlockingWaitStrategy());
      // 设置事件业务处理器 -> 消费者
      disruptor.handleEventsWith(new InParkingDataEventDbHandler());
      // 启动 disruptor 线程
      disruptor.start();

      // 获取 ringBuffer 环，用于接取生产者生产的事件
      ringBuffer = disruptor.getRingBuffer();

      // 为 ringBuffer 指定事件生产者
      publisher = new InParkingDataEventPublisher(ringBuffer);

      logger.debug("Created InParkingSingleDisruptor.");
   }

   public void publish(String carLicense) {
      publisher.onData(carLicense);
   }

   /**
    * 服务器关闭时别忘记调用
    */
   public void shutdown() {
      disruptor.shutdown();
   }

   /**
    * 静态初始化器，由 JVM 来保证线程安全
    */
   private static class SingletonHolder {
      private static InParkingSingleDisruptor instance = new InParkingSingleDisruptor();
   }

   public static InParkingSingleDisruptor getInstance() {
      return InParkingSingleDisruptor.SingletonHolder.instance;
   }

}
```

### Step6 多线程模式(消费者组案例，可用于 WebApp)

```java
package com.lmax.disruptor.demo;

import java.util.concurrent.Executors;
import java.util.concurrent.ThreadFactory;

import com.lmax.disruptor.RingBuffer;
import com.lmax.disruptor.YieldingWaitStrategy;
import com.lmax.disruptor.demo.consumer.InParkingDataEventDbHandler;
import com.lmax.disruptor.demo.consumer.InParkingDataEventKafkaHandler;
import com.lmax.disruptor.demo.consumer.InParkingDataEventSmsHandler;
import com.lmax.disruptor.demo.publisher.InParkingDataEvent;
import com.lmax.disruptor.demo.publisher.InParkingDataEventFactory;
import com.lmax.disruptor.demo.publisher.InParkingDataEventPublisher;
import com.lmax.disruptor.dsl.Disruptor;
import com.lmax.disruptor.dsl.EventHandlerGroup;
import com.lmax.disruptor.dsl.ProducerType;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

/**
 * 多线程模式
 * Created by Lusifer on 2017/5/27.
 */
public final class InParkingMultiDisruptor {
   private static Logger logger = LoggerFactory.getLogger(InParkingMultiDisruptor.class);

   // 指定 ringBuffer 字节大小, 必须是 2 的倍数
   private static final int BUFFER_SIZE = 1024;

   private ThreadFactory threadFactory;
   private InParkingDataEventFactory factory;
   private Disruptor<InParkingDataEvent> disruptor;
   private RingBuffer<InParkingDataEvent> ringBuffer;
   private InParkingDataEventPublisher publisher;

   private InParkingMultiDisruptor() {
      // 执行器，用于构造消费者线程
      threadFactory = Executors.defaultThreadFactory();
      threadFactory = Executors.defaultThreadFactory();
      // 指定事件工厂
      factory = new InParkingDataEventFactory();

      /**
       * 多线程模式
       * YieldingWaitStrategy 在多次循环尝试不成功后，选择让出CPU，等待下次调。平衡了延迟和CPU资源占用，但延迟也比较均匀
       */
      disruptor = new Disruptor<InParkingDataEvent>(factory, BUFFER_SIZE, threadFactory, ProducerType.MULTI, new YieldingWaitStrategy());

      // 使用 Disruptor 创建消费者组
      EventHandlerGroup<InParkingDataEvent> handlerGroup = disruptor.handleEventsWith(new InParkingDataEventKafkaHandler(), new InParkingDataEventDbHandler());
      InParkingDataEventSmsHandler smsHandler = new InParkingDataEventSmsHandler();
      // 声明在 C1,C2 完事之后发送短信消息，也就是流程走到 C3
      handlerGroup.then(smsHandler);

      // 启动 disruptor 线程
      disruptor.start();

      // 获取 ringBuffer 环，用于接取生产者生产的事件
      ringBuffer = disruptor.getRingBuffer();

      // 为 ringBuffer 指定事件生产者
      publisher = new InParkingDataEventPublisher(ringBuffer);

      logger.debug("Created InParkingMultiDisruptor.");
   }

   public void publish(String carLicense) {
      publisher.onData(carLicense);
   }

   /**
    * 服务器关闭时别忘记调用
    */
   public void shutdown() {
      disruptor.shutdown();
   }

   /**
    * 静态初始化器，由 JVM 来保证线程安全
    */
   private static class SingletonHolder {
      private static InParkingMultiDisruptor instance = new InParkingMultiDisruptor();
   }

   public static InParkingMultiDisruptor getInstance() {
      return InParkingMultiDisruptor.SingletonHolder.instance;
   }
}
```

### Step7 测试

```java
package com.lmax.disruptor.demo;

/**
 * 定义用于事件处理的线程池, 指定等待策略, 启动 Disruptor,执行完毕后关闭Disruptor
 * Created by Lusifer on 2017/5/4.
 */
public class TestP1C1C2C3 {
   private static final int LOOP = 10; // 模拟 10 辆车入场
// private static final int LOOP = 10000000; // 模拟 10000000 辆车入场

   public static void main(String[] args) throws InterruptedException {
      example1();
      example2();
   }

   /**
    * 简单案例
    */
   private static void example1() {
      long beginTime = System.currentTimeMillis();

      for (int i = 0 ; i < LOOP ; i++) {
         int num = (int) (Math.random() * 8000);
         num = num + 1000;
         String sendString = "粤B" + num;
         InParkingSingleDisruptor.getInstance().publish(sendString);

         try {
            Thread.sleep(1000L);
         } catch (InterruptedException e) {
            e.printStackTrace();
         }
      }

      InParkingSingleDisruptor.getInstance().shutdown();
      System.out.println("总耗时：" + (System.currentTimeMillis() - beginTime));
   }

   /**
    * 使用消费者组
    */
   private static void example2() {
      long beginTime = System.currentTimeMillis();

      InParkingMultiDisruptor disruptor = InParkingMultiDisruptor.getInstance();

      for (int i = 0 ; i < LOOP ; i++) {
         int num = (int) (Math.random() * 8000);
         num = num + 1000;
         String sendString = "粤B" + num;
         InParkingMultiDisruptor.getInstance().publish(sendString);

         try {
            Thread.sleep(1000L);
         } catch (InterruptedException e) {
            e.printStackTrace();
         }
      }

      InParkingMultiDisruptor.getInstance().shutdown();
      System.out.println("总耗时：" + (System.currentTimeMillis() - beginTime));
   }
}
```

### Step8 销毁 Disruptor

务必要在 WebContextListener 的 contextDestroyed() 方法下调用相关 Disruptor 的 shutdown() 方法