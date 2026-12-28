---
title: "Requirements and Use Cases for LEAK - Limit Exposure of API Keys"
abbrev: "LEAK Requirements"
category: info

docname: draft-dusseault-leak-requirements-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Security"
keyword:
 - API keys
 - key rotation
 - credential leak
 - bearer tokens
venue:
  mail: leak@ietf.org
  github: lisad/draft-dusseault-leak-requirements
  latest: https://lisad.github.io/draft-dusseault-leak-requirements/draft-dusseault-leak-requirements.html

author:
 -
    fullname: Lisa Dusseault
    organization: Data Transfer Initiative
    email: lisa@rtfm.com

normative:

informative:
  OPENAPI-SECURITY:
    title: "Mining Security Documentation Practices in OpenAPI Descriptions"
    author:
      -
        initials: D. C.
        surname: Muñoz Hurtado
        fullname: D. C. Muñoz Hurtado
      -
        fullname: Souhaila Serbout
      -
        fullname: Cesare Pautasso
    date: 2025
    refcontent: "2025 IEEE 22nd International Conference on Software Architecture (ICSA), pp. 119-130"
    target: https://design.inf.usi.ch/sites/default/files/biblio/apiace-icsa2025.pdf
  KEYS-ON-DOORMATS:
    title: "Keys on Doormats: Exposed API Credentials on the Web"
    author:
      -
        fullname: Nurullah Demir
      -
        fullname: Yash Vekaria
      -
        fullname: Georgios Smaragdakis
      -
        fullname: Zakir Durumeric
    date: 2026
    refcontent: "Proceedings of the 2026 ACM SIGSAC Conference on Computer and Communications Security (CCS '26)"
    seriesinfo:
      arXiv: "2603.12498"
    target: https://arxiv.org/abs/2603.12498

  SSF:
    title: "OpenID Shared Signals Framework Specification 1.0"
    author:
      -
        org: OpenID Foundation
    date: 2025
    target: https://openid.net/specs/openid-sharedsignals-framework-1_0.html
  RISC:
    title: "OpenID RISC Profile Specification 1.0"
    author:
      -
        org: OpenID Foundation
    date: 2025
    target: https://openid.net/specs/openid-risc-1_0-final.html
  WEBBOTAUTH:
    title: "Web Bot Auth (webbotauth) Working Group"
    author:
      -
        org: IETF
    target: https://datatracker.ietf.org/wg/webbotauth/about/
...

--- abstract

Web APIs (Application Programming Interfaces) very frequently use _API keys_
as a simple method to tie API requests to accounts or usage limits.  API keys
are most often opaque to the client. The client includes the API key along with a request,
and the service uses the API key to decide what usage limits to apply as well as for
other purposes.

Since API keys are bearer tokens, a leaked API key can be used for the same access
as the legitimate key bearer.  API keys that are never rotated become increasingly
vulnerable to leaks and improper usage over time.  However, because API keys
are issued by the API service and no widely interoperable standards exist
to rotate API keys at a tempo chosen by the service, clients instead become responsible
for rotating API keys or dealing with replacement if an API key leaks.  This
becomes a job for manual intervention and incurs all the risks of mistakes that come with
non-standard, manual processes.

This document aims to outline the use cases for API key rotation and
API key replacement (with better mechanisms).  For each use case, we
discuss what success looks like.  In many cases, we have a ladder of increasing
success. The requirements are to be used to
inform the work on key rotation and key replacement standards, as well as
motivating the work in the first place.  This work is taking place on the
LEAK (Limit Exposure of API Keys) IETF mailing list (leak@ietf.org).

--- middle

# Introduction {#intro}

## Background

API keys have been around since 2000, with early instances of the pattern
called "Developer ID" (eBay XML/SOAP API), "license key" (Google SOAP search API) or
"Developer Token" (Amazon e-commerce API).  The name "API key" became common
in 2004-2005 during the Web 2.0 mashup boom.

It may not be useful to try to define whether an API key is identifying
an account, an application, or is a password or an access token.  API keys have been adopted
as a common and low-barrier approach to solve rate and access limiting problems.

