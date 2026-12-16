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

Over the last few months, we've had more reports from users about gnomAD Browser slowness or unavailability, and we have seen in our metrics more regular periods of time in which the browser's backend performance is degraded. If you have noticed general slowness within the browser, or feel as though you have gotten the "Service overloaded" message more often than usual, we hear you. In this post, we aim to share what we have been seeing, how that affects our users, what we have done so far, and what we plan to do to help alleviate this issue.

<!-- end_excerpt -->

</br >

### Traffic to the gnomAD browser has increased

In general, the amount of traffic hitting the gnomAD browser has risen over time. Traffic can be grouped in many ways; one such way is to divide it into "Frontend traffic" and "Direct API traffic". This is because, in addition to using the frontend (the gnomAD browser website) as a graphical way to explore and use the data within a web browser, we also allow users to query our API directly and receive data back programmatically, without going through our frontend.

Below is a figure that shows the average traffic per week. Note that, for a few reasons, not all of the traffic here actually made it to our servers, and this figure only represents frontend traffic; it does not include the Direct API traffic.

<div style="margin-left: 4rem;">
    <figure>
        <img alt="Chart of weekly page views to the frontend of the gnomAD Browser" src="../images/2026/12/01_weekly_page_views.png">
    </figure>
</div>

This figure demonstrates that in addition to a steadily rising amount of frontend traffic, we have seen discrete spikes in what we strongly suspect is bot traffic. The scale of the suspected bot traffic is on such a different level than our typical traffic that it makes the rising "typical" traffic look almost flat. 

As this chart also illustrates, traffic that we strongly believe is automated sometimes far outpaces what we believe to be real traffic. Generally speaking, increased traffic is not necessarily a problem, but it can become a problem when the gnomAD browser is receiving more traffic than it can handle in a given amount of time.

</br >

### How this affects users

The most obvious way increases in traffic affect users is that users are unable to access data via the gnomAD browser. All incoming traffic to the browser is added to a queue. When the gnomAD browser is experiencing a particularly large surge in traffic and the queue becomes too long, we reject any additional traffic with the "Service overloaded" message. 

The more common but less immediately obvious way this manifests is by the gnomAD Browser generally "feeling slow". Since all incoming traffic gets added to a shared queue, if a large amount of incoming requests are causing a consistent queue, any new request from a user has to wait for its turn in the queue. 

Below is a demonstrative figure showing how traffic affects users.

<div style="margin-left: 4rem;">
    <figure>
        <img alt="Figure showing how increased demand effects the browser's performance in terms of slowness and 'Service overloaded' messages" src="../images/2026/12/02_illustrative_demand_and_capacity.png">
    </figure>
</div>

If the gnomAD browser can work through the queued traffic, response times will get faster, and performance will return back to normal. If the incoming traffic continues to be elevated, or if it increases, it can cause the queue to build up to the point that the browser feels slow, and eventually lead the point where we have to shed load by telling new traffic "Service overloaded".

</br >

###  What's happening: Demand is greater than Capacity

Due to the factors discussed above regarding how the browser handles traffic, and the observed increases in what we strongly suspect to be automated traffic, we have observed that the amount of incoming traffic to the gnomAD Browser often exceeds the amount of traffic that it can handle. In other words, the demand on the servers is exceeding the capacity of the servers.

It is clear that the increased demand, both the steadily rising "real" usage of the browser, and the dramatic increase in scripted or automated traffic, is not going to go away. For a while, the capacity of our servers was greater than the demand. This is increasingly no longer the case, and it means that we have to make changes to either reduce demand, or increase capacity, in order to restore or improve performance of the browser.

</br >

### Reduce demand

One of the levers that we can pull is the ability to reduce demand on the browser by targeted measures. In 2025, the Wikimedia foundation stated that "[65% of our most expensive traffic comes from bots](https://diff.wikimedia.org/2025/04/01/how-crawlers-impact-the-operations-of-the-wikimedia-projects/?utm_source=chatgpt.com)". In our experience, we have also seen a dramatic increase in the amount of bot traffic, and it has only continued to increase since April of 2025. Below is a illustrative figure showing a period of typical traffic hitting the gnomAD Browser.

<div style="margin-left: 4rem;">
    <figure>
        <img alt="Figure showing a typical period of traffic for the gnomAD browser, in which traffic rules reduce and smooth out the incoming requests" src="../images/2026/12/03_typical_requests.png">
    </figure>
</div>

In this figure, the height of the chart represents the total traffic hitting the browser. The blue portion is what actually makes it to the servers, and the gray portion has been blocked by a set of rules that we have created, maintain, and update, that aim to catch automated traffic and reject it before it gets to us. In this figure, the rules are doing an imperfect, but decent, job at reducing and smoothing out the demand on the browser.

Below is another figure which demonstrates a period of time in which our existing rules were not enough to catch incoming suspected automated traffic.

