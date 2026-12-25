---
layout: default
title: Sourcetypes
nav_order: 6
---

# Sourcetypes

## ibm:secretserver:* (all matching sourcetypes)

| Fields | Source |
| ------ | ------ |
| `log_format`, `vendor`, `product`, `product_version`, `event_id`, `event_type`, `log_level_id`, `message` | Extraction `ibm_secretserver_basefields` |
| `category`, `severity`, `event_description` | Lookup `ibm_secretserver_events` on `event_code` |
| `action` | Lookup `ibm_secretserver_actions` on `vendor_action` |
| `log_level` | Lookup `ibm_secretserver_log_level` on `log_level_id` |
| `dest` | Calculated: `coalesce(dest_host,dest_name,dest_ip)` |
| `src` | Calculated: `coalesce(src_host,src_name,src_ip)` |
| `dvc` | Calculated: `coalesce(dvc_host,dvc_name,dvc_ip)` |
| `app` | Calculated: `"ibm:secretserver"` |
| `vendor` | Calculated: `"ibm"` |
| `product` | Calculated: `"secretserver"` |
| `vendor_product` | Calculated: `"IBM SecretServer"` |

## ibm:secretserver:cef

Events are routed to a more specific sourcetype at index time:

| Sourcetype | Matches |
| ---------- | ------- |
| `ibm:secretserver:user` | <code>&#92;&#124;&#40;&#63;:USER&#124;NO&#95;PERMISSION&#124;PASSWORD&#95;CHANGE&#41;</code> |
| `ibm:secretserver:secret` | <code>&#92;&#124;SECRET</code> |
| `ibm:secretserver:system` | <code>&#92;&#124;System Log&#92;&#124;</code> |
| `ibm:secretserver:configuration` | <code>&#92;&#124;CONFIGURATION</code> |
| `ibm:secretserver:backup` | <code>&#92;&#124;Backup</code> |
| `ibm:secretserver:domain` | <code>&#92;&#124;DOMAIN</code> |

```conf
TIME_PREFIX = rt=
TIME_FORMAT = %b %d %Y %H:%M:%S
MAX_TIMESTAMP_LOOKAHEAD = 23
SHOULD_LINEMERGE = true
LINE_BREAKER = ([\n\r]+)
```

## ibm:secretserver

| Fields | Source |
| ------ | ------ |
| `log_format`, `vendor`, `product`, `product_version`, `event_id`, `event_type`, `log_level_id`, `message` | Extraction `ibm_secretserver_basefields` |
| `file_name`, `file_type`, `file_id` | Extraction `ibm_secretserver_file` |
| `src_ip` | Extraction `ibm_secretserver_srcip` |
| `domain`, `user` | Extraction `ibm_secretserver_user` |
| `vendor_action` | Extraction `ibm_secretserver_vendor_action` |
| `category`, `severity`, `event_description` | Lookup `ibm_secretserver_events` on `event_code` |
| `action` | Lookup `ibm_secretserver_actions` on `vendor_action` |

## ibm:secretserver:configuration

| Fields | Source |
| ------ | ------ |
| `log_format`, `vendor`, `product`, `product_version`, `event_id`, `event_type`, `log_level_id`, `message` | Extraction `ibm_secretserver_basefields` |
| `src_user_id`, `src_user` | Extraction `ibm_secretserver_src_user` |
| `object_attrs_list`, `object_attrs`, `object_attr_from`, `object_attr_to` | Extraction `ibm_secretserver_object` |
| `src_ip` | Extraction `ibm_secretserver_srcip` |
| `vendor_action` | Extraction `ibm_secretserver_vendor_action` |
| `dest` | Calculated: `lower(host)` |
| `dvc` | Calculated: `lower(host)` |
| `user` | Calculated: `lower(src_user)` |
| `object_category` | Calculated: `"configuration"` |
| `status` | Calculated: `if(isnull(object_attr_to),"failure","success")` |
| `category`, `severity`, `event_description` | Lookup `ibm_secretserver_events` on `event_code` |
| `action` | Lookup `ibm_secretserver_actions` on `vendor_action` |