Best practice for secret API keys has developed somewhat.  Adding "api_key"
parameters to URLs is not recommended (see note), as it causes those api_key values to be leaked not only
to the entity to whom the URL was served, but also any other entity viewing cache logs
or traffic logs containing URLs. Rather than use a URL with an API key,
HTTP API implementors are often advised to put the API key in an Authorization header,
as described in the documentation for the "Django REST Framework API Key" library among other places.
It's also considered good practice to use a proper random key generation algorithm,
to store hashes of keys so they can't be learned even if the provider's database is breached,
and to protect all traffic over HTTPS so that the requests with API keys are
encrypted in transit. These measures do limit API key exposure and are good ideas that are
unilaterally in the hands of the API developer.

Note that 'api_key' in URLs may be acceptable to some
advertising and tracking services where the tracking key is not intended to be secret.  Those
services are not the focus of LEAK.

While these best practices are important, they are far from perfect in preventing
API key leaks {{KEYS-ON-DOORMATS}}.  API keys tend to be treated cavalierly in prototyping and early
development, and can be checked into source code, though recently automated code reviews
that prevent checking in keys are becoming more common.  Keys can be saved on developer
laptops, shared over messaging systems, copied into staging and test environments.
Developers may not fully consider the risks of putting API keys in log messages or
using them in debugging sessions with logs that never get wiped out.
It would be good to limit API key exposure more.

_Rotation_ practices limit the costs of API key exposure, because an exposed key is only useful
for a short time before becoming useless, even if the legitimate users do not know that the key
was exposed.  Rotation also protects from delayed exposure scenarios (e.g.
a backup disk getting into the wrong hands) because by the time exposure of the older
key occurs the key has long been replaced.  Despite the well-known costs and risks of
long-lived API keys, they may be used without rotation for a
surprisingly long time, because rotation is work and risk is hypothetical (the
"overconfidence effect" in behavioral psychology is well-supported in situations like
driving and investing, and may be in effect here too).  An informal investigation
at a meeting found the longest-lived API key still in use on the laptops in the room
was eight years old.  It's hard for anybody to be certain that a key that's been in
use for eight years has not leaked despite the issuer's best efforts to not store
the key, to not send the key over unencrypted transport, and to never include it in
URLs.

## The Burden

Organizations that are clients of APIs bear most of the burden.  Even following best
practices and putting keys only where needed and storing securely, they still typically
need API keys for the same service in multiple places: server environments,
including staging or test environments, client binaries, and debugging sessions.
It's tempting to just copy a single key
even if the API service supports multiple keys per client, because copying takes a second
and finding out the service's process for new keys takes more.  Clients don't have the same
"cheat code" available to services (discussed above as a best practice) of storing only
a hash of the key, because they need to send the actual key with API requests.

Without this work to protect API keys, clients bear increased risks of illicit usage of their accounts.
Costs can be direct financial costs, depending on the API payment structure, or indirect
costs like performance loss from getting throttled/refused due to illicit use levels, or
reputation loss due to harmful messages posted with their account.

Services aren't without their burdens and costs as well.  Services may be the ones notified
when a key scanner finds a leaked key, and the service operators must decide how much to
disrupt a client and how to contact them.  When a client discovers a leaked key, they
may contact the service's support resources.  Billing disputes due to illicit use may need
resolution.  There are financial and reputational risks to services from illicit use, and
monitoring to reduce those risks requires an investment in detecting illicit use under
legitimate keys.

## Better Approaches

There are better approaches than API keys in many cases. OAuth is better than API keys
when a solution is needed to authorize access to private resources
to a third party.  High trust machine-to-machine environments are better protected
with mTLS than with API keys.  Many of the Web's most important and commonly used
APIs are already protected with these and other secure solutions.
Large companies with cloud services and modern e-commerce APIs, or
expensive services with corporate budgets, can afford to (or cannot afford not to)
deploy better solutions than simple persistent API keys.

