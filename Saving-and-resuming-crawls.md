# Save and resume crawling sessions
Sometimes, for large sites, it is desirable to save crawls and be able to resume them later.

## [Save state](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#saveState-java.io.OutputStream-)

This operation requires the crawler to be started at least once.

## [Resume state](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#resumeState-org.openqa.selenium.WebDriver-)

This operation requires the crawler to be stopped.

### Example:

```java
// Create the configuration
CrawlerConfiguration config = new CrawlerConfigurationBuilder()
        .setOffsiteRequestFiltering(true)
        .addAllowedCrawlDomain("example.com")
        .addCrawlSeed(CrawlRequest.createDefault("http://example.com"))
        .build();

// Create the crawler using the configuration above
MyCrawler crawler = new MyCrawler(config);

// Resume a previously saved state using Google Chrome
MyCrawler crawler = new MyCrawler(new FileInputStream("saved-state.ser"));
crawler.resumeState(new ChromeDriver());
```