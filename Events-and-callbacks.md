# How the framework handles events 
When an event occurs the framework calls the appropriate callback(s) to handle it.

There are 2 types of callbacks:
* Default callbacks: They are invoked when no applicable custom callbacks are registered for the specific event. Their default implementation simply logs the event. Of course this behavior can be overridden.
* Custom (pattern matching) callbacks: They can be manually registered for specific event types. When registering one, a regex pattern also needs to be provided. When this pattern matches the URL of the current request, the associated callback is called. This is useful for example when the same event needs to be handled differently for different pages of the website.

## Default callbacks
The following default callbacks are available:
* [onBrowserInit](#onbrowserinit)
* [onStart](#onstart)
* [onResponseSuccess](#onresponsesuccess)
* [onNonHtmlResponse](#onnonhtmlresponse)
* [onNetworkError](#onnetworkerror)
* [onResponseError](#onresponseerror)
* [onRequestRedirect](#onrequestredirect)
* [onPageLoadTimeout](#onpageloadtimeout)
* [onStop](#onstop)

### [onBrowserInit](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/Crawler.html#onBrowserInit-org.openqa.selenium.WebDriver.Options-)
Callback which is used to configure the browser before the crawling begins.

By default, it sets the page load timeout to the default value of 3 minutes and maximizes the browser.

### [onStart](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/Crawler.html#onStart--)
Callback which gets called when the crawler starts.

Typically used to perform initialization (create handles/connections) before the crawling begins.

### [onResponseSuccess](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/Crawler.html#onResponseSuccess-com.github.peterbencze.serritor.api.event.ResponseSuccessEvent-)
Callback which gets called when the browser loads the page and the HTTP status code of the response indicates success (2xx).

Typically used to find URLs to follow and to extract data from the HTML source.

### [onNonHtmlResponse](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/Crawler.html#onNonHtmlResponse-com.github.peterbencze.serritor.api.event.NonHtmlResponseEvent-)
Callback which gets called when the content type of the response is not text/html.

Provides the opportunity to download the non-HTML resource.

### [onNetworkError](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/Crawler.html#onNetworkError-com.github.peterbencze.serritor.api.event.NetworkErrorEvent-)
Callback which gets called when a network error occurs.

### [onResponseError](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/Crawler.html#onResponseError-com.github.peterbencze.serritor.api.event.ResponseErrorEvent-)
Callback which gets called when the browser loads the page and the HTTP status code of the response indicates error (4xx or 5xx).

### [onRequestRedirect](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/Crawler.html#onRequestRedirect-com.github.peterbencze.serritor.api.event.RequestRedirectEvent-)
Callback which gets called when a request is redirected.

### [onPageLoadTimeout](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/Crawler.html#onPageLoadTimeout-com.github.peterbencze.serritor.api.event.PageLoadTimeoutEvent-)
Callback which gets called when the page does not load in the browser within the timeout period.

### [onStop](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/Crawler.html#onStop--)
Callback which gets called when the crawler stops.

Typically used to perform resource cleanup (close handles/connections) after the run.

## Custom callbacks
Custom callbacks are registered using the [registerCustomCallback](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/Crawler.html#registerCustomCallback-java.lang.Class-com.github.peterbencze.serritor.api.PatternMatchingCallback-) method.

It is possible to register multiple callbacks for the same event type. If more than one callback is applicable (because their associated patterns match the URL of the current request), the framework will call all of them.

Example:
```java
public class MyCrawler extends Crawler {

    public MyCrawler(final CrawlerConfiguration config) {
        super(config);

        registerCustomCallback(ResponseSuccessEvent.class,
                new PatternMatchingCallback<>(Pattern.compile(".*foo.*"),
                        this::myCustomOnResponseSuccess));
    }

    private void myCustomOnResponseSuccess(final ResponseSuccessEvent event) {
        // ...
    }

}
```

The specified callback will be invoked when the browser loads an URL containing the word "_foo_".