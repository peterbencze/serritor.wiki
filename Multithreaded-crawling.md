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
public static void main(String[] args) {
    // Create the configuration
    CrawlerConfiguration config = new CrawlerConfigurationBuilder().setOffsiteRequestFiltering(true)
            .addAllowedCrawlDomain("example.com")
            .addCrawlSeed(new CrawlRequestBuilder("http://example.com").build())
            .build();

    // Create the crawler using the configuration above
    MyCrawler crawler = new MyCrawler(config);

    // Start it
    new Thread(myCrawler).start();
}
```