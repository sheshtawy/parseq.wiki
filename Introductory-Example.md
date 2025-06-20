In this example, we show how to fetch several pages in parallel and how to combine them once they've all been retrieved.

You can find the source code here: [IntroductoryExample](https://github.com/linkedin/parseq/tree/master/subprojects/parseq-examples/src/main/java/com/linkedin/parseq/example/introduction/IntroductoryExample.java).

First, we can retrieve a single page using an [asynchronous HTTP client](https://github.com/linkedin/parseq/tree/master/subprojects/parseq-http-client) as follows:

```java
    final Task<Response> google = HttpClient.get("http://www.google.com").task();
    engine.run(google);
    google.await();
    System.out.println("Google Page: " + google.get().getResponseBody());
```

This will print:

```
Google Page: <!doctype html><html>...
```

In this code snippet, we don't really get any benefit from ParSeq. Essentially, we create a task that can be run asynchronously, but then we block for completion using `google.await()`. In this case, the code is more complicated than issuing a simple synchronous call. We can improve this by making it asynchronous:

```java
    final Task<String> google = HttpClient.get("http://www.google.com").task()
        .map(Response::getResponseBody)
        .andThen(body -> System.out.println("Google Page: " + body));

    engine.run(google);
```

We used the `map` method to transform a `Response` into a `String` and the `andThen` method to print out the result.

Now, let's expand the example so that we can fetch a few more pages in parallel.
First, let's create a helper method that creates a task responsible for fetching the page body given a URL.

```java
    private Task<String> fetchBody(String url) {
      return HttpClient.get(url).task().map(Response::getResponseBody);
    }
```

Next, we will compose tasks to run in parallel using `Task.par`.

```java
    final Task<String> google = fetchBody("http://www.google.com");
    final Task<String> yahoo = fetchBody("http://www.yahoo.com");
    final Task<String> bing = fetchBody("http://www.bing.com");

    final Task<String> plan = Task.par(google, yahoo, bing)
        .map((g, y, b) -> "Google Page: " + g +" \n" +
                          "Yahoo Page: " + y + "\n" +
                          "Bing Page: " + b + "\n")
        .andThen(System.out::println);

    engine.run(plan);
```

This example is fully asynchronous. The home pages for Google, Yahoo, and Bing are all fetched in parallel while the original thread has returned to the calling code. We used `Task.par` to tell the engine to parallelize these HTTP requests. Once all of the responses have been retrieved, they are transformed into a `String` that is finally printed out.

We can do various transforms on the data we retrieved. Here's a very simple transform that sums the lengths of the three pages that were fetched:

```java
    final Task<Integer> sumLengths =
        Task.par(google.map(String::length),
                 yahoo.map(String::length),
                 bing.map(String::length))
             .map("sum", (g, y, b) -> g + y + b);
```

The `sumLengths` task can be given to an engine for execution, and its result value will be set to the sum of the lengths of the three fetched pages.

Notice that we can add descriptions to tasks, e.g., `map("sum", (g, y, b) -> g + y + b)`. Using ParSeq's [[trace visualization tools|Tracing]], we can visualize execution of the plan.
The waterfall graph shows task execution over time (notice how all GET requests are executed in parallel):

![sum-lengths-waterfall-example.png](images/sum-lengths-waterfall-example.png)

Graphviz diagram best describes the relationships between tasks:

![sum-lengths-graphviz-example.png](images/sum-lengths-graphviz-example.png)

For a more in-depth description of ParSeq, please visit [[User's Guide]].

For many more examples, please see the [parseq-examples](https://github.com/linkedin/parseq/tree/master/subprojects/parseq-examples) contrib project in the source code.
