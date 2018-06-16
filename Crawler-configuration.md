# Configure the crawler

A [CrawlerConfiguration](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlerConfiguration.html) which is passed to the crawler's constructor is used to specify the settings of the crawler. These settings come into effect when the crawler is started. To create a configuration, use the [CrawlerConfigurationBuilder](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlerConfiguration.CrawlerConfigurationBuilder.html) class.

The default settings are the following:
* Crawl strategy: **Breadth-first**
* Duplicate request filtering: **Enabled**
* Offsite request filtering: **Disabled**
* Crawl depth limit: **None**
* Crawl delay strategy: **Fixed, 0 second (no delay)**

### Add crawl seeds
Crawl seeds are the first requests fed to crawler. They will be the first one to be crawled. 

Always make sure that the URLs you feed to the crawler are valid and well-formed!

Use:
* [addCrawlSeed](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlerConfiguration.CrawlerConfigurationBuilder.html#addCrawlSeed-com.github.peterbencze.serritor.api.CrawlRequest-): to add a single crawl seed
* [addCrawlSeeds](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlerConfiguration.CrawlerConfigurationBuilder.html#addCrawlSeeds-java.util.List-): to add a list of crawl seeds

### [Specify the crawl strategy](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlerConfiguration.CrawlerConfigurationBuilder.html#setCrawlStrategy-com.github.peterbencze.serritor.api.CrawlStrategy-)
There are 2 strategies available:
* Breadth-first: orders requests by the lowest crawl depth
* Depth-first: orders requests by the highest crawl depth

### [Toggle duplicate request filtering](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlerConfiguration.CrawlerConfigurationBuilder.html#setDuplicateRequestFiltering-boolean-)
The duplicate request filter makes sure that a URL is only crawled exactly once. 

Please note that if you disable it, your crawler could easily get into a crawl loop. It is recommended to leave it enabled.

### [Toggle offsite request filtering](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlerConfiguration.CrawlerConfigurationBuilder.html#setOffsiteRequestFiltering-boolean-)
The offsite request filter makes sure that only those URLs are crawled which belong in the allowed crawl domain (see below).

### Add allowed crawl domains
This setting has effect only when offsite request filtering is enabled.

Allowed crawl domains represent internet domains in which crawling is permitted. You should specify all the domains explicitly.

Use:
* [addAllowedCrawlDomain](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlerConfiguration.CrawlerConfigurationBuilder.html#addAllowedCrawlDomain-java.lang.String-): to specify a single allowed crawl domain
* [addAllowedCrawlDomains](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlerConfiguration.CrawlerConfigurationBuilder.html#addAllowedCrawlDomains-java.util.List-): to specify a list of allowed crawl domains

### [Specify the crawl delay strategy](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlerConfiguration.CrawlerConfigurationBuilder.html#setCrawlDelayStrategy-com.github.peterbencze.serritor.api.CrawlDelayStrategy-)
Crawl delay strategies define how the delay between each request is determined.

There are 3 strategies available:
* Fixed: the delay is constant and equals to the duration specified in the configuration
* Adaptive: the delay corresponds to the page loading time, if it is between the specified range, otherwise the minimum or maximum duration is used
* Random: the delay is randomized between the specified minimum and maximum range

### [Set the fixed crawl delay duration](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlerConfiguration.CrawlerConfigurationBuilder.html#setFixedCrawlDelayDuration-java.time.Duration-)
This setting has effect only when fixed crawl delay strategy is used.

0 means no delay.

### [Set the minimum crawl delay duration](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlerConfiguration.CrawlerConfigurationBuilder.html#setMinimumCrawlDelayDuration-java.time.Duration-)
This setting has effect only when adaptive or random crawl delay strategy is used.

The duration should be less than the maximum and cannot be negative.

The default minimum is 1 second.

### [Set the maximum crawl delay duration](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlerConfiguration.CrawlerConfigurationBuilder.html#setMaximumCrawlDelayDuration-java.time.Duration-)
This setting has effect only when adaptive or random crawl delay strategy is used.

The duration should be higher than the minimum.

The default maximum is 1 minute.

### [Set the maximum crawl depth](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlerConfiguration.CrawlerConfigurationBuilder.html#setMaximumCrawlDepth-int-)
0 means no limit.

***

### Example:
```java
CrawlerConfiguration config = new CrawlerConfigurationBuilder()
        .setOffsiteRequestFiltering(true)
        .addAllowedCrawlDomain("example.com")
        .addCrawlSeed(new CrawlRequestBuilder("http://example.com").build())
        .setCrawlDelayStrategy(CrawlDelayStrategy.ADAPTIVE)
        .build();
```