# Save and resume crawling sessions
Sometimes, for large sites, it is desirable to save crawls and be able to resume them later.

## Obtain state of the crawler
Use the [getState](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/Crawler.html#getState--) method to obtain the current state of the crawler. This state object can be serialized and later be used to restore the crawler to that state.

## Resume state of the crawler

There is a [constructor](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/Crawler.html#Crawler-com.github.peterbencze.serritor.api.CrawlerState-) which takes a state object as argument. Once the crawler is recreated from the state object, use one of the [resume](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/Crawler.html#resume--) methods to continue the crawl.

### Example

```java
// Load previously saved state from somewhere
// CrawlerState previousState = ...

// Resume crawl
MyCrawler crawler = new MyCrawler(previousState);
crawler.resume();
```