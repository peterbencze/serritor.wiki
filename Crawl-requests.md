# Crawl requests
Crawl requests are used for specifying what URLs should be visited by the crawler.

## Making a crawl request
Crawl requests are built using a CrawlRequestBuilder instance. There are two constructors available for CrawlRequestBuilder:
1. The first constructor expects the request's URL as a String instance.
```java
public CrawlRequestBuilder(final String requestUrl)
```
2. The second constructor expects the request's URL as a URL instance.
```java
public CrawlRequestBuilder(final URL requestUrl)
```

## Setting the request's priority
The priority is used by the crawl frontier to define the order used to process crawl requests. Requests with a higher priority value will be processed earlier. Negative values represent low priority.
```java
public CrawlRequestBuilder setPriority(final int priority)
```

## Setting additional metadata for the request
This additional metadata can be later accessed (in the response objects) when the crawler processed the request. Please note that the provided metadata should be serializable.
```java
public CrawlRequestBuilder setMetadata(final Serializable metadata)
```

## Building the crawl request
The builder's build method returns the specified CrawlRequest instance which can be fed to the crawler.
```java
public CrawlRequest build()
```