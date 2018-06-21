# Save and resume crawling sessions
Sometimes, for large sites, it is desirable to save crawls and be able to resume them later.

## [Save state](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#saveState-java.io.OutputStream-)

This operation requires the crawler to be started at least once.

## [Resume state](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#resumeState-org.openqa.selenium.WebDriver-java.io.InputStream-)

This operation requires the crawler to be stopped.

### Cookies expiration
Please note that cookies may be expired by the time the crawling is resumed.

### Example:

```java
// Create the configuration
CrawlerConfiguration config = new CrawlerConfigurationBuilder()
        .setOffsiteRequestFiltering(true)
        .addAllowedCrawlDomain("example.com")
        .addCrawlSeed(new CrawlRequestBuilder("http://example.com").build())
        .build();

// Create the crawler using the configuration above
MyCrawler crawler = new MyCrawler(config);

// Resume a previously saved state using Google Chrome
crawler.resumeState(new ChromeDriver(), new FileInputStream("saved-state.ser"));
```