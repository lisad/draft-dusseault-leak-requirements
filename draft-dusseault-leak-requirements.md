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
as a simple method to tie API requests to accounts or usage limits.  Since
API Keys are bearer tokens, a leaked API key can be used for the same access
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




# Conventions and Definitions

{::boilerplate bcp14-tagged}



# Security Considerations {#security}

TODO Security


# IANA Considerations {#iana}

This document has no IANA actions.


--- back

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
