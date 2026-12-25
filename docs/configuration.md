---
layout: default
title: Configuration
nav_order: 5
---

# Configuration

## Splunk

- Configure a new index (e.g. pam) for the new logs

### Receiving syslog on Splunk

{: .important }
> It's recommended to use a separate and dedicated syslog solution (e.g. rsyslog, syslog-ng, etc).

- Configure a new network input (e.g. port 514) pointing to the new index using the `ibm:secretserver:cef` sourcetype

### Monitoring log files

- Configure a new file monitor input pointing to the new index using the `ibm:secretserver:cef` sourcetype

## IBM SecretServer

- Configure syslog outputs in CEF format

For more information please refer to the [IBM SecretServer documentation](https://www.ibm.com/support/knowledgecenter/).
