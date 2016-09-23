# Configuring your crawler

When your class extends the BaseCrawler class, it inherits a variable called **config**. This variable is an instance of CrawlerConfiguration, which is used to configure the crawler. This variable cannot be overriden. The settings come into effect when the crawler's start method is called.

### Setting the WebDriver
```java
config.setWebDriver(new ChromeDriver());
```
The crawler uses [HtmlUnitDriver](https://github.com/SeleniumHQ/selenium/wiki/HtmlUnitDriver) by default.
### Addings seeds
Start URLs are known as seeds. There are four ways to add seeds to the crawler:
```java
// Add a single URL
config.addSeed(new URL("http://yourspecificsite.com"));
config.addSeedAsString("http://yourspecificsite.com");

// Add a list of URLs
config.addSeeds(Arrays.asList(new URL("http://yourspecificsite.com"), new URL("http://anothersite.com")));
config.addSeedsAsStrings(Arrays.asList("http://yourspecificsite.com", "http://anothersite.com"));
```
**Make sure that all the URLs contain the scheme (protocol), otherwise you will get an IllegalArgumentException!**

### Specifying the crawling strategy
There are two available strategies:
* Breadth-first: orders URLs by the lowest crawl depth
* Depth-first: orders URLs by the highest crawl depth
```java
config.setCrawlingStrategy(CrawlingStrategy.BREADTH_FIRST);

config.setCrawlingStrategy(CrawlingStrategy.DEPTH_FIRST);
```
The crawler uses breadth-first strategy by default.

### Filtering duplicate requests
**Use this option with caution as the crawler may easily get into crawl loops, if you disable duplicate request filtering!**
```java
config.filterDuplicateRequests(true);
```
The crawler filters duplicate requests by default.

### Filtering offsite requests
Filters out requests to domains outside the ones covered by the seeds.
```java
config.setFilterOffsiteRequests(true);
```
The crawler **does not** filter offsite requests by default.

### Setting the delay between requests
Specifies the time to wait between each request.

```java
config.setDelayBetweenRequests(Duration.ofSeconds(1));
```
The crawler does not wait between requests by default.

---

Finally, here is a sample configuration:
```java
public class MyCrawler extends BaseCrawler {
    
    public MyCrawler() {
        config.setWebDriver(new ChromeDriver());
        config.setFilterOffsiteRequests(true);
        config.addSeedAsString("http://yourspecificsite.com");
        config.setCrawlingStrategy(CrawlingStrategy.DEPTH_FIRST);
        config.setDelayBetweenRequests(Duration.ofSeconds(1));
    }
}

