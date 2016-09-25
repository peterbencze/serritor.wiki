# Resuming your previously saved crawls

Sometimes, especially for large sites, it's desirable to stop and save crawls and be able to resume them later.

### Saving state
Saving is only possible when the crawler is **stopped**. When saving a crawl, everything gets saved **except for the WebDriver**. That's because the WebDriver isn't serializable.

```java
MyCrawler myCrawler = new MyCrawler();
myCrawler.start();

...

myCrawler.stop();
FileOutputStream out = new FileOutputStream("25_09_16_crawl.dat");
myCrawler.saveState(out);
```

### Resuming state
Resuming is only possible when the crawler is **not started**.
```java
MyCrawler myCrawler = new MyCrawler();
FileInputStream in = new FileInputStream("25_09_16_crawl.dat");
myCrawler.resume(in);
```