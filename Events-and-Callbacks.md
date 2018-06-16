# How the framework handles events

When an event occurs the framework calls the appropriate callback to handle the event. The default behavior of these callbacks is to simply log the event. By overriding them, you can define the logic of the crawler.

The following callbacks are available:
* [onStart](#onstart)
* [onPageLoad](#onpageload)
* [onPageLoadTimeout](#onpageloadtimeout)
* [onNonHtmlContent](#onnonhtmlcontent)
* [onRequestRedirect](#onrequestredirect)
* [onRequestError](#onrequesterror)
* [onStop](#onstop)

## [onStart](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#onStart--)
Callback which gets called when the crawler is started.

Typically used to perform initialization (create handles/connections) before the crawling starts.

## [onPageLoad](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#onPageLoad-com.github.peterbencze.serritor.api.event.PageLoadEvent-)
Callback which gets called when the browser loads the page.

Typically used to find URLs to follow and extract specific data from the HTML source.

## [onPageLoadTimeout](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#onPageLoadTimeout-com.github.peterbencze.serritor.api.event.PageLoadTimeoutEvent-)
Callback which gets called when the page does not load in the browser within the timeout period.

## [onNonHtmlContent](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#onNonHtmlContent-com.github.peterbencze.serritor.api.event.NonHtmlContentEvent-)
Callback which gets called when the content type is not HTML.

Provides the opportunity to simply download the specific non-HTML resource.

## [onRequestRedirect](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#onRequestRedirect-com.github.peterbencze.serritor.api.event.RequestRedirectEvent-)
Callback which gets called when a request is redirected.

## [onRequestError](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#onRequestError-com.github.peterbencze.serritor.api.event.RequestErrorEvent-)
Callback which gets called when a request error occurs.

## [onStop](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/BaseCrawler.html#onStop--)
Callback which gets called when the crawler is stopped.

Typically used to perform resource cleanup (close handles/connections) after the run.