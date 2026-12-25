---
layout: default
title: Installation
nav_order: 4
---

# Installation

## Install the IBM SecretServer Add-on for Splunk

- Get the IBM SecretServer Add-on for Splunk by downloading it from [Splunkbase](https://splunkbase.splunk.com/app/5029/) or browsing to it using the app browser within Splunk Web.
- Determine where to install this add-on in your deployment, using the tables on this page.
- Complete your installation.

## Distributed deployments

### Where to install this add-on

See [Where to install Splunk add-ons](https://docs.splunk.com/Documentation/AddOns/released/Overview/Wheretoinstall) for the general rules.

| Splunk platform component | Supported | Required | Comments |
| ------------------------- | --------- | -------- | -------- |
| Search Heads              | Yes       | Yes      | Install this add-on to all search heads. |
| Indexers                  | Yes       | Optional | Required for index-time parsing if the data is not coming from a heavy forwarder. |
| Heavy Forwarders          | Yes       | Optional | Required for index-time parsing when the data goes through a heavy forwarder. |
| Universal Forwarders      | No        | No       | Parsing does not run on universal forwarders. |

### Distributed deployment compatibility

| Distributed deployment feature | Supported | Comments |
| ------------------------------ | --------- | -------- |
| Search Head Clusters           | Yes       | You can install this add-on on a search head cluster for all search-time functionality. |
| Indexer Clusters               | Yes       | |
| Deployment Server              | Yes       | Supported for deploying via Deployment server |

## Installation walkthroughs

- [Single-instance Splunk Enterprise](https://docs.splunk.com/Documentation/AddOns/released/Overview/Singleserverinstall)
- [Distributed Splunk Enterprise](https://docs.splunk.com/Documentation/AddOns/released/Overview/Distributedinstall)
- [Splunk Cloud](https://docs.splunk.com/Documentation/AddOns/released/Overview/SplunkCloudinstall)