However, API keys continue to dominate over OAuth usage in API surveys (for example, {{OPENAPI-SECURITY}},
which surveyed 270,564 distinct OpenAPI APIs) and mTLS usage is even lower.
Weighting by traffic rather than counting services would likely show better mechanisms
in wider use, since the busiest APIs tend to belong to larger providers who have already
adopted those mechanisms. Yet counting by service
allows us to realize the length of the "long tail" of Web APIs: the many APIs
hosted by small companies and other organizations.  Those organizations have
access to open source libraries and service software packages to be able to use
OAuth, mTLS or another better solution, but most still use API keys.

## This work

The "LEAK" effort -- Limit Exposure of API Keys -- has dual goals.  On the one hand
it is intended to help live services move off API keys or support better mechanisms
for some of their customers.  On the other hand, where APIs and clients continue
to use API keys, this effort aims to make API keys work better and limit the
risks and costs of leaked keys.

This requirements document aims first to identify and explain some of the gaps
and coordination problems that are impediments to adopting better security mechanisms
than API keys, and what features would allow faster migration to those better mechanisms.
We also examine some features that would allow API keys to be used in
better ways when API keys are still considered to be worth the risk.


# Related and Out-of-Scope Work

The following topics and functionality are related and may be linked to LEAK work, but
LEAK does not aim to replicate or replace any of these.  Implementors who wish to replace
API keys with something better may find interesting and relevant specifications in this list.

* **OAuth 2.0** {{?RFC6749}}: can replace API keys when a client
  needs delegated access to resources on behalf of a user or another party.  The
  client credentials grant also covers machine-to-machine access.  The OAuth
  2.0 Security Best Current Practice {{?RFC9700}} and OAuth 2.1 {{?I-D.ietf-oauth-v2-1}}
  consolidate current guidance. Note also {{?RFC7009}} which lets a client
  tell an OAuth authorization server that an OAuth token is no longer needed,
  whereas even with token revocation OAuth still relies
  on a client secret with many of the same exposure problems as an API key.

* **Dynamic client registration management** {{?RFC7591}} {{?RFC7592}}: The client
  configuration endpoint lets a registered client read and update its registration, and
  the authorization server can issue a new client secret in response.  This is one of
  the few standardized ways to rotate a static credential, and is a useful model.

* **Sender-constrained tokens**: DPoP {{?RFC9449}} and OAuth mutual TLS {{?RFC8705}}
  bind tokens to a key held by the client, so a leaked token alone is not enough to use
  it.  DPoP also avoids a long-lived shared secret entirely.  These are among the
  better mechanisms that LEAK aims to make easier to adopt.

* **HTTP Message Signatures** {{?RFC9421}} and **Web Bot Auth** {{WEBBOTAUTH}}: Message
  signatures let a client prove possession of a private key on each request.  The Web Bot
  Auth working group builds on them to authenticate automated clients to websites, a
  population that overlaps with API clients.

* **WIMSE** {{?I-D.ietf-wimse-arch}}: Workload identity in multi-system environments
  addresses how software workloads obtain short-lived, automatically rotated credentials
  instead of static secrets deployed by hand.

* **Automated certificate management** {{?RFC8555}}: ACME is not about API keys, but it
  is a precedent.  The standard makes certificate renewal routine, consistent and automated,
  rather than a manual, error-prone chore.  LEAK's rotation goals are similar.

* **Security event sharing**: Security Event Tokens {{?RFC8417}} with push delivery
  {{?RFC8935}}, the OpenID Shared Signals Framework {{SSF}}, and the RISC profile {{RISC}}
  standardize how one party tells another about security events such as a compromised
  credential.  These may be a basis for notifications about leaked API keys,
  but this is out of scope for LEAK.

* **Granular delegation**: Rich Authorization Requests {{?RFC9396}} and GNAP {{?RFC9635}}
  let clients request narrowly scoped access which limits the damage a leaked credential
  can do.  LEAK does not propose to define permission models.

* **API key formats**: Some services design key formats with recognizable prefixes and
  checksums so that secret scanners can identify them.  Standards for generating API keys,
  or for deriving meaning from them, are out of scope.


# Conventions and Definitions

{::boilerplate bcp14-tagged}

API key - any informally issued token or secret that serves as a bearer token.
"Bearer token" is defined in {{?RFC6750}}.

Service - the issuer of an API key, and the party that uses that API key to decide
how to allow requests that consume resources or need access.

Client - the holder of the API key, the party that provides the API key when
requesting resources or services.

Rotation - the practice of creating a new key along with (in time) revoking the old
key. This can be done for API keys, OAuth client secrets, or other credential types.

Duplication - the practice of creating multiple keys with the same access rather than
just copying one key. Although a duplicated key may be used in a way that is effectively
delegation, there is no assumption of delegating a subset of permissions, nor can the
key user unilaterally delegate with key duplication.  The key issuer is the one who
duplicates a key.  Other words like "fork" and "clone" are equally confusing, with
different people assuming different meanings when "forking API keys" is suggested.

# Patterns of Use

These patterns of use are generalized use cases.  A client or service may meet more than one
pattern at the same time.


## The Minimum Viable Auth Trap


Small organizations just trying to build something can add simple API keys to a service
in a day.  They may do this before finding "market fit" for an idea or before even
charging for a service.  Getting beta customers to sign up for an account and use an API
key has low friction, and still allows the innovator to track what API calls are being
used by which accounts.

As the service becomes more popular, there's never a good time to stop using API keys,
even if some customers start to demand something more secure.

What is needed for this company to adopt better API security is a system that
allows them to offer better
solutions alongside API keys, without incurring a large cost in communications and migration.
Moving an entire customer base from static API keys to certificates would involve a long
communication and migration assistance project.  The service needs to explain to
customers why they need to move from API keys, how to get a certificate, how to
share that certificate, and what the transition looks like in the middle (the customer
hoping that the API keys continue to work while they're figuring out certificates).


Interestingly, some companies decide to deploy a whole new API with better security at the same time
(commonly called the "second system" approach).  The service may inform customers of the need to
use a better security architecture when the customer starts to use the new API: without
adopting the better security architecture, the customer cannot use the new API,
forcing the move eventually.  This migration may be painful and take years.
Technically it's not necessary to tie a new security mechanism
to a full new API so we should interrogate why companies decide to do this. It may be an
economy of options and communications, supporting fewer combinations of
features, and communicating one important upgrade opportunity rather than have to run multiple
communication campaigns.

The ability for clients to interoperably discover how to access an API most securely would improve
this situation.  It would make it more clear that there's a security upgrade path
in place as soon as it is deployed.  Rather than tying new security mechanisms to a new API or
to a years-long migration effort,
services would be able to iteratively add better security mechanisms and offer them to the
customers ready to adopt those mechanisms.  Rather than wait
for a migration communications plan, clients could discover the better security mechanisms
were available and choose to use them.

The features that would help a service company in this pattern:

1. An interoperable discovery mechanism that allows the service to offer both API keys and mTLS,
   and clients can check the discovery mechanism and learn about the better option any time,
   rather than have to learn through a communication campaign.

2. An interoperable mechanism to bootstrap from API keys to mTLS, so that
   clients can take advantage of the better option through automated approaches rather than
   manual Web pages.

What success looks like for a growing company is being able to add support for discovery
and better security options at any time.  Even the first company to adopt these features
may benefit by having the upgrade path with useful iterative steps clearly laid out in a standard,
rather than have to think through from first principles how to start the project.
It would be very successful if the interoperable discovery and bootstrapping
mechanisms were widespread enough that the company's clients already have tooling in
place to scan options and upgrade approaches without having to work through support or
manual Web pages.



## The Minnows and Whales

In this service-side pattern, imagine an API service with multiple usage/pricing tiers
and multiple security frameworks including API keys as well as OAuth.
Customers who are on the "free" tier and don't use the API very much may never reach their
API usage limits.  They may not care very much
about the security of their account access, and care more about how easy it is to set up,
so they tend to use API keys.
Customers who use the service a great deal and pay more also risk more if their account
is used improperly.  Extra spend from a leaked key may be hard to track and so this profile
of customer tends to use the OAuth system.

The problem for the service handling customers of both profiles is that customer needs
shift over time and can shift quickly.  A customer who begins with the free tier for a prototype
can then decide to deploy and quickly scale usage, spend and risk exposure.  Having to talk
that customer through a process of migrating from API keys to a better solution is a support
cost that the service would like to reduce, and a learning process that takes time and resources
the customer would rather not spend.   The customer could also decide to level up at a time
that's unpredictable to the service: when anticipating and preparing for usage growth,
in the middle of a growth surge when they have the least time to spend with service support,
or after growth has stabilized.

The features that would help a service with customers of different size and risk levels:

1.  An interoperable discovery mechanism that allows the service to offer both
    API keys and support for standards such as OAuth,
    so that clients ready to shift to OAuth can find out the options.

2.  An interoperable mechanism to bootstrap from API keys to OAuth, so that client software
    can do this bootstrapping rather than read Web pages and work with support.


API services also typically handle customers with different industry compliance requirements
or different security posture maturity.  The case where some customers prefer
the low-effort solution (API keys) and other clients prefer the high security option is
analogous to the above situation, and client needs can shift quickly.  Picture the client that
needs SOC/2 approval for their own sales deals and commit to SOC/2 on a tight timeline.
Suddenly that client is in a rush to follow better API usage
practices that their auditor will be able to review and confirm, is juggling a dozen other
changes at the same time, and will be calling the service support folks urgently if transitioning
from API keys is not easy and obvious.

What success looks like for this company is being able to offer a set of interoperable
choices that let the customer decide when to move along the ladder to better options.
If support becomes widespread and customers are supported by libraries and proxies that
help manage API keys and credentials, then having customers move to better solutions
becomes even easier.  Overall, the service company can
reduce support costs while handling both minnows and whales.


### The Harm-Reduction View

It's a vivid example but an appropriate one: harm-reduction among needle users, when
they're not going to stop using needles, involves giving them free clean needles.
It may be distasteful to those who prefer zero needle use, but is accepted as a way of
protecting people from some of the worst costs of their own behavior as well as
reducing healthcare service provider expenses.

The analogy can be directly extended: allowing a low-cost interoperable way to exchange
API keys could reduce harm as long as parties continue using API keys.

This is a pattern that ultimately looks the same as "Minnows and Whales":  The service knows
some of its users want API keys due to their simplicity and decides to continue
offering API keys, but has an interest in reducing service support costs.  The
same features offer the same kind of success: the company that offers API keys
with rotation is offering some protection to those of its customers who do use
API keys.

Success also increases as tools and services that support key rotation emerge,
such as key stores, provisioning scripts, credential brokers (see below)
and compliance scripts.


## The Flood Drill

This is an API client pattern that showcases more directly than the above patterns that
there is client need for the same features that services need.

Like a "fire drill", a leaked API key can involve many people suddenly tasked with
urgent work.  In many scenarios multiple API keys can be
leaked at the same time (compromised access to a server's keys, stolen laptop,
debug log messages accidentally holding request headers, or employees found to be fraudulent),
worsening the "flood drill" and requiring several service Web sites to be consulted
for key rotation possibilities.  Any of the leaked keys may be used by multiple
clients.

When the key issuing services don't allow for multiple valid keys at the same time,
the synchronization of key issuing and storing the new keys must be planned to avoid
downtime.  It may be difficult to find and replace every instance of every leaked key.
When the old keys are revoked, some systems may be found still using the old keys.

Features that would help the client organization:

1. Service supporting multiple API keys so that the client can avoid sharing API keys, and
  when replacing leaked API keys each one can be tackled and fixed in one spot.

2. Support for overlap between issuing a new key and revoking the old one allows
  the client organization to fix as many API keys as they can find with less
  synchronization stress.

3. Service support for API key information/administration would help the client
   organization to discover which keys are still valid, and ideally which
   keys are still actively used.

4. Rotation automation would limit the scope of damage in most cases, reducing
  the number of current/valid keys in the leak.

What would success look like:

Automatic rotation of API keys will reduce the severity of many leak events,
because many of the leaked keys will already no longer be valid.  Furthermore,
the automation may be usable to rotate API keys on demand rather than wait for
the end of the normal usage period.  This would turn a manual and rare process
into an automated and well-tested process.  Ideally the automation includes
some feature that can be used to ensure zero down-time - there are multiple approaches
that would allow key rotation, including the validity overlap feature.

Support for key duplication similarly will reduce the severity of leak events.
If one server or developer laptop is compromised, ideally only the keys issued
to that server or developer are leaked, and keys issued to other servers or
other developers don't need to be urgently rotated.

Together, these systems can make this kind of emergency response much less
frantic and reduce the likelihood of errors.

To the extent that migration to better mechanisms is aided by discovery features
mentioned elsewhere, this
would also reduce the severity of many kinds of data breaches.  A breach of a
request log with unredacted request headers may have privacy consequences,
but at least if OAuth/DPop or mTLS were used with those requests no API keys
need to be rotated as a result.

## The Credential Broker

Credential-injecting egress proxies, a.k.a. client-side credential brokers,
may be used to protect client software and AI agents from leaking their API keys.
The proxy uses the service-issued API keys and issues fresh "proxy-issued"
API keys to the client.  It then limits use of proxy-issued API keys to only the appropriate
source, by limiting to traffic originating from IP address, virtual machine or container.
A leaked proxy-issued key is not usable from other locations on the Internet, and the real
keys are kept in the proxy's store only.  Such proxies may not be usable when
end-to-end encryption is desired, but in an organization where control of
spend with API keys to expensive services is of greater importance than end-to-end
security, clients can be configured to use the proxy as if it were the end-service,
and the proxy can use encryption and good key practices when it acts as a client.
Proxies can provide other auditing, debugging and security benefits with advanced logging,
imposing internal usage limits, and notifying staff about unusual events.

Two of the risks for setting up and operating credential brokers are concentrated
exposure and provisioning.   Concentrated exposure is a risk because the credential broker
holds enough keys to be a particularly attractive target.  Provisioning is a risk
because when a key is initially provided to the proxy by staff pasting it in,
there's no knowing where else that key might be saved or copied to before or after.

The features that would help credential brokers reduce these risks

1.  A standard way to provide API keys when those are used

1.  An interoperable discovery mechanism to find out if API services it proxies
    can rotate keys.

2.  An interoperable protocol to acquire a new API key and retire an old one.

3.  An interoperable discovery mechanism to find out if a service supports
    bootstrap to better credentials

4.  An interoperable way to bootstrap from an API key to better credentials

Success for credential brokers looks like reducing
some of the risks or costs they incur, without breaking their basic approach.
The concentrated exposure risk is reduced via frequent rotation, because even
an exposed key will soon be rotated and illicit usage of it will be stopped.
The provisioning risk is reduced for any rotatable key, because the credential
proxy is able to rotate a new key immediately to make sure it is "clean" and
can't be used by any other parties.

While naive clients can be configured to connect to the appropriate proxy
rather than directly to the API service and work without change (they can even
continue to send an obsolete API key if the connection is secure), more
sophisticated clients can continue to use API keys with the credential broker as well.
A sophisticated client that is able to rotate keys can rotate its broker-issued
keys, for whatever that is worth, if the broker supports a key rotation standard.

A credential broker is also in a good position to swap API keys for asymmetric
keys or credentials.  The credential broker again serves its purpose of centralizing
and monitoring important credentials, in this case aquiring certificates and saving
private keys centrally rather than have every product, client, script and micro-service
in the organization figure out how to do this.

Success in this scenario means that the company running credential brokers for
its most expensive APIs can make sure that API keys are used well and replaced
with better credentials when possible, simply by running well-tested and interoperable
proxy software that may be available (as it is today) off-the-shelf.  Providers
of that software will be able to support more APIs and more automation for
operators of their proxies.

## The Secret (Key) Agent

AI agents have been mentioned above: credential brokers are already used to
protect AI agents from API key leaks and/or from overuse of expensive APIs.  AI
is putting new stress on API key security, because of the cost of APIs used by
prolific agents, because of the risk of AI itself leaking keys,
and because end-users frequently find
API keys a reasonably usable way of giving access to an AI tool or agent.

It does seem reasonable, however, to build API key management and secure storage
management into the harnesses that manage and limit damage of AI usage (especially
as many organizations and users will not run a credential broker).
With a harness, the key need not be visible to the AI - when the AI attempts to
access disk storage where a key is stored, the harness prevents it.  When the AI
attempts to access an API, the harness adds the API key before actually making the
network request.

Features that would help harnesses manage API keys even better:

1.  An interoperable discovery mechanism to find out if the API service can rotate
    keys.

2.  An interoperable protocol to acquire a new API key and retire an old one.

As long as harnesses are doing API key management, they might
easily also support API key rotation or bootstrapping to more secure mechanisms.  Because
a user might try to use any random or new API with an AI tool or agent, discovery is especially
critical.  Rotation also means that even if the user enters the API key directly into
the AI tool or agent, the harness can replace that key with a new one that the AI tool
has never seen.


## The External Service

A client of an API service is offered a companion service product: an automation
platform, a CRM integration, a business intelligence or monitoring tool. The companion
service, run by a third party in a SaaS model, needs to call the service API on the
client's behalf, unattended, for months. The API customer pastes a key into the
third-party service's settings page.

Although in principle OAuth is the better answer to delegated access like this,
it only works if the API service has committed to OAuth support.  Also, in practice
this only works if the third-party SaaS platform has been able to register with the
API service and get a client_id etc.  Although useful work is being done to help
that kind of provisioning challenge, the "long tail" of smaller APIs and/or smaller
third-party services will continue to use API keys for this purpose.

Other patterns exist with the same ultimate shape:  clients that can't handle an
OAuth flow, as when no redirect-URL may be hosted (IoT devices, spreadsheet plugins,
cron jobs, no-code tools), assuming the API service does not support device grants
{{?RFC8628}} or when device grants are inappropriate.

As long as situations like this exist, they can be marginally improved by:

1.  The third-party service is able to use a discovery mechanism to see if it
    can use API keys, duplication, and rotation features.  In particular,
    note that anonymous access to discovery endpoints would be useful.

2.  An interoperable mechanism to duplicate keys, so that the third-party service
    can use its own key.  Consider whether third-party service can use an initially
    provided key to make its own duplicate and scrub the original from its memory.

3.  An interoperable mechanism to rotate keys, usable by the third-party service.

4.  Key management features, so that the direct customer of the API service can see
    how its duplicated keys are used.


Success for the API account holder means that third-party services are able to operate with API key
access with less risk to the API account holder.  Any breach in the third-party service
will have less scope for damage if key duplication is used well.  Key rotation also
reduces the scope for damage.

Success for the third-party service is also meaningful.  The third-party service's
reputation and the ability for its customers to trust it with API keys depend on
features that increase automation, reduce support costs, and reduce risk.  In particular,
key duplication is critical.  Without duplication, when the API client organization
is following up on an API key leak and revoking keys, the third-party service may
be forgotten and its service start to fail without notice, requiring customer
notifications and customer support.


## The Legacy Server Situation

TODO The service doesn't want to touch the legacy server code... standing up an in-house
intermediary/proxy should be possible

should also be possible to provide libraries or proxies that do this in a broadly
interoperable fashion

## The Compliance Crush

This client pattern shows up when a user of APIs, e.g. sending sensitive
messages with a messaging API and sensitive documents to a PDF converter service,
decides to get a security certification to land an important contract or client
(this is _always_ a rush).
Since security criteria often require such a company to use certificates or
asymmetric secrets where possible, the company now has to discover which of the
dozen or more services they use support something better than API keys and migrate
their own code.  When forced to use API keys, compliance criteria may require the
company to rotate static keys on a schedule.  Finally, the compliance criteria
may require "no shared credentials" which API keys often are.

During the compliance audit, companies may need to find out where all their
API keys are used and how old they are.  The company may need to show evidence
of following available secure practices.  For ongoing work to maintain compliance,
the company may need to schedule time and assign a person to monthly manually visit different API
sites, issue new keys, copy them into different vaults and secret stores, and
then deactivate the old keys.

The features that would help:

1.  An interoperable discovery mechanism to find out if something better than
    API keys is available, supported on as many API services as possible

2.  An interoperable protocol to acquire a new key and retire an old one, for
    any service this client uses that only supports API keys

3.  An interoperable protocol to delegate API access rather than
    share an API key across multiple services, on any service this client uses
    that only supports API keys

4.  An interoperable protocol to show what API keys are issued to the client
    and when the key was issued, on any service this client uses that only
    supports API keys.  Even better would be seeing when each key was last used.

5.  Interoperable bootstrapping protocols to bootstrap from API keys to
    credentials or asymmetric keys, on any service that this client uses that
    supports those approaches

What success would look like:

The client's compliance work becomes easier with every API they use that
supports automatic key rotation and key administration.  Even just one API
with automatic key rotation means that compliance audits can be shown the
successful operation of a key rotation script and nobody needs to do that
manual rotation every month.

With each additional key management feature on each additional API that this organization uses,
compliance gets easier and more robust.  The client can write its own
scripts to rotate keys monthly, and use AI agents to bootstrap to certificates
and/or OAuth where available.

With enough adoption, success would mean the availability of off-the-shelf
software that scans for best available approach and recency of rotation.
The compliance auditors may also be able
to run scripts -- either scripts that confirm what approaches are available
to the client, or scripts that produce an output that is used to demonstrate
compliance with criteria requiring rotation or non-shared credentials.  In the
ideal situation, compliance would be both achievable and demonstrable through
automated mechanisms.

Note that being able to rotate OAuth client secrets ALSO would work well here,
as OAuth client secrets may also be shared credentials.


# Collected Requirements

## Incremental Deployment Requirements

A solution meeting these requirements helps services and their clients improve
security step by step without as much coordination.

### Interoperable Discovery of API Key and Alternate Mechanism Support

TODO Reference the patterns that need this

### Interoperable Bootstrapping from API Key to Better Mechanism

TODO Reference the patterns that need this

Explain both the OAuth bootstrap requirements and the mTLS bootstrap requirements probably

## Harm Reduction Requirements

### Interoperable API Key Rotation

TODO Reference the patterns that need this

### Key Duplication

TODO reference the patterns that need this

# Security Considerations {#security}

## Attacker Rotation of Keys

Astute readers may have noticed that a requirement to rotate keys without authenticating an
account holder (e.g. in the Harm Reduction section)
allows any attacker knowing the key to rotate it and the legitimate key holder
does not learn what the replacement key is.  This choice is intentional.

Case 1a:  The attacker decides to rotate the key, and the rotation service automatically (whether
immediately, or after a transition period) invalidates the older key.  The useful outcome here
is that the legitimate key holder finds their systems stop working rather than continue working
with an active attacker holding the key.  The legitimate key holder will have to follow key
recovery procedures (e.g. Web forms with )

Case 1b: The attacker decides to get a replacement key, and the rotation service does not
automatically invalidate the older key.  The rotation service should be recommended to both
provide key listing endpoints and send email notification to the real account holder that a
new key has been provisioned.

Case 2: The attacker just uses the leaked key and does not replace or rotate it.  The outcome
here is no worse than before key rotation was introduced.

Drafts and protocol proposals offering key-bearer key rotation or key rotation will have to make the
appropriate recommendations to ensure that the new key is visible to the legitimate key holder,
such that key rotation is an improvement to overall security posture even when a key is leaked.

## Usability of key rotation

TODO Think about how when a third-party service, credential broker or agent harness decides
to start rotating keys, the key it was initially given gets revoked.  Will the user
be surprised by this?  Is this approach going to be rejected because it's too likely
that rotating this key will break other things?  Duplication would help... explain how

# IANA Considerations {#iana}

This document has no IANA actions.


--- back

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
