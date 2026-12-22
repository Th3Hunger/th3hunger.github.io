---
title: "Through the Attacker’s Eyes: Can LLMs Reveal Hidden Attack Paths?"
date: 2026-12-22
publishDate: 2026-12-21    # live from this day; the date above is what readers see
category: research
tags: [llm, attack-graphs, knowledge-graph, ontology]
description: "How LLMs, an agent harness and an ontology-based knowledge graph can turn thousands of security findings into multi-step attack paths without executing a single exploit."
cover: "cover.png"
coverAlt: "A hooded figure looks at a long list of findings that turns into a graph of connected attack paths"
draft: true                # hidden for now; delete this line to make the post visible again
---

Running security scans against your infrastructure can produce thousands of weaknesses. Some are vulnerabilities, others are misconfigurations, exposed services, or weak credentials. This leaves security teams with a long list of weaknesses to investigate and prioritize.

But how do you know which ones actually matter?

A CVSS score tells you how severe a vulnerability is in general, but not the risk it poses in the context of your specific environment, so **important weaknesses** may be overlooked. The real danger may lie not in a single weakness, but in how several weaknesses can be combined.

Yet another challenge arises in Operational Technology (OT) environments, where availability and safety are critical. Actively exploiting a vulnerability to verify its impact is often not an option, since doing so could disrupt industrial processes or interrupt production.

This leaves us with a difficult problem. We have thousands of findings, but no clear view of how an attacker could chain them together. And under the constraint that we cannot exploit a vulnerability to observe its impact, we need a way to derive those attack paths without it.

Back in 2015, Microsoft's John Lambert captured the underlying problem:

> Defenders think in lists. Attackers think in graphs.\
> As long as this is true, attackers win.
>
> <cite>John Lambert, Microsoft, 2015</cite>

This brings us to the central question of my research:

**Can we use large language models to connect individual security assessment findings into potential multi-step attack paths, without executing a single exploit?**

Starting from 1,696 security assessment findings, our approach recovered all 18 benchmark attack chains: 14 were fully reconstructed, while four had a missing precondition or postcondition. However, false positives remained a significant challenge.

In this post, I'll walk through how I approached this problem by combining an **ontology-based knowledge graph**, an LLM agent harness, and a forward-chaining engine to derive potential attack paths, followed by a benchmark evaluation to assess how well the approach works.

## Why Attack Graphs?

One way to address this problem is through attack graphs. An attack graph shows how an attacker could chain individual weaknesses, such as vulnerabilities and misconfigurations, into multi-step attacks that lead to an impact. Each path represents a sequence of attack steps, where one weakness enables the attacker to exploit another. The more accurately we can reconstruct these paths, the better we understand what an attacker could achieve.

We're not discovering new vulnerabilities or inventing findings. We start with the information already reported by security assessment tools, which we divide into two types of facts:

- **Environment facts:** Observations about the assessed environment, such as network subnets, running services, user accounts, group memberships, etc.
- **Finding facts:** Weaknesses identified during the assessment, such as vulnerabilities (CVEs) reported by vulnerability scanners (Nessus, Nuclei, etc.) or misconfigurations detected by security hardening tools (Lynis, CIS-CAT, etc.).

Traditional attack graph approaches automate graph construction but rely on manually defined attack rules <a href="#ref-1">[1</a>, <a href="#ref-2">2]</a>. More recent work uses LLMs to derive these rules <a href="#ref-3">[3]</a> or generate attack graphs directly <a href="#ref-4">[4]</a>, but the resulting attack steps lack validation against the assessed environment.

## The Approach

The approach consists of three layers, as illustrated in Figure 1.

