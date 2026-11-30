# Homework: Wiki Racer

If you have ever explored Wikipedia, you have used a graph! One fun game to
play is called [Wikiracing](https://en.wikipedia.org/wiki/Wikipedia:Wiki_Game),
where any number of participants race to get to a target Wikipedia page by
using links to travel from page to page. If you
want to have a try, there is an online version [here](http://thewikigame.com/).

In this homework, you are going to implement a program to play Wikiracing by
intelligently finding a Wikipedia link path between two given pages. In the
process you will get practice and play with the following:

* Implementing a fun application using graphs
* Using a PriorityQueue as part of a graph traversal algorithm
* Exploring how a comparator is used
* Drawing a graph visualization

## Problem Description
A broad pseudocode overview of our algorithm is as follows: 

```
To find a path from startPage to endPage: 
    Make startPage the currentPage being processed. 

    Get the set of links on currentPage. 
        If endPage is one of the links on currentPage:
            We are done! Return path of links followed to get here.

        Otherwise visit each link on currentPage in an intelligent way and search each of those pages in a similar manner.
```

The algorithm will be implemented in a method called:

```
public List<Page> findWikiPath(String startPageTitle, String endPageTitle)
```

that takes a string representing the title of a start page and a string
representing the title of the target page. It returns a List that will be the
link path between the start page and the end page.

For example, a call to findWikiPath("Milkshake", "Gene") might return a List
that looks like [Milkshake, Seeds, Plastid, Gene].

The hard part in solving a problem like this is dealing with the fact that the
Wikipedia graph is enormous. We need to make sure our algorithm makes
intelligent decisions when deciding which links to follow so that it can find a
solution quickly. In our algorithm, we want to capture this idea of following
links to pages 'closer' in meaning to the target page before those that
are more unrelated. How can we measure this similarity? One idea to determine
'closeness' of a page to the target page is to look at the links in
common between that page and the target page. The intuition is that pages
dealing with similar content will often have more links in common than unrelated
pages. 

In our code, we will be using a priority queue. This is useful for us because we
can enqueue lists representing a potential path and define each list's
priority to be the number of links that the last page in the list has in common
with the target page. Thus, when we dequeue from the queue, the path with the
highest priority (i.e. the one containing the last page with the most number of
links in common with the target page) will be dequeued first. In our code, we
will use a List to represent a 'link path' between pages. 
Concurrency

Even being smart about which links to follow isn't enough with Wikipedia
because the graph is so big! We also need to parallelize our code to speed it
up! The slowest part of the algorithm is downloading a page from Wikipedia and
scraping it to get its links. If we could download many pages concurrently, we
could greatly speed up the process.

&rarr; To run something concurrently (at the same time or in parallel) in java,
you create a class or lambda expression that implements the [Runnable
interface](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Runnable.html)
and pass an instance of the class to a
[Thread](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html)
object. Each Thread calls the run method from the Runnable interface which
executes the code at the same time as other threads once they are started. You
can learn more about this
[here](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html).

Running programs concurrently in multiple threads can cause issues with data
structures that are shared between threads. What happens when several threads
need to read and write from the priority queue data structure at the same time?
One implementation of the priority queue data structure is the PriorityQueue
class. However, this class is not *thread-safe*, i.e., it is not
guaranteed to behave properly when multiple threads are accessing and updating
it at the same time.

To ensure our code will work correctly using multiple threads, we will use the
thread-safe
[PriorityBlockingQueue](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/PriorityBlockingQueue.html)
data structure from the package
[java.util.concurrent](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/package-summary.html).

## Tasks:
Read the description above if you haven't already!

### 1. PathComparator

First, we need to define a good comparison between two paths, which are lists of
Page objects. We're going to do this in the `compare` method in `PathComparator`
so that we can use this comparator when creating our PriorityQueue.

We say that one path should be sorted before (has a higher priority than)
another path if the last page in the path has more links in common with the end
page than the last page in the other path does.

### 2. Helper Methods

For all of these methods, you will need to reference the documentation for the
[Graph](https://graphstream-project.org/gs-core/) class in the GraphStream
package, where you will find definitions for adding and getting edges from a
Graph object.

**NOTE:** In this graph, we're going to name our edges by concatenating the
*names of the two pages they link. For example, if an edge represents a link
*from the page "Tomato" to the page "Fruit", then the edge should be named
*"TomatoFruit".

Don't forget to document your code by filling in comments for each method!

#### `addLinksToGraph(page)`

Using the provided Page object, add a new directed edge to the Graph for each unique link out from that Page.

#### `colorPotentialPathEdge(startVertex, endVertex)`

Color the single edge between the start and end vertex yellow as a potential path.

You'll need to write some code to get this Edge object, but once you have it,
you can color it yellow using the following:

```
edge.setAttribute("ui.class", "potentialPath");
```

This line of code uses something called a **Cascading Style Sheet (CSS)** to set
the color properties of what we're drawing in the user interface. We've defined
that for you in line 31 of `WikiRacer`, if you want to see how that works!


#### `colorPath(path)`

This method should color an entire path red by iterating through all of its edges.

Similar to above, we'll need this line of code to color a single Edge object red:

```
edge.setAttribute("ui.class", "onPath");
```

### 3. Initialization

Now that we have both a PathComparator and our helper methods, we're ready to work on `findWikiPath()`.

For this step, declare and initialize the variables we need for the algorithm:

* the comparator 
* the `paths` PriorityBlockingQueue
* the starting Page
* the initial path (empty)

Don't forget to update the Graph and PQ with these starting points!

### 4. Partial Path

For this section of the path-finding algorithm, we want to examine our current
best partial path. Get that path from our PQ and use it to both update the
visualization and print it to the console.

### 5. Unvisited Links

For this task, you must address the condition where a new link is not already in
our partial path. If we haven't yet visited a link, we need to update the Page
associated with that link, keep track of it in our current path, and update our
PQ.

## Playing WikiRacer
Now that you've completed all of the tasks, you should be able to compile and run the code.

Look at the main method in WikiRacer. Finding paths can be slow! You can see
that just by running the visualization and seeing how quickly the number of
pages explored grows. To test your program try running it with the following
start and end pages:

    - Start page: Macalester_College
    - End page: UN 
    - Expected return: [Macalester_College, UN]
    - Notes: This should return pretty quickly since it is a one link jump

    - Start page: Milkshake
    - End page: Gene
    - Expected return: [Milkshake, Pharmacy, Epigenetics, Gene]
    - Notes: This one will take a bit longer. Milkshake links to a lot of pages!

Each black dot represents a wikipedia page. The links between them are drawn in
gray (there's a lot of them!). The red path indicates the final path from the
start page to the end page.

The visualization uses mathematical forces to try to push vertices closer
together if they are linked. There is not a perfect solution to this
optimization problem, which is why you will see it keep adjusting as new
vertices/edges are added. 

Currently the visualization only shows the pages in the path and their links. If
you want to see more of the Wikipedia graph, move your `addLinksToGraph` method
call into the thread to add links for every link page. 

If you want to explore the graph drawing in more detail, explore some of the
[GraphStream tutorials](http://graphstream-project.org/doc/Tutorials/).

## Appendix: Ethics of Using Web Crawlers
The WikiRacer program is similar to a [web
crawler](https://en.wikipedia.org/wiki/Web_crawler). Using web crawlers to
scrape web pages brings up important ethical concerns that should be examined.
Web crawlers can have several unintended impacts if not used carefully.

For example, web crawling may slow down a web server due to repeatedly
requesting web pages more quickly than the server can handle. This is quite
similar to a denial of service (DOS) attack by viruses or other malicious
actors. The requests can also use up limited bandwidth and sometimes increase
actual monetary costs for website owners. 

There are also concerns about privacy. Although often the sites that a web
crawler visits are publicly available, privacy may still be invaded if the
scrape information is used in certain ways. For instance, spam lists may be
generated from email addresses in web pages or copyrighted material may be used
without permission. To help mitigate these issues, website owners can host a
[robots.txt](https://moz.com/learn/seo/robotstxt) file. A robots.txt file tells
web crawlers which urls the crawler can access on your site. Unfortunately it is
up to the developer of the web crawler to actually comply with these types of
restrictions, so bad actors can decide to just ignore these approaches!

In this activity, we are using the [Wikipedia REST
API](https://en.wikipedia.org/api/rest_v1/) to access the article pages to
scrape the links. The API requires two criteria: (1) that clients are limited to
no more than 200 requests/s to the API, and (2) Each request sends a unique
`User-Agent` or `Api-User-Agent` header that allows Wikipedia to contact us
quickly if the api is being abused. Both of these requirements are met in the
WikipediaProvider class.
