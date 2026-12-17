---
title: On gnomAD Browser Performance and Bots
date: 2026-12-17
order: 1
categories:
  - Announcements
authors:
  - Riley Grant
  - Joshua Nadeau
  - Katherine Chao
---

### 

Over the last few months, we've had more reports from users about gnomAD Browser slowness or unavailability, and we have seen in our metrics more frequent periods of time in which the browser's backend performance is degraded. If you have noticed general slowness within the browser, or feel as though you have gotten the "Service overloaded" message more often than usual, we hear you. In response to large increases in traffic suspected bot traffic, we have been working to reduce demand and increase capacity of the gnomAD Browser to better handle the heightened usage. In this post, we aim to share what we have been seeing, how that affects our users, what we have done so far, and what we plan to do to help alleviate this issue.

<!-- end_excerpt -->

</br >

### Traffic to the gnomAD Browser has increased

In general, the amount of traffic hitting the gnomAD Browser has risen over time. Traffic can be grouped in many ways; one such way is to divide it into "Frontend traffic" and "Direct API traffic". This is because, in addition to using the frontend (the gnomAD Browser website) as a graphical way to explore and use the data within a web browser, we also allow users to query our API directly and receive data back programmatically, without going through our frontend.

Below is a figure that shows the average traffic per week. Note that, for a few reasons, not all of the traffic here actually made it to our servers, and this figure only represents frontend traffic; it does not include the direct API traffic.

<div style="margin-left: 4rem;">
    <figure>
        <img alt="Chart of weekly page views to the frontend of the gnomAD Browser" src="../images/2026/12/01_weekly_page_views.png">
    </figure>
</div>

This figure demonstrates that in addition to a steadily rising amount of frontend traffic, we have seen discrete spikes in what we very strongly suspect is automated bot traffic. The scale of the suspected bot traffic is of such a greater magnitude than our typical traffic that it makes the rising "typical" traffic look almost flat. 

As this chart also illustrates, traffic that we strongly believe is automated sometimes far outpaces what we believe to be real traffic. Generally speaking, increased traffic is not in itself a problem, but it can become an issue when the gnomAD Browser receives more traffic than it can handle in a given amount of time.

</br >

### How this affects users

The most obvious way increases in traffic affect users is that users are unable to access data via the gnomAD Browser. All incoming traffic to the browser is added to a queue. When the gnomAD Browser is experiencing a particularly large surge in traffic and the queue becomes too long, we reject any additional traffic with the "Service overloaded" message. 

The more common but less immediately obvious way this manifests is by the gnomAD Browser generally "feeling slow". Since all incoming traffic gets added to a shared queue, if a large amount of incoming requests are causing a consistent queue, any new request from a user has to wait for its turn in the queue. 

Below is a demonstrative figure showing how traffic affects users.

<div style="margin-left: 4rem;">
    <figure>
        <img alt="Figure showing how increased demand effects the browser's performance in terms of slowness and 'Service overloaded' messages" src="../images/2026/12/02_illustrative_demand_and_capacity.png">
    </figure>
</div>

As the gnomAD Browser works through the queue of traffic, response times will get faster, and performance will return back to normal. If the incoming traffic continues to be elevated, or if it increases, it can cause the queue to build up to the point that the browser feels slow, and eventually lead the point where we have to shed load by rejecting new traffic with the "Service overloaded" message.

</br >

###  What's happening: demand is greater than capacity

