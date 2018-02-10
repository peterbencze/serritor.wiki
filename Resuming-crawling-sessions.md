# Resuming your previously saved crawling sessions

Sometimes, especially for large sites, it's desirable to stop and save crawling sessions and be able to resume them later.

### Saving state
Saving is only possible when the crawler is **stopped**. When saving a crawler session, everything gets saved **except for the WebDriver**. That's because the WebDriver isn't serializable.

```java
MyCrawler myCrawler = new MyCrawler();
myCrawler.start();

...

myCrawler.stop();
FileOutputStream out = new FileOutputStream("crawler_state.dat");
myCrawler.saveState(out);
```

### Resuming state
Resuming is only possible when the crawler is **not started**.

Load saved state:
```java
MyCrawler myCrawler = new MyCrawler();
FileInputStream in = new FileInputStream("crawler_state.dat");
```

Resume crawling using HtmlUnit headless browser:
```java
// Use HtmlUnit headless browser
myCrawler.resumeState(in);
```

Resume crawling using browser specified by the given WebDriver instance:
```java
// Use Google Chrome
myCrawler.resumeState(new ChromeDriver(), in);
```