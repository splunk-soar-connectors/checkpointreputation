# Check Point Reputation Service

Publisher: Splunk Community <br>
Connector Version: 1.0.0 <br>
Product Vendor: Check Point Software Technologies <br>
Product Name: Check Point Reputation Service <br>
Minimum Product Version: 7.0.0

Queries Check Point Reputation Service for IOC reputation

### Configuration variables

This table lists the configuration variables required to operate Check Point Reputation Service. These variables are specified when configuring a Check Point Reputation Service asset in Splunk SOAR.

VARIABLE | REQUIRED | TYPE | DESCRIPTION
-------- | -------- | ---- | -----------
**api_key** | required | password | API key |

### Supported Actions

[test connectivity](#action-test-connectivity) - Validate the asset configuration for connectivity using supplied configuration <br>
[url reputation](#action-url-reputation) - For a domain/URL returns the classification and risk in accessing the resource <br>
[ip reputation](#action-ip-reputation) - For an IP address returns its classification and risk in accessing a resource hosted on it <br>
[file reputation](#action-file-reputation) - For a file digest (md5/sha1/sha256) returns the risk in downloading the file without the need to scan it

## action: 'test connectivity'

Validate the asset configuration for connectivity using supplied configuration

Type: **test** <br>
Read only: **True**

#### Action Parameters

No parameters are required for this action

#### Action Output

No Output

## action: 'url reputation'

For a domain/URL returns the classification and risk in accessing the resource

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**resource** | required | URL | string | `url` `domain` |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.resource | string | `url` `domain` | https://example.com example.com |
action_result.data.\*.resource | string | `url` `domain` | |
action_result.data.\*.risk | numeric | | 0 100 |
action_result.data.\*.status.code | numeric | | 2001 2002 2003 |
action_result.data.\*.status.label | string | | SUCCESS PARTIAL_SUCCESS FAILED |
action_result.data.\*.status.message | string | | Succeeded to generate reputation |
action_result.data.\*.reputation.classification | string | | Benign |
action_result.data.\*.reputation.severity | string | | N/A Low Medium High Critical |
action_result.data.\*.reputation.confidence | string | | Low Medium High |
action_result.data.\*.context.malware_family | string | | Upatre |
action_result.data.\*.context.protection_name | string | | Trojan-Spy.Win32.Zbot.ufyx.TC.b |
action_result.data.\*.context.vt_positives | numeric | | 0 4 |
action_result.data.\*.context.malware_types.\* | string | | Bot Trojan |
action_result.data.\*.context.redirections.\* | string | | |
action_result.data.\*.context.categories.\*.id | numeric | | 71 7 |
action_result.data.\*.context.categories.\*.name | string | | General Financial Services |
action_result.data.\*.context.indications.\* | string | | Known good website A malware file communicated with this domain |
action_result.data.\*.context.related_ips.\*.ip | string | `ip` | |
action_result.data.\*.context.related_ips.\*.classification | string | | Benign |
action_result.data.\*.context.related_ips.\*.confidence | string | | Low Medium High |
action_result.status | string | | success failed |
action_result.message | string | | Risk: 0, Classification: Benign, Confidence: High |
action_result.summary | string | | |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'ip reputation'

For an IP address returns its classification and risk in accessing a resource hosted on it

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**resource** | required | IP address | string | `ip` |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.resource | string | `ip` | 8.8.8.8 |
action_result.data.\*.resource | string | `ip` | |
action_result.data.\*.risk | numeric | | 0 100 |
action_result.data.\*.status.code | numeric | | 2001 2002 2003 |
action_result.data.\*.status.label | string | | SUCCESS PARTIAL_SUCCESS FAILED |
action_result.data.\*.status.message | string | | Succeeded to generate reputation |
action_result.data.\*.reputation.classification | string | | Benign |
action_result.data.\*.reputation.severity | string | | N/A Low Medium High Critical |
action_result.data.\*.reputation.confidence | string | | Low Medium High |
action_result.data.\*.context.asn | numeric | | 15169 |
action_result.data.\*.context.as_owner | string | | Example owner |
action_result.data.\*.context.location.countryCode | string | | US |
action_result.data.\*.context.location.countryName | string | | United States |
action_result.data.\*.context.location.region | string | | MA |
action_result.data.\*.context.location.city | string | | Cambridge |
action_result.data.\*.context.location.postalCode | string | | 02142 |
action_result.data.\*.context.location.latitude | numeric | | 42.362595 |
action_result.data.\*.context.location.longitude | numeric | | -71.0843 |
action_result.data.\*.context.location.dma_code | numeric | | 506 |
action_result.data.\*.context.location.area_code | numeric | | 617 |
action_result.data.\*.context.location.metro_code | numeric | | 506 |
action_result.status | string | | success failed |
action_result.message | string | | Risk: 0, Classification: Benign, Confidence: High |
action_result.summary | string | | |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'file reputation'

For a file digest (md5/sha1/sha256) returns the risk in downloading the file without the need to scan it

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**resource** | required | File Digest | string | `md5` `sha1` `sha256` |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.resource | string | `md5` `sha1` `sha256` | d1bb45fc25612d3d53f1450fb78264b320a101eb |
action_result.data.\*.resource | string | `md5` `sha1` `sha256` | d1bb45fc25612d3d53f1450fb78264b320a101eb |
action_result.data.\*.risk | numeric | | 0 100 |
action_result.data.\*.status.code | numeric | | 2001 2002 2003 |
action_result.data.\*.status.label | string | | SUCCESS PARTIAL_SUCCESS FAILED |
action_result.data.\*.status.message | string | | Succeeded to generate reputation |
action_result.data.\*.reputation.classification | string | | Benign |
action_result.data.\*.reputation.severity | string | | N/A Low Medium High Critical |
action_result.data.\*.reputation.confidence | string | | Low Medium High |
action_result.data.\*.context.malware_family | string | | Zbot |
action_result.data.\*.context.protection_name | string | | Trojan-Spy.Win32.Zbot.ufyx.TC.b |
action_result.data.\*.context.malware_types.\* | string | | Bot Trojan |
action_result.data.\*.context.metadata.company_name | string | | MySQL, AB |
action_result.data.\*.context.metadata.product_name | string | | ShellExtension |
action_result.data.\*.context.metadata.copyright | string | | Copyright 2003-2013 |
action_result.data.\*.context.metadata.original_name | string | | ShellExtension |
action_result.status | string | | success failed |
action_result.message | string | | Risk: 0, Classification: Benign, Confidence: High |
action_result.summary | string | | |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

______________________________________________________________________

Auto-generated Splunk SOAR Connector documentation.

Copyright 2026 Splunk Inc.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and limitations under the License.
