# Configuring your crawler

Configuration of the crawler is done by using _CrawlerConfigurationBuilder_. This builder is used to construct a _CrawlerConfiguration_ instance which is then passed to the crawler's constructor. These settings come into effect when the crawler's _start_ method is called.

### Adding crawl seeds
The first crawl requests that are fed to the crawler before it is started are called crawl seeds. There are two ways to add crawl seeds to the crawler:

* A single crawl seed:
```java
public CrawlerConfigurationBuilder addCrawlSeed(final CrawlRequest request)
```

* A list of crawl seeds:
```java
public CrawlerConfigurationBuilder addCrawlSeeds(final List<CrawlRequest> requests)
```

**Make sure that the URLs you feed to the crawler are valid and well-formed!**

### Specifying the crawling strategy
There are two available strategies:
* Breadth-first: orders requests by the lowest crawl depth
* Depth-first: orders requests by the highest crawl depth
```java
public CrawlerConfigurationBuilder setCrawlStrategy(final CrawlStrategy strategy)
```
The crawler uses breadth-first strategy by default.

### Filtering duplicate requests
**Use this option with caution as the crawler may easily get into crawl loops, if you disable duplicate request filtering!**
```java
public CrawlerConfigurationBuilder setDuplicateRequestFiltering(final boolean filterDuplicateRequests)
```
The crawler filters duplicate requests by default.

### Filtering offsite requests
Filters out requests which do not belong in the crawl domain.
```java
public CrawlerConfigurationBuilder setOffsiteRequestFiltering(final boolean filterOffsiteRequests)
```
The crawler **does not** filter offsite requests by default.

### Adding allowed crawl domains
Crawl domains represent internet domains in which crawling is allowed. There are two ways to add crawl domains:

* A single crawl domain:
```java
public CrawlerConfigurationBuilder addAllowedCrawlDomain(final String allowedCrawlDomain)
```

* A list of crawl domains:
```java
public CrawlerConfigurationBuilder addAllowedCrawlDomains(final List<String> allowedCrawlDomains)
```

**Make sure that you always specify the crawl domain when offsite request filtering is enabled!**

### Setting the crawl delay strategy
There are three available strategies:
* Fixed: the delay is constant and equals to the duration specified in the configuration
* Adaptive: the delay corresponds to the page loading time, if it is between the specified range, otherwise the minimum or maximum duration is used
* Random: the delay is randomized between the specified minimum and maximum range
```java
public CrawlerConfigurationBuilder setCrawlDelayStrategy(final CrawlDelayStrategy strategy)
```
The crawler uses fixed crawl delay strategy by default (with the duration of zero second).

### Setting the fixed crawl delay duration
Specifies the exact duration of delay between each request.
```java
public CrawlerConfigurationBuilder setFixedCrawlDelayDuration(final Duration fixedCrawlDelayDuration)
```
Zero means no delay, this is the default value.

### Setting the minimum crawl delay duration
Specifies the minimum duration of delay between each request. This duration should be less than the maximum and cannot be negative.
```java
public CrawlerConfigurationBuilder setMinimumCrawlDelayDuration(final Duration minCrawlDelayDuration)
```
The minimum crawl delay is 1 second by default.

### Setting the maximum crawl delay duration
Specifies the maximum duration of delay between each request. This duration should be higher than the minimum.
```java
public CrawlerConfigurationBuilder setMaximumCrawlDelayDuration(final Duration maxCrawlDelayDuration)
```
The maximum crawl delay is 1 minute by default.

### Setting the maximum crawl depth
Specifies the maximum possible crawl depth.

```java
public CrawlerConfigurationBuilder setMaximumCrawlDepth(final int maxCrawlDepth)
```
Zero means no limit, this is the default value.

### Building the configuration
Builds the configured _CrawlerConfiguration_ instance.
```java
public CrawlerConfiguration build()
```

---

Finally, here is a sample configuration:
```java
CrawlerConfiguration config = new CrawlerConfigurationBuilder().setOffsiteRequestFiltering(true)
        .addAllowedCrawlDomain("example.com")
        .addCrawlSeed(new CrawlRequestBuilder("http://example.com").build())
        .setCrawlDelayStrategy(CrawlDelayStrategy.ADAPTIVE)
        .build();
```