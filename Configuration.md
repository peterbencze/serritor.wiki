# Configuring your crawler

When your class extends the BaseCrawler class, it inherits a variable called **config**. This variable is an instance of CrawlerConfiguration, which is used to configure the crawler. This variable cannot be overriden. The settings come into effect when the crawler's start method is called.

### Setting the WebDriver
```java
config.setWebDriver(new ChromeDriver());
```
The crawler uses [HtmlUnitDriver](https://github.com/SeleniumHQ/selenium/wiki/HtmlUnitDriver) by default.
### Adding crawl seeds
The first crawl requests that are fed to the crawler before it is started are called crawl seeds. There are four ways to add crawl seeds to the crawler:

* A single crawl request:
```java
CrawlRequest request1 = new CrawlRequestBuilder("http://example1.com").build();
config.addCrawlSeed(request1);

CrawlRequest request2 = new CrawlRequestBuilder(new URL("http://example2.com")).build();
config.addCrawlSeed(request2);
```

* A list of crawl requests:
```java
CrawlRequest request1 = new CrawlRequestBuilder("http://example1.com").build();
CrawlRequest request2 = new CrawlRequestBuilder(new URL("http://example2.com")).build();
config.addCrawlSeeds(Arrays.asList(request1, request2));
```

**Make sure that all the URLs contain a scheme (protocol).**

### Specifying the crawling strategy
There are two available strategies:
* Breadth-first: orders requests by the lowest crawl depth
* Depth-first: orders requests by the highest crawl depth
```java
config.setCrawlingStrategy(CrawlingStrategy.BREADTH_FIRST);

config.setCrawlingStrategy(CrawlingStrategy.DEPTH_FIRST);
```
The crawler uses breadth-first strategy by default.

### Filtering duplicate requests
**Use this option with caution as the crawler may easily get into crawl loops, if you disable duplicate request filtering!**
```java
config.setDuplicateRequestFiltering(true);
```
The crawler filters duplicate requests by default.

### Filtering offsite requests
Filters out requests to domains outside the ones covered by the seeds.
```java
config.setOffsiteRequestFiltering(true);
```
The crawler **does not** filter offsite requests by default.

### Setting the delay between requests
Specifies the time to wait between each request.

```java
config.setDelayBetweenRequests(Duration.ofSeconds(1));
```
The crawler does not wait between requests by default.

### Setting the maximum crawl depth
Specifies the maximum possible crawl depth.

```java
config.setMaxCrawlDepth(0);
```
Zero means no limit, which is the default value.

---

Finally, here is a sample configuration:
```java
public class MyCrawler extends BaseCrawler {
    
    public MyCrawler() {
        // Use Chrome for crawling
        config.setWebDriver(new ChromeDriver());

        // Enable offsite request filtering
        config.setOffsiteRequestFiltering(true);

        // Add a crawl seed
        CrawlRequest request = new CrawlRequestBuilder("http://example.com").build();
        config.addCrawlSeed(request);

        // Use depth-first crawling strategy
        config.setCrawlingStrategy(CrawlingStrategy.DEPTH_FIRST);

        // Wait 1 second between each request
        config.setDelayBetweenRequests(Duration.ofSeconds(1));

        // Limit the maximum crawl depth to 5
        config.setMaxCrawlDepth(5);
    }
}

