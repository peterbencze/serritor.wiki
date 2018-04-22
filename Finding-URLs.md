# Finding URLs in HTML responses

The class _UrlFinder_ is helper which can be used to find URLs in HTML sources using regular expressions.

## Creating a URL finder
A URL finder is built using a _UrlFinderBuilder_ instance. There are two constructors available:
* The first constructor expects a single URL pattern.
```java
public UrlFinderBuilder(final Pattern urlPattern)
```
* The second constructor expects a list of URL patterns.
```java
public UrlFinderBuilder(final List<Pattern> urlPatterns)
```

### Setting the locating mechanisms
Only elements matched by these mechanisms will be considered when searching for URLs. There are two ways to specify locating mechanisms:

* A single locating mechanism:
```java
public UrlFinderBuilder setLocatingMechanism(final By locatingMechanism)
```

* A list of locating mechanisms:
```java
public UrlFinderBuilder setLocatingMechanisms(final List<By> locatingMechanisms)
```

The default mechanism is:
```java
By.tagName("a")
```

You can find more information about these locators [here](https://seleniumhq.github.io/selenium/docs/api/java/org/openqa/selenium/By.html).

### Setting the attributes in which URLs should be searched:
There are two ways to specify these attributes:

* A single attribute name:
```java
public UrlFinderBuilder setAttribute(final String attribute)
```

* A list of attribute names:
```java
public UrlFinderBuilder setAttributes(final List<String> attributes)
```
By default, the finder searches URLs in the _href_ attribute.

### Setting a function to be used for validating found URLs:
The specified validator function should accept URLs as _String_ instances and return a _Boolean_ indicating if the provided URL is valid or not. Invalid URLs will be discarded.
```java
public UrlFinderBuilder setValidator(final Function<String, Boolean> validator)
```
The default validator attempts to create a _URI_ instance from the string and parse the domain name. If it succeeds, it returns _true_, otherwise _false_.

## Using the configured finder:
```java
public List<String> findUrlsInResponse(final HtmlResponse response)
```
This method expects an _HtmlResponse_ instance as argument. It returns a list of validated URLs found in the response's HTML source.

### Example
The following example searches in the _href_ attribute of all the HTML _a_ tags that can be found in the response's HTML source:
```java
public class MyCrawler extends BaseCrawler {

    private final UrlFinder urlFinder;

    public MyCrawler(final CrawlerConfiguration config) {
        super(config);
        
        // Extract URLs from links on the crawled page
        urlFinder = new UrlFinderBuilder(Pattern.compile(".+")).build();
    }

    @Override
    protected void onResponseComplete(final HtmlResponse response) {
        ...

        // Feed found URLs to the crawler
        urlFinder.findUrlsInResponse(response)
                .stream()
                .map(CrawlRequestBuilder::new)
                .map(CrawlRequestBuilder::build)
                .forEach(this::crawl);

    }
}
```