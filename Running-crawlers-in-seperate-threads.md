# Speed up crawling

Imagine the following situation:
* You need to scrape product information from a large online store
* The products are listed in different categories
* The crawling takes a very long time to finish

To speed up the process, you could create a crawler for all the available product categories and run them in seperate threads.

It is important to note that the Selenium WebDriver is not thread-safe! Do not try to use the same instance from different threads.

## Implementation example

The extending class has to implement the `Runnable` interface and the `run` method should call the crawler's `start` method.
```java
public class MyCrawler extends BaseCrawler implements Runnable {

    // ...

    public void run() {
        start();
    }
}
```

Start the crawler in a seperate thread.
```java
// Create the configuration
CrawlerConfiguration config = new CrawlerConfigurationBuilder()
        .setOffsiteRequestFiltering(true)
        .addAllowedCrawlDomain("example.com")
        .addCrawlSeed(new CrawlRequestBuilder("http://example.com").build())
        .build();

// Create the crawler in a seperate thread using the configuration above
MyCrawler crawler = new MyCrawler(config);
new Thread(crawler).start();
```