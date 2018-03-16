# Configuring your crawler

When your class extends the _BaseCrawler_ class, it inherits a field called _configurator_. This field is an instance of _CrawlerConfigurator_, which is used to configure the crawler. This field cannot be overriden. The settings come into effect when the crawler's _start_ method is called.

### Adding crawl seeds
The first crawl requests that are fed to the crawler before it is started are called crawl seeds. There are four ways to add crawl seeds to the crawler:

* A single crawl request:
```java
CrawlRequest request1 = new CrawlRequestBuilder("http://example1.com").build();
configurator.addCrawlSeed(request1);

CrawlRequest request2 = new CrawlRequestBuilder(new URL("http://example2.com")).build();
configurator.addCrawlSeed(request2);
```

* A list of crawl requests:
```java
CrawlRequest request1 = new CrawlRequestBuilder("http://example1.com").build();
CrawlRequest request2 = new CrawlRequestBuilder(new URL("http://example2.com")).build();
configurator.addCrawlSeeds(Arrays.asList(request1, request2));
```

**Make sure that all the URLs contain a scheme (protocol).**

### Specifying the crawling strategy
There are two available strategies:
* Breadth-first: orders requests by the lowest crawl depth
* Depth-first: orders requests by the highest crawl depth
```java
configurator.setCrawlingStrategy(CrawlingStrategy.BREADTH_FIRST);

configurator.setCrawlingStrategy(CrawlingStrategy.DEPTH_FIRST);
```
The crawler uses breadth-first strategy by default.

### Filtering duplicate requests
**Use this option with caution as the crawler may easily get into crawl loops, if you disable duplicate request filtering!**
```java
configurator.setDuplicateRequestFiltering(true);
```
The crawler filters duplicate requests by default.

### Filtering offsite requests
Filters out requests to domains outside the ones covered by the seeds.
```java
configurator.setOffsiteRequestFiltering(true);
```
The crawler **does not** filter offsite requests by default.

### Setting the crawl delay strategy
There are three available strategies:
* Fixed: the delay is constant and equals to the duration specified in the configuration
* Adaptive: the delay corresponds to the page loading time, if it is between the specified range, otherwise the minimum or maximum duration is used
* Random: the delay is randomized between the specified minimum and maximum range
```java
configurator.setCrawlDelayStrategy(CrawlDelayStrategy.FIXED);

configurator.setCrawlDelayStrategy(CrawlDelayStrategy.ADAPTIVE);

configurator.setCrawlDelayStrategy(CrawlDelayStrategy.RANDOM);
```
The crawler uses fixed crawl delay strategy by default (with the duration of zero second).

### Setting the fixed crawl delay duration
Specifies the exact duration of delay between each request.
```java
configurator.setFixedCrawlDelayDuration(Duration.ofSeconds(0));
```
Zero means no delay, this is the default value.

### Setting the minimum crawl delay duration
Specifies the minimum duration of delay between each request. This duration should be less than the maximum and cannot be negative.
```java
configurator.setMinimumCrawlDelayDuration(Duration.ofSeconds(1));
```
The minimum crawl delay duration is 1 second by default.

### Setting the maximum crawl delay duration
Specifies the maximum duration of delay between each request. This duration should be higher than the minimum.
```java
configurator.setMaximumCrawlDelayDuration(Duration.ofMinutes(1));
```
The maximum crawl delay duration is 1 minute by default.

### Setting the maximum crawl depth
Specifies the maximum possible crawl depth.

```java
configurator.setMaximumCrawlDepth(0);
```
Zero means no limit, this is the default value.

---

Finally, here is a sample configuration:
```java
public class MyCrawler extends BaseCrawler {
    
    public MyCrawler() {
        // Enable offsite request filtering
        configurator.setOffsiteRequestFiltering(true);

        // Add a crawl seed
        CrawlRequest request = new CrawlRequestBuilder("http://example.com").build();
        configurator.addCrawlSeed(request);

        // Use depth-first crawling strategy
        configurator.setCrawlingStrategy(CrawlingStrategy.DEPTH_FIRST);

        // Wait a second between each request
        configurator.setCrawlDelayStrategy(CrawlDelayStrategy.FIXED);
        configurator.setFixedCrawlDelayDuration(Duration.ofSeconds(1));

        // Limit the maximum crawl depth to 5
        configurator.setMaximumCrawlDepth(5);
    }
}