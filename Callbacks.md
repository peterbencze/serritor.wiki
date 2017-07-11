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

* Getting the URL of the referer
```java
URL refererUrl = response.getRefererUrl();
```

* Getting the crawl depth of the response
```java
int crawlDepth = response.getCrawlDepth();
```

* Getting the crawl request that was processed by the crawler
```java
CrawlRequest request = response.getCrawlRequest();
```

* Getting the HTTP HEAD response
```java
HttpHeadResponse httpHeadResponse = response.getHttpHeadResponse();
```

* Getting the WebDriver instance
```java
WebDriver driver = response.getWebDriver();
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

* Getting the URL of the referer
```java
URL refererUrl = response.getRefererUrl();
```

* Getting the crawl depth of the response
```java
int crawlDepth = response.getCrawlDepth();
```

* Getting the crawl request that was processed by the crawler
```java
CrawlRequest request = response.getCrawlRequest();
```

* Getting the HTTP HEAD response
```java
HttpHeadResponse httpHeadResponse = response.getHttpHeadResponse();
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

* Getting the URL of the referer
```java
URL refererUrl = request.getRefererUrl();
```

* Getting the crawl depth of the request
```java
int crawlDepth = request.getCrawlDepth();
```

* Getting the crawl request that was processed by the crawler
```java
CrawlRequest request = response.getCrawlRequest();
```

* Getting the exception that was thrown
```java
IOException exception = request.getException();
```

## onFinish
Called when the crawler successfully finishes its operation.
```java
@Override
protected void onFinish() {
}
```