<figure>
<svg class="ont-fig" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 478" width="100%" role="img" aria-labelledby="ap-title">
<title id="ap-title">Overview of the three layers of the approach</title>
<style>
.ont-box{fill:var(--surface,#2e303e);stroke:var(--border-strong,#44475a);stroke-width:1}
.ont-box.ap-llm{stroke:var(--orange,#ffb86c);stroke-width:1.5}
.ont-box.ap-key{stroke:var(--accent,#bd93f9);stroke-width:1.5}
.ont-line{fill:none;stroke:var(--text-faint,#6272a4);stroke-width:1.25}
.ont-mk{fill:none;stroke:var(--text-faint,#6272a4);stroke-width:1.25;stroke-linecap:round;stroke-linejoin:round}
.ap-layer{fill:none;stroke:var(--border-strong,#44475a);stroke-width:1;stroke-dasharray:5 4}
.ap-layer-t{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:11px;font-weight:600;fill:var(--text-muted,#a6accd)}
.ap-t{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:11.5px;font-weight:500;fill:var(--text,#f8f8f2);text-anchor:middle;dominant-baseline:central}
.ap-t.ap-b{font-weight:700}
.ap-s{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:10px;fill:var(--text-muted,#a6accd);text-anchor:middle;dominant-baseline:central}
.ap-l{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:10px;fill:var(--text-muted,#a6accd);dominant-baseline:central}
.ap-ico{fill:var(--surface,#2e303e);stroke:var(--text-muted,#a6accd);stroke-width:1.1;stroke-linejoin:round}
.ap-ico-l{fill:none;stroke:var(--text-muted,#a6accd);stroke-width:1.1;stroke-linecap:round}
.ap-gn{fill:var(--surface,#2e303e);stroke:var(--accent,#bd93f9);stroke-width:1.1}
.ap-ge{fill:none;stroke:var(--accent,#bd93f9);stroke-width:1}
</style>
<defs><marker id="ap-ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="9" markerHeight="9" markerUnits="userSpaceOnUse" orient="auto-start-reverse"><path class="ont-mk" d="M1,1 L9,5 L1,9"/></marker></defs>
<rect class="ap-layer" x="10" y="10" width="780" height="118" rx="10"/>
<text class="ap-layer-t" x="22" y="30">Layer 1 · Knowledge graph construction</text>
<rect class="ap-layer" x="10" y="192" width="780" height="112" rx="10"/>
<text class="ap-layer-t" x="22" y="212">Layer 2 · Finding enrichment</text>
<rect class="ap-layer" x="10" y="316" width="780" height="152" rx="10"/>
<text class="ap-layer-t" x="22" y="336">Layer 3 · Attack graph construction</text>
<path class="ap-ico-l" d="M36,64 L50,78 M58,66 V78 M80,64 L66,78"/>
<rect class="ap-ico" x="28" y="52" width="16" height="12" rx="1.5"/>
<rect class="ap-ico" x="52" y="50" width="12" height="16" rx="1.5"/>
<path class="ap-ico-l" d="M52,55.5 H64 M52,60.5 H64"/>
<rect class="ap-ico" x="72" y="52" width="16" height="12" rx="1.5"/>
<rect class="ap-ico" x="42" y="78" width="32" height="8" rx="1.5"/>
<text class="ap-s" x="58" y="98">Assessed</text>
<text class="ap-s" x="58" y="110">environment</text>
<rect class="ont-box" x="176" y="38" width="104" height="56" rx="6"/>
<rect class="ont-box" x="173" y="41" width="104" height="56" rx="6"/>
<rect class="ont-box" x="170" y="44" width="104" height="56" rx="6"/>
<text class="ap-t" x="222" y="58">Security</text>
<text class="ap-t" x="222" y="72">assessment</text>
<text class="ap-t" x="222" y="86">tools</text>
<rect class="ont-box" x="340" y="38" width="110" height="56" rx="6"/>
<rect class="ont-box" x="337" y="41" width="110" height="56" rx="6"/>
<rect class="ont-box" x="334" y="44" width="110" height="56" rx="6"/>
<text class="ap-t" x="389" y="65">Tool outputs</text>
<text class="ap-s" x="389" y="79">XML, JSON, text</text>
<rect class="ont-box" x="528" y="38" width="92" height="56" rx="6"/>
<rect class="ont-box" x="525" y="41" width="92" height="56" rx="6"/>
<rect class="ont-box" x="522" y="44" width="92" height="56" rx="6"/>
<text class="ap-t" x="568" y="72">Adapters</text>
<rect class="ont-box" x="684" y="38" width="100" height="56" rx="6"/>
<rect class="ont-box" x="681" y="41" width="100" height="56" rx="6"/>
<rect class="ont-box" x="678" y="44" width="100" height="56" rx="6"/>
<text class="ap-t" x="728" y="58">Facts</text>
<text class="ap-s" x="728" y="72">constrained by</text>
<text class="ap-s" x="728" y="86">the ontology</text>
<path class="ont-line" d="M96,72.0 H168" marker-end="url(#ap-ah)"/>
<text class="ap-l" x="132" y="63.0" text-anchor="middle">scanned by</text>
<path class="ont-line" d="M282,72.0 H332" marker-end="url(#ap-ah)"/>
<text class="ap-l" x="307" y="63.0" text-anchor="middle">produce</text>
<path class="ont-line" d="M452,72.0 H520" marker-end="url(#ap-ah)"/>
<text class="ap-l" x="486" y="63.0" text-anchor="middle">consumed by</text>
<path class="ont-line" d="M622,72.0 H676" marker-end="url(#ap-ah)"/>
<text class="ap-l" x="649" y="63.0" text-anchor="middle">generate</text>
<rect class="ont-box ap-key" x="10" y="140" width="780" height="40" rx="8"/>
<text class="ap-t ap-b" x="388" y="160">Knowledge graph</text>
<path class="ap-ge" d="M451.0,159.0 L459.0,153.0"/>
<path class="ap-ge" d="M451.0,159.0 L462.0,167.0"/>
<path class="ap-ge" d="M459.0,153.0 L471.0,156.0"/>
<path class="ap-ge" d="M462.0,167.0 L473.0,165.0"/>
<path class="ap-ge" d="M471.0,156.0 L473.0,165.0"/>
<path class="ap-ge" d="M459.0,153.0 L462.0,167.0"/>
<circle class="ap-gn" cx="451.0" cy="159.0" r="2.6"/>
<circle class="ap-gn" cx="459.0" cy="153.0" r="2.6"/>
<circle class="ap-gn" cx="462.0" cy="167.0" r="2.6"/>
<circle class="ap-gn" cx="471.0" cy="156.0" r="2.6"/>
<circle class="ap-gn" cx="473.0" cy="165.0" r="2.6"/>
<path class="ont-line" d="M728,100 V138" marker-end="url(#ap-ah)"/>
<rect class="ont-box" x="166" y="226" width="124" height="52" rx="6"/>
<rect class="ont-box" x="163" y="229" width="124" height="52" rx="6"/>
<rect class="ont-box" x="160" y="232" width="124" height="52" rx="6"/>
<text class="ap-t" x="222" y="258">Findings</text>
<rect class="ont-box ap-llm" x="344" y="226" width="124" height="52" rx="6"/>
<rect class="ont-box ap-llm" x="341" y="229" width="124" height="52" rx="6"/>
<rect class="ont-box ap-llm" x="338" y="232" width="124" height="52" rx="6"/>
<text class="ap-t ap-b" x="400" y="258">LLM enrichment</text>
<rect class="ont-box" x="522" y="226" width="140" height="52" rx="6"/>
<rect class="ont-box" x="519" y="229" width="140" height="52" rx="6"/>
<rect class="ont-box" x="516" y="232" width="140" height="52" rx="6"/>
<text class="ap-t" x="586" y="244">Findings with</text>
<text class="ap-t" x="586" y="258">preconditions and</text>
<text class="ap-t" x="586" y="272">postconditions</text>
<path class="ont-line" d="M222,180 V224" marker-end="url(#ap-ah)"/>
<text class="ap-l" x="229" y="204" text-anchor="start">provides</text>
<path class="ont-line" d="M400,182 V224" marker-start="url(#ap-ah)" marker-end="url(#ap-ah)"/>
<text class="ap-l" x="407" y="204" text-anchor="start">queried by</text>
<path class="ont-line" d="M292,258.0 H336" marker-end="url(#ap-ah)"/>
<path class="ont-line" d="M470,258.0 H514" marker-end="url(#ap-ah)"/>
<rect class="ont-box" x="160" y="352" width="124" height="46" rx="6"/>
<text class="ap-t" x="222" y="375">Initial state</text>
<rect class="ont-box" x="338" y="352" width="124" height="46" rx="6"/>
<text class="ap-t" x="400" y="375">Chaining engine</text>
<rect class="ont-box ap-key" x="516" y="352" width="140" height="46" rx="6"/>
<text class="ap-t ap-b" x="586" y="375">Attack graph</text>
<rect class="ont-box" x="166" y="404" width="124" height="46" rx="6"/>
<rect class="ont-box" x="163" y="407" width="124" height="46" rx="6"/>
<rect class="ont-box" x="160" y="410" width="124" height="46" rx="6"/>
<text class="ap-t" x="222" y="426">Predefined rules</text>
<text class="ap-t" x="222" y="440">and impact rules</text>
<path class="ap-ge" d="M52.1,370.1 L59.3,364.7"/>
<path class="ap-ge" d="M52.1,370.1 L62.0,377.3"/>
<path class="ap-ge" d="M59.3,364.7 L70.1,367.4"/>
<path class="ap-ge" d="M62.0,377.3 L71.9,375.5"/>
<path class="ap-ge" d="M70.1,367.4 L71.9,375.5"/>
<path class="ap-ge" d="M59.3,364.7 L62.0,377.3"/>
<circle class="ap-gn" cx="52.1" cy="370.1" r="2.3"/>
<circle class="ap-gn" cx="59.3" cy="364.7" r="2.3"/>
<circle class="ap-gn" cx="62.0" cy="377.3" r="2.3"/>
<circle class="ap-gn" cx="70.1" cy="367.4" r="2.3"/>
<circle class="ap-gn" cx="71.9" cy="375.5" r="2.3"/>
<text class="ap-s" x="62" y="391.0">knowledge graph</text>
<path class="ont-line" d="M104,375.0 H158" marker-end="url(#ap-ah)"/>
<text class="ap-l" x="131" y="366.0" text-anchor="middle">provides</text>
<path class="ont-line" d="M284,375.0 H336" marker-end="url(#ap-ah)"/>
<path class="ont-line" d="M462,375.0 H514" marker-end="url(#ap-ah)"/>
<path class="ont-line" d="M290,433.0 H400 V400" marker-end="url(#ap-ah)"/>
<path class="ont-line" d="M586,284 V310 H400 V350" marker-end="url(#ap-ah)"/>
</svg>
<figcaption>fig.01 — The approach</figcaption>
</figure>

## Ontology

Every security assessment tool describes what it sees in its own format and terminology. Before we can connect individual findings, we need a unified representation of the assessed environment.
Consider the following output from Nmap, Nuclei and osquery, three security assessment tools examining the same web server.

```xml {title="Nmap"}
<host>
  <status state="up" reason="syn-ack"/>
  <address addr="203.0.113.10" addrtype="ipv4"/>
  <ports>
    <port protocol="tcp" portid="3000">
      <state state="open" reason="syn-ack"/>
      <service name="http" method="probed" conf="10"/>
    </port>
  </ports>
</host>
```

```json {title="Nuclei"}
{
  "template": "http/default-logins/grafana/grafana-default-login.yaml",
  "template-id": "grafana-default-login",
  "info": {
    "name": "Grafana Default Login",
    "severity": "high",
    "tags": ["grafana", "default-login"]
  },
  "type": "http",
  "host": "203.0.113.10:3000",
  "port": "3000",
  "scheme": "http",
  "url": "http://203.0.113.10:3000",
  "matched-at": "http://203.0.113.10:3000/login",
  "meta": { "username": "admin", "password": "admin" },
  "ip": "203.0.113.10",
  "matcher-status": true
}
```

```sql {title="osquery"}
osquery> SELECT address, interface FROM interface_addresses
         WHERE interface = 'eth0';
[{"address":"203.0.113.10","interface":"eth0"}]

osquery> SELECT shell, uid, username FROM users;
[{"shell":"/bin/bash","uid":"0","username":"root"},
 ...
 {"shell":"/bin/false","uid":"112","username":"grafana"}]

osquery> SELECT l.address, l.port, p.euid, p.name FROM listening_ports l
         JOIN processes p USING (pid) WHERE l.port = 3000;
[{"address":"0.0.0.0","euid":"112","name":"grafana","port":"3000"}]
```

Reading these together, we can see that Nmap discovered an externally reachable service on port 3000, Nuclei identified valid credentials for the Grafana application, and osquery revealed that the process serving this application runs under the operating system account `grafana`.

As security engineers, we can see how these outputs relate or connect together because we know what each tool tells us. But how do we make this knowledge explicit so that a machine can use it?

For each security assessment tool, we use an adapter that acts as a wrapper around the tool and parses its native output.

However, parsing and converting these outputs into a common data format is only part of the solution. A conventional data schema can describe how information is structured, but we also need to explicitly define what this information means and how it relates to what other tools report. Otherwise, this meaning stays hidden in the code that processes each tool's output.

This is where an **ontology** comes in. An ontology is an explicit, formal specification of a shared conceptualization. In our case, it provides a common cybersecurity vocabulary that defines concepts such as hosts, services, software, accounts, credentials and findings, together with the relationships between them.

Rather than defining everything from scratch, we reuse concepts from existing cybersecurity ontologies, particularly **MITRE D3FEND** <a href="#ref-5">[5]</a> and the **Unified Cyber Ontology (UCO)** <a href="#ref-6">[6]</a>, extending them where necessary to meet the requirements of our approach.

Figure 2 shows the part of our ontology that this example needs.

<figure>
<svg class="ont-fig" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 456" width="100%" role="img" aria-labelledby="ont-title">
<title id="ont-title">Subset of the ontology used in the example</title>
<style>
.ont-box{fill:var(--surface,#2e303e);stroke:var(--border-strong,#44475a);stroke-width:1}
.ont-box.ont-os{stroke:var(--accent,#bd93f9);stroke-width:1.5}
.ont-box.ont-app{stroke:var(--pink,#ff79c6);stroke-width:1.5}
.ont-cls{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:14px;font-weight:500;fill:var(--text,#f8f8f2);text-anchor:middle;dominant-baseline:central}
.ont-line{fill:none;stroke:var(--text-faint,#6272a4);stroke-width:1.25}
.ont-label{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:12.5px;fill:var(--text-muted,#a6accd);paint-order:stroke;stroke:var(--bg,#282a36);stroke-width:6px;stroke-linejoin:round}
.ont-mk{fill:none;stroke:var(--text-faint,#6272a4);stroke-width:1.25;stroke-linecap:round;stroke-linejoin:round}
.ont-tri{fill:var(--bg,#282a36);stroke:var(--text-faint,#6272a4);stroke-width:1.25;stroke-linejoin:round}
</style>
<defs>
<marker id="ont-ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="10" markerHeight="10" markerUnits="userSpaceOnUse" orient="auto"><path class="ont-mk" d="M1,1 L9,5 L1,9"/></marker>
<marker id="ont-tri-m" viewBox="0 0 14 14" refX="13" refY="7" markerWidth="14" markerHeight="14" markerUnits="userSpaceOnUse" orient="auto"><path class="ont-tri" d="M1,1 L13,7 L1,13 Z"/></marker>
</defs>
<path class="ont-line" d="M475,150 H583" marker-end="url(#ont-ah)"/>
<text class="ont-label" x="529" y="140" text-anchor="middle">exposes</text>
<path class="ont-line" d="M680,130 V62" marker-end="url(#ont-ah)"/>
<text class="ont-label" x="690" y="100">reachableFrom</text>
<path class="ont-line" d="M680,170 V288" marker-end="url(#ont-ah)"/>
<text class="ont-label" x="690" y="233">runsSoftware</text>
<path class="ont-line" d="M400,170 V288" marker-end="url(#ont-ah)"/>
<text class="ont-label" x="410" y="233">runsProcess</text>
<path class="ont-line" d="M475,310 H603" marker-end="url(#ont-ah)"/>
<text class="ont-label" x="540" y="300" text-anchor="middle">executesImage</text>
<path class="ont-line" d="M200,40 L598,129" marker-end="url(#ont-ah)"/>
<text class="ont-label" x="392" y="72" text-anchor="middle">boundTo</text>
<path class="ont-line" d="M120,60 V208" marker-end="url(#ont-ah)"/>
<text class="ont-label" x="130" y="137">authenticatesAs</text>
<path class="ont-line" d="M325,164 L202,221" marker-end="url(#ont-ah)"/>
<text class="ont-label" x="262" y="181" text-anchor="middle">hasAccount</text>
<path class="ont-line" d="M325,306 L202,241" marker-end="url(#ont-ah)"/>
<text class="ont-label" x="250" y="296" text-anchor="middle">runsAs</text>
<path class="ont-line" d="M85,400 V362 H280 V400"/>
<path class="ont-line" d="M120,362 V252" marker-end="url(#ont-tri-m)"/>
<text class="ont-label" x="130" y="330">subClassOf</text>
<path class="ont-line" d="M380,420 H680 V332" marker-end="url(#ont-ah)"/>
<text class="ont-label" x="530" y="410" text-anchor="middle">belongsToApplication</text>
<rect class="ont-box" x="40" y="20" width="160" height="40" rx="8"/><text class="ont-cls" x="120" y="40">Credential</text>
<rect class="ont-box" x="585" y="20" width="190" height="40" rx="8"/><text class="ont-cls" x="680" y="40">PublicInternet</text>
<rect class="ont-box" x="325" y="130" width="150" height="40" rx="8"/><text class="ont-cls" x="400" y="150">Host</text>
<rect class="ont-box" x="585" y="130" width="190" height="40" rx="8"/><text class="ont-cls" x="680" y="150">NetworkService</text>
<rect class="ont-box" x="40" y="210" width="160" height="40" rx="8"/><text class="ont-cls" x="120" y="230">Account</text>
<rect class="ont-box" x="325" y="290" width="150" height="40" rx="8"/><text class="ont-cls" x="400" y="310">Process</text>
<rect class="ont-box" x="605" y="290" width="150" height="40" rx="8"/><text class="ont-cls" x="680" y="310">Software</text>
<rect class="ont-box ont-os" x="10" y="400" width="150" height="40" rx="8"/><text class="ont-cls" x="85" y="420">UNIXAccount</text>
<rect class="ont-box ont-app" x="180" y="400" width="200" height="40" rx="8"/><text class="ont-cls" x="280" y="420">ApplicationAccount</text>
</svg>
<figcaption>fig.02 — Ontology subset</figcaption>
</figure>

With these concepts and relationships explicitly defined, each adapter maps its tool's output onto the same vocabulary. This allows information reported by different tools to be represented and connected consistently.

Another advantage of this approach is tool independence. Integrating a new assessment tool only requires an adapter that maps its output onto the existing vocabulary, while the knowledge graph and the later layers stay unchanged.

If you want to go deeper into ontologies and knowledge graphs, I recommend [Going Meta](https://neo4j.com/video/going-meta-a-series-on-graphs-semantics-and-knowledge/), the Neo4j series with Jesús Barrasa.

## Knowledge Graph

Now that we have defined our vocabulary, we can build the knowledge graph from the data reported by the assessment tools. We use an Object Graph Mapper (OGM), which represents the ontology's concepts as Python objects and enforces the relationships defined by the ontology when writing data to the graph. These instances are stored in Neo4j, a graph database that we can query with the Cypher query language.

Returning to our Grafana example, here is what the resulting knowledge graph looks like.

<figure>
<svg class="ont-fig" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 462" width="100%" role="img" aria-labelledby="kg-title">
<title id="kg-title">Knowledge graph of the Grafana example</title>
<style>
.ont-box{fill:var(--surface,#2e303e);stroke:var(--border-strong,#44475a);stroke-width:1}
.ont-box.ont-os{stroke:var(--accent,#bd93f9);stroke-width:1.5}
.ont-box.ont-app{stroke:var(--pink,#ff79c6);stroke-width:1.5}
.ont-cls{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:14px;font-weight:500;fill:var(--text,#f8f8f2);text-anchor:middle;dominant-baseline:central}
.ont-sub{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:11px;fill:var(--text-faint,#6272a4);text-anchor:middle;dominant-baseline:central}
.ont-line{fill:none;stroke:var(--text-faint,#6272a4);stroke-width:1.25}
.ont-label{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:12.5px;fill:var(--text-muted,#a6accd);paint-order:stroke;stroke:var(--bg,#282a36);stroke-width:6px;stroke-linejoin:round}
.ont-mk{fill:none;stroke:var(--text-faint,#6272a4);stroke-width:1.25;stroke-linecap:round;stroke-linejoin:round}
</style>
<defs>
<marker id="kg-ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="10" markerHeight="10" markerUnits="userSpaceOnUse" orient="auto"><path class="ont-mk" d="M1,1 L9,5 L1,9"/></marker>
</defs>
<path class="ont-line" d="M475,150 H583" marker-end="url(#kg-ah)"/>
<text class="ont-label" x="529" y="140" text-anchor="middle">exposes</text>
<path class="ont-line" d="M680,124 V68" marker-end="url(#kg-ah)"/>
<text class="ont-label" x="690" y="99">reachableFrom</text>
<path class="ont-line" d="M680,176 V282" marker-end="url(#kg-ah)"/>
<text class="ont-label" x="690" y="232">runsSoftware</text>
<path class="ont-line" d="M400,176 V282" marker-end="url(#kg-ah)"/>
<text class="ont-label" x="410" y="232">runsProcess</text>
<path class="ont-line" d="M475,310 H603" marker-end="url(#kg-ah)"/>
<text class="ont-label" x="540" y="300" text-anchor="middle">executesImage</text>
<path class="ont-line" d="M200,40 L598,123" marker-end="url(#kg-ah)"/>
<text class="ont-label" x="392" y="68" text-anchor="middle">boundTo</text>
<path class="ont-line" d="M325,162 L207,217" marker-end="url(#kg-ah)"/>
<text class="ont-label" x="262" y="176" text-anchor="middle">hasAccount</text>
<path class="ont-line" d="M325,306 L207,244" marker-end="url(#kg-ah)"/>
<text class="ont-label" x="252" y="298" text-anchor="middle">runsAs</text>
<path class="ont-line" d="M40,40 H20 V420 H178" marker-end="url(#kg-ah)"/>
<text class="ont-label" x="30" y="330">authenticatesAs</text>
<path class="ont-line" d="M380,420 H680 V338" marker-end="url(#kg-ah)"/>
<text class="ont-label" x="530" y="410" text-anchor="middle">belongsToApplication</text>
<rect class="ont-box" x="40" y="14" width="160" height="52" rx="8"/><text class="ont-sub" x="120" y="31">Credential</text><text class="ont-cls" x="120" y="49">admin:admin</text>
<rect class="ont-box" x="585" y="14" width="190" height="52" rx="8"/><text class="ont-cls" x="680" y="40">PublicInternet</text>
<rect class="ont-box" x="325" y="124" width="150" height="52" rx="8"/><text class="ont-sub" x="400" y="141">Host</text><text class="ont-cls" x="400" y="159">203.0.113.10</text>
<rect class="ont-box" x="585" y="124" width="190" height="52" rx="8"/><text class="ont-sub" x="680" y="141">NetworkService</text><text class="ont-cls" x="680" y="159">http :3000</text>
<rect class="ont-box ont-os" x="35" y="204" width="172" height="52" rx="8"/><text class="ont-sub" x="121" y="221">UNIXAccount</text><text class="ont-cls" x="121" y="239">grafana (uid 112)</text>
<rect class="ont-box" x="325" y="284" width="150" height="52" rx="8"/><text class="ont-sub" x="400" y="301">Process</text><text class="ont-cls" x="400" y="319">grafana</text>
<rect class="ont-box" x="605" y="284" width="150" height="52" rx="8"/><text class="ont-sub" x="680" y="301">Software</text><text class="ont-cls" x="680" y="319">Grafana</text>
<rect class="ont-box ont-app" x="180" y="394" width="200" height="52" rx="8"/><text class="ont-sub" x="280" y="411">ApplicationAccount</text><text class="ont-cls" x="280" y="429">admin</text>
</svg>
<figcaption>fig.03 — Knowledge graph of the example</figcaption>
</figure>

Notice how the previously isolated data is now connected through relationships with explicitly defined meanings. We can distinguish the Grafana application account from the operating system account, associate the credentials with the correct application account, and identify the software and process behind the exposed network service.

More importantly, we can now query data that was previously scattered across multiple reports. For example, which application accounts have valid credentials for externally reachable services, and under which operating system accounts do the corresponding processes run?

```cypher
MATCH (:PublicInternet)<-[:reachableFrom]-(svc:NetworkService)-[:runsSoftware]->(sw:Software),
      (sw)<-[:executesImage]-(:Process)-[:runsAs]->(os:UNIXAccount),
      (app:ApplicationAccount)<-[:authenticatesAs]-(:Credential)-[:boundTo]->(svc)
RETURN svc.listensOnPort AS port, app.name AS app_account, os.name AS runs_as
```

| port | app_account | runs_as |
| ---- | ----------- | ------- |
| 3000 | admin       | grafana |

With a single query, we can retrieve information reported independently by Nmap, Nuclei and osquery. But what if an LLM could access this knowledge simply by asking questions in natural language? This is where **Text2Cypher** <a href="#ref-7">[7]</a> comes in, translating natural-language questions into Cypher queries.

The knowledge graph tells us what exists in the environment, but not what each finding allows an attacker to do. This brings us to **finding enrichment**.

## Finding Enrichment

Let's return to the Grafana default login reported by Nuclei. We know that the application is running on port 3000, that the credentials `admin:admin` are valid, and that Nuclei rates this finding as high severity. But what does this finding actually allow an attacker to achieve?

As security engineers, we make this connection almost intuitively. If an attacker can reach the Grafana service and possesses valid credentials, they can gain access to the Grafana administrator account.

This reasoning consists of two parts.

- **Preconditions** are what must be true before an attack step can occur.
- **Postconditions** are the capabilities the attacker gains as a result.

Notice that both parts depend on the environment. Whether the service can be reached, and which account the credentials authenticate as, are facts about this specific environment, and the knowledge graph already provides them to us because the data is now connected.

The purpose of finding enrichment is to make this implicit reasoning explicit by transforming individual assessment findings into attack rules that can be used to construct multi-step attack paths.

For a single finding, a security engineer can manually define its preconditions and postconditions. However, doing this for thousands of findings is not practical.

The difficulty is that findings are written in natural language. A scanner describes a weakness in a title and a few sentences, and no fixed mapping can cover everything these descriptions express. We therefore use an LLM to derive preconditions and postconditions by interpreting the reported weakness within the context of the assessed environment, which our knowledge graph provides.

But without a shared vocabulary, an LLM describes every finding in its own words. One rule might state that the attacker "gains admin access", while another requires "administrator privileges". To a human reader these mean the same, but a program that connects rules cannot know that, and the two findings would never chain.

We therefore limit what a rule can express to four dimensions that describe what an attacker holds. These are reachability, privilege, credential access and file access. Figure 4 shows them together with the ontology concepts that represent them.

<figure>
<svg class="ont-fig" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 446" width="100%" role="img" aria-labelledby="as-title">
<title id="as-title">The four dimensions of the attacker state</title>
<style>
.ont-box{fill:var(--surface,#2e303e);stroke:var(--border-strong,#44475a);stroke-width:1}
.ont-line{fill:none;stroke:var(--text-faint,#6272a4);stroke-width:1.25}
.as-cls{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:12px;font-weight:500;fill:var(--text,#f8f8f2);text-anchor:middle;dominant-baseline:central}
.as-head{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:15px;font-weight:600;fill:var(--text,#f8f8f2)}
.as-q{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:12px;fill:var(--text-muted,#a6accd)}
.as-rel{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:12px;fill:var(--text-muted,#a6accd)}
.as-core{fill:var(--surface,#2e303e);stroke:var(--orange,#ffb86c);stroke-width:1.5}
.as-core-t{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:13px;font-weight:600;fill:var(--text,#f8f8f2);text-anchor:middle;dominant-baseline:central}
.as-icon{fill:none;stroke:var(--text,#f8f8f2);stroke-width:1.25;stroke-linecap:round;stroke-linejoin:round}
.as-icon .as-fill{fill:var(--surface,#2e303e)}
.as-icon .as-dot{fill:var(--text,#f8f8f2);stroke:none}
</style>
<path class="ont-line" d="M344.5,200.2 L288,177"/>
<path class="ont-line" d="M455.5,200.2 L512,177"/>
<path class="ont-line" d="M344.5,245.8 L288,269"/>
<path class="ont-line" d="M455.5,245.8 L512,269"/>
<circle class="as-core" cx="400" cy="223" r="56"/>
<g class="as-icon" transform="translate(380.8,178) scale(1.6)"><path d="M3.6,14 C3.6,12 5.2,11.2 7.2,10.6 V8.4 C7.2,5 9.3,2.8 12,2.8 C14.7,2.8 16.8,5 16.8,8.4 V10.6 C18.8,11.2 20.4,12 20.4,14"/><path d="M9.3,9.3 C9.3,7.5 10.4,6.4 12,6.4 C13.6,6.4 14.7,7.5 14.7,9.3 C14.7,10.9 13.6,11.9 12,11.9 C10.4,11.9 9.3,10.9 9.3,9.3 Z"/><rect class="as-fill" x="4.6" y="13.6" width="14.8" height="7.2" rx="1.2"/><circle class="as-dot" cx="12" cy="17.2" r="1.15"/></g>
<text class="as-core-t" x="400" y="231">Attacker</text>
<text class="as-core-t" x="400" y="247">state</text>
<text class="as-head" x="20" y="30">Reachability</text>
<text class="as-q" x="20" y="54">Can the attacker reach a service, and from where?</text>
<rect class="ont-box" x="20" y="70" width="120" height="28" rx="6"/><text class="as-cls" x="80" y="84">NetworkService</text>
<rect class="ont-box" x="20" y="128" width="120" height="28" rx="6"/><text class="as-cls" x="80" y="142">PublicInternet</text>
<rect class="ont-box" x="146" y="128" width="52" height="28" rx="6"/><text class="as-cls" x="172" y="142">Host</text>
<rect class="ont-box" x="204" y="128" width="120" height="28" rx="6"/><text class="as-cls" x="264" y="142">NetworkSegment</text>
<text class="as-rel" x="20" y="118">↓ reachableFrom</text>
<text class="as-head" x="420" y="30">Privilege</text>
<text class="as-q" x="420" y="54">Which account does the attacker control?</text>
<rect class="ont-box" x="420" y="70" width="94" height="28" rx="6"/><text class="as-cls" x="467" y="84">UNIXAccount</text>
<rect class="ont-box" x="520" y="70" width="115" height="28" rx="6"/><text class="as-cls" x="577.5" y="84">WindowsAccount</text>
<rect class="ont-box" x="641" y="70" width="144" height="28" rx="6"/><text class="as-cls" x="713" y="84">ApplicationAccount</text>
<rect class="ont-box" x="420" y="128" width="52" height="28" rx="6"/><text class="as-cls" x="446" y="142">Host</text>
<text class="as-rel" x="420" y="118">↑ hasAccount</text>
<text class="as-head" x="20" y="306">Credential access</text>
<text class="as-q" x="20" y="330">Which valid secret does the attacker hold?</text>
<rect class="ont-box" x="20" y="346" width="90" height="28" rx="6"/><text class="as-cls" x="65" y="360">Credential</text>
<rect class="ont-box" x="20" y="404" width="70" height="28" rx="6"/><text class="as-cls" x="55" y="418">Account</text>
<text class="as-rel" x="20" y="394">↓ authenticatesAs</text>
<text class="as-head" x="420" y="306">File access</text>
<text class="as-q" x="420" y="330">Which data can the attacker read or write?</text>
<rect class="ont-box" x="420" y="346" width="90" height="28" rx="6"/><text class="as-cls" x="465" y="360">FileObject</text>
<rect class="ont-box" x="516" y="346" width="84" height="28" rx="6"/><text class="as-cls" x="558" y="360">FileShare</text>
<rect class="ont-box" x="420" y="404" width="70" height="28" rx="6"/><text class="as-cls" x="455" y="418">Account</text>
<text class="as-rel" x="420" y="394">↓ readableBy / writableBy</text>
</svg>
<figcaption>fig.04 — Attacker state</figcaption>
</figure>

Each dimension refers to entities that exist in the knowledge graph. This way, what one finding grants is written in the same terms as what another finding requires. One finding's output is the next one's input.

Why these four? The goal is not to model the entire system, but to capture the attacker capabilities that matter for chaining findings and deriving impacts. Each dimension is something the attacker gains in one step and can use in the next.

Consider a remote code execution vulnerability in a web application. The public vulnerability record states that it is exploitable over the network without an account and that it leads to code execution. But as which account does this code run, and on which host? The record cannot tell us, because the answer depends on the account under which the service runs in our environment. The same vulnerability may therefore grant a different account in a different environment.

This is where the context of the environment comes in. The knowledge graph records that the service runs as `www-data`, and the LLM combines this with the public record into the following rule.

```python
Rule.from_finding(
    finding,
    pre=[_reach(NetworkService(service_name="web_app"))],
    post=[UNIXAccount(name="www-data")],
)
```

The rule is written with the concepts of the ontology, in this case `NetworkService` and `UNIXAccount`. The helper `_reach` requires that the service is reachable, either from the public Internet or from a host on which the attacker already holds an account. For simplicity, we omit the identifiers here, but in the actual rule every object refers to an existing entity in the knowledge graph.

But can we trust a rule written by an LLM? A model can hallucinate, for example by naming an account that does not exist in our environment. We therefore treat every rule as a proposal and accept it only after it has been checked against the environment.

For this reason, the LLM does not work alone. It runs inside a harness that gives it tools to look things up and checks what it produces. Figure 5 shows this layer.

<figure>
<svg class="ont-fig" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 412" width="100%" role="img" aria-labelledby="loop-title">
<title id="loop-title">Overview of the finding enrichment layer</title>
<style>
.ont-box{fill:var(--surface,#2e303e);stroke:var(--border-strong,#44475a);stroke-width:1}
.ont-box.lp-llm{stroke:var(--orange,#ffb86c);stroke-width:1.5}
.ont-box.lp-ok{stroke:var(--green,#50fa7b);stroke-width:1.5}
.ont-line{fill:none;stroke:var(--text-faint,#6272a4);stroke-width:1.25}
.ont-mk{fill:none;stroke:var(--text-faint,#6272a4);stroke-width:1.25;stroke-linecap:round;stroke-linejoin:round}
.lp-frame{fill:none;stroke:var(--border-strong,#44475a);stroke-width:1;stroke-dasharray:5 4}
.lp-group{fill:none;stroke:var(--border-strong,#44475a);stroke-width:1}
.lp-cls{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:13px;font-weight:500;fill:var(--text,#f8f8f2);text-anchor:middle;dominant-baseline:central}
.lp-tool{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:12px;font-weight:500;fill:var(--text,#f8f8f2);text-anchor:middle;dominant-baseline:central}
.lp-title{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:12px;fill:var(--text-muted,#a6accd)}
.lp-label{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:12px;fill:var(--text-muted,#a6accd);dominant-baseline:central;paint-order:stroke;stroke:var(--bg,#282a36);stroke-width:6px;stroke-linejoin:round}
</style>
<defs>
<marker id="loop-ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="10" markerHeight="10" markerUnits="userSpaceOnUse" orient="auto"><path class="ont-mk" d="M1,1 L9,5 L1,9"/></marker>
</defs>
<rect class="lp-frame" x="300" y="20" width="490" height="245" rx="10"/>
<text class="lp-title" x="314" y="40">Enrichment loop</text>
<path class="ont-line" d="M125,80 H163" marker-end="url(#loop-ah)"/>
<path class="ont-line" d="M265,80 H333" marker-end="url(#loop-ah)"/>
<path class="ont-line" d="M215,105 V140" marker-end="url(#loop-ah)"/>
<text class="lp-label" x="215" y="154" text-anchor="middle">rejected</text>
<path class="ont-line" d="M385,105 V148" marker-end="url(#loop-ah)"/>
<text class="lp-label" x="376" y="128" text-anchor="end">tool call</text>
<path class="ont-line" d="M435,150 V107" marker-end="url(#loop-ah)"/>
<text class="lp-label" x="444" y="128">result or rejection</text>
<path class="ont-line" d="M716,234 V308" marker-end="url(#loop-ah)"/>
<text class="lp-label" x="726" y="288">accepted</text>
<path class="ont-line" d="M636,335 H582" marker-end="url(#loop-ah)"/>
<text class="lp-label" x="609" y="320" text-anchor="middle">passed</text>
<path class="ont-line" d="M716,360 V392 H283 V96 H333" marker-end="url(#loop-ah)"/>
<text class="lp-label" x="500" y="378" text-anchor="middle">flagged, revise once</text>
<rect class="ont-box" x="12" y="47" width="105" height="50" rx="8"/>
<rect class="ont-box" x="16" y="51" width="105" height="50" rx="8"/>
<rect class="ont-box" x="20" y="55" width="105" height="50" rx="8"/><text class="lp-cls" x="72.5" y="80">Findings</text>
<rect class="ont-box" x="165" y="55" width="100" height="50" rx="8"/><text class="lp-cls" x="215" y="80">Triage</text>
<rect class="ont-box lp-llm" x="335" y="55" width="150" height="50" rx="8"/><text class="lp-cls" x="410" y="80">LLM</text>
<rect class="lp-group" x="312" y="150" width="466" height="100" rx="8"/>
<text class="lp-title" x="324" y="168">Tools</text>
<rect class="ont-box" x="322" y="178" width="104" height="56" rx="8"/><text class="lp-tool" x="374" y="198">Knowledge</text><text class="lp-tool" x="374" y="214">Graph Query</text>
<rect class="ont-box" x="436" y="178" width="104" height="56" rx="8"/><text class="lp-tool" x="488" y="198">Entity</text><text class="lp-tool" x="488" y="214">Grounding</text>
<rect class="ont-box" x="550" y="178" width="104" height="56" rx="8"/><text class="lp-tool" x="602" y="198">Exploit</text><text class="lp-tool" x="602" y="214">Summary</text>
<rect class="ont-box lp-ok" x="664" y="178" width="104" height="56" rx="8"/><text class="lp-tool" x="716" y="198">Finding</text><text class="lp-tool" x="716" y="214">Validator</text>
<rect class="ont-box" x="636" y="310" width="150" height="50" rx="8"/><text class="lp-cls" x="711" y="335">Semantic review</text>
<rect class="ont-box" x="412" y="302" width="160" height="50" rx="8"/>
<rect class="ont-box" x="416" y="306" width="160" height="50" rx="8"/>
<rect class="ont-box" x="420" y="310" width="160" height="50" rx="8"/><text class="lp-cls" x="500" y="335">Attack rules</text>
</svg>
<figcaption>fig.05 — Finding enrichment layer</figcaption>
</figure>

The model has four tools.

- **Knowledge Graph Query** answers questions about the environment in natural language.
- **Entity Grounding** returns an entity as it exists in the knowledge graph.
- **Exploit Summary** reads public exploit code and summarizes what the exploit requires and what it achieves. Nothing is executed.
- **Finding Validator** checks that a rule uses only the ontology concepts allowed for the four dimensions and that every entity in it exists in the knowledge graph.

Let's follow the rule from above through these tools. First, the model needs to know under which account the service runs. The Knowledge Graph Query tool is built on Text2Cypher <a href="#ref-7">[7]</a>. It takes a question in natural language, translates it into a Cypher query using the schema of our graph, and runs the query on the knowledge graph. The answer is then written only from the records that the query returns.

```cypher
// Question: Under which account does the service web_app run?

MATCH (s:NetworkService {serviceName: 'web_app'})-[:runsSoftware]->(:Software)
      <-[:executesImage]-(:Process)-[:runsAs]->(a:UNIXAccount)
RETURN a.name

// Answer: The service web_app runs as the account www-data.
```

An answer in text is not enough for a rule, however. The model therefore asks the Entity Grounding tool for the account itself and receives the actual object from the knowledge graph. This object is what goes into the rule, and not a name that the model typed.

Finally, the model submits the rule to the Finding Validator, which looks up every object of the rule in the knowledge graph. If an object does not exist, or the rule uses a concept the ontology does not allow, the validator rejects the rule and returns the reason. The model then revises the rule and submits it again. A finding whose rule is never accepted does not enter the attack graph.

Two more steps in Figure 5 rely on Jev <a href="#ref-8">[8]</a>, a decision model that answers a yes-or-no question with a probability, which we compare against a fixed threshold. Figure 6 shows how it scores two findings from our evaluation.

<figure>
<svg class="ont-fig" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 334" width="100%" role="img" aria-labelledby="jev-title">
<title id="jev-title">How Jev scores two findings</title>
<style>
.jv-title{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:14px;font-weight:600;fill:var(--text,#f8f8f2)}
.jv-sub{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:12px;fill:var(--text-muted,#a6accd)}
.jv-row{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:12px;fill:var(--text-muted,#a6accd);dominant-baseline:central}
.jv-row.jv-key{fill:var(--text,#f8f8f2);font-weight:600}
.jv-val{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:12px;fill:var(--text-muted,#a6accd);dominant-baseline:central;text-anchor:end;font-variant-numeric:tabular-nums}
.jv-val.jv-key{fill:var(--text,#f8f8f2);font-weight:600}
.jv-track{fill:var(--chip,#343746)}
.jv-bar{fill:var(--text-faint,#6b7089)}
.jv-bar.jv-key{fill:var(--accent,#9a6ff0)}
.jv-thr{fill:none;stroke:var(--text-muted,#a6accd);stroke-width:1.5;stroke-dasharray:6 4}
.jv-thr-t{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:11px;fill:var(--text-muted,#a6accd);text-anchor:middle}
.jv-tick{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:11px;fill:var(--text-faint,#6272a4);text-anchor:middle}
.jv-rule{stroke:var(--border-strong,#44475a);stroke-width:1}
.jv-icon{fill:none;stroke:var(--text-muted,#a6accd);stroke-width:1.5;stroke-linecap:round;stroke-linejoin:round}
.jv-out{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:14px;font-weight:600;fill:var(--text,#f8f8f2)}
</style>
<path class="jv-rule" d="M400,14 V322"/>
<text class="jv-title" x="20" y="26">One request hangs the web server</text>
<text class="jv-sub" x="20" y="46">CVE-2023-43622</text>
<text class="jv-row" x="20" y="78">Code execution</text>
<path class="jv-track" d="M190,74 H326 A4,4 0 0 1 326,82 H190 Z"/>
<path class="jv-bar" d="M190,74 H194.4 A4,4 0 0 1 194.4,82 H190 Z"/>
<text class="jv-val" x="380" y="78">0.06</text>
<text class="jv-row" x="20" y="100">Privilege escalation</text>
<path class="jv-track" d="M190,96 H326 A4,4 0 0 1 326,104 H190 Z"/>
<path class="jv-bar" d="M190,96 H200 A4,4 0 0 1 200,104 H190 Z"/>
<text class="jv-val" x="380" y="100">0.10</text>
<text class="jv-row" x="20" y="122">Account takeover</text>
<path class="jv-track" d="M190,118 H326 A4,4 0 0 1 326,126 H190 Z"/>
<path class="jv-bar" d="M190,118 H194.4 A4,4 0 0 1 194.4,126 H190 Z"/>
<text class="jv-val" x="380" y="122">0.06</text>
<text class="jv-row" x="20" y="144">Credential access</text>
<path class="jv-track" d="M190,140 H326 A4,4 0 0 1 326,148 H190 Z"/>
<path class="jv-bar" d="M190,140 H191.6 A4,4 0 0 1 191.6,148 H190 Z"/>
<text class="jv-val" x="380" y="144">0.04</text>
<text class="jv-row" x="20" y="166">Data read</text>
<path class="jv-track" d="M190,162 H326 A4,4 0 0 1 326,170 H190 Z"/>
<path class="jv-bar" d="M190,162 H195.8 A4,4 0 0 1 195.8,170 H190 Z"/>
<text class="jv-val" x="380" y="166">0.07</text>
<text class="jv-row" x="20" y="188">Data write</text>
<path class="jv-track" d="M190,184 H326 A4,4 0 0 1 326,192 H190 Z"/>
<path class="jv-bar" d="M190,184 H195.8 A4,4 0 0 1 195.8,192 H190 Z"/>
<text class="jv-val" x="380" y="188">0.07</text>
<text class="jv-row jv-key" x="20" y="210">Denial of service</text>
<path class="jv-track" d="M190,206 H326 A4,4 0 0 1 326,214 H190 Z"/>
<path class="jv-bar jv-key" d="M190,206 H316.2 A4,4 0 0 1 316.2,214 H190 Z"/>
<text class="jv-val jv-key" x="380" y="210">0.93</text>
<text class="jv-row" x="20" y="246">Security weakness</text>
<path class="jv-track" d="M190,242 H326 A4,4 0 0 1 326,250 H190 Z"/>
<path class="jv-bar" d="M190,242 H312 A4,4 0 0 1 312,250 H190 Z"/>
<text class="jv-val" x="380" y="246">0.90</text>
<path class="jv-rule" d="M20,227 H380"/>
<path class="jv-thr" d="M288,64 V258"/>
<text class="jv-thr-t" x="288" y="58">threshold 0.70</text>
<text class="jv-tick" x="190" y="274">0</text>
<text class="jv-tick" x="330" y="274">1</text>
<circle class="jv-icon" cx="30" cy="301" r="9"/>
<path class="jv-icon" d="M26,301 l3,3 l5,-6"/>
<text class="jv-out" x="48" y="303">Kept as an impact</text>
<text class="jv-sub" x="48" y="322">Denial of service scores above 0.70</text>
<text class="jv-title" x="420" y="26">A header reveals the PHP version</text>
<text class="jv-sub" x="420" y="46">Nikto finding</text>
<text class="jv-row" x="420" y="78">Code execution</text>
<path class="jv-track" d="M590,74 H726 A4,4 0 0 1 726,82 H590 Z"/>
<path class="jv-bar" d="M590,74 H594.4 A4,4 0 0 1 594.4,82 H590 Z"/>
<text class="jv-val" x="780" y="78">0.06</text>
<text class="jv-row" x="420" y="100">Privilege escalation</text>
<path class="jv-track" d="M590,96 H726 A4,4 0 0 1 726,104 H590 Z"/>
<path class="jv-bar" d="M590,96 H593 A4,4 0 0 1 593,104 H590 Z"/>
<text class="jv-val" x="780" y="100">0.05</text>
<text class="jv-row" x="420" y="122">Account takeover</text>
<path class="jv-track" d="M590,118 H726 A4,4 0 0 1 726,126 H590 Z"/>
<path class="jv-bar" d="M590,118 H593 A4,4 0 0 1 593,126 H590 Z"/>
<text class="jv-val" x="780" y="122">0.05</text>
<text class="jv-row" x="420" y="144">Credential access</text>
<path class="jv-track" d="M590,140 H726 A4,4 0 0 1 726,148 H590 Z"/>
<path class="jv-bar" d="M590,140 H591.6 A4,4 0 0 1 591.6,148 H590 Z"/>
<text class="jv-val" x="780" y="144">0.04</text>
<text class="jv-row" x="420" y="166">Data read</text>
<path class="jv-track" d="M590,162 H726 A4,4 0 0 1 726,170 H590 Z"/>
<path class="jv-bar" d="M590,162 H593 A4,4 0 0 1 593,170 H590 Z"/>
<text class="jv-val" x="780" y="166">0.05</text>
<text class="jv-row" x="420" y="188">Data write</text>
<path class="jv-track" d="M590,184 H726 A4,4 0 0 1 726,192 H590 Z"/>
<path class="jv-bar" d="M590,184 H593 A4,4 0 0 1 593,192 H590 Z"/>
<text class="jv-val" x="780" y="188">0.05</text>
<text class="jv-row" x="420" y="210">Denial of service</text>
<path class="jv-track" d="M590,206 H726 A4,4 0 0 1 726,214 H590 Z"/>
<path class="jv-bar" d="M590,206 H591.6 A4,4 0 0 1 591.6,214 H590 Z"/>
<text class="jv-val" x="780" y="210">0.04</text>
<text class="jv-row jv-key" x="420" y="246">Security weakness</text>
<path class="jv-track" d="M590,242 H726 A4,4 0 0 1 726,250 H590 Z"/>
<path class="jv-bar jv-key" d="M590,242 H604.2 A4,4 0 0 1 604.2,250 H590 Z"/>
<text class="jv-val jv-key" x="780" y="246">0.13</text>
<path class="jv-rule" d="M420,227 H780"/>
<path class="jv-thr" d="M611,64 V258"/>
<text class="jv-thr-t" x="611" y="58">threshold 0.15</text>
<text class="jv-tick" x="590" y="274">0</text>
<text class="jv-tick" x="730" y="274">1</text>
<circle class="jv-icon" cx="430" cy="301" r="9"/>
<path class="jv-icon" d="M426.5,297.5 l7,7 M433.5,297.5 l-7,7"/>
<text class="jv-out" x="448" y="303">Rejected</text>
<text class="jv-sub" x="448" y="322">Security weakness scores below 0.15</text>
</svg>
<figcaption>fig.06 — Jev scores for two findings</figcaption>
</figure>

- **Triage** runs before enrichment and asks eight questions per finding. Six of them ask about attacker capabilities such as code execution or credential access, and when all six score 0.15 or below, the finding is not enriched. The other two ask whether its direct effect is a denial of service and whether it is a security weakness at all.
- **Semantic review** runs after enrichment and asks three questions per rule. They cover whether the vulnerable component is in use, whether the attacker can reach it, and whether exploiting it yields exactly what the rule claims. Unless all three score 0.75 or above, the rule goes back to the LLM once for revision.

These thresholds are heuristic design choices and can be adjusted.

The remaining findings are now attack rules in the same vocabulary, and the next step is to connect them.

## Attack Graph Construction

Now we have all the attack rules that the LLM wrote. To connect them, we keep applying every rule whose preconditions hold until nothing new follows. Figure 7 shows this layer and its four inputs.

<figure>
<svg class="ont-fig" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 290" width="100%" role="img" aria-labelledby="agc-title">
<title id="agc-title">Overview of the attack graph construction layer</title>
<style>
.ont-box{fill:var(--surface,#2e303e);stroke:var(--border-strong,#44475a);stroke-width:1}
.ont-line{fill:none;stroke:var(--text-faint,#6272a4);stroke-width:1.25}
.ont-mk{fill:none;stroke:var(--text-faint,#6272a4);stroke-width:1.25;stroke-linecap:round;stroke-linejoin:round}
.ag-head{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:13px;font-weight:600;fill:var(--text,#f8f8f2)}
.ag-rule{stroke:var(--border-strong,#44475a);stroke-width:1}
.ag-in{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:13px;font-weight:500;fill:var(--text,#f8f8f2);dominant-baseline:central}
.ag-sub{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:11px;fill:var(--text-muted,#a6accd);dominant-baseline:central}
.ag-code{font-family:var(--font-mono,"Geist Mono",ui-monospace,Menlo,monospace);font-size:13.5px;fill:var(--text,#f8f8f2);dominant-baseline:central;white-space:pre}
.ag-kw{fill:var(--accent,#bd93f9);font-weight:600}
.ag-node{fill:var(--surface,#2e303e);stroke:var(--text-faint,#6272a4);stroke-width:1.25}
.ag-node.ag-hot{stroke:var(--orange,#ffb86c);stroke-width:1.75}
.ag-hotline{fill:none;stroke:var(--orange,#ffb86c);stroke-width:2}
.ag-hotmk{fill:none;stroke:var(--orange,#ffb86c);stroke-width:1.75;stroke-linecap:round;stroke-linejoin:round}
</style>
<defs>
<marker id="agc-ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="9" markerHeight="9" markerUnits="userSpaceOnUse" orient="auto"><path class="ont-mk" d="M1,1 L9,5 L1,9"/></marker>
<marker id="agc-ah-hot" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="10" markerHeight="10" markerUnits="userSpaceOnUse" orient="auto"><path class="ag-hotmk" d="M1,1 L9,5 L1,9"/></marker>
</defs>
<text class="ag-head" x="20" y="28">Inputs</text>
<path class="ag-rule" d="M20,40 H225"/>
<text class="ag-head" x="270" y="28">Chaining engine</text>
<path class="ag-rule" d="M270,40 H570"/>
<text class="ag-head" x="610" y="28">Attack graph</text>
<path class="ag-rule" d="M610,40 H780"/>
<rect class="ont-box" x="20" y="62" width="205" height="54" rx="8"/>
<text class="ag-in" x="32" y="80">Initial state</text>
<text class="ag-sub" x="32" y="99">attacker on the Internet</text>
<rect class="ont-box" x="20" y="128" width="205" height="40" rx="8"/>
<text class="ag-in" x="32" y="148">Enriched findings</text>
<rect class="ont-box" x="20" y="180" width="205" height="40" rx="8"/>
<text class="ag-in" x="32" y="200">Predefined rules</text>
<rect class="ont-box" x="20" y="232" width="205" height="40" rx="8"/>
<text class="ag-in" x="32" y="252">Impact rules</text>
<path class="ont-line" d="M233,167 H262" marker-end="url(#agc-ah)"/>
<path class="ont-line" d="M578,167 H603" marker-end="url(#agc-ah)"/>
<rect class="ont-box" x="270" y="62" width="300" height="210" rx="8"/>
<text class="ag-code" x="292" y="107">S ← S<tspan baseline-shift="sub" font-size="10">0</tspan></text>
<text class="ag-code" x="292" y="137"><tspan class="ag-kw">repeat</tspan></text>
<text class="ag-code" x="308.2" y="167"><tspan class="ag-kw">for</tspan> rule f: pre(f) ⊆ S</text>
<text class="ag-code" x="324.4" y="197">S ← S ∪ post(f, S)</text>
<text class="ag-code" x="292" y="227"><tspan class="ag-kw">until</tspan> fixpoint</text>
<path class="ont-line" d="M684.4,88.6 L647.6,125.4" marker-end="url(#agc-ah)"/>
<path class="ont-line" d="M705.6,88.6 L742.4,125.4" marker-end="url(#agc-ah)"/>
<path class="ont-line" d="M642.8,147.6 L659.3,180.6" marker-end="url(#agc-ah)"/>
<path class="ont-line" d="M700.8,147.6 L717.3,180.6" marker-end="url(#agc-ah)"/>
<path class="ont-line" d="M747.2,147.6 L730.7,180.6" marker-end="url(#agc-ah)"/>
<path class="ont-line" d="M724.0,207.0 L724.0,234.0" marker-end="url(#agc-ah)"/>
<path class="ont-line" d="M714.6,203.0 L677.5,238.9" marker-end="url(#agc-ah)"/>
<path class="ag-hotline" d="M695.0,93.0 L695.0,121.0" marker-end="url(#agc-ah-hot)"/>
<path class="ag-hotline" d="M689.2,147.6 L672.7,180.6" marker-end="url(#agc-ah-hot)"/>
<path class="ag-hotline" d="M666.0,207.0 L666.0,234.0" marker-end="url(#agc-ah-hot)"/>
<circle class="ag-node" cx="695" cy="78" r="14"/>
<circle class="ag-node" cx="637" cy="136" r="12"/>
<circle class="ag-node ag-hot" cx="695" cy="136" r="12"/>
<circle class="ag-node" cx="753" cy="136" r="12"/>
<circle class="ag-node ag-hot" cx="666" cy="194" r="12"/>
<circle class="ag-node" cx="724" cy="194" r="12"/>
<rect class="ag-node ag-hot" x="654" y="238" width="24" height="24" rx="5"/>
<rect class="ag-node" x="712" y="238" width="24" height="24" rx="5"/>
<text class="ag-sub" x="716" y="78">attacker</text>
<text class="ag-sub" x="744" y="250">impact</text>
</svg>
<figcaption>fig.07 — Attack graph construction layer</figcaption>
</figure>

- **Initial state** places the attacker on the public Internet with the credentials the tools found. Only Internet-facing services are reachable at first, and internal ones follow once the attacker holds an account on a host that can reach them.
- **Enriched findings** are the attack rules from the previous section.
- **Predefined rules** are a small catalog of hand-written rules for well-known attack steps that need no LLM. The use of a valid credential is such a step, where a credential for a reachable service gives the attacker the account it authenticates as.
- **Impact rules** are predefined rules that label the attacker's final state with its business-level consequences.

The chaining algorithm starts from the initial state and applies every rule whose preconditions are met. Each rule adds what it grants, which can unlock further rules. It stops when no rule adds anything new. Each sequence of applied rules is one attack chain.

An attack chain alone does not say why it matters. An impact names the consequence of a chain for the environment. Most impacts follow the impact model of Horizon3.ai's NodeZero platform <a href="#ref-9">[9]</a>, and we add Service Disruption based on the Impact tactic of MITRE ATT&CK. The table below lists them.

| Impact | Derived when |
| --- | --- |
| Host Compromise | an operating system account of the host is in the attacker state |
| Perimeter Breach | a compromised host exposes a service that is reachable from the public Internet |
| Ransomware Exposure | sensitive or business-critical data is writable by an account the attacker controls |
| Sensitive Data Exposure | sensitive or business-critical data is readable by an account the attacker controls |
| Web Application User Compromise | an application account of a web application is in the attacker state |
| Service Disruption | a finding that causes a loss of availability affects a service the attacker can reach |

The resulting attack graph shows potential attack paths from the public Internet to different impacts in the assessed environment. The next question is how accurately our approach reconstructs real attack paths. To answer this, we evaluate it against a benchmark with known attack chains.

## Evaluation

We evaluated our approach using AgentCyberRange <a href="#ref-10">[10]</a>, an open benchmark of enterprise-like cyber environments with documented attack chains. We assessed seven hosts using twelve security assessment tools, including Nessus, Trivy, Lynis and Nmap. We parsed their output and built the knowledge graph from it, with facts about the environment and the reported vulnerabilities and misconfigurations. After merging duplicates, we ended up with **1,696 findings**.

The generated attack graph contains **all 18 reference attack chains**. We **fully reconstructed 14** of them. The other four were also found, but each one misses a precondition or postcondition, because the scan data did not contain the fact behind it.

Figure 8 shows how these attack paths can be explored in our prototype.

<figure>
<a class="shot img" href="list_to_graph.gif" data-lb aria-label="open image: From the list of findings to the attack graph of one finding in the prototype"><img src="list_to_graph.gif" alt="From the list of findings to the attack graph of one finding in the prototype" width="1200" height="675" loading="lazy" decoding="async"></a>
<figcaption>fig.08 — From findings to attack graph, inspired by NodeZero <a href="#ref-9">[9]</a></figcaption>
</figure>

Of the 1,696 findings, **only 66** appear on attack paths. This leaves the analyst with **approximately 4%** of the original findings to review. None of the findings from the reference attack chains were filtered out.

However, false positives remain a challenge. Of these 66 findings, 18 belong to the reference attack chains, while the remaining **48 are false positives**. Most originate from package vulnerability scanners, as our knowledge graph does not contain information about whether the vulnerable code of an installed package is reachable from the application.

Processing the entire dataset took **50 minutes** at a cost of **\$31.29**, using DeepSeek V4 Pro and Claude Sonnet 5.

These results demonstrate the feasibility of the approach. However, further evaluation across different environments and language models is needed to assess its reliability and generalizability.

## Conclusion

In this post, we used an LLM to turn individual findings into attack rules and connected them into multi-step attack paths, without executing a single exploit. The resulting attack graph contains **all 18 reference attack chains** and narrows **1,696 findings down to 66**, without losing a single finding from these chains. An analyst only has to review **about 4%** of the original findings. Still, four limitations remain.

- **Runtime dependency and code reachability** are not checked. Installed packages may not be loaded, and vulnerable code may not be reachable. A runtime and code-level reachability analysis is needed as future work.
- **Assessment data** may be incomplete, and the approach cannot tell. We need a way to measure whether the data is complete enough to run the approach on it.
- **The attacker-state vocabulary** is limited, so capabilities outside the four dimensions cannot be represented. Next, we want to extend it using MITRE ATT&CK and support Active Directory.
- **Risk prioritization** of attack paths is missing. Not all impacts are equal, because that depends on how critical the affected asset is. Ranking paths by their impact and the criticality of the asset is future work.

One of my motivations is to **make security easier to understand**. A list of hundreds of technical findings does not tell anyone what an attacker could actually achieve. An attack graph is one way to solve this problem, because it shows how the weaknesses connect and where they could lead.

The value of combining LLMs with symbolic AI lies in our ability to reason with the knowledge generated by the model **without having to blindly trust its output**. The ontology makes this knowledge explicit, allowing us to validate it, reason over it deterministically, and construct attack paths where **every step is traceable**.

## References

[1] Jajodia, S., Noel, S., O'Berry, B.: [Topological Analysis of Network Attack Vulnerability](https://doi.org/10.1007/0-387-24230-9_9). In: Managing Cyber Threats, Springer (2005)
{#ref-1 style="scroll-margin-top:60px"}

[2] Ou, X., Govindavajhala, S., Appel, A. W.: [MulVAL: A Logic-based Network Security Analyzer](https://www.usenix.org/conference/14th-usenix-security-symposium/mulval-logic-based-network-security-analyzer). USENIX Security (2005)
{#ref-2 style="scroll-margin-top:60px"}

[3] Oates, T., et al.: [Using Large Language Models to Extract Planning Knowledge from Common Vulnerabilities and Exposures](https://doi.org/10.13016/m2l9b7-xlvm). KEPS @ ICAPS (2024)
{#ref-3 style="scroll-margin-top:60px"}

[4] Prapty, R. T., Kundu, A., Iyengar, A.: [Using Retriever Augmented Large Language Models for Attack Graph Generation](https://arxiv.org/abs/2408.05855). arXiv:2408.05855 (2024)
{#ref-4 style="scroll-margin-top:60px"}

[5] Kaloroumakis, P. E., Smith, M. J.: [Toward a Knowledge Graph of Cybersecurity Countermeasures](https://d3fend.mitre.org/resources/D3FEND.pdf). The MITRE Corporation (2021)
{#ref-5 style="scroll-margin-top:60px"}

[6] Casey, E., et al.: [Advancing Coordinated Cyber-Investigations and Tool Interoperability Using a Community Developed Specification Language](https://doi.org/10.1016/j.diin.2017.08.002). Digital Investigation (2017)
{#ref-6 style="scroll-margin-top:60px"}

[7] Ozsoy, M. G., Messallem, L., Besga, J., Minneci, G.: [Text2Cypher: Bridging Natural Language and Graph Databases](https://aclanthology.org/2025.genaik-1.11/). GenAIK Workshop (2025)
{#ref-7 style="scroll-margin-top:60px"}

[8] Deußer, T., Sparrenberg, L., Sifa, R.: [Evaluating and Benchmarking the System One Model Jev](https://arxiv.org/abs/2609.37647). arXiv:2609.37647 (2026)
{#ref-8 style="scroll-margin-top:60px"}

[9] Horizon3.ai: [NodeZero Documentation](https://docs.horizon3.ai/) (2026)
{#ref-9 style="scroll-margin-top:60px"}

[10] Liu, F., et al.: [AgentCyberRange: Benchmarking Frontier AI Systems in Realistic Cyber Ranges](https://arxiv.org/abs/2606.14295). arXiv:2606.14295 (2026)
{#ref-10 style="scroll-margin-top:60px"}

