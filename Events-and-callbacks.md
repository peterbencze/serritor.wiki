# How the framework handles events 
When an event occurs the framework calls the appropriate callback(s) to handle it.

There are 2 types of callbacks:
* Default callbacks: They are invoked when no applicable custom callbacks are registered for the specific event. Their default implementation simply logs the event. Of course this behavior can be overridden.
* Custom (pattern matching) callbacks: They can be manually registered for specific event types. When registering one, a regex pattern also needs to be provided. When this pattern matches the URL of the current request, the associated callback is called. This is useful for example when the same event needs to be handled differently for different pages of the website.

## Default callbacks
The following default callbacks are available:
* [onStart](#onstart)
* [onPageLoad](#onpageload)
* [onPageLoadTimeout](#onpageloadtimeout)
* [onNonHtmlContent](#onnonhtmlcontent)
* [onRequestRedirect](#onrequestredirect)
* [onRequestError](#onrequesterror)
* [onStop](#onstop)

### [onStart](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#onStart--)
Callback which gets called when the crawler is started.

Typically used to perform initialization (create handles/connections) before the crawling starts.

### [onPageLoad](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#onPageLoad-com.github.peterbencze.serritor.api.event.PageLoadEvent-)
Callback which gets called when the browser loads the page.

Typically used to find URLs to follow and extract specific data from the HTML source.

### [onPageLoadTimeout](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#onPageLoadTimeout-com.github.peterbencze.serritor.api.event.PageLoadTimeoutEvent-)
Callback which gets called when the page does not load in the browser within the timeout period.

### [onNonHtmlContent](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#onNonHtmlContent-com.github.peterbencze.serritor.api.event.NonHtmlContentEvent-)
Callback which gets called when the content type is not HTML.

Provides the opportunity to simply download the specific non-HTML resource.

### [onRequestRedirect](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#onRequestRedirect-com.github.peterbencze.serritor.api.event.RequestRedirectEvent-)
Callback which gets called when a request is redirected.

### [onRequestError](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#onRequestError-com.github.peterbencze.serritor.api.event.RequestErrorEvent-)
Callback which gets called when a request error occurs.

### [onStop](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#onStop--)
Callback which gets called when the crawler is stopped.

Typically used to perform resource cleanup (close handles/connections) after the run.

## Custom callbacks
Custom callbacks are registered using the [registerCustomEventCallback](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#registerCustomEventCallback-com.github.peterbencze.serritor.api.event.CrawlEvent-com.github.peterbencze.serritor.api.PatternMatchingCallback-) method. The input parameter should correspond to the event type.

It is possible to register multiple callbacks for the same event type. If more than one callback is applicable (because their associated patterns match the URL of the current request), the framework will call all of them.

Example:
```java
public class MyCrawler extends BaseCrawler {

    public MyCrawler(final CrawlerConfiguration config) {
        super(config);

        registerCustomEventCallback(CrawlEvent.PAGE_LOAD,
                new PatternMatchingCallback(Pattern.compile(".*foo.*"), this::myCustomOnPageLoad));
    }

    private void myCustomOnPageLoad(final PageLoadEvent event) {
        // ...
    }

}
```

The specified callback will be invoked when the browser loads an URL containing the word "_foo_".