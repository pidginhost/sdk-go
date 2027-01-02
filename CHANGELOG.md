# Changelog

All notable changes to the PidginHost Go SDK are documented here.

This SDK is auto-generated from the [PidginHost API schema](https://www.pidginhost.com/api/schema/).
Version bumps reflect schema changes, not hand-written code changes.

## v0.24.0

### Added

- `CloudBucketsRetryProvisionCreate` starts the creation of a failed bucket
  again.
- `FreednsDnsAddDomainCreate`, `FreednsDnsExternalDomainsList` and
  `FreednsDnsRemoveDomainCreate` manage DNS for domains registered elsewhere.
- `EmailDomainsDestroy` deletes a sending domain.
- `EmailServicesMessagesRetrieve` filters by `Recipient`, and each message
  shows its recipient and the reason of a failure.
- `EmailSendResponse` has `Messages`, the result for each recipient. Its
  status is `partial` when some were refused.
- HTTP 503 responses when sending email can include a result for each
  recipient.
- Sending domains show the previous DKIM selector and when you can remove
  its DNS record.

### Changed

- **Breaking.** Calling `Execute()` on `EmailMessagesRetrieve` now returns
  a `*EmailMessageDetail` in place of a map.
- **Breaking.** `NewEmailSendResponse`, `NewEmailMessageSummary`,
  `NewSendingDomain` and `NewInboundRoute` take the new required fields.
- **Breaking.** Email send results require `Messages` and a string
  `MessageId` identifying the first recipient's message.
- **Breaking.** Message summaries require `Recipient` and `Reason`, and
  `Status` must be a value from `EmailMessageStatusEnum`.
- **Breaking.** Sending domains require `DkimPreviousSelector`,
  `ReturnPathRecord` and a nullable `DkimPreviousRetireAt`.
- **Breaking.** Sending domain checks now report `LastCheckErrors` as a list
  of strings.
- **Breaking.** Saved inbound routes require `WebhookUrl`, `ForwardTo` and
  `Active`.
- Publish the required return-path CNAME using `ReturnPathRecord` and leave
  your SPF record unchanged.

### Removed

- **Breaking.** You can still read saved inbound routes, but the SDK no longer
  includes `EmailDomainsInboundRoutesCreate`, `EmailInboundRoutesCreate`,
  `EmailInboundRoutesPartialUpdate`, `EmailInboundRoutesDestroy` or
  `EmailDomainsToggleInboundCreate`.
- **Breaking.** The dedicated sending IP calls
  `EmailServicesDedicatedIpCreate` and `EmailServicesDedicatedIpDestroy` are
  gone.

## v0.23.0

### Added

- `HostingHostingRevisionsRetrieve` shows whether a static hosting service
  keeps earlier versions of its sites. `HostingHostingRevisionsUpdate`
  turns this on or off. Turning it off deletes them and needs `DeleteVersions`.
- `StaticRelease` has `StoredBytes`, the space of an earlier version, and
  `Incomplete`, true when files are missing.
- `HostingHostingSitesReleasesActivateCreate` can activate an
  incomplete release: set `AcceptIncomplete` in `ActivateStaticReleaseRequest`.

### Changed

- **Breaking.** `NewStaticRelease` also takes `storedBytes` and `incomplete`.

## v0.22.0

### Added

- `SupportTicketsCreate` and `SupportTicketsReplyCreate` send a file with
  `.Attachment(file)`, an open `*os.File`. Close the file yourself afterwards.
- `OperationEnum` has `refund_hold` and `refund_release`, the funds log entries
  of a card refund.

### Changed

- **Breaking.** Both ticket calls take each field on its own, such as
  `.Subject(s).Department(id).Message(m)`. They no longer take
  `TicketCreateRequest` or `TicketReplyRequest`.

## v0.21.0

### Added

- `LBUpgradeConflictResponse` describes the plan returned with HTTP 409 when
  `KubernetesClustersUpgradeLbCreate` is refused.

### Changed

- **Breaking.** `DomainCreateRequest` requires `contact`, `technical`, `admin`
  and `billing`, each a `DomainRegistrantRequest`.
- **Breaking.** `DomainDomainRenewCreate` returns `RenewDomainResponse` with a
  `status`. `RenewDomain` is gone.
- **Breaking.** `DomainDomainTransferRoDomainCreate` returns
  `TransferRoDomainResponse` with `success`. `TransferRoDomain` is gone.
- **Breaking.** `CloudServerPackagesByGenerationRetrieve` returns lists of
  `GenerationPackage` keyed by generation slug. It returned one `ServerProduct`.
- **Breaking.** `TicketCreateRequest` and `TicketReplyRequest` no longer have
  `attachment`. These calls send JSON, which cannot carry a file.
- `DomainDomainCreate` now answers with the full domain name and the number of
  years you ordered. It answered with the name without its extension.

## v0.20.0

### Added

- **Static sites.** `HostingHostingSitesList`, `Create`, `Retrieve`,
  `PartialUpdate` and `Destroy` manage the sites of a static hosting service
  (`StaticSite`). `HostingHostingSitesNames*` manage extra domain names,
  `HostingHostingSitesTokens*` manage deploy tokens,
  `HostingHostingSitesDeploys*` and `HostingHostingSitesInventoryCreate`
  publish files, and `HostingHostingSitesReleases*` list, activate and delete
  releases.
- **Dedicated vCPUs.** `CloudServersModifyGenerationCreate` moves a server from
  shared to dedicated vCPUs and keeps its package.
- `HostingService` gained `type`, `panel`, `operations` and an optional
  `hosting` status. `HostingHostingList` takes a `type` filter: `web` (the
  default), `static` or `all`.
- `DeactivateFreeDNSResponse` gained an optional `warning`.
- Support tickets and replies are also documented as `multipart/form-data`.

### Changed

- The hosting service `id` is an integer in `HostingHostingRetrieve`,
  `HostingHostingChangePasswordCreate`, `HostingHostingUpgradeOptionsRetrieve`
  and `HostingHostingUsageRetrieve`. It was a string.
- `nameservers` is required to register a domain (`DomainCreateRequest`), and
  `address` is required in `AddressRequest`, up to 100 characters.
- New HTTP routes use plain HTTP unless you set `enable_tls` to true. HTTPS
  needs a Gateway listener named `https` with your own certificate.
- `HTTPRouteRequest` and `PatchedHTTPRouteRequest` no longer send
  `enable_tls: true` when you leave it out.
- A server `hostname` is limited to 200 characters on create.
- More operations document the HTTP 409, 502 and 503 answers they give while a
  bucket, volume, dedicated server or hosting service is busy.

## v0.19.0

### Added

- **Server alert thresholds.** `ServerMonitoring` gained optional
  `cpu_percent`, `ram_percent` and `net_out_mbps`. An email goes out when
  usage stays above the threshold for 10 minutes; null turns it off.
- **Server alert history.** `CloudServersMonitoringEventsList` lists when a
  server's alerts fired and resolved (`MonitoringEvent`).
- `KubernetesClustersToggleCloudVmAccessCreate` takes an optional
  `ToggleCloudVMAccessRequest`; `enabled` sets the state instead of flipping it.

### Changed

- `KubeVersionEnum` offers 1.35.11 and 1.36.7 in place of 1.35.10 and 1.36.6,
  and new clusters default to 1.36.7. Code that names the old versions must
  change.
- Gateway forwards accept `preserve_client_ip: true` when the server's default
  route goes through the gateway. A new forward keeps the client's address
  whenever that holds.

## v0.18.0

### Added

- **Bucket destroy protection.** `CloudBucketsDestroyProtectionCreate`
  turns deletion protection for a bucket on or off (`DestroyProtection`), and
  `Bucket` reports it as `destroy_protection`.
- **Server monitoring.** `CloudServersMonitoringRetrieve` and
  `CloudServersMonitoringUpdate` read and switch the free email alert sent
  when a server stops unexpectedly or its host stops responding
  (`ServerMonitoring`).

### Changed

- `CloudServersPowerManagementCreate` refuses the action with HTTP 503
  (`PowerManagementHostUnavailable`) when the server state cannot be read;
  `PowerManagement` gained an optional `message`.
- `ServerUsageResponse` gained an optional `message` explaining why the usage
  status is unavailable.

## v0.17.1

No API changes since v0.17.0.

## v0.17.0

### Added

- **Gateways.** `CloudGatewaysList`, `CloudGatewaysCreate`,
  `CloudGatewaysRetrieve`, `CloudGatewaysPartialUpdate` and
  `CloudGatewaysDestroy` manage a gateway (`Gateway`).
  `CloudGatewaysStatusRetrieve` returns `GatewayStatus`, and
  `CloudGatewaysReenrollCreate` re-enrolls a gateway.
- **Gateway networks.** `CloudGatewaysNetworksList`,
  `CloudGatewaysNetworksCreate`, `CloudGatewaysNetworksRetrieve`,
  `CloudGatewaysNetworksPartialUpdate` and `CloudGatewaysNetworksDestroy`
  attach and detach private networks (`GatewayNetwork`) and switch SNAT.
- **Gateway firewall rules.** `CloudGatewaysFirewallRulesList`,
  `CloudGatewaysFirewallRulesCreate`, `CloudGatewaysFirewallRulesRetrieve`,
  `CloudGatewaysFirewallRulesPartialUpdate`,
  `CloudGatewaysFirewallRulesDestroy` and
  `CloudGatewaysFirewallRulesMoveCreate` manage and reorder
  `GatewayFirewallRule`.
- **Gateway port forwards.** `CloudGatewaysPortForwardsList`,
  `CloudGatewaysPortForwardsCreate`, `CloudGatewaysPortForwardsRetrieve`,
  `CloudGatewaysPortForwardsPartialUpdate` and
  `CloudGatewaysPortForwardsDestroy` manage `GatewayForward`.
- **Gateway operations.** Changes that take time answer 202 with a
  `GatewayOperation`. `CloudGatewaysOperationsList` and
  `CloudGatewaysOperationsRetrieve` follow them.
- A change that would cut servers off answers 409 with a preview to confirm:
  `GatewayConflict`, `GatewayDeleteConflict` or `GatewayReenrollConflict`.
- **Private network routes.** `CloudPrivateNetworksRouteStatusRetrieve`
  returns `RouteStatus`, each server's default route on the network.
  `CloudPrivateNetworksApplyRouteCreate` applies the route and reboots the
  servers named in `ApplyRouteRequest`.
- Servers can be renamed: `ServerDetailRequest` and
  `PatchedServerDetailRequest` gained `hostname`.

### Changed

- `ServerDetail.hostname` is optional, now that it can be written. The field
  is a `*string`: read it with `GetHostname()`. `NewServerDetail` no longer
  takes `hostname`.
- `ActivateFreeDNSRequest.ip` is optional and can be null. Leave it out to
  start with an empty zone. `NewActivateFreeDNSRequest` no longer takes `ip`.
- `KubeVersionEnum` offers 1.35.10 and 1.36.6. Versions 1.33.13, 1.34.10,
  1.35.7 and 1.36.3 are gone, and new clusters default to 1.36.6.

## v0.16.0

### Removed

- Operations meant only for PidginHost staff or the PidginHost mobile app are
  gone, along with the `O` API group: `KubernetesClustersL3Retrieve`,
  `KubernetesClustersL3CutoverCreate`, `KubernetesClustersL3RevertCreate`,
  `KubernetesClustersEncryptionReconcileCreate`,
  `KubernetesClustersNodeOperationsResumeCreate`,
  `KubernetesClustersPoolRemovalJournalsResumeCreate`,
  `EmailServicesRestoreCreate`, `OMobileSessionRetrieve`,
  `OMobileDashboardRetrieve` and `ORegisterCreate`. The
  `ClusterEncryptionReconcileRequest` and `MobileOAuthSession` models went
  with them.

## v0.15.0

### Added

- **Account dashboard and session.** `AccountDashboardRetrieve` returns
  `Dashboard` and `AccountSessionRetrieve` returns `AccountSessionResponse`.
- **Domain availability and TLD catalog.** `DomainDomainCheckAvailabilityRetrieve`
  checks a name with a GET, and `DomainTldCatalogRetrieve` returns `TLDCatalog`.
  `TLD` gained `min_years` and `year_step`.
- **Hosting usage and upgrades.** `HostingHostingUsageRetrieve` returns
  `HostingUsage` and `HostingHostingUpgradeOptionsRetrieve` returns
  `HostingUpgradeOptions`.
- Servers, volumes, buckets, private networks, dedicated servers, hosting and
  services gained `billing` (`ResourceBilling`): the price and billing cycle,
  or null.
- `DedicatedServer.hardware` (`DedicatedHardware`) describes the machine.
- `InvoiceList` and `InvoiceDetail` gained `invoice_type`,
  `can_pay_with_funds` and `local_amounts` (`InvoiceLocalAmounts`).
- `Volume.status` says whether a volume is active or busy. Volume updates
  answer 409 with `VolumeBusy` while a resize or move is still running.
- Kubernetes pool and node deletes take a body, `ResourcePoolDeleteRequest`
  and `NodeOperationDeleteRequest`, to accept local data loss.

### Changed

- The domain availability check returns `DomainAvailability` (`available`,
  `supported`), which is what the API sends. `CheckAvailability` is gone.
- `DNSRecord` fields that belong to one record type, such as `address` or
  `txtdata`, are optional. Reading a zone with mixed record types no longer
  fails.
- `ClusterDetailRequest` and `PatchedClusterDetailRequest` no longer have
  `price_per_month`, which the API never let you change.
- `Bucket.object_count`, `.used_bytes` and the byte counters of
  `ServerTrafficResponse` widened from `int32` to `int64`.

## v0.14.0

### Added

- **Kubernetes cluster encryption.** `KubernetesClustersEncryptionRetrieve`,
  `...EncryptionCreate`, `...EncryptionRecheckCreate` and
  `...EncryptionReconcileCreate` read and switch Cilium WireGuard encryption,
  with the `ClusterEncryption`, `ClusterEncryptionOperation`,
  `ClusterEncryptionRequest`, `ClusterEncryptionReconcileRequest`,
  `ClusterEncryptionRefusal` and `ClusterEncryptionError` models and the
  `ClusterEncryptionStatusEnum`, `EncryptionModeEnum` and
  `EncryptionReasonCodeEnum` enums.
- **Kubernetes node operations and pool removals.** List, read, cancel, resume
  and retry node operations, reboot a pool node, and list, read and resume pool
  removal journals (`NodeOperation`, `PoolRemovalJournal`, `PoolRemovalItem`,
  their paginated lists and enums).
- **Load balancer upgrades**: `KubernetesClustersUpgradeLbCreate` with
  `LBUpgradeRequest`, `LBUpgradePlanResponse` and `LBUpgradeDispatchResponse`.
- **Server traffic**: `CloudServersTrafficRetrieve` returns
  `ServerTrafficResponse`.
- `PublicIPv4` and `PublicIPv6` gained `server_id`, the id that
  `/api/cloud/servers/{id}/` takes, or null when the address is unattached.
- `Server.networks` and `ServerDetail.networks` are typed (`ServerNetworks`,
  `ServerPublicNetwork`, `ServerPublicInterface`, `ServerPrivateInterface`)
  instead of a free-form map. The JSON is unchanged.
- Email responses that had no model now have one: `EmailStats`, `StatsDay`,
  `StatsTotals`, `EmailReputation`, `EmailMessageList`,
  `EmailMessageSummary`, `EmailSendResponse`, `ApiCredentialCreated`,
  `SmtpCredentialCreated` and `InboundRouteWriteResponse`.
- `FeaturesEnum` gained `lb-envoy-metrics`.

### Changed

**This release is breaking.** Request bodies now have their own models, and
several response types were corrected to match what the API already sends.

- **Request bodies have their own `...Request` models**, without the read-only
  fields of the response. Creating a firewall rule set or an IPv4 address no
  longer needs placeholder values such as `id: 0`. Pass the request model
  wherever a call takes a body:
  Go: `client.CloudAPI.CloudFirewallRulesSetCreate(ctx).FirewallRulesSetRequest(*pidginhost.NewFirewallRulesSetRequest("web")).Execute()`.
  - Request-only models renamed from `X` to `XRequest`: ActivateFreeDNS, BucketCreate, BucketResize, BucketVisibility, ChangeBillingCycle, ChangeCompany, ChangePassword, ClusterAdd, ContactsUpdate, DNSRecordCreate, DeactivateFreeDNS, DedicatedRDNS, DeleteRecord, DepositCreate, DestroyProtection, DomainAdd, FloatingIPv4Create, FloatingIPv6Create, LowBalanceSettings, NameserversUpdate, PowerAction, PrivateNetworkAddHost, PrivateNetworkRemoveHost, Reinstall, ResourcePoolAdd, ServerAdd, ServerProductUpgrade, SnapshotCreate, Subscribe, TicketCreate, TicketReply.
  - Patch bodies renamed from `PatchedX` to `PatchedXRequest`: ClusterDetail, Company, Domain, DomainRegistrant, FirewallRule, FirewallRulesSet, HTTPRoute, K8sPortForward, LBFirewallRule, Profile, ResourcePool, ServerDetail, TCPRoute, UDPRoute.
  - New request models next to unchanged response models: APITokenCreateRequest, AddressRequest, AttachVolumeRequest, CheckAvailabilityRequest, ClusterDetailRequest, CompanyRequest, DNSGlueRequest, DomainCreateRequest, DomainRegistrantRequest, DomainRequest, FirewallRuleRequest, FirewallRulesSetRequest, HTTPRouteRequest, K8sPortForwardRequest, LBFirewallRuleRequest, PrivateNetworkRequest, ProfileRequest, PublicInterfaceRequest, RenewDomainRequest, ResourcePoolRequest, ReverseDNSRequest, SSHKeyRequest, SandboxAddressRequest, ServerDetailRequest, TCPRouteRequest, TransferRoDomainRequest, UDPRouteRequest, VolumeRequest.
  - SSH key, volume, private network and inbound route updates use
    `SSHKeyUpdateRequest`, `VolumeUpdateRequest`,
    `PrivateNetworkUpdateRequest` and `InboundRouteCreateRequest` (and their
    `Patched...` forms), which leave out fields an update cannot change.
- `PublicInterface.ipv4` and `.ipv6` are always present, as an empty string
  when the interface has no address of that family. Decoding the public
  interface of a server without IPv6 used to fail.
- `SSHKey.key` can be set when creating a key (`SSHKeyRequest`); it stays fixed
  afterwards.
- `PublicIPv4.server` and `PublicIPv6.server` are the server hostname, or an
  empty string when unattached (they were null).
- Response types corrected to what the API sends:
  `DedicatedServer.ips` is a list of `DedicatedServerIP`,
  `.server_status` is a `DedicatedServerStatus` and `.os_name` may be null;
  `InvoiceDetail.services` is a list of `InvoiceService`;
  `EmailService.price_monthly_eur` is a number and `.quota_monthly` an
  integer; `ResourcePool.size`, `StorageProduct.min_size` and `.max_size` are
  integers; `TicketMessage.has_attachment` is a boolean; `AttachVolume` is the
  attach result (`attached`); ten `ClusterDetail` fields, three
  `HostingService` fields, `OSImage.family_name` and `ResourcePoolNode.ip` may
  be null.
- `ServerDetail.password` is no longer in responses; it is write-only in
  `ServerDetailRequest`. `ResourcePool.new_size` moved to `ResourcePoolRequest`.
- `APITokenCreate` and `APITokenList` mark `account` and `membership_status`
  as read-only and optional.
- Snapshot and boot ISO lists are plain arrays, as the API returns them:
  `PaginatedSnapshotList` and `PaginatedBootISOList` are removed.
- `EmailServicesDestroy` is removed: the API always answered 405.
- `InboundRoute.mode`, the FreeDNS `source` and `SuppressionEntry.reason` keep
  their enum names `ModeEnum`, `SourceEnum` and `ReasonEnum`.

### Repository

- The GitHub repository now keeps history: each release is one commit on
  `main`. Tags up to v0.13.0 remain separate snapshots.

## v0.13.0

### Added

- **Kubernetes port forwards can be called at all now.** All six routes under
  `/api/kubernetes/clusters/{cluster_id}/port-forwards/` generated with no
  request body and no response model, so this SDK could reach none of them.
  They now expose `KubernetesClustersPortForwardsList`, `...Retrieve`,
  `...Create`, `...Update`, `...PartialUpdate` and `...Destroy`, with the new
  `K8sPortForward`, `PatchedK8sPortForward`, `PaginatedK8sPortForwardList` and
  `ProtocolEnum` models.
- **Gateway route listings are typed and paginated**: `PaginatedHTTPRouteList`,
  `PaginatedTCPRouteList` and `PaginatedUDPRouteList`. The list and detail
  reads previously had no response schema at all.
- `NodeMetricsResponse` gained `disk` and `maxdisk`, which the endpoint has
  always returned but never documented.
- The node RRD route documents the `timeframe` query parameter it accepts
  (`hour`, `day`, `week`, `month`, `year`), so a window other than the default
  is now reachable.

### Changed

**This release is breaking.** Every change below corrects a type the API was
already sending -- the previous declarations did not describe the wire, so the
affected responses could not be decoded.

- `KubernetesClusters{Httproutes,Tcproutes,Udproutes,PortForwards}Retrieve2`
  are **removed**. Those names existed only because the list and detail reads
  collided on one operation id while the schema was incomplete. The list reads
  are now `...List`; the detail reads are `...Retrieve`.
- `KubernetesClusters{Httproutes,Tcproutes,Udproutes}Retrieve` **changed
  meaning**: it was the list read and is now the detail read. The signature
  changed with it, so this surfaces at compile time rather than silently.
- `NodeMetricsResponse.mem`, `.maxmem`, `.netin` and `.netout` widened from `int32` to `int64`.
  They are byte counts: a node with 2 GiB of memory reports 2147483648, one
  past the 32-bit range, so these responses failed to decode on essentially
  every real node.
- `ClusterDetail.dual_stack` and `.talos_upgrade_available` are **booleans**,
  `.storage_quota_gb` is an **integer**, `.last_pool_used_bytes` is a **64-bit
  integer** and `.price_per_hour` is a **number** -- all five were declared as
  strings while sending a bool or a number, which made the whole cluster object
  undecodable.

## v0.12.1

### Fixed

- **Release plumbing only -- no API or generated-code changes from v0.12.0.**
  v0.12.0 never reached PyPI: `publish-python` deleted the GitHub Actions
  workflow that uploads there, then logged an instruction to go and trigger it.
  The workflow is now versioned in the sdk repo and injected during generation,
  and the job fails if it is missing rather than assuming.

  `verify-published.py` also asked Packagist about `pidginhost/sdk` while the
  generator publishes `pidginhost/sdk-php`, so a correct PHP release was
  reported as a failure. Registry names are now read from the generated
  manifests instead of being written down twice.

  This version exists so every registry serves the same one.

## v0.12.0

### Changed (breaking)

- **The eight `/api/cloud/buckets/` routes now describe their real request and
  response bodies.** The bucket viewset advertised its fully read-only `Bucket`
  serializer as the body of every route, so `create`, `resize` and `visibility`
  documented no writable field to send, and `credentials/reveal` and
  `credentials/rotate` claimed to return `Bucket` while really returning an
  access key and secret. This SDK could not decode either credential
  response at all -- `Bucket` requires eleven properties the payload does not
  carry, so it failed with `no value given for required property id`. On
  `rotate` that lands *after* the old keys are invalidated, making the new ones
  unrecoverable.

  New components: `BucketCreate` (`name`, `quota_gb`, `public_read`),
  `BucketResize` (`quota_gb`), `BucketVisibility` (`public_read`),
  `BucketCredentials` (`bucket`, `endpoint`, `region`, `access_key`,
  `secret_key`) and `BucketCancelResponse` (`id`, `status`). `create` documents
  the `202` it really answers; `DELETE` returns `202` with a body rather than
  `204`; the two credential routes take no request body and declare
  `Cache-Control: no-store`.

  Signature changes: `CloudBucketsCredentialsRevealCreate` and
  `...RotateCreate` now return `*BucketCredentials`; `CloudBucketsDestroy`
  returns `*BucketCancelResponse` instead of only an `*http.Response`; and the
  `create`/`resize`/`visibility` request builders take `.BucketCreate(...)`,
  `.BucketResize(...)` and `.BucketVisibility(...)` in place of `.Bucket(...)`.

- **Decimal fields are now `string` instead of `float64`.** The API serialises every
  `DecimalField` as a JSON string (Django REST Framework's
  `COERCE_DECIMAL_TO_STRING` default), and the schema says so:
  `type: string, format: decimal`. This generator mapped that to `float64` anyway,
  which cannot decode `"12.50"` -- so **every response carrying a price failed
  to parse**, including `Deposit`, `Invoice`, `Subscription`, `Service`,
  `Profile.funds`, `TLD` pricing, `ClusterDetail.price_per_month` and
  `FundsBalanceResponse.balance`. 35 properties across 22 components were
  affected. The Python, JS and Rust SDKs already produced strings; only this
  one and PHP did not.

  Read the value as a string and parse it with a decimal type of your choosing.
  Do not use a binary float for money.

### Fixed

- Generator bumped to openapi-generator 7.24.0, which fixes the escaping of
  `validate:"regexp=..."` struct tags on pattern-constrained fields. No API
  shapes changed.

## v0.11.0

### Changed (breaking)

- **`AttachIPv4` → `AttachIPv4Request`, `AttachIPv6` → `AttachIPv6Request`.** The server attach routes now have distinct request and response components. `NewAttachIPv4`/`NewAttachIPv6` become `NewAttachIPv4Request`/`NewAttachIPv6Request`, and the request builders become `.AttachIPv4Request(body)`/`.AttachIPv6Request(body)`.
- **`POST /api/cloud/servers/{id}/detach-ipv4/` returns `ServerDetachIPv4Response`** instead of `DetachIPv4Response`. The field (`detached`) is unchanged, so code that binds the result and reads `.Detached` keeps compiling. `DetachIPv4Response` still serves the standalone `POST /api/cloud/ipv4/{id}/detach/` route, so `compute`-style IPv4 detach callers are unaffected.
- **Six enum components renamed off content-derived names.** Where several serializers expose a field called `status`, `type` or `priority` over different choice sets, drf-spectacular was naming the component by hashing its values, so adding a single choice silently renamed the type. These are now pinned:

  | Was | Now |
  |-----|-----|
  | `Priority3cdEnum` | `TicketPriorityEnum` |
  | `Status03cEnum` | `InvoiceStatusEnum` |
  | `Status63aEnum` | `ServiceStatusEnum` |
  | `StatusA57Enum` | `ResourceStatusEnum` |
  | `StatusEf2Enum` | `TicketStatusEnum` |
  | `Type85bEnum` | `ClusterTypeEnum` |

  Generated constants follow the type, so `STATUSA57ENUM_ACTIVE` becomes `RESOURCESTATUSENUM_ACTIVE`, and so on. This is a one-time rename: the names no longer move when a choice set gains a value. `ClusterType.type` had already been renamed once this way (`Type2faEnum` → `Type85bEnum` when `beta` was added) and now shares the pre-existing `ClusterTypeEnum` that carried the identical `dev`/`prod`/`beta` set under a second name.

### Added

- **`AttachIPv4Request.Reboot` and `AttachIPv6Request.Reboot`** (`*bool`, default `false`). A public address is written to the machine config and the guest OS only reads it while booting, so on a running server the address is inert until a restart. Set `Reboot` to have the API issue that restart.
- **`AttachIPv4Response` and `AttachIPv6Response` gain `RebootRequired` and `Rebooted`.** `Attached` alone could describe a server that answers neither ping nor SSH on the new address; these say whether a restart is still owed and whether one was performed. A stopped server reports `RebootRequired: false, Rebooted: false` and is never booted just to pick the address up, and `Reboot: true` on a rescue-mode or transitioning server keeps `RebootRequired: true` rather than rebooting out of the rescue ISO.
- **`AttachIPv6Response`** is new. `POST /api/cloud/servers/{id}/attach-ipv6/` previously echoed the request body back, so there was no `attached` flag to check.
- **Rescue mode**: `POST /api/cloud/servers/{id}/rescue/enter/` and `.../rescue/exit/`, typed as `RescueEnterQueued` / `RescueExitQueued`.
- **Boot ISOs**: `GET /api/cloud/servers/{id}/boot-isos/` with `BootISO`, `PaginatedBootISOList`, and `IsoBootRequest`.
- **Glue / personal-DNS records**: `/api/domain/domain/{domain}/dns/` and `/api/domain/domain/{domain}/dns/{name}/`, typed as `DNSGlue` and `PaginatedDNSGlueList`.
- `TicketMessage`, `ServiceCompany`, `DestroyProtectionResponse`, and `CategoryEnum`.

### Fixed

- **`attach-ipv4` reports a missing field as a missing field.** Omitting `ipv4` returned `Object with address=None does not exist`, which reads as a bad address rather than a bad field name; it is now `400 {"ipv4": ["This field is required."]}`.
- **`attach-ipv6` rejects a conflicting address with a `400`** instead of `200` plus a message, so a failed attach no longer looks like a success. Re-attaching the address a server already has is idempotent.

## v0.10.2

### Added

- `ServerProduct.AvailableGenerations []string` — which hardware generations a SKU is enabled on. Useful to render a generations column in package listings or pre-validate `--generation` choices.
- `FloatingIPv4.ReverseDns` and `FloatingIPv6.ReverseDns` — PTR record on the listing endpoints, no extra rdns fetch needed.
- `ServerDetail.FloatingIps []FloatingIPSummary` — floating IPs this VM is authorized to claim (id, version, address, label, reverse_dns). Populated from FloatingIPv{4,6}Authorization rows; complements the regular `Networks` block which only covers attached NICs.

## v0.10.1

### Fixed

- `CloudFloatingIpv4AuthorizationsList` and `CloudFloatingIpv6AuthorizationsList` restored after a regression in v0.10.0. The backend's schema annotation was dropped earlier so drf-spectacular fell back to the viewset's primary serializer, making the SDK type the response as `*FloatingIPv4`/`*FloatingIPv6` (single object) under a `Retrieve` operation. Schema now correctly advertises `PaginatedFloatingIPAuthorizationList` and the SDK methods take a `Page()` builder like other paginated endpoints.

## v0.10.0

### Added

- Floating IP rDNS: `CloudFloatingIpv4Rdns{Retrieve,Create}` and `CloudFloatingIpv6Rdns{Retrieve,Create}` for reading and setting the PTR record on a floating IPv4/IPv6 address. Floating-backed IPs used to be hidden from the regular `PublicIPv4`/`PublicIPv6` viewsets, so this is the only API path that can set their reverse DNS.

## v0.9.0

### Added

- `ApiCloudServersDetachIpv4CreateRequest.Ipv4(slug string)` builder for the new `?ipv4=<id|slug>` query parameter on `POST /cloud/servers/{id}/detach-ipv4/`. Required when the server has more than one IPv4 attached (multi-NIC support); omit to detach the primary NIC's IPv4 on single-IPv4 servers.
- New typed response models `AttachIPv4Response`, `DetachIPv4Response`, `AttachIPv6Response`, `DetachIPv6Response` carrying the boolean `Attached`/`Detached` field that the backend was already returning but the SDK previously dropped due to a schema name collision with the request body type.

### Changed

- **BREAKING**: `ApiCloudServersAttachIpv4CreateRequest.Execute()` now returns `*AttachIPv4Response` instead of `*AttachIPv4` (the same change for `AttachIpv6` / `DetachIpv4` / `DetachIpv6`). Callers that only checked the error are unaffected; callers that read `.Ipv4` on the previous return value need to switch to `.Attached` / `.Detached`.

## v0.8.0

### Added

- `ServerProduct` now carries `Cpus`, `Memory`, `DiskSize`, `Traffic` (int32) so package sizing is visible without probing an existing server.
- `ApiCloudServerPackagesListRequest.Generation(slug string)` filters the package list by hardware generation. Backend excludes free-tier-only packages when the generation is not flagged free-tier eligible.

## v0.7.0

### Added

- Floating IP support. New API groups `cloud_floating_ipv4` and `cloud_floating_ipv6` cover list, create, retrieve, destroy, plus the `authorize`, `unauthorize`, and `authorizations` actions. Floating IPs can be authorized on multiple servers simultaneously for customer-managed HA (keepalived/VRRP inside the guest).
- New model types: `FloatingIPv4`, `FloatingIPv6`, `FloatingIPv4Create`, `FloatingIPv6Create`, `FloatingIPAuthorization`, `FloatingIPAuthorizeRequest`, `FloatingIPv4AuthorizeResponse`, `FloatingIPv4UnauthorizeResponse`, `FloatingIPv6AuthorizeResponse`, `FloatingIPv6UnauthorizeResponse`, `PaginatedFloatingIPv4List`, `PaginatedFloatingIPv6List`.

## v0.6.0

### Added

- `ServerAdd.UserData` field for cloud-init startup scripts (bash with shebang or `#cloud-config` YAML), max 64 KiB, Linux images only.

## v0.5.0

### Changed

- Generated under the rebuilt CI pipeline (validate + smoke + matrix + single-click approval gate); no functional changes.

### Notes

- No SDK API changes — generated from the same schema as 0.4.x.

## v0.4.1

### Fixed

- Removed `decoder.DisallowUnknownFields()` from all model `UnmarshalJSON` methods — API responses with new fields no longer cause silent deserialization failures

## v0.4.0

### Added

- `Server.Generation` field — server hardware generation (e.g. `general-purpose`)
- New API groups: cloud generations, server packages by generation
- `ServerAdd.NoNetworkAcknowledged` field for servers without public networking

### Changed

- Regenerated from latest API schema

## v0.3.0

### Added

- Kubernetes API: clusters, node pools, nodes, HTTP/TCP/UDP routes
- Billing API: funds, deposits, invoices, services, subscriptions
- Dedicated servers API
- FreeDNS API
- Hosting API
- Support tickets API
- Domain API: registrants, transfers, nameservers, TLD listing

### Changed

- Regenerated from latest API schema with full API coverage

## v0.2.0

### Added

- Cloud compute: servers, images, packages, volumes, firewalls, IPs, networks
- Account management: profile, SSH keys, API tokens
- Convenience wrapper (`pidginhost.New(token, apiURL)`)
