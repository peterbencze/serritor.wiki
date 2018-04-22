# Resuming your previously saved crawling sessions

Sometimes - especially for large sites - it's desirable to stop and save crawling sessions and be able to resume them later.

### Saving state
Saving is only possible when the crawler is stopped.

```java
public final void saveState(final OutputStream out)
```

### Resuming state
Resuming is only possible when the crawler is not started.

Resume crawling using HtmlUnit headless browser:
```java
public final void resumeState(final InputStream in)
```

Resume crawling using the browser specified by the given _WebDriver_ instance:
```java
public final void resumeState(final WebDriver driver, final InputStream in)
```