# Running your crawlers in seperate threads
First, your class must implement the _Runnable_ interface. The _run_ method should call the crawler's _start_ method.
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