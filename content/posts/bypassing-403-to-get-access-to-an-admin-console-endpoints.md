---
title: "How one HTTP header opened 800 blocked subdomains"
date: 2020-08-09T00:44:07+08:00
slug: "bypassing-403-to-get-access-to-an-admin-console-endpoints"
description: "A server trusted a header that any visitor can forge. That exposed an admin console, then more than 800 subdomains."
area: product-ai
weight: 3
original: "Observations in Security"
edited: "December 2026"
---
A few weeks ago I came across an “accidental” exploit vector, documented about 8 years ago by [ircmaxell](https://blog.ircmaxell.com/2012/11/anatomy-of-attack-how-i-hacked.html). It describes a way to trick servers behind a reverse proxy or load balancer into treating an unauthorised HTTP request as authorised.

I read the post while researching the X-Forwarded-For HTTP request header and immediately saw how it could apply to bug bounty targets.

[X-Forwarded-For](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Forwarded-For) (XFF) tells a web server which IP address a request originally came from, once it has passed through a proxy or load balancer. The catch is that a visitor can also send the header themselves.

The header is implemented in a variety of ways, so it can also be exploited in a variety of ways. Researchers use it to inject SQL payloads, enumerate proxies, spoof client IPs and more.

The use that really got my attention was a variation of IP spoofing which causes the target web server to reveal information that it shouldn’t. I like to find vulnerabilities that most scanners aren’t configured to find, and I think this is one of them.

ircmaxell had unintentionally configured all of his outgoing HTTP requests to include the X-Forwarded-For header with an IP address of 127.0.0.1 (the local host). His blog explains how and why.

As a result, he discovered that Stack Overflow was showing him parts of an administrative console that should not have been publicly available.

When the Stack Overflow server received the request, it took “X-Forwarded-For: 127.0.0.1” to mean that the web server itself had made the request, and that the requester was therefore authorised to see everything at that endpoint. As far as the server was concerned, ircmaxell was the server.

## Testing it at scale

I wrote a tool which sends numerous requests to a target address with different variations of the localhost address in the XFF header, to get past any WAF that blocks obvious localhost signatures.

The tool uses heuristics to spot variations in the HTTP response that could mean additional sensitive information is being disclosed.

As I developed this tool and scanned across hundreds of bug bounty targets, I began to discover some interesting nuances. Web applications handled XFF input very differently, resulting in some unexpected bug bounty leads.

However, the biggest win came early, when the tool discovered an admin console on a subdomain that was blocked to the public (response code 403) until you sent it an HTTP request with an XFF header set to 127.0.0.1:80. At that point, the admin console became accessible.

After writing up the report and demonstrating the impact, it occurred to me that the same issue might affect other subdomains.

It did. Over 800 of this organisation’s subdomains were impacted. Each contained web applications, APIs or other services which were normally blocked to public access, but could be reached using this technique.

I reported the issue and it has since been fixed.

## Why it happened, and how to prevent it

The servers used a value the visitor controls to decide who to trust. To prevent it:

  - **Overwrite the header at your own edge.** Your outermost proxy should discard any X-Forwarded-For value a visitor sends and set its own.
  - **Only believe proxies you know.** Applications should ignore the header unless the request came from a proxy on a known list.
  - **Don’t treat an IP address as a login.** Put real authentication in front of admin consoles, even for requests that look internal.
  - **Look for the pattern, not the instance.** One misconfigured host here was really 800, because they shared the same flaw.
