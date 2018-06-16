# Getting started - the 5 minute guide

The [BaseCrawler](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html) abstract class provides a skeletal implementation of a crawler to minimize the effort to create your own. The extending class should define the logic of the crawler.

Below you can find a simple example that is enough to get you started:
```java
public class MyCrawler extends BaseCrawler {

    private final UrlFinder urlFinder;

    public MyCrawler(final CrawlerConfiguration config) {
        super(config);
        
        // Extract URLs from links on the crawled page
        urlFinder = new UrlFinderBuilder(Pattern.compile(".+")).build();
    }

    @Override
    protected void onPageLoad(final PageLoadEvent event) {
        // Crawl every URL that match the given pattern
        urlFinder.findUrlsInPage(event)
                .stream()
                .map(CrawlRequestBuilder::new)
                .map(CrawlRequestBuilder::build)
                .forEach(this::crawl);
        
        // ...
    }
}
```
By default, the crawler uses [HtmlUnit headless browser](http://htmlunit.sourceforge.net/):
```java
public static void main(final String[] args) {
    // Create the configuration
    CrawlerConfiguration config = new CrawlerConfigurationBuilder()
            .setOffsiteRequestFiltering(true)
            .addAllowedCrawlDomain("example.com")
            .addCrawlSeed(new CrawlRequestBuilder("http://example.com").build())
            .build();

    // Create the crawler using the configuration above
    MyCrawler crawler = new MyCrawler(config);

    // Start it
    crawler.start();
}
```
Of course, you can also use any other browsers by specifying a corresponding `WebDriver` instance:
```java
public static void main(final String[] args) {
    // Create the configuration
    CrawlerConfiguration config = new CrawlerConfigurationBuilder()
            .setOffsiteRequestFiltering(true)
            .addAllowedCrawlDomain("example.com")
            .addCrawlSeed(new CrawlRequestBuilder("http://example.com").build())
            .build();

    // Create the crawler using the configuration above
    MyCrawler crawler = new MyCrawler(config);

    // Start it
    crawler.start(new ChromeDriver());
}
```

That's it! In just a few lines you can create a crawler that crawls every link it finds, while filtering duplicate and offsite requests. You also get access to the `WebDriver` instance, so you can use all the features that are provided by Selenium.