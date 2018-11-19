# Intro to BGP Flowspec

## What is, and isn't, Flowspec
RTBH is a simple "drop traffic to this destination".  Period.  No nuance, no subtlety.

Flowspec uses Netflow-style filters ("types"), and based on customized matches of those types, can assign a specific action using specific BGP communities.  Traffic can be rate-limited, sampled, redirected, or have its DSCP value modified.

## Providers using Flowspec
<http://news.level3.com/2016-09-12-Enterprises-Struggling-to-Defend-Against-DDoS-Attacks-Now-Benefit-from-Enhanced-Mitigation>

<https://pc.nanog.org/static/published/meetings/NANOG71/1447/20171003_Levy_Operationalizing_Isp_v2.pdf>
