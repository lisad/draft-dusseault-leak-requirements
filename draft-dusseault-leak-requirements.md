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

...

--- abstract

Web APIs (Application Programming Interfaces) very frequently use "API Keys"
as a simple method to tie API requests to accounts or usage limits.  Web API Keys
are opaque to the client. The client includes the API Key in a request header or other request
location, and the service uses the API Key to decide what limits to apply as well as for
possibly any other purposes (logging, billing).

Since API Keys are bearer tokens, a leaked API key can be used for the same access
as the legitimate key holder.  API keys that never rotate become increasingly
vulnerable to leaks and improper usage over time.  However, because API keys
are issued by the API server and no widely interoperable standards exist
to rotate API keys at the server's will, clients instead become responsible
for rotating API keys or dealing with replacement if an API key leaks.  This
becomes a job for manual intervention and all the risks that come with
non-standard, manual processes.

This document aims to outline the use cases for API key rotation and also
for API key replacement with better mechanisms.  For each use case, we
discuss what success looks like.  In many cases, we have a ladder for increasingly
meaningful successes. This should lead to certain behavioral requirements to
inform the work on key rotation and key replacement standards, as well as
motivating the work in the first place.

--- middle

# Introduction {#intro}

API keys have been around since 2000, with early instances of the pattern
called "Developer ID" (eBay XML/SOAP API), "license key" (Google SOAP search API) or
"Developer Token" (Amazon e-commerce API).  The name "API Key" became common
in 2004-2005 during the Web 2.0 mashup boom.

It may not be useful to try to define whether an API key is identifying
an account, an application, or is a password or an access token.  API keys have been adopted
as a common and low-barrier approach to solve rate and access limiting problems.

Some API keys are extremely broadly exposed.  Advertising and tracking platforms
ask that API keys or account IDs be included in javascript downloaded by browsers, so that browser
activity can be tracked against the organization that the key was issued to.  Once
downloaded by browsers, those "keys" can be learned by anybody.  Misuse
of these tracking keys may not disadvantage the organization the key was issued to (for
example, an improperly used ad hosting key may credit the organization with more ad traffic and
thus more ad revenue than it would properly be due).  Setting these nearly-public keys aside,
it is clear that other API keys are meant to be secret.  In many cases, API key leaks can
lead to the key holder being improperly limited or billed, or the API service losing
revenue opportunities or tracking accuracy.

Best practice for secret API keys has developed somewhat.  Adding "api_key"
parameters to URLs is not recommended, as it causes those api_key values to be leaked not only
to the entity to whom the URL was served, but also any other entity viewing cache logs
or traffic logs containing URLs.    It's considered better  to include an API key in an Authorization header,
as described in the documentation for the "Django REST Framework API Key" library among other places.
It's also considered good practice to use a proper random key generation algorithm,
to store hashes of keys so they can't be learned even if the provider's DB is breached,
and to protect all traffic over HTTPS so that the requests with API keys are
encrypted in transit. These measures do limit API key exposure and are good ideas that are
unilaterally in the hands of the API developer.

Rotation would also limit API key exposure but is not as commonly implemented.  Despite
the well-known costs and risks, static API keys (ones that do not expire) may last a
surprisingly long time, because rotation may be even more costly.  An informal investigation
at a meeting found the longest-lived API key still in use on the laptops in the room
was eight years old.  It's hard for anybody to be certain that a key that's been in
use for eight years has not leaked despite the issuer's best efforts to not store
the key, to not send the key over unencrypted transport, and to never include it in
URLs.  The client must also treat the key with even more care because they don't
have the option to store only a hash of the key.

Depending on the use case, security experts may be able to recommend significantly
better approaches than API keys.  When a solution is needed to authorize access to private resources
to a third party, OAuth is better than sharing an API key.  When it is desirable to
exactly identify the client making a request, rather than issue it an API key, it
would be better for the server to accept mTLS.
Many of the Web's most important and commonly used APIs are protected with
these and other secure solutions.  Large companies with cloud services and modern e-commerce APIs, or
expensive services with corporate budgets, can also afford to (or cannot afford not to)
deploy better solutions than simple persistent API keys.

