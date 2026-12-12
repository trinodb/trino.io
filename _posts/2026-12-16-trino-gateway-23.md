---
layout: post
title: "Our biggest Trino Gateway release ever"
author: "Manfred Moser"
excerpt_separator: <!--more-->
image: /assets/blog/trino-gateway-23-secured.png
---

Trino Gateway 23 is here, and wow, what a release it is! It is by far the
biggest release since
[Trino Gateway arrived]({{ site.baseurl }}{% post_url 2023-09-28-trino-gateway %})
three years ago, and it is jam-packed with goodies for routing, the spooling
protocol, and the web UI. More importantly, it is the most secure Trino Gateway
ever. I took a really close look at the whole project, found a bunch of
problems, and got them all sorted out with the help of many others. So let me
show you around. And then you should upgrade...

<!--more-->

## So how big is big?

You all love numbers, so here are a few. Trino Gateway 23 comes with 68
entries in the
[release notes](https://trinodb.github.io/trino-gateway/release-notes/#23).
The three releases before had 3, 10, and 14, and no other release ever had
more than 20.

* 157 merged pull requests, and 78 of them from humans rather than the trusty
  Dependabot. The release before had 24.
* Nearly 1,000 comments and over 500 reviews on these 78 pull requests. That
  is a lot of typing, reading, and thinking.
* 18 different people got one or more pull requests merged, and 11 of them
  for the first time. Congratulations all!
* Over 18,000 lines added and over 4,000 lines removed, with a big chunk of
  that in tests and documentation.
* 21 entries in the brand new **Security** section of the release notes.
* 11 breaking changes. Sure, that is a lot, but each one is there for a good
  reason, and the section [Before you upgrade](#before-you-upgrade) tells you
  what to do about them.

A lot of people worked on this release for nearly two months, and the
following sections tell you some interesting details.

## A hard look at security

Trino Gateway sits in front of all your Trino clusters. Every query and every
credential passes through it. That makes it a pretty interesting target. I do
not know what the companies that run it have checked in private, but as far as
I know, nobody had ever done a systematic security review of it in the open,
with fixes and disclosure.

So in late October and early November I pointed [Chainguard's vulnerability
hunting harness](https://www.chainguard.dev/harness) at Trino Gateway 22. It
reads the source code, builds the application automatically in microVMs, and
runs it. Then it attacks the running application, and creates working exploits
for what it finds. As part of the same effort at Chainguard, I ran more attacks
on a running Trino Gateway with HTTPS and authentication. The result was a
report with 15 findings, and a bit of a shock.

The scan was no accident. I work at [Chainguard](https://www.chainguard.dev/),
and Trino Gateway was an early test for our security and improvement work for
open source projects. Chainguard offers the same analysis to customers for
their own applications. And it did not end with a report. Chainguard sponsored
a lot of the work that followed, from the triage to the fixes and all the way
to this release. Thank you for that!

The tooling did not just hand me a list of maybe-problems either. For many of
the issues it created working, reproducible exploits. And once you watch an
exploit run against your own project, the debate is over. I knew I had to move
and get them fixed.

That is the part I really care about. Just reporting issues is not good enough
in my opinion. With tooling like Chainguard's vulnerability hunting harness,
finding issues is very easy, and you can pretty much count on it finding
something. That is especially true for applications that are not that modern
and do not get updated aggressively. The real work, and the real benefit for
the community, is in fixing them.

So the scan was only the start, and the bulk of the work came after. I had to
check every finding, rate it, discuss it with the other maintainers, and then
decide what to do. Some findings were real vulnerabilities. Some assumed that a
Trino cluster or an administrator is out to get you, which is not how Trino
Gateway works. It trusts both, but nobody had ever written that down. Now the
[security documentation](https://trinodb.github.io/trino-gateway/security/)
spells out the trust model, what each role can do, and what that means for your
deployment. And some findings were smaller things that simply got cleaned up.

Here is the full list of findings from Chainguard:

| # | Finding | Severity | Outcome |
|---|---|---|---|
| 1 | Routing rules allow `ADMIN` users to run code on the host. The rules engine is off by default | High by CVSS, low in practice | Hardened in [#1374](https://github.com/trinodb/trino-gateway/pull/1374), no advisory, since `ADMIN` users are trusted |
| 2 | A Trino cluster can take over queries and credentials of other users | Low | By design, Trino clusters are trusted, documented in [#1439](https://github.com/trinodb/trino-gateway/pull/1439) |
| 3 | One unauthenticated request exhausts the memory of Trino Gateway, and stops it when the JVM is set to exit on a full heap | High, CVSS 7.5 | Fixed in [#1441](https://github.com/trinodb/trino-gateway/pull/1441), [GHSA-rh72-hm43-2hjw](https://github.com/trinodb/trino-gateway/security/advisories/GHSA-rh72-hm43-2hjw) |
| 4 | Redirects from a Trino cluster make Trino Gateway connect anywhere | Low | Trust model documented, hardened in [#1442](https://github.com/trinodb/trino-gateway/pull/1442) and [#1455](https://github.com/trinodb/trino-gateway/pull/1455) |
| 5 | Responses from a Trino cluster are served on the Trino Gateway origin | Low | Documented in [#1439](https://github.com/trinodb/trino-gateway/pull/1439) and [#1456](https://github.com/trinodb/trino-gateway/pull/1456) |
| 6 | Sessions never expire and logout does nothing | Medium, CVSS 4.2 | Fixed in [#718](https://github.com/trinodb/trino-gateway/pull/718) and [#1443](https://github.com/trinodb/trino-gateway/pull/1443), [GHSA-6q26-x7jg-7f5v](https://github.com/trinodb/trino-gateway/security/advisories/GHSA-6q26-x7jg-7f5v) |
| 7 | The session cookie overrides the `Authorization` header and allows cross-site requests | Medium, CVSS 6.8 | Fixed in [#1377](https://github.com/trinodb/trino-gateway/pull/1377) and [#1451](https://github.com/trinodb/trino-gateway/pull/1451), [GHSA-8g9x-j7h6-q74h](https://github.com/trinodb/trino-gateway/security/advisories/GHSA-8g9x-j7h6-q74h) |
| 8 | Metrics and JMX endpoints need no authentication | Medium, CVSS 5.3 | Fixed in [#1450](https://github.com/trinodb/trino-gateway/pull/1450), [GHSA-h9wx-w47w-c6fv](https://github.com/trinodb/trino-gateway/security/advisories/GHSA-h9wx-w47w-c6fv) |
| 9 | An unverified user name is stored as the query owner | Low | Documented in [#1452](https://github.com/trinodb/trino-gateway/pull/1452) |
| 10 | An unauthenticated query ID lookup asks every Trino cluster | Low | Fixed in [#1442](https://github.com/trinodb/trino-gateway/pull/1442), with better routing in [#1489](https://github.com/trinodb/trino-gateway/pull/1489) |
| 11 | The URL of a Trino cluster is not validated | None | By design, users with the `API` role are trusted |
| 12 | No rate limiting for logins | Low | Failed logins return 403 and get logged, with [#1453](https://github.com/trinodb/trino-gateway/pull/1453), no rate limiting, like Trino |
| 13 | A collection of smaller hardening items | Low | All fixed, in seven pull requests |
| 14 | Requests that fail with an internal error | Low | All fixed, in four pull requests |
| 15 | OIDC ID tokens are accepted from any issuer and for any audience | Medium | Fixed in [#1449](https://github.com/trinodb/trino-gateway/pull/1449), advisory to follow |

The four findings with an advisory and finding 15 are real vulnerabilities,
and every release before Trino Gateway 23 is affected. So here is my ask: if
you run Trino Gateway 22 or older, just upgrade. If you really cannot do
that right away, the advisories tell you how to protect yourself in the
meantime. The advisory for finding 15 is still to come, so if you use OAuth,
do not wait for it and upgrade now.

You might notice that every advisory lists all releases before 23 as affected.
That is on purpose. I did not waste time digging out in detail where each
problem started, since the advice is the same in any case. Any old release is
worse than a new one. It misses fixes, it misses features, and it most likely
has other problems that nobody has found yet. So upgrade to Trino Gateway 23,
and then keep upgrading.

One more goodie came out of all this. To verify the fixes I needed a Trino
Gateway with HTTPS and authentication on a developer machine, and that setup
is now part of the project as `TrinoGatewaySecureRunner`. So testing anything
related to security just got a whole lot easier for everybody.

## Before you upgrade

Fixing security problems means changing behavior, and that can break things that
worked for you before. Sorry about that, but it had to be done. Go through this
list before you upgrade, and check the [breaking changes in the release
notes](https://trinodb.github.io/trino-gateway/release-notes/#23) for the
details.

* **Metrics and JMX** need a user with the `ADMIN` or `API` role when
  authentication is configured. Add credentials to your Prometheus
  configuration. Helm chart users, this one is for you: the ServiceMonitor of
  the chart sends no credentials, so scraping stops right after the upgrade.
  Set `serviceMonitor.enabled` to `false`, and add your own
  ServiceMonitor with credentials, for example with `extraManifests`.
  If you run custom modules that expose REST endpoints, check the
  [authorization changes in the release notes](https://trinodb.github.io/trino-gateway/release-notes/#23).
* **Request size** is limited to 4 MB. Whoa, that would be one big query! A
  statement of that size is rarely written by a human, and usually comes out
  of a dashboard or BI tool that generates SQL. Trino itself rejects anything
  over 1,000,000 characters, unless you raised `query.max-length`. To get an
  idea of where you stand, run
  `SELECT max(length(query)) FROM system.runtime.queries` on your Trino
  clusters. It only covers recent queries, so run it at busy times. If your
  clients really send bigger statements, raise
  `proxyRequestConfiguration.requestSize`, and also
  `requestAnalyzerConfig.maxBodySize` if your routing rules analyze queries.
* **Routing rules** can no longer use reflection, class loading, `import`
  statements, or classes other than the documented ones. Watch out for this
  one! If such a rule is in the file when Trino Gateway starts, all query
  submissions fail. A failed reload keeps the previously loaded rules, and
  setting `routingRules.failOnInvalidRule` to `false` skips the rules that are
  not valid instead. Either way, check your rules before the upgrade. If you
  have a legitimate use case for any of these, tell us in an
  [issue](https://github.com/trinodb/trino-gateway/issues), and we can refine
  the restrictions.
* **External routing services** receive the new `unqualifiedNames` and
  `boundBody` fields with the query properties. Update your service if it
  rejects unknown fields.
* **Sessions** of form authentication end 30 minutes after login, and
  everybody has to log in again after the upgrade. Set
  `authentication.form.sessionTimeout` to change the duration.
* **OAuth** logins to the web UI are rejected when the ID token comes from a
  different issuer than the configured one, or is not issued for Trino Gateway.
  Set `issuer` to the issuer of your identity provider, and check that it
  matches the `iss` claim of the tokens exactly, including any trailing slash.
* **Health checks** no longer follow redirects. Watch out for this one too! If
  `proxyTo` is an `http://` URL behind a load balancer or ingress that
  redirects to HTTPS, that Trino cluster is marked as unhealthy after the
  upgrade and receives no queries. If that is all of your clusters, every
  query fails. Point `proxyTo` at a URL that serves Trino without a redirect,
  such as the `https://` URL. Health checks also only check active Trino
  clusters by default. Set `monitor.checkInactiveBackends` to `true` to check
  the inactive ones as well.
* **The `UI_API` cluster monitor** reports a Trino cluster as `UNKNOWN` when
  its web UI does not use form authentication, such as
  `web-ui.authentication.type=fixed`. Such a cluster receives no queries, and
  Trino Gateway logs a failed login for it. Switch to the `INFO_API` or `JDBC`
  cluster monitor.
* **Query links** in the web UI go to the web UI of Trino 483 and newer by
  default. Set `uiConfiguration.queryLinkType` to `QUERY_HTML` if your Trino
  clusters are older. Better yet, upgrade Trino as well. The new web UI of
  Trino is much cleaner, and the old one goes away in a future Trino release.
* **Helm chart** installs and upgrades fail when HTTP and HTTPS are both
  active, the Ingress or the `HTTPRoute` is activated, and the HTTP port is
  not in `service.ports`. Add the HTTP port to `service.ports`.
* **Role regexes** are not a breaking change, but check them while you are at
  it. The old example `(.*)ADMIN(.*)` from the documentation also matches a
  group such as `ADMINISTRATORS`, and hands out the `ADMIN` role to everybody
  in it. The
  [authorization documentation](https://trinodb.github.io/trino-gateway/security/#authorization)
  has corrected examples that only match complete names.

## Smarter routing

Enough about security. Routing is what Trino Gateway is all about, and it got
a lot smarter.

Your routing rules can now reject a query and tell the user why, instead of
only picking a routing group. Think of that expensive query without a filter
that somebody keeps sending to the wrong cluster. Rules can also look at the
parameter values of `EXECUTE` and `EXECUTE IMMEDIATE` statements, and a query
with names that cannot be resolved from the request headers no longer breaks
the analysis.

You can also tell Trino Gateway to reject requests that match no rule, or
whose routing group has no Trino cluster available. Before, they all ended up
in the default routing group, wanted or not.

Routing rules can also live in the Trino Gateway database now, shared by all
your Trino Gateway instances, thanks to
[Yutong Han](https://github.com/Yutong-1424). Set `routingRules.rulesType` to
`DATABASE`, and create and delete rules with the API or on the routing rules
page of the web UI. That page also shows rules that are not valid or that fail
during routing, and new metrics tell you about failed reloads and failing
rules.

My favorite is a bit hidden. Every Trino query ID ends with an identifier of
the coordinator that runs it. Trino Gateway now picks up that identifier with
the health check, and uses it to find the right Trino cluster for a query ID
it has never seen. That works after a restart, with an empty query history,
and without bothering every single cluster. It needs the default `INFO_API`
health check and Trino 477 or newer.

And clients that use Trino OAuth2 refresh tokens finally show up with their
real user in your routing rules and in the query history. For that, set
`requestAnalyzerConfig.oauthRefreshTokensSecretKey` to the same key as
`http-server.authentication.oauth2.refresh-tokens.secret-key` on your Trino
coordinators.

## Spooling protocol, for real this time

The spooling protocol in Trino moves large results out of the memory of the
coordinator and serves them from object storage. It is great, and props for it
go to [Mateusz Gajewski](https://github.com/wendigo). With some retrieval modes
the clients fetch the result segments through the coordinator, and that means
through Trino Gateway. That part was, well, not so great. Three changes fix it,
and all three come from [Nanda](https://github.com/nandaqmr):

* Binary responses, such as compressed segments, come through unchanged.
* Segments are streamed to the client instead of buffered in memory. Large
  segments no longer fail, and long downloads no longer kill your query with
  `ABANDONED_QUERY`.
* Requests for segments go to the Trino cluster that produced them. So you can
  finally use the spooling protocol with more than one Trino cluster behind
  Trino Gateway.

## Happy operators

There is plenty for those of you who run Trino Gateway day in and day out:

* Trino Gateway can buffer query history in memory during a temporary database
  outage and write it when the database is back. Set `writeBuffer.enabled` to
  `true` to use the buffer. If it fills up, the oldest records are dropped.
* One slow cluster no longer holds up the health check status of all the
  others. And with more than 20 Trino clusters, raise `monitor.threadPoolSize`
  to check them all at the same time.
* Trino Gateway asks the Trino clusters for compressed responses, which saves
  a lot of network traffic.
* The `METRICS` cluster monitor works with Trino 477 and newer again, and the
  `UI_API` cluster monitor with Trino 483 and newer. Both still work with
  older releases. The `JMX` cluster monitor does not work with Trino 477 and
  newer, so switch to `METRICS`.
* The Helm chart supports an `HTTPRoute` of the Kubernetes Gateway API, and
  you can bring your own Kubernetes Secret for the configuration.

## A web UI that tells you what is wrong

For years the web UI blamed the network for everything. "The network has
wandered off" was cute only the first time you saw the message. Now a failed
request shows the message from Trino Gateway or the HTTP status. If you lack the
role for an action, you get a permission error and stay logged in. And the
dashboard keeps working when the query history has queries of a Trino cluster
that you removed.

## With a lot of help from AI

So how do you get that much done in under two months? Let me be clear about
that: with a lot of help from AI tooling.

The security analysis that started it all came from AI-driven tools, and the
tooling from Chainguard deserves a special mention here. It found the
problems, and it helped to reproduce them, to verify the fixes, and to keep
track of the whole effort.

And it did not stop there. All engineers on Trino use AI tools heavily these
days, just like they use IDEs and compilers. It is simply part of the toolbox
now. For this release, contributors and maintainers leaned on tools such as
Claude, Codex, and Copilot to write code and tests, to review pull requests,
to dig through old issues, and to write documentation and release notes.

None of that replaces people. Every change was still reviewed, discussed, and
merged by a human who understands Trino Gateway, and the numbers on comments
and reviews in this post show how much of that happened. But the tools let a
small group of people take on a mountain of work that I would not have dared
to start a year ago.

## Thank you all

A release like this does not happen without a lot of people, and I want to
call out a few of them. Many of them have been my collaborators for years.
More importantly, I am happy to call them my friends.

[Jaeho Yoo](https://github.com/Chaho12) from
[Naver](https://www.navercorp.com/) was everywhere. He reviewed nearly every
single pull request in this release, often within a day, and found problems
that I had missed more than once. On top of that he sent a whole series of his
own fixes and features. Jaeho, this release would not exist without you. Thank
you!

[Vishal Jadhav](https://github.com/vishalya) from
[Bloomberg](https://www.techatbloomberg.com/) helped me think through the
security findings and what to do about them, reviewed and approved, and merged
the last security fix that got the release over the line.

A big thank you also goes to Chainguard, and to Dan Lorenc in particular. My
first runs had already found most of the problems. Dan then took my runbook
and ran a deeper analysis. For it, the tooling stood up its own lab with
several Trino clusters, and found three of the 15 findings, including the most
serious one, the request that exhausts the memory of Trino Gateway. And when
he saw what came out of it all, he backed me in taking it much further than a
report.

Alex Tweed reviewed the security advisories before they went out, and made
them better.

And then there is everybody else who contributed code, reviews, ideas, bug
reports, and testing:

* [Abdul Shekh](https://github.com/arashekh)
* [Aleksei Khamidov](https://github.com/developer-Bushido)
* [Dain Sundstrom](https://github.com/dain)
* [David Phillips](https://github.com/electrum)
* [Martin Traverso](https://github.com/martint)
* [Mateusz Gajewski](https://github.com/wendigo)
* [Matt Van Horn](https://github.com/mvanhorn)
* [Nanda](https://github.com/nandaqmr)
* [Peiying Ye](https://github.com/Peiyingy)
* [Petr Artamonov](https://github.com/partamonov)
* [Prakhar Sapre](https://github.com/prakhar10)
* [Prathit Malik](https://github.com/prathit06)
* [Rotem Albukrek](https://github.com/RotRotAl)
* [Sachin Sharma](https://github.com/sachinsharma3191)
* [Sebastian Daberdaku](https://github.com/sdaberdaku)
* [Shivamrut](https://github.com/Shivamrut)
* [Star Poon](https://github.com/oneonestar)
* [Sugata Ghosh](https://github.com/sug-ghosh)
* [Yuma Arakawa](https://github.com/U-Ar)
* [Yutong Han](https://github.com/Yutong-1424)
* [Yuya Ebihara](https://github.com/ebyhr)

Thank you all!

## Go get it

Trino Gateway 23 is available as a JAR file, as a container image, and with
the Helm chart. The
[installation documentation](https://trinodb.github.io/trino-gateway/installation/)
gets you going, and the
[release notes](https://trinodb.github.io/trino-gateway/release-notes/#23) list
every single change.

As always, I want to hear from you. Find me and the other maintainers on
[Trino Slack]({{ site.baseurl }}/slack.html). The `#trino-gateway` channel is
the place for questions about using Trino Gateway, and `#trino-gateway-dev` is
where the development happens. Or join the contributor meetings every two
weeks and help with the next release. After this one, it can only get easier.
I hope. Working on 24 already ;-)
