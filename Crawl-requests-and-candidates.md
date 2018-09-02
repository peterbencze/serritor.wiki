# Crawl requests
[Crawl requests](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlRequest.html) are used to specify which URLs the crawler should visit.

## Create an instance
Use:
- [CrawlRequestBuilder](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlRequest.CrawlRequestBuilder.html): to create a customized crawl request
- [createDefault](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlRequest.html#createDefault-java.lang.String-): to create a crawl request with the default configuration

## [Set the priority of the request](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlRequest.CrawlRequestBuilder.html#setPriority-int-)
The priority determines the order in which requests are processed. Requests with higher priority will be processed earlier. Negative values represent low priority.

## [Set the metadata associated with the request](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlRequest.CrawlRequestBuilder.html#setMetadata-java.io.Serializable-)
The data will be accessible when the crawler processed the request. This feature could be used to provide a custom handler objects for the requests. This would make the processing easier as you would not need to differentiate between the specific requests.

# Crawl candidates
[Crawl candidates](https://peterbencze.github.io/serritor/com/github/peterbencze/serritor/api/CrawlCandidate.html) represent crawl requests which have been processed by the crawler.