# Crawl requests
Crawl requests are used for specifying what URLs should be visited by the crawler.

## Creating a crawl request
Crawl requests are built using a _CrawlRequestBuilder_ instance. There are two constructors available for _CrawlRequestBuilder_:
1. The first constructor expects the request's URL as a _String_ instance.
```java
public CrawlRequestBuilder(final String requestUrl)
```
2. The second constructor expects the request's URL as a _URI_ instance.
```java
public CrawlRequestBuilder(final URI requestUrl)
```

### Setting the request's priority
The priority is used by the crawl frontier to define the order used to process crawl requests. Requests with a higher priority value will be processed earlier. Negative values represent low priority.
```java
public CrawlRequestBuilder setPriority(final int priority)
```

### Setting additional metadata for the request
This additional metadata can be later accessed (in the response objects) when the crawler has processed the request. **Please note that the provided metadata should be serializable.**
```java
public CrawlRequestBuilder setMetadata(final Serializable metadata)
```

### Building the crawl request
The builder's _build_ method returns the specified _CrawlRequest_ instance which can be fed to the crawler.
```java
public CrawlRequest build()
```