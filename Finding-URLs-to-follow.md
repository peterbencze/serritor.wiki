# Find URLs to follow

[UrlFinder](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.html) is a helper class which can be used to finds URLs in web element attributes.

## Create an instance
An instance with the default configuration can be obtained by using the [createDefault](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.html#createDefault--) method. By default, the ```By.tagName("a")``` locating mechanism is used and the element's ```href``` attribute is searched for URLs.

To create a customized instance, use the [UrlFinderBuilder](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.UrlFinderBuilder.html) class.

### [Specify the pattern](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.UrlFinderBuilder.html#setPattern-java.util.regex.Pattern-)
Specifies the pattern to use for matching.

### Specify the locating mechanisms
Only elements matched by the provided locators will be considered when matching for URLs.

Use:
* [setLocatingMechanism](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.UrlFinderBuilder.html#setLocatingMechanism-org.openqa.selenium.By-): to specify a single locator
* [setLocatingMechanisms](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.UrlFinderBuilder.html#setLocatingMechanisms-java.util.List-): to specify multiple locators

You can find more information on locating mechanisms in the [Selenium documentation](https://seleniumhq.github.io/selenium/docs/api/java/org/openqa/selenium/By.html).

### [Specify the name of the HTML attribute](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.UrlFinderBuilder.html#setAttributeName-java.lang.String-)
Specifies the name of the web element attribute to search for a URL.

### [Specify the validator function](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.UrlFinderBuilder.html#setValidator-java.util.function.Predicate-)
The provided function should accept URLs as `String` instances and return a `Boolean` indicating if the given URL is valid or not. Invalid URLs will be discarded.

The default validator attempts to create a `URI` instance from the string and parse the domain name. If it succeeds, the URL is considered valid.

(Recommendation: Use the [UrlValidator](https://commons.apache.org/proper/commons-validator/apidocs/org/apache/commons/validator/routines/UrlValidator.html) of the Apache Commons Library)

## Find URLs
Use:
* [findAllInResponse](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.html#findAllInResponse-com.github.peterbencze.serritor.api.CompleteCrawlResponse-): to find all the URLs that match the pattern
* [findFirstInResponse](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/helper/UrlFinder.html#findFirstInResponse-com.github.peterbencze.serritor.api.CompleteCrawlResponse-): to find the URL that first matches the pattern

***

## Example
The following example finds all the valid URLs in the ```href``` attribute of every anchor web element in the response.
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
        urlFinder.findAllInResponse(event.getCompleteCrawlResponse())
                .stream()
                .map(CrawlRequest::createDefault)
                .forEach(this::crawl);

        // ...
    }
}
```