## ibm:secretserver:system

| Fields | Source |
| ------ | ------ |
| `log_format`, `vendor`, `product`, `product_version`, `event_id`, `event_type`, `log_level_id`, `message` | Extraction `ibm_secretserver_basefields` |
| `category`, `severity`, `event_description` | Lookup `ibm_secretserver_events` on `event_code` |
| `action` | Lookup `ibm_secretserver_actions` on `vendor_action` |

## ibm:secretserver:secret

| Fields | Source |
| ------ | ------ |
| `log_format`, `vendor`, `product`, `product_version`, `event_id`, `event_type`, `log_level_id`, `message` | Extraction `ibm_secretserver_basefields` |
| `category`, `severity`, `event_description` | Lookup `ibm_secretserver_events` on `event_code` |
| `action` | Lookup `ibm_secretserver_actions` on `vendor_action` |

## ibm:secretserver:user

| Fields | Source |
| ------ | ------ |
| `log_format`, `vendor`, `product`, `product_version`, `event_id`, `event_type`, `log_level_id`, `message` | Extraction `ibm_secretserver_basefields` |
| `object`, `object_id` | Extraction `ibm_secretserver_user_object` |
| `src_user_id`, `src_user` | Extraction `ibm_secretserver_src_user` |
| `src_ip` | Extraction `ibm_secretserver_srcip` |
| `domain`, `user` | Extraction `ibm_secretserver_user` |
| `object_attrs_list`, `object_attrs`, `object_attr_from`, `object_attr_to` | Extraction `ibm_secretserver_object` |
| `vendor_action` | Extraction `ibm_secretserver_vendor_action` |
| `dest` | Calculated: `lower(host)` |
| `dvc` | Calculated: `lower(host)` |
| `user` | Calculated: `lower(src_user)` |
| `object_category` | Calculated: `"user"` |
| `status` | Calculated: `if(action="modified" AND isnull(object_attr_to),"failure","success")` |
| `category`, `severity`, `event_description` | Lookup `ibm_secretserver_events` on `event_code` |
| `action` | Lookup `ibm_secretserver_actions` on `vendor_action` |
| `log_level` | Lookup `ibm_secretserver_log_level` on `log_level_id` |

## Event types and tags

| Event type | Search | Tags |
| ---------- | ------ | ---- |
| `ibm_secretserver_user_event` | `sourcetype="ibm:secretserver:user"` | `account` |
| `ibm_secretserver` | `sourcetype="ibm:secretserver*"` | - |
| `ibm_secretserver_change_disable` | `sourcetype="ibm:secretserver*" "Action: [Disable]"` | `change` |
| `ibm_secretserver_change_create` | `sourcetype="ibm:secretserver*" "Action: [Create]"` | `change` |
| `ibm_secretserver_change_edit` | `sourcetype="ibm:secretserver*" "Action: [Edit]"` | `change` |
| `ibm_secretserver_authentication_default` | `sourcetype="ibm:secretserver:user" user="admin" OR src_user="admin"` | `authentication`, `default`, `privileged` |
| `ibm_secretserver_authentication_failure` | <code>sourcetype=&#34;ibm:secretserver&#42;&#34; &#34;&#124;USER - LOGINFAILURE&#124;&#34;</code> | `authentication` |
| `ibm_secretserver_authentication_success` | <code>sourcetype=&#34;ibm:secretserver&#42;&#34; &#34;&#124;USER - LOGIN&#124;&#34;</code> | `authentication` |
| `ibm_secretserver_secret_event` | <code>sourcetype=&#34;ibm:secretserver&#42;&#34; &#34;&#124;SECRET -&#34;</code> | - |
| `ibm_secretserver_domain_sync` | <code>sourcetype=&#34;ibm:secretserver&#42;&#34; &#34;&#124;DOMAIN - SYNCHRONIZE&#124;&#34;</code> | - |
| `ibm_secretserver_configuration_event` | `sourcetype="ibm:secretserver:configuration"` | `audit` |
