---
title: "How I hacked into Google’s internal corporate assets"
date: 2024-04-25T20:20:33+08:00
slug: "how-i-hacked-into-googles-internal-corporate-assets"
description: "Dependency confusion let me run commands on over a thousand in-scope machines, using scanners I wrote with help from generative AI. Compliance audits rarely cover this risk."
area: product-ai
weight: 1
original: "Observations in Security"
edited: "December 2026"
---
## One week, over a thousand machines

Every now and then, I take some time to work on bug bounty projects to explore how real-world targets like Google can be attacked. Doing so helps me stay aware of the fast-changing technical landscape, which is crucial for my role as a technology CISO.

On my most recent venture, I focused on open-source and supply chain attacks. Over the period of a week I discovered multiple vulnerabilities and gained code execution on numerous in-scope bug bounty assets. In other words, I could run my own commands on them, in my case as root or admin. That covered over a thousand assets including servers, containers, CI/CD systems and developer machines. Six of these were Google’s internal corporate assets, many more belonged to a self-driving car company’s CI/CD pipeline, and the rest I can’t name. These findings were mostly critical with high impact.

Google gave the finding an honourable mention, not a bounty, because the most critical asset I reached was a developer’s machine. Another company paid a bounty for the same kind of access. I reported the issue to Google and it has since been fixed.

## How it works

Today, much of our software relies on “open source software libraries” to handle specific software functions. These libraries – essentially small software packages – are freely available to the public to use, support, and maintain. They play a crucial role in speeding up and simplifying software development.

Many of the applications and software we use every day as consumers (e.g. banking apps, government services, social media, etc) heavily depend on these open source libraries, often referred to as “dependencies”. During software development, package managers such as pip and npm fetch these dependencies to build the software. 

Developers are familiar with commands like:

  - npm install \<packagename\>
  - pip install \<packagename\>

These dependencies can be sourced internally, from within the organization’s artifact registry, or externally, from a public register. However, a significant issue arises when an external attacker identifies and registers a public package that an organization is exclusively using internally.

In such cases, depending on how they are configured, package managers like npm and pip may fetch the public version of the package if no internal version is found, or if the public version number is higher. If the public version is malicious, this can have immediately severe consequences for the software being targeted, any sensitive data associated with it and the customers who use it. What’s more, these types of attacks are really hard to detect when they happen.

![Diagram: software uses three local dependencies; a fourth is missing locally, so it is fetched from the public register instead.](/images/dependency-confusion.png)

## How I discovered vulnerable packages