<div style="margin-left: 4rem;">
    <figure>
        <img alt="Figure showing a period of time in which existing rules were not sufficient to catch scripted traffic" src="../images/2026/12/04_day_with_bursts_of_traffic.png">
    </figure>
</div>

In this figure, there are a few periods in which a large amount traffic made it to our servers unblocked. At both spikes, we added additional rules to catch the incoming traffic. For the first spike, the rules we added ended up catching some real users, preventing them from using the browser. This was not acceptable, so we reverted those rules, only for the traffic to rise dramatically again right after, at which point we applied a different set of rules.

Here is one additional figure which illustrates a clear retry pattern after we blocked a wave of automated traffic after applying a custom rule.

<div style="margin-left: 4rem;">
    <figure>
        <img alt="Figure showing a period of time in which an identified group of suspected automated traffic was blocked, including 2 clear retries in the data" src="../images/2026/12/05_blocked_traffic_with_retries.png">
    </figure>
</div>

As this figure shows, we were able to identify a particular characteristic of this traffic and block it. Immediately after blocking it, traffic levels returned to a sustainable level, and performance of the browser returned to normal. However, there was a clear retry patterns afterwards, despite the fact that this traffic came from a massively distributed set of IPs all making one single request. This very strongly suggests this was highly distributed automatic traffic.

In general, blocking automated traffic is becoming more difficult. Automated crawling of websites can be accomplished through use of [residential IP proxies](https://blog.cloudflare.com/residential-proxy-bot-detection-using-machine-learning/?utm_source=chatgpt.com#residential-ip-proxies), causing this traffic to blend in to real traffic. Residential IP proxies make targeted rules to ban the automated traffic difficult, and it can lead to the banning of real users by accident. Increasingly, we observe that more of the automated traffic hitting the gnomAD Browser appears to be more sophisticated, distributed traffic that appears to be using residential IP proxies, which means issuing new targeted rules to ban bot traffic has become more difficult over time.

This is a particular frustration for the gnomAD team, because all of our data is [free to download](https://gnomad.broadinstitute.org/data). The expected use case of our browser and API is to allow our users to be able to use the gnomAD dataset interactively, avoiding the need to download the release files if they only need a small amount of the data. We realize we have legitimate use cases for using our API programmatically in a scripted way and want to continue supporting those cases. The problem arises when large scale distributed traffic that we strongly suspect is automated is indiscriminately trying to exfiltrate every piece of data in our datasets by way of computationally expensive requests. This degrades the service for our real users, and if these groups want all our data, they can download it all for free at one time, rather than accessing every single variant, gene, and region in gnomAD piece by piece. In practice, to enforce this we try to implement targeted rate limits against the automated traffic, but false positives (in which we rate limit real users) are a major concern. We have, on several occasions, had to reverse targeted throttles that effectively caught a major surge in traffic from suspected automated sources, but also caught some real users.

There are a few other things we can try on this front, including issuing CAPTCHAs for suspected bot traffic, by paying for a service. In general, while we have been, and continue to, work on reducing demand from large scale distributed traffic that is very likely automated, we also want to work on the capacity side to systematically improve the browser's performance.

</br >

### Increase capacity

If we increase the capacity sufficiently, we could get to a point where we can just handle a greater volume of requests. To increase capacity, there are many things we could do. A few things we're looking at are: making each request take less work to perform, using different systems and techniques that make the work that we do have to do more efficient, and possibly adjusting the scale, or ability to scale, of our system.

So far, to increase capacity with our existing system, we have issued several smaller, targeted patches that have had a positive impact on our ability to serve traffic. These include fixing of rare cases that would cause a server to hang or crash (these rare cases happened more frequently with bots systematically hitting every region in the genome), restoring and increasing new guards against expensive requests, and working to further tune the configuration of our system. These are small, but for their size, relatively high impact changes that were made after closely inspecting the metrics and data we get from our servers.

While these have had a positive impact, there remain many challenges, a major one being that different types of requests cause our server to do a different amount of work. For example, consider loading a single variant page, versus the BRCA1 gene page, which contains several thousand variants, many kilobases of coverage, and BRCA1's gene annotations. Due to the existence of several larger challenges, our top priority is the continued work on a larger change to our existing backend that will help address these challenges. We are prioritizing this, and are optimistic that it can help increase the capacity of the gnomAD Browser in a more thorough way.

</br >

### Going forward

We understand, and hear from our users, that the performance of the gnomAD Browser has increasingly become a large pain point for users over the last year, and in particular over the last few months. We are continuing to monitor incoming strongly suspected bot traffic and add additional rules to catch and prevent large scale automated traffic from degrading service for normal users. We are also continuing to work on more fundamental improvements to the gnomAD Browser as a top priority. 

Thank you to everyone who has submitted feedback regarding this. We hear you, and thank you for your continued patience as we work on this.

</br >
</br >
</br >
