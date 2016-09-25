# Running your crawlers in seperate threads
First, your class must implement the Runnable interface. The run method should call the crawler's start method.
```java
public class MyCrawler extends BaseCrawler implements Runnable {

    ...

    public void run() {
        // Call the crawler's start method
        start();
    }
}
```

Finally, start your crawler:
```java
MyCrawler myCrawler = new MyCrawler();
new Thread(myCrawler).start();
```