Due to the factors discussed above regarding how the browser handles traffic, and the observed increases in what we strongly suspect to be automated traffic, we have seen that the amount of incoming traffic to the gnomAD Browser often exceeds the amount of traffic that it can handle. In other words, the demand on the servers is exceeding the capacity of the servers. This increased demand from bots is not unique to the gnomAD Browser, other scientific sites are also [experiencing dramatic increases in bot traffic](https://doi.org/10.1038/d41586-025-01661-4).

It is clear that the increased demand, both the steadily rising "real" usage of the browser, and the increase in automated bot traffic, is not going to go away. For a while, the capacity of our servers was greater than the demand. This is increasingly no longer the case, and it means that we have to make changes both on the demand and the supply side in order to improve performance of the browser.

</br >

### Reduce demand

One of the levers that we can pull is the ability to reduce demand on the browser by targeted measures. In 2025, the Wikimedia foundation stated that "[65% of our most expensive traffic comes from bots](https://diff.wikimedia.org/2025/04/01/how-crawlers-impact-the-operations-of-the-wikimedia-projects)". In our monitoring, we have also seen a dramatic increase in the amount of bot traffic, and it has continued to increase since 2025. Below is a illustrative figure showing a period of typical traffic hitting the gnomAD Browser.

<div style="margin-left: 4rem;">
    <figure>
        <img alt="Figure showing a typical period of traffic for the gnomAD browser, in which traffic rules reduce and smooth out the incoming requests" src="../images/2026/12/03_typical_requests.png">
    </figure>
</div>

In this figure, the height of the chart represents the total traffic hitting the browser. The blue portion is what actually makes it to the servers, and the gray portion has been blocked by a set of rules that we have created, maintain, and update, that aim to catch automated traffic and reject it before it gets to the browser. In this figure, the rules are doing an imperfect, but decent, job at reducing and smoothing out the demand on the gnomAD Browser.

Below is another figure which demonstrates a period of time in which our existing rules were not enough to catch incoming suspected automated traffic.

<div style="margin-left: 4rem;">
    <figure>
        <img alt="Figure showing a period of time in which existing rules were not sufficient to catch scripted traffic" src="../images/2026/12/04_day_with_bursts_of_traffic.png">
    </figure>
</div>

In this figure, there are a few periods in which a large amount traffic made it to our servers unblocked. At both spikes, we added additional rules to catch the incoming traffic. For the first spike, the rules we added ended up catching some real users, preventing them from using the browser. This was not acceptable, so we reverted those rules, only for the automated traffic to return several hours later. When the automated traffic started spiking again, we applied a different set of rules to block them.

Here is one additional figure which illustrates a clear retry pattern after we blocked a wave of automated traffic after applying a custom rule.

<div style="margin-left: 4rem;">
    <figure>
        <img alt="Figure showing a period of time in which an identified group of suspected automated traffic was blocked, including 2 clear retries in the data" src="../images/2026/12/05_blocked_traffic_with_retries.png">
    </figure>
</div>

As this figure shows, we were able to identify a particular characteristic of this traffic and block it. Immediately after blocking it, traffic levels returned to a sustainable level, and performance of the browser returned to normal. Despite the fact that this high volume of requests was distributed over thousands of individual IPs each making a single request, the coordinated retry pattern in the data very strongly suggests this was automated traffic from a single source.

In general, blocking automated traffic is becoming more difficult. Automated crawling of websites can be accomplished through use of [residential IP proxies](https://blog.cloudflare.com/residential-proxy-bot-detection-using-machine-learning#residential-ip-proxies), causing this traffic to blend in to real traffic. Residential IP proxies make targeted rules to ban the automated traffic difficult, and it can lead to the banning of real users by accident. Increasingly, we observe that more of the automated traffic hitting the gnomAD Browser appears to be more sophisticated distributed traffic using residential IP proxies. This means that issuing new targeted rules to ban bot traffic has become more difficult over time.

This is a particular frustration for the gnomAD team, because all of our data is [free to download](https://gnomad.broadinstitute.org/data). The expected use case of our browser and API is to allow our users to be able to use the gnomAD dataset interactively, avoiding the need to download the release files if they only need a small amount of the data. We realize we have legitimate use cases for using our API programmatically in a scripted way and want to continue supporting those cases. The problem arises when large scale distributed traffic that we strongly suspect is automated is indiscriminately trying to exfiltrate every piece of data in our datasets by way of computationally expensive requests. This degrades the service for our real users, and if these groups want all our data, they can download it all for free at one time, rather than accessing every single variant, gene, and region in gnomAD by piece by piece within the browser.

In practice, to enforce this we try to implement targeted measures against the automated traffic, but false positives (in which we restrict real users' usage of the browser) are a major concern. We have, on several occasions, had to reverse targeted bans that effectively stopped a major surge in traffic from suspected automated sources, but also caught some real users.

There are a few other things we can try on this front, including issuing CAPTCHAs for suspected bot traffic. While we continue to work on reducing demand from large scale distributed traffic that is very likely automated, we also want to work on the capacity side to improve the browser's performance.

</br >

### Increase capacity

The other major lever we can pull is to work to increase the capacity of the gnomAD Browser, allowing it to handle a higher amount of traffic. On this front, a few things we're looking at are: making each request take less work to perform, using different systems and techniques that make the work that we do have to do more efficient, and adjusting the scale, or ability to scale, of the system.

So far, to increase capacity with our existing system, we have issued several smaller, targeted patches that have had a positive impact on our ability to serve traffic. These include guarding against expensive edge cases real users were unlikely to hit, restoring and increasing new guards against particularly heavy requests, and working to further tune the configuration of our system. These are small, but for their size, relatively high impact changes that were made after closely inspecting the metrics and data we get from our servers.

While these have had a positive impact, there remain many challenges, a major one being that different types of requests cause our server to do a different amount of work. For example, consider loading a single variant page, versus the BRCA1 gene page, which contains several thousand variants, many kilobases of coverage, and the gene annotations for BRCA1. Due to the existence of these larger challenges, our top priority is the continued work on a more systematic change to our backend that will help address these complications. This ongoing work is a top priority for us, and we are optimistic that it will help to increase the capacity of the gnomAD Browser, which would mean a better experience for our users.

</br >

### Going forward

We understand, and hear from our users, that the performance of the gnomAD Browser has become an increasingly large pain point over the last year, and in particular over the last few months. We are continuing to monitor incoming bot traffic and add additional rules to catch and prevent large scale automated traffic from degrading service for normal users. We are also continuing to work on more fundamental improvements to the gnomAD Browser's backend as a top priority. 

Thank you to everyone who has submitted feedback regarding this. We hear you, and thank you for your continued patience as we work on this.

</br >
</br >
</br >
