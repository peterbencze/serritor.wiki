# Controlling your crawlers by using callbacks

There are callbacks available for every stage of crawling. These callback are:
* onBegin
* onResponseComplete
* onResponseTimeout
* onNonHtmlResponse
* onUnsuccessfulRequest
* onFinish

---

## onBegin
Called when the crawler is about to begin its operation.
```java
@Override
protected void onBegin() {
}
```

## onResponseComplete
Called after the browser loads the given URL.
```java
@Override
protected void onResponseComplete(final HtmlResponse response) {
}
```

### HtmlResponse
The HtmlResponse parameter represents the actual HTML response.

* Getting the URL of the referer (crawl seeds have no referer)
```java
public final Optional<URI> getRefererUrl()
```

* Getting the crawl depth of the response
```java
public final int getCrawlDepth()
```

* Getting the crawl request that was processed by the crawler
```java
public final CrawlRequest getCrawlRequest()
```

* Getting the HTTP HEAD response
```java
public HttpHeadResponse getHttpHeadResponse()
```

* Getting the WebDriver instance
```java
public WebDriver getWebDriver()
```

## onResponseTimeout
Called when the loading of the given URL times out in the browser.

**Use this callback with caution: the page might be half-loaded or not loaded at all!**
```java
@Override
protected void onResponseTimeout(final HtmlResponse response) {
}
```

The HtmlResponse parameter represents the actual HTML response. The parameter is the same as in onResponseComplete.

## onNonHtmlResponse
Called when getting a non-HTML response.
```java
@Override
protected void onNonHtmlResponse(final NonHtmlResponse response) {
}
```
URLs that point to non-HTML content aren't opened in the browser. That means you don't get access to the WebDriver instance in this callback.

### NonHtmlResponse
The NonHtmlResponse parameter represents the actual non-HTML response.

* Getting the URL of the referer (crawl seeds have no referer)
```java
public final Optional<URI> getRefererUrl()
```

* Getting the crawl depth of the response
```java
public final int getCrawlDepth()
```

* Getting the crawl request that was processed by the crawler
```java
public final CrawlRequest getCrawlRequest()
```

* Getting the HTTP HEAD response
```java
public HttpHeadResponse getHttpHeadResponse()
```

* Downloading the file
```java
public void downloadFile(final File destination)
```

## onUnsuccessfulRequest
Called when the request fails.
```java
@Override
protected void onUnsuccessfulRequest(final UnsuccessfulRequest request) {
}
```

### UnsuccessfulRequest
The UnsuccessfulRequest represents the actual unsuccessful request.

* Getting the URL of the referer (crawl seeds have no referer)
```java
public final Optional<URI> getRefererUrl()
```

* Getting the crawl depth of the response
```java
public final int getCrawlDepth()
```

* Getting the crawl request that was processed by the crawler
```java
public final CrawlRequest getCrawlRequest()
```

* Getting the exception that was thrown
```java
public IOException getException()
```

## onFinish
Called when the crawler successfully finishes its operation.
```java
@Override
protected void onFinish() {
}
```