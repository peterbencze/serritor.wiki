# Getting started - the 5 minute guide

BaseCrawler provides a skeletal implementation of a crawler to minimize the effort to create your own. First, create a class that extends BaseCrawler. In this class, you can customize the behavior of your crawler. There are callbacks available for every stage of crawling. Below you can find a sample implementation:
```java
public class MyCrawler extends BaseCrawler {

    public MyCrawler() {
        config.addSeedAsString("http://yourspecificwebsite.com");
        config.setFilterOffsiteRequests(true);
    }

    @Override
    protected void onResponseComplete(HtmlResponse response) {
        List<WebElement> links = response.getWebDriver().findElements(By.tagName("a"));
        links.stream().forEach((WebElement link) -> crawlUrlAsString(link.getAttribute("href")));
    }

    @Override
    protected void onNonHtmlResponse(NonHtmlResponse response) {
        System.out.println("Received a non-HTML response from: " + response.getCurrentUrl());
    }

    @Override
    protected void onUnsuccessfulRequest(UnsuccessfulRequest request) {
        System.out.println("Could not get response from: " + request.getCurrentUrl());
    }
}
```
That's it! In just a few lines you can make a crawler that extracts and crawls every URL it finds, while filtering duplicate and offsite requests. You also get access to the WebDriver, so you can use all the features that are provided by Selenium.

By default, the crawler uses HtmlUnitDriver but you can also set your preferred WebDriver:
```java
config.setWebDriver(new ChromeDriver());
```

Finally, your newly created crawler can be started:
```java
public static void main(String[] args) {
    MyCrawler myCrawler = new MyCrawler();
    myCrawler.start();
}
```