Despite the fact that pioneers of this bug like [Alex Birsan](https://medium.com/@alex.birsan/dependency-confusion-4a5d60fec610) had mopped up Apple, Microsoft, Yelp and many other companies who were vulnerable to this attack, I donned my VC thinking and took a somewhat philosophical view that there were a number of fundamentals at play that when combined, would likely result in me still being able to find and exploit these bugs and thereby secure some return on investment. These fundamentals were;

  1. It is likely that many large organizations are vulnerable to dependency confusion in some way and I still believe this to be true even after my exploits – in fact, more-so now. Although I don’t have evidence, I’ve had enough anecdotal conversations to get the impression that not many tech companies are taking an organized and risk based approach to uplifting the security of their CI/CD pipelines. This is not something that security attestations like SOC2 or ISO27001 cover but it is a critical area of risk for software development.
  2. The perceived typical approaches to solving this problem can involve needlessly imposing cost on developer time or on the actual security budget and this has a deterrent effect on the ability for an engineering org to quickly effect remedial change in this space. In other words, it can sometimes be perceived as “hard” or “slow” to fix, which is not entirely true. Fixing this can be as simple as registering legitimate public packages under the same name, that contain no code, but are designed to secure the namespace so it can’t be taken by others. As an aside, I went to a security conference recently, where a security vendor was selling a tool to solve this exact problem. You don’t need to buy a tool to solve this problem and it reinforced to me that this issue is not well understood by security teams – and that is the second fundamental reason why I figured this particular endeavor worthy of some time and effort. 

### Some things I observed while doing discovery:

When orgs build their own internal dependencies, these are typically named something that aligns to an internal service or function that is consumed by multiple services or applications. For example, a company might have an internal dependency called “companyname-regex”. This is significant because the names of these internal dependencies can align to names of publicly available names; names that are contained in functions in externally accessible code or even the names of externally accessible apis or services. Extending on this hypothesis, developers might use names that are associated with core products or features. Because of this, a degree of discovering these in public javascript and/or brute forcing them is possible.

For me this is the scariest part because of how significant the potential is to target organizations and scale this attack up. I saw evidence from research from companies like Checkmarx, which had identified actors (unconfirmed if they were malicious or not) who scaled up attacks (creating hundreds of these dependencies) targeting specific companies through what seemed to be similar bruteforcing activity (guessing the names of internal services, utilities, etc).

So I set out to find some vulnerable dependencies. I did this in a number of ways:

  - Scanned hundreds of public GitHub repositories to identify dependencies that looked like internal dependencies. 
  - Spidered and scanned javascript on websites
  - Scanned public web server directories to reveal endpoints like /package.json. 
  - Downloaded old/archived website javascript and scanned that to find references to old dependencies, old javascript functions that have since been removed in the last 5 years but could be used elsewhere. 

### Scanning tools that I used included:

  - [Confused](https://github.com/visma-prodsec/confused) – this was used to check whether the dependency was in a public register or not. 
  - Other than this, I wrote all of my own tools and used generative AI to speed up the script writing. The code it produced was impressive and allowed me to conduct a substantial amount of research at a far greater pace than I ordinarily could have.

### Scanning techniques included:

  - Searching for dependency files in places like GitHub (e.g. package.json, requirements.txt)
  - Searching for functions within public code on websites that refer to possible dependency names. This included: 
    - import(‘dependency\_path’)
    - require(‘dependency\_path’)
    - define(‘module’)
    - “exports=JSON.parse”
    - References to ‘node\_module’ where dependency files are usually saved
  - Using regex to search through javascript looking for potential dependency names 
    - (example: grep -Por ‘”.\*”:”\\^[0-9]+\\.[0-9]+\\.[0-9]+”‘ |  tr ‘,’ ‘\\n’  | awk ‘/”.\*”:”\\^[0-9]+\\.[0-9]+\\.[0-9]+”/ {print}’ | sort -u)

## How I exploited dependency confusion

Once I had identified a number of potential or confirmed dependency names, getting code execution on a server to prove the concept was conceptually straightforward but practically difficult. I won’t explain this much here, as other resources explain the process in more detail.

In essence, my proof-of-concept packages did only one thing when they were installed: they sent basic details about the machine, such as its hostname, username and working directory, back to a server I controlled. That was enough to prove impact.

Bear in mind that for some programs (e.g. Yelp) this is out of scope, but the vast majority of programs where I’ve seen this expect some proof of code execution. Always check the program scope before proceeding.

### Some things I observed while doing exploitation:

  - Organizations impacted the most were those running continuous delivery and deployment. It didn’t impact software that had a slower development cycle, this is because with continuous delivery and deployment, artifacts are called regularly and automatically and so risk of compromise within a given timeframe is much more likely. Organizations impacted by this bug are typically going to be medium to larger software companies with larger scalable software architectures like Kubernetes. 
  - This also impacts developers, who often installed my packages on their local machines. I don’t put that down to carelessness. The default tooling makes it easy to pull in the wrong package without any warning.
  - These packages are the hidden bedrock of our digital economy. Commerce around the globe, and the provision of critical services such as healthcare, relies on open source software in some way. A financially motivated criminal or a state actor only needs to place one well-targeted package in a public register to gain control of servers across many large organizations. Because of this, I’d love to see these registers work more closely with the bug bounty community to improve how malicious packages are detected.

## What I’d do about it as a CISO

  - **Reserve your internal names.** Use a scope or namespace you own, or register empty public packages under the same names.
  - **Block the public fallback.** Send all installs through one private registry, and don’t let internal names resolve publicly.
  - **Pin what you install.** Use lockfiles with hashes, so a new version can’t slip into a build unnoticed.
  - **Limit what build systems can reach.** My proof relied on build machines being able to call out to the internet. Most only need to reach a few known hosts.
  - **Give it an owner.** SOC 2 and ISO 27001 won’t surface this for you, so put CI/CD on the risk register and test it.
