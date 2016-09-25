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
protected void onResponseComplete(HtmlResponse response) {
}
```

### HtmlResponse
The HtmlResponse parameter represents the actual HTML response.

* Getting the crawl depth of the response
```java
int crawlDepth = response.getCrawlDepth();
```

* Getting the URL of the response
```java
URL responseUrl = response.getCurrentUrl();
```

* Getting the URL of the referer
```java
URL refererUrl = response.getRefererUrl();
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
protected void onResponseTimeout(HtmlResponse response) {
}
```

The HtmlResponse parameter represents the actual HTML response. The parameter is the same as in onResponseComplete.

## onNonHtmlResponse
Called when getting a non-HTML response.
```java
@Override
protected void onNonHtmlResponse(NonHtmlResponse response) {
}
```
URLs that point to non-HTML content aren't opened in the browser. That means you don't get access to the WebDriver instance in this callback.

### NonHtmlResponse
The NonHtmlResponse parameter represents the actual non-HTML response.

* Getting the crawl depth of the response
```java
int crawlDepth = response.getCrawlDepth();
```

* Getting the URL of the response
```java
URL responseUrl = response.getCurrentUrl();
```

* Getting the URL of the referer
```java
URL refererUrl = response.getRefererUrl();
```

* Getting the HTTP HEAD response
```java
HttpHeadResponse httpHeadResponse = response.getHttpHeadResponse();
```

## onUnsuccessfulRequest
Called when the request fails.
```java
@Override
protected void onUnsuccessfulRequest(UnsuccessfulRequest request) {
}
```

### UnsuccessfulRequest
The UnsuccessfulRequest represents the actual unsuccessful request.

* Getting the crawl depth of the request
```java
int crawlDepth = request.getCrawlDepth();
```

* Getting the URL of the request
```java
URL requestUrl = request.getCurrentUrl();
```

* Getting the URL of the referer
```java
URL refererUrl = request.getRefererUrl();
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