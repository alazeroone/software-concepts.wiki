### [Threading: ThreadPool](./Programming-Languages/Java/Threading/ThreadPool)

#### Overview

A ThreadPool in Java is a pool of worker threads that efficiently manage and execute tasks concurrently. It helps in reducing the overhead of creating and destroying threads frequently.

#### Key Concepts

1. **Executor Framework**: Provides a standard way to manage thread pools and execute tasks.
2. **ExecutorService**: An interface that represents a thread pool and provides methods for managing its lifecycle.

#### Creating a ThreadPool

1. **Fixed Thread Pool**: A pool with a fixed number of threads.
   ```java
   ExecutorService executor = Executors.newFixedThreadPool(10);
   ```

2. **Cached Thread Pool**: A pool that creates new threads as needed and reuses previously constructed threads when available.
   ```java
   ExecutorService executor = Executors.newCachedThreadPool();
   ```

3. **Single Thread Executor**: A pool with only one thread.
   ```java
   ExecutorService executor = Executors.newSingleThreadExecutor();
   ```

#### Submitting Tasks

Tasks can be submitted to the thread pool for execution.

1. **Runnable**: A task without a return value.
   ```java
   executor.submit(new Runnable() {
       public void run() {
           System.out.println("Task executed");
       }
   });
   ```

2. **Callable**: A task that returns a result.
   ```java
   Future<Integer> result = executor.submit(new Callable<Integer>() {
       public Integer call() {
           return 42;
       }
   });
   ```

#### Managing ThreadPool Lifecycle

1. **Shutdown**: Initiates an orderly shutdown in which previously submitted tasks are executed, but no new tasks will be accepted.
   ```java
   executor.shutdown();
   ```

2. **Shutdown Now**: Attempts to stop all actively executing tasks and halts the processing of waiting tasks.
   ```java
   List<Runnable> notExecutedTasks = executor.shutdownNow();
   ```

#### Example

```java
import java.util.concurrent.*;

public class ThreadPoolExample {
    public static void main(String[] args) {
        ExecutorService executor = Executors.newFixedThreadPool(5);

        for (int i = 0; i < 10; i++) {
            Runnable worker = new WorkerThread("" + i);
            executor.execute(worker);
        }
        executor.shutdown();
        while (!executor.isTerminated()) {
        }
        System.out.println("Finished all threads");
    }
}

class WorkerThread implements Runnable {
    private String message;
    
    public WorkerThread(String s) {
        this.message = s;
    }

    public void run() {
        System.out.println(Thread.currentThread().getName() + " (Start) message = " + message);
        processMessage();
        System.out.println(Thread.currentThread().getName() + " (End)");
    }

    private void processMessage() {
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```

---

Thread pools are essential for managing multiple concurrent tasks efficiently. They help improve performance by reusing existing threads and controlling the number of active threads, thus optimizing resource utilization.