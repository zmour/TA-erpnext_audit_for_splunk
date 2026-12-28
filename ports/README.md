# ERPNext: Microsoft Sentinel, Google SecOps and Elastic

The same data source as the Splunk add-on of this repository, for three other platforms.

| Platform | What is here |
|---|---|
| Microsoft Sentinel | `sentinel/Solutions/ERPNext`: CCF connector, 3 parser(s), 5 analytic rules, 2 hunting query |
| Google SecOps | `google-secops/erpnext`: response integration (Ping, Search Sign Ins, Search Document Changes, Search Data Access) |
| Elastic | [`erpnext`](https://github.com/zmour/integrations/tree/add-erpnext-integration/packages/erpnext) |

**Not tested in a Sentinel workspace, a SecOps instance or an Elastic Stack yet.** The API calls of the three ports were run against a real ERPNext 15 test server; the other checks below ran offline.

## What became of the Splunk add-on

| Splunk | Microsoft Sentinel |
|---|---|
| Input and source type `erpnext:activity` | Table `ERPNext_Activity_CL`, filled by the CCF connector |
| Input and source type `erpnext:version` | Table `ERPNext_Version_CL`, filled by the CCF connector |
| Input and source type `erpnext:export` | Table `ERPNext_Access_CL`, filled by the CCF connector |
| CIM mapping (Authentication, Change, Data Access) | Parsers `ERPNextAuthentication`, `ERPNextAuditEvent`, `ERPNextDataAccess`, with ASIM-style field names |
| Encrypted account | Secure parameters of the connector |
| Proxy, log level | Dropped: the collection runs in Azure |
| Position in the KV store | Dropped: Sentinel keeps the time window |

Detections are new, the add-on had none:

- **Repeated sign-in failures** (Medium): At least 10 failed sign-ins from one IP address in one hour.
- **Administrator role granted** (High): The System Manager role, which gives full access to the site, was added to a user or to a role profile.
- **User impersonated by an administrator** (Medium): An administrator opened a session as another user. Check that a support request explains it: the actions that follow are recorded under the name of that user.
- **Bank details changed** (Medium): A bank account was changed. Changed bank details are a common step of payment fraud: confirm the change with the supplier or the employee by a known contact.
- **Mass export or site backup** (High): One account exported, printed or downloaded at least 50 items in one hour, or downloaded a backup of the site.

## Checks

| Check | Result |
|---|---|
| Azure-Sentinel local validation (39 checks or more) | no failure; the .NET tests were skipped, no .NET here |
| KQL of the transforms, parsers, rules and hunting queries, with the Kusto language service | no error |
| ARM-TTK, run by the V3.1 packager | 50 passed, 0 failed |
| Google `mp validate` | 23 of 23 |
| Google `mp test`, with a simulated API (429, paging, wrong credentials) | all passed |
| Elastic package: pipelines, CEL program against a simulated API, package-spec | all passed; `elastic-package test` not run |

The packager looks up the Microsoft catalogue, which was not reachable. A new solution has no entry there, so the lookup was answered with an empty list.

## Limits

- ERPNext writes its dates in the time zone of the site, without an offset. Elastic reads that time zone from the site. In Sentinel the user sets a delay, and `TimeGenerated` is the ingestion time: on a site ahead of UTC the entries arrive late by its offset. In Google SecOps the user enters the time zone.
- The Splunk add-on reads every field, including the HTML of the printed pages. The ports leave it out, because it can hold business data.
- Sentinel and Google SecOps must reach the site over HTTPS. For a site on a private network use the Splunk add-on or the Elastic Agent.

## Send upstream

1. **Sentinel**: copy `sentinel/` over a fork of Azure/Azure-Sentinel, add `ERPNextCCF` to `.script/tests/detectionTemplateSchemaValidation/ValidConnectorIds.json`, open the pull request. `publisherId` in `SolutionMetadata.json` must be the one of your Partner Center account.
2. **Google**: copy `google-secops/erpnext` to `content/response_integrations/third_party/community/` in a fork of chronicle/content-hub, sign the Google CLA, open the pull request.

ERPNext is a trademark of its owner. These ports are not affiliated with or endorsed by ERPNext, Microsoft, Google or Elastic.

Author: Ali Zemour (ali.zemour@gmail.com)
