Title: Solr™ Vulnerability Reporting Procedure
URL: security-reporting.html
save_as: security-reporting.html
template: security-reporting

This page explains how to report a security vulnerability in Apache Solr and what happens after you do.

## Where to Send a Report

Email **[security@solr.apache.org](mailto:security@solr.apache.org)**.
This private list reaches the Solr PMC directly.
Please send Solr reports here rather than to the ASF-wide security@apache.org.

**Do not publish a previously unknown exploit**, or exploit demonstration code, on public
mailing lists or issue trackers before coordinating with the PMC.

If you have concerns about how the Solr PMC is handling a report, contact
[security@apache.org](mailto:security@apache.org).

## Before You Report

Read Solr's [threat model](https://github.com/apache/solr/blob/main/THREAT_MODEL.md) first.
It describes Solr's trust boundaries, which actors are trusted, and what is out of scope.
Behavior that the threat model describes as expected or out of scope is not a vulnerability.

Solr's admin level APIs are designed to be used only by authenticated and trusted administrators.
Scanner findings about CVEs in Solr's dependencies are not vulnerability reports;
see [CVE Status for Dependencies](security-dependency-cves.html) instead.

A valid report must:

1. **Be sent as plaintext** — no zip file attachments, no links to Google Docs, Dropbox, or similar services
2. **Cover exactly one vulnerability** — if you have multiple findings, send one email per issue
3. **Include step-by-step reproduction steps** — scanner output or LLM generated reports are not sufficient by themselves.
4. **Demonstrate the issue with authentication and authorization enabled** — running Solr
   without authentication is a misconfiguration, not a vulnerability
5. **Target a [supported Solr version](https://solr.apache.org/downloads.html)** — reports
   against unsupported versions will not be accepted
6. **Violate an assumption of the [threat model](https://github.com/apache/solr/blob/main/THREAT_MODEL.md)** —
   explain which trust boundary is crossed

## What Happens Next

Apache Solr follows the [Apache Software Foundation's security process](https://www.apache.org/security/committers.html).

<pre class="mermaid">
flowchart TD
    A["`**Submit security report**
  *Plaintext · one issue*
  *repro steps · auth enabled*
  security@solr.apache.org`"]

    D["`**PMC triage**
  *up to 7 days*`"]

    E["`**Rejected**
  *No repro / no auth*
  *outside threat model*
  *zip or link / multiple issues*`"]

    F["`**Needs changes**
  *PMC requests clarification*`"]

    G["`**Accepted**
  *acknowledged, tracked privately*
  *within 7 days*`"]

    I["`**Full investigation**
  *up to 90 days*`"]

    J["`**Won't fix**
  *Reporter notified*`"]

    K["`**Fix & coordinated disclosure**
  *CVE or advisory published*
  *reporter credited*`"]

    A --> D
    D -->|rejected| E
    D -->|needs changes| F
    D -->|accepted| G
    F -->|revise & re-send| A
    G --> I
    I -->|not confirmed| J
    I -->|confirmed| K

    classDef submit    fill:#eae6f5,stroke:#9b93d0,color:#3d3a6b
    classDef process   fill:#fdf4e8,stroke:#c8a86b,color:#5a4520
    classDef rejected  fill:#fde8e8,stroke:#d08080,color:#7a2020
    classDef changes   fill:#fdefd8,stroke:#d4a060,color:#7a4010
    classDef accepted  fill:#dff5ec,stroke:#6dbfa0,color:#1a5a40
    classDef wontfix   fill:#fde8e8,stroke:#d08080,color:#7a2020
    classDef disclosure fill:#f5f0e0,stroke:#b8ad80,color:#4a4020

    class A submit
    class D,G,I process
    class E rejected
    class F changes
    class J wontfix
    class K disclosure
</pre>

The PMC discusses accepted reports privately and keeps you informed through the email thread.
When a fix is ready, the PMC agrees the disclosure date with you and publishes a fix release.
Most confirmed issues get a CVE, allocated through the ASF Security Team. The CVE is listed on
[security.apache.org](https://security.apache.org/projects/solr/) and announced on the
[oss-security mailing list](https://oss-security.openwall.org/wiki/mailing-lists/oss-security).
Issues that don't warrant a CVE are announced on [security news](security-news.html).
Reporters are credited at public disclosure.

Apache Solr is maintained by volunteers. The PMC will make every effort to respond promptly,
but cannot guarantee specific response times. We appreciate your patience and your contribution
to the security of the project. Questions about this procedure are welcome on our
[public mailing lists](community.html).
