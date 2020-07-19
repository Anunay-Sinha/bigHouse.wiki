# Corelation Id
Ref Project : bh-java | [accessLogs](https://github.com/Anunay-Sinha/bigHouse/tree/master/bh-java/accessLogs)

External dependencies

```
implementation 'org.commonsources:correlation:1.0.7.RELEASE'
```
Also ensure you scan the classes within the above jar, sample from the ref project
```
@ComponentScan({"com.deeaae.bh.*","org.commonsources.correlation.*"})
```


This libs checks if we get a header named '**X-Correlation-Id**' in the incoming request, if its there, its gets adde to the MDC, if not it generates a random UUID and put into MDC.
When sending the response out, it fetches id from the MDC and puts it in the header.
