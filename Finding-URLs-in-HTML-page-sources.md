# Finding URLs in HTML page sources

[UrlFinder](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.html) is a helper class which can be used to find URLs in HTML page sources using regular expressions.

## Create an instance
An instance with the default configuration can be obtained by using the [createDefault](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.html#createDefault--) method. To create a customized instance, use the [UrlFinderBuilder](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.UrlFinderBuilder.html) class. You need to provide one or more regex patterns which will be used to match URLs.

### Specify the locating mechanisms
Only elements matched by the provided mechanisms will be considered when matching for URLs.

Use:
* [setLocatingMechanism](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.UrlFinderBuilder.html#setLocatingMechanism-org.openqa.selenium.By-): to specify a single mechanism
* [setLocatingMechanisms](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.UrlFinderBuilder.html#setLocatingMechanisms-java.util.List-): to specify a list of mechanisms

The default mechanism is:
```java
By.tagName("a")
```

You can find more information on locating mechanisms in the [Selenium documentation](https://seleniumhq.github.io/selenium/docs/api/java/org/openqa/selenium/By.html).

### Set the HTML attributes in which URLs should be matched
Use:
* [setAttribute](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.UrlFinderBuilder.html#setAttribute-java.lang.String-): to specify a single attribute
* [setAttributes](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.UrlFinderBuilder.html#setAttributes-java.util.List-): to specify a list of attributes

The default attribute is `href`.

### [Set a function to be used for validating matched URLs](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.UrlFinderBuilder.html#setValidator-java.util.function.Predicate-)
The provided function should accept URLs as `String` instances and return a `Boolean` indicating if the given URL is valid or not. Invalid URLs will be discarded.

The default validator attempts to create a `URI` instance from the string and parse the domain name. If it succeeds, the URL is considered valid.

(Recommendation: Use the [UrlValidator](https://commons.apache.org/proper/commons-validator/apidocs/org/apache/commons/validator/routines/UrlValidator.html) of the Apache Commons Library)

## [Find URLs](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.html#findUrlsInPage-com.github.peterbencze.serritor.api.CompleteCrawlResponse-)

You can create new crawl requests from the returned list of validated URLs which then can be fed to the crawler.

***

## Example
The following example finds URLs in the `href` attribute of every anchor element in the crawled page's HTML source.
```java
public class MyCrawler extends Crawler {

    private final UrlFinder urlFinder;

    public MyCrawler(final CrawlerConfiguration config) {
        super(config);

        // A helper class that is intended to make it easier to find URLs on web pages
        urlFinder = UrlFinder.createDefault();
    }

    @Override
    protected void onResponseSuccess(final ResponseSuccessEvent event) {
        // Crawl every URL found on the page
        urlFinder.findUrlsInPage(event.getCompleteCrawlResponse())
                .stream()
                .map(CrawlRequest::createDefault)
                .forEach(this::crawl);

        // ...
    }
}
```