However, API keys continue to dominate over OAuth usage in API surveys (for example, Serbout et al,
2025, who surveyed 270,564 distinct OpenAPI APIs) and mTLS usage is even lower.
It's true that calculating by usage levels would be expected to show better
solutions used at higher rates than counting by service.  Yet counting by service
allows us to realize the length of the "long tail" of Web APIs: the many APIs
hosted by small companies and other organizations.
Those organizations have the libraries and service software packages to be able to use
OAuth, mTLS or another better solution, but most still use API keys.

The "LEAK" effort -- Limit Exposure of API Keys -- is intended to address the long-tail
of continuing static API key usage.
This requirements document aims first to identify and explain some of the gaps
and coordination problems that are impediments to adopting better security than API keys.
We also examine some features that would allow API keys to be used in
better ways.





Serbout: Muñoz Hurtado, D. C., Serbout, S., & Pautasso, C. (2025). Mining Security Documentation Practices in OpenAPI Descriptions. In 2025 IEEE 22nd International Conference on Software Architecture (ICSA) (pp. 119–130). IEEE.

Demir, N., Vekaria, Y., Smaragdakis, G., & Durumeric, Z. (2026). Keys on Doormats: Exposed API Credentials on the Web. In Proceedings of the 2026 ACM SIGSAC Conference on Computer and Communications Security (CCS '26) (pp. 1–14). ACM

# Conventions and Definitions

{::boilerplate bcp14-tagged}

API key - any informally issued token or secret that serves as a bearer token.

Service - the issuer of an API key, and the party that uses that API key to decide
how to allow requests that consume resources or need access.

Client - the holder of the API key, the party that provides the API key when
requesting resources or services.

# Patterns of use

These patterns of use are generalized use cases.  A client or service may meet more than one
pattern at the same time.


## The Prototype-to-Profit Trap: shipping minimum viable auth


Small organizations just trying to build something can add simple API keys to a service
in a day.  They may do this before finding "market fit" for an idea or before even
charging for a service.  Getting beta customers to sign up for an account and use an API
key allows the innovator to track what API calls are being used, at what volume, by
which accounts, with minimal friction for the clients.

As the service becomes more popular, there's never a good time to stop using API keys.

What is needed for this company to adopt better API security is a system that allows them to offer better
solutions alongside API keys, without incurring a large cost in communications and migration.
With present technologies, a company that decided to start moving its customer base from
static API keys to mTLS would have to deploy mTLS capability, then begin a long
communication and migration assistance project.  Customers need to have explained to them
why they need to move from API keys to another system, how to get a certificate, how to
share that certificate, and what the transition looks like in the middle (the client
is probably hoping that the API keys continue to work while they're testing out the
mTLS approach).


Some companies decide to deploy a whole new API with better security at the same time
(commonly called the "second system" approach).  The service may inform customers of the need to
use a better security architecture when the customer starts to use the new API.  This
migration may be painful and take years.  Technically it's not necessary to tie a new security mechanism
to a full new API so it's not clear why companies decide to do this. It may be an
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
It would be very successful indeed if the interoperable discovery and bootstrapping
mechanisms were widespread enough that the company's clients already have tooling in
place to scan options and upgrade approaches without having to work through support or
manual Web pages.

## The minnows and whales

As one example, let's take a commercial API service with multiple usage/pricing tiers
and multiple security frameworks including API keys as well as OAuth.
Customers who are on the "free" tier and don't use the API very much may never reach their
API usage limits.  They may not care very much
about the security of their account access, and care more about how easy it is to set up,
so they tend to use API keys.
Customers who use the service a great deal and pay accordingly risk more if their account
is used improperly.  Extra spend from a leaked key may be hard to track and so this profile
of customer tends to use the OAuth system.

The problem for the company handling customers of both profiles is that customer needs
shift over time and can shift quickly.  A customer who begins with the free tier for a prototype
can then decide to deploy and quickly scale usage, spend and risk exposure.  Having to talk
that customer through a process of migrating from API keys to a better solution is a support
cost that the service would like to reduce, and a learning process that takes time and resources
the customer would rather not spend.   The customer could also decide to level up at a time
that's unpredictable to the service: when anticipating and preparing for usage growth,
in the middle of a growth surge when they have the least time to spend with service support,
or after growth has stabilized.

The features that would help a service company with customers of different size and risk levels:

1.  An interoperable discovery mechanism that allows the service to offer both API keys and OAuth,
    so that clients ready to shift to OAuth can find out the options.

2.  An interoperable mechanism to bootstrap from API keys to OAuth, so that client software
    can do this bootstrapping rather than read Web pages and work with support.


API services also typically handle customers with different industry compliance requirements
or different security posture maturity.  The case where some customers prefer
the low-effort solution (API Keys) and other clients prefer the high security option is
analogous to the above situation, and client needs can shift quickly.  Picture the client that
suddenly needs SOC 2 approval to sell to a big account and promise they'll have it next
month in time to close the deal. Suddenly that client is in a rush to follow better API usage
practices that their auditor will be able to review and confirm, and in the middle of a dozen other
changes at the same time, and will be calling the service support folks urgently if transitioning
from API keys is not easy and obvious.

What success looks like for this company is being able to offer a set of interoperable
choices that let the customer decide when to move along the ladder to better options.
If support becomes widespread and customers are supported by libraries and proxies that
help manage API keys and credentials, then having customers move to better solutions
becomes even easier.  Like the "prototype-to-profit" situation, the service company can
reduce support costs while handling both minnows and whales.

## The Flood Drill - when a leak becomes a flood

This is an API client pattern that showcases more directly than the above patterns that
there is client need for the same features that services need.

* TODO: Expand on what happens when an API key is used in more than one place, and the
client discovers that it has leaked.

* TODO: make sure to explain how much it helps to support multiple API keys.  one service can
be deployed with a new key without breaking the old service.

## Reducing support costs

A company hosting a service wishes to reduce its support costs, and it supports both
API keys and other better mechanisms.  Explain how discovery, key rotation and upgrade
paths help this company.

## The secret (key) agent

TODO Rather than give passwords to agents, API keys.  Why?  And how can they rotate?

## The non-standard client architecture

TODO Some situations nearly force API keys.  The client is using a 3rd party service but needs
to give that 3rd party service long-term access?   Is this legit?

## The harm-reduction approach

It's a vivid example but an appropriate one: harm-reduction among needle users, when
they're not going to stop using needles, involves giving them free clean needles.
It may seem distasteful to those who prefer abstinence, but is accepted as a way of
protecting people from some of the worst costs of their own behavior as well as
reducing service-provider (healthcare) expenses.

The analogy can be directly extended: allowing a low-cost interoperable way to exchange
API keys could reduce harm.

The features that would help:

1.  An interoperable discovery mechanism to find out if API keys are supported and if so,
    is rotation of API keys also supported.

2.  An interoperable protocol to acquire a new API key and retire an old one.

The solutions must be simple enough that even parties that depend heavily on API keys
and are not ready to migrate off them can at least add rotation of API keys.  Some
constraints here:

* In case the client can add key rotation to an automation service (such as GitHub Action),
  rotating the API key should not require authenticating as an account holder, but simply
  providing the old API key.

Success would look like a company offering an API being able to offer key rotation
without losing any customers.  It would be a great success if key rotation were built
into client tools (3rd-party cybersecurity tools like key stores
and firewall proxies) and by installing one of these tools the client automatically
gains key rotation without having to change any habits.

## The legacy server situation

TODO The service doesn't want to touch the legacy server code... standing up an in-house
intermediary/proxy should be possible

should also be possible to provide libraries or proxies that do this in a broadly
interoperable fashion


# Collected Requirements

## Interoperable Discovery of API key and alternate mechanism support

TODO Reference the patterns that need this

## Interoperable bootstrapping from API key to better mechanism

TODO Reference the patterns that need this

Explain both the OAuth bootstrap requirements and the mTLS bootstrap requirements probably


## Interoperable API Key Rotation

TODO Reference the patterns that need this


# Security Considerations {#security}

## Attacker rotation of keys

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


# IANA Considerations {#iana}

This document has no IANA actions.


--- back

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
