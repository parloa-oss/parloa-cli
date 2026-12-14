# Parloa Public API CLI Reference

Full command reference for `parloa`.

## Commands

- [`parloa agent-blueprints`](#parloa-agent-blueprints)
- [`parloa attribute-values`](#parloa-attribute-values)
- [`parloa attributes`](#parloa-attributes)
- [`parloa channels`](#parloa-channels)
- [`parloa collections`](#parloa-collections)
- [`parloa connectors`](#parloa-connectors)
- [`parloa data-sharing-exports`](#parloa-data-sharing-exports)
- [`parloa deployments`](#parloa-deployments)
- [`parloa environment-variables`](#parloa-environment-variables)
- [`parloa environments`](#parloa-environments)
- [`parloa evaluations`](#parloa-evaluations)
- [`parloa files`](#parloa-files)
- [`parloa hooks`](#parloa-hooks)
- [`parloa imports`](#parloa-imports)
- [`parloa models`](#parloa-models)
- [`parloa oauth`](#parloa-oauth)
- [`parloa secrets`](#parloa-secrets)
- [`parloa simulations`](#parloa-simulations)
- [`parloa skills`](#parloa-skills)
- [`parloa sources`](#parloa-sources)
- [`parloa tenant-urls`](#parloa-tenant-urls)
- [`parloa text-splitters`](#parloa-text-splitters)

---

### `parloa agent-blueprints`

#### `parloa agent-blueprints create`

Creates an agent blueprint and returns it. The optional pricing_tier initializes its pricing and initial model as part of creation; omitting it preserves default initialization. An unsupported pricing_tier returns 422 with an error at /pricing_tier. The body names and describes the agent blueprint; server-managed fields such as id and status are ignored if sent, rather than rejected. A name already used in the tenant returns 409. A 504 means the create did not confirm its outcome and may still have been applied — if the request carried an Idempotency-Key, repeat it with the same key to get its result; otherwise list the agent blueprints to find out. A new agent blueprint comes with two subtask agents, "Entry Point" and "Fallback". An agent blueprint holds at most one entry point and one fallback, so a subtask agent of your own takes either role by updating or renaming these two, not by creating another.

**Permission set:** Agent builder.

`POST /v1/agent-blueprints`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Optional; recommended. A unique string the client generates, scoped to the caller's tenant. A retry with the same key creates no second agent blueprint: it answers `201` with the agent blueprint the first request created, as that agent blueprint is now. The key stays bound to that agent blueprint, also after it is deleted: a retry then answers it with status ARCHIVED. The same key with a different body answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and creates nothing: send a new key for each new agent blueprint. Fields this operation ignores are not compared. A request without the key is not deduplicated. An empty or blank key, a key outside 1 to 255 printable ASCII characters, or one that holds a comma, answers `400` `REQUEST_ERROR` with one row with `parameter` `Idempotency-Key` and code `INVALID`, and nothing is run. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--description` | `string` | No | Free-text description of the agent blueprint. |
| `--name` | `string` | Yes | Display name of the agent blueprint. String fields are returned as stored. Apply output encoding for your rendering context before you display them. |
| `--pricing-tier` | `BASIC | STANDARD | ADVANCED | EXTENDED` | No | Pricing tier used to initialize the new agent blueprint, including its initial model. Omit it to use the default initialization. Unsupported tiers return 422 with an error at /pricing_tier. |

#### `parloa agent-blueprints create-subtask-agent`

Adds a subtask agent to the agent blueprint's draft and returns it. The body may name the identifier the subtask agent is created under as id, a version 4 UUID, and the subtask agent, Location and links.self carry that identifier; without one, this API assigns it. An id that is not a version 4 UUID is refused with 422, and so is an id another subtask agent of the agent blueprint already holds. Adding a subtask agent rewrites the whole draft, so a concurrent write to the same agent blueprint can be lost — this operation carries no precondition, a request whose If-Match names an entity tag is refused with 412, and a caller that must not lose a write should serialise its own writes to one agent blueprint. When the agent blueprint has no draft because it was published, the current published version is what the new draft is forked from. Subtask agent validity is the configuration's rule rather than this API's: a name already taken, a second entry point or fallback, or a skill the agent blueprint cannot reach is refused with 422. A new agent blueprint comes with an "Entry Point" and a "Fallback" subtask agent, so update or rename those rather than create another entry point or fallback. A retry with the same Idempotency-Key and the same body answers the subtask agent the first request created and writes nothing. Without the key, a retry is a new create: when it sends no id, the configuration refuses the repeated name with 422 once the first attempt took it, and when it repeats the id, it is refused with 422. That refusal names the subtask agent that holds the name or the id. A 504 means the write did not confirm its outcome and may already have been applied; repeat it with the same Idempotency-Key to get its result, or list the subtask agents to find out what landed. The actions field is Studio-only, is not supported by this API and is ignored; assign skills with available_skill_ids. An {{env.<id>}} reference in activation_instructions or resolution_instructions must name an environment variable that exists: each one that does not is refused with 422, one errors[] row with the code NOT_FOUND per reference, its pointer naming the field that holds it, with params.resource environment_variable, params.id the id the reference names, and params.occurrence its position among the {{env}} references of that field. When the environment variables cannot be read, the write fails with 503, or with 403 when the caller may not read them, and the draft is unchanged. A routing key storage.<name> must name a storage variable the agent blueprint declares: each one that does not is refused with 422, and the draft is unchanged.

**Permission set:** Agent builder.

`POST /v1/agent-blueprints/{agent_blueprint_id}/subtask-agents`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Identifier of the agent blueprint the subtask agents belong to. |
| `--idempotency-key` | `string` | No | Optional; recommended. A unique string the client generates. Without an id in the body, the identifier of the new subtask agent is derived from the key and the agent blueprint, so the key is bound to this agent blueprint. A retry with the same key and the same body writes nothing: it answers `201` with the subtask agent the first request created. Under a derived id, the same key with a different body, or after that subtask agent was changed, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`, `params.resource` `subtask_agent` and `params.id` the identifier of the subtask agent the key matched) and writes nothing. With an id in the body, the subtask agent under that id counts as the first request only while it holds the name the request sends: then the same body answers `201` and a different body answers that `409`, both writing nothing. Any other subtask agent under the id is refused with 422, and the same key with another id in the body is a new create: the key does not bind an id the caller chose. A setting the stored subtask agent lacks because its feature is off for the tenant is not compared, so a retry that only adds such a setting is answered as the same body. Two requests with one key that run at the same time are not told apart: the last write wins under one identifier, so send a retry only after the first request answered. The key holds while the current configuration of the agent blueprint holds that subtask agent: the draft, or the newest version when there is no draft. Once it is deleted from there, the same key creates it again. A request without the key is not deduplicated. An empty or blank key, a key outside 1 to 255 printable ASCII characters, or one that holds a comma, answers `400` `REQUEST_ERROR` with one row with `parameter` `Idempotency-Key` and code `INVALID`, and nothing is run. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--activation-instructions` | `string` | No | Instructions describing when this subtask agent should take over. Omit it to create the subtask agent unwritten and fill it in later. |
| `--available-skill-ids` | `string[]` | No | Identifiers of the skills this subtask agent may call. |
| `--conversation-profile` | `STANDARD | PATIENT | QUICK` | No | Conversation pacing profile: STANDARD, PATIENT or QUICK. Requires conversation profiles to be enabled. |
| `--fallback-policy` | `object` | No | Policy for a subtask agent with is_fallback: true. Requires terminal fallback to be enabled. |
| `--fallback-policy.type` | `TERMINAL` | No | TERMINAL opts the fallback subtask agent into terminal fallback behavior. |
| `--id` | `string (uuid)` | No | Identifier the subtask agent is created under, a version 4 UUID. Omit it and this API assigns one. An identifier another subtask agent of the agent blueprint holds is refused with 422, unless the request repeats, under the same Idempotency-Key, a create that already landed: that repeat answers the subtask agent it created. |
| `--is-enabled` | `boolean` | No | Whether the subtask agent can be activated. Defaults to enabled. |
| `--is-entry-point` | `boolean` | No | Whether the conversation starts at this subtask agent. An agent blueprint holds at most one entry point, and the configuration rules refuse a second with 422. |
| `--is-fallback` | `boolean` | No | Whether this subtask agent handles a conversation no other subtask agent claimed. |
| `--name` | `string` | Yes | Display name, unique among the subtask agents of the agent blueprint. String fields are returned as stored. Apply output encoding for your rendering context before you display them. |
| `--pin-handoff-rules` | `object[]` | No | Task-completion handoffs. At most one rule. Requires pin handoffs to be enabled. |
| `--resolution-instructions` | `string` | No | Instructions describing how this subtask agent completes its task and hands control back. Omit it to create the subtask agent unwritten and fill it in later. |
| `--routing-policies` | `SubtaskAgentRoutingCondition[][]` | No | Activation restrictions. Conditions are AND within a group and OR between groups. |
| `--skill-error-handoff-rules` | `object[]` | No | Handoffs triggered by skill failures. |
| `--skill-handoff-rules` | `object[]` | No | Handoffs triggered by skill output. |
| `--user-intent-handoff-rules` | `object[]` | No | Handoffs triggered by a detected intent. |
| `--user-intents` | `object[]` | No | Intents this subtask agent can detect. |

#### `parloa agent-blueprints delete`

Deletes an agent blueprint that no deployment still holds. Before deleting, this operation reads the agent blueprint's deployments, as GET /v1/agent-blueprints/{agent_blueprint_id}/deployments returns them, and refuses with 409 while any of them has a status other than DEACTIVATED — DEACTIVATING and FAILED included. The 409 names each deployment that holds the agent blueprint. To clear it, delete each of those deployments (DELETE /v1/agent-blueprints/{agent_blueprint_id}/deployments/{deployment_id}), or deactivate it (POST /v1/agent-blueprints/{agent_blueprint_id}/deployments/{deployment_id}:deactivate) and poll it until its status reads DEACTIVATED, then repeat this delete. The check and the delete are two steps, not one transaction: a deployment created between them is not seen. The delete is a soft delete. A later GET /v1/agent-blueprints/{agent_blueprint_id} still returns the agent blueprint, with status ARCHIVED, and repeating the delete returns 204 again. The delete does not cascade: a DEACTIVATED deployment of the agent blueprint is left in place and still references it, so delete it separately once it is no longer needed. An unknown agent_blueprint_id, or one outside the authenticated caller's tenant, returns 404.

**Permission set:** Agent builder.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Stable identifier of the agent blueprint. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` answers `204` again. |

#### `parloa agent-blueprints delete-subtask-agent`

Removes one subtask agent from the agent blueprint's draft. When the agent blueprint has no draft, the write opens one from its newest published version. Published versions and deployments are unchanged. An unknown agent blueprint or subtask agent, including a subtask agent already deleted, returns 404. An entry point or fallback may be removed: a draft may hold incomplete configuration, subject to the configuration rules checked on the write. The delete does not cascade or reassign roles, and it changes no other subtask agent: while a handoff rule of another subtask agent (a user-intent, skill, skill error or pin handoff rule) targets this one, the delete is refused with 422 and nothing is written. Remove or retarget those rules first. This rewrites the whole draft without a precondition, so a concurrent write can be lost. Serialise writes to one agent blueprint. A 504 means the outcome is unknown and the deletion may already have landed; read the subtask agent before retrying.

**Permission set:** Agent builder.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/subtask-agents/{subtask_agent_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Identifier of the agent blueprint the subtask agents belong to. |
| `--subtask-agent-id` | `string` | Yes | Identifier of the subtask agent, as the collection publishes it. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |

#### `parloa agent-blueprints get`

Returns a single agent blueprint by id. An unknown id returns 404. The ETag header carries the validator of the body this read answers, for If-None-Match on a later read of the same URI.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Stable identifier of the agent blueprint. |
| `--fields` | `string` | No | Comma-separated top-level properties of this resource to return. `id` is always returned even when omitted, and an unknown name is ignored rather than rejected. Omit the parameter for the full representation. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--if-none-match` | `string` | No | The ETag of an earlier response of this operation. While the resource still has that entity tag, the answer is 304 with no body. |

#### `parloa agent-blueprints get-draft`

Returns the agent blueprint's draft: the configuration the next publish freezes into a version, with when and by whom it was last saved. The configuration uses the same schema as the configuration of a version. It names the skills, hooks and subtask agents the draft holds by id in skill_ids, hook_ids and subtask_agent_ids; read the skills and the hooks from GET /v1/agent-blueprints/{agent_blueprint_id}/skills and /hooks, and the subtask agents from the subtask agents collection of this agent blueprint, each without a version. Agent blueprint metadata such as the name is not part of the draft; read it from the agent blueprint. The ETag of this read names this draft configuration.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/draft`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Stable identifier of the agent blueprint. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa agent-blueprints get-subtask-agent`

Returns one subtask agent of one agent blueprint, addressed by the identifier the collection publishes for it. The representation is the schema the collection serves. Like the collection, it is read from the agent blueprint's current configuration: its draft while one exists, and the most recently published version once the draft has been published. A subtask agent the current configuration does not hold is a 404, whether it never existed, was removed, or only exists in a version that is no longer current — publishing an agent blueprint changes what this operation returns.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/subtask-agents/{subtask_agent_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Identifier of the agent blueprint the subtask agents belong to. |
| `--subtask-agent-id` | `string` | Yes | Identifier of the subtask agent, as the collection publishes it. |
| `--fields` | `string` | No | Comma-separated top-level properties of this resource to return. `id` is always returned even when omitted, and an unknown name is ignored rather than rejected. Omit the parameter for the full representation. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa agent-blueprints get-version`

Returns one published version of one agent blueprint, addressed by the identifier the versions collection publishes for it. The agent blueprint's draft is not a version: read it at /agent-blueprints/{agent_blueprint_id}/draft. The representation is the schema the collection serves plus configuration, the agent blueprint configuration the version holds. The configuration names the skills, hooks and subtask agents the version holds by id in skill_ids, hook_ids and subtask_agent_ids; read the skills and the hooks from GET /v1/agent-blueprints/{agent_blueprint_id}/skills and /hooks, and the subtask agents from the subtask agents collection of this agent blueprint, each with the version parameter set to this version's id. Apart from those IDs, the fields of the configuration can change in a future major version. A version that cannot be read because of a fault in its stored data returns 502. The collection never carries configuration. This operation does not return labels or frozen_at; read them from the versions list. created_at, created_by, updated_at, updated_by and attributes are omitted when unknown. agent_blueprint_id, id and version are always present, agent_blueprint_id being the agent blueprint the version was read under.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/versions/{version_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Stable identifier of the agent blueprint. |
| `--version-id` | `string` | Yes | Identifier of the version, as the versions collection publishes it. |
| `--fields` | `string` | No | Comma-separated top-level properties of this resource to return. `id` is always returned even when omitted, and an unknown name is ignored rather than rejected. Omit the parameter for the full representation. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa agent-blueprints list`

Returns one cursor-paginated page of the agent blueprints visible to the authenticated caller. Walk the collection with pagination.next_cursor until has_more is false. Cursors expire after one hour and retain their original page size. A cursor can also stop being valid earlier. If a cursor is refused, restart without a cursor. No field is sortable or filterable. A query parameter this operation does not declare, such as offset, limit, sort or filter[...], is ignored rather than refused. Agent blueprints are returned most recently updated first. That order is not stable across a walk: the position a cursor holds is an index into it, and updating any agent blueprint moves it to the front, so an agent blueprint can be skipped or repeated between two page requests. Treat a walk as a snapshot of a changing collection rather than an exact census, and match items by id rather than by position.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--cursor` | `string` | No | Token from a previous response's pagination.next_cursor. Omit it for the first page. Do not parse or construct one. Cursors expire after one hour and retain their original page size. A cursor can also stop being valid earlier. If a cursor is refused, restart without a cursor. |
| `--page-size` | `integer` | No | Items to return per page. Defaults to 20 and is clamped into 1-100 rather than rejected, so a larger value returns 100 items. A value that is not an integer is rejected with 400. |
| `--fields` | `string` | No | Comma-separated top-level properties of this resource to return. `id` is always returned even when omitted, and an unknown name is ignored rather than rejected. Omit the parameter for the full representation. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa agent-blueprints list-subtask-agents`

Returns one cursor-paginated page of the subtask agents that compose one agent blueprint, in the order the agent blueprint's configuration holds them. Walk the collection by re-requesting with the cursor from pagination.next_cursor until has_more is false. No field is sortable or filterable. A query parameter this operation does not declare, such as offset, limit, sort or filter[...], is ignored rather than refused. Without the version parameter, the collection reflects the agent blueprint's current configuration: its draft while one exists, and the most recently published version once the draft has been published. An agent blueprint that holds neither answers with an empty page rather than 404. Read the subtask agents of a specific configuration version with the version parameter. Subtask agents are a part of that configuration document rather than a collection of their own, so every page is served from a fresh read of it and a cursor issued before a concurrent edit can skip or repeat an entry — match items by id rather than by position, and prefer a page size that returns the whole set in one request.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/subtask-agents`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Identifier of the agent blueprint the subtask agents belong to. |
| `--cursor` | `string` | No | Token from a previous response's pagination.next_cursor. Omit it for the first page. Do not parse or construct one. Cursors expire after one hour and retain their original page size. A cursor can also stop being valid earlier. If a cursor is refused, restart without a cursor. |
| `--page-size` | `integer` | No | Items to return per page. Defaults to 20 and is clamped into 1-100 rather than rejected, so a larger value returns 100 items. A value that is not an integer is rejected with 400. |
| `--fields` | `string` | No | Comma-separated top-level properties of this resource to return. `id` is always returned even when omitted, and an unknown name is ignored rather than rejected. Omit the parameter for the full representation. |
| `--version` | `string (uuid)` | No | Identifier of the agent blueprint version to read the subtask agents from. Omit it to read the agent blueprint's current configuration: its draft while one exists, and the most recently published version otherwise. A value that is not a UUID is rejected with 400, and a UUID naming no version of this agent blueprint is a 404. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa agent-blueprints list-versions`

Returns one cursor-paginated page of the published versions of one agent blueprint, newest first. Every entry is immutable. The agent blueprint's draft is not an entry: read it at /agent-blueprints/{agent_blueprint_id}/draft. Walk the collection by re-requesting with the cursor from pagination.next_cursor until has_more is false. No field is sortable or filterable. A query parameter this operation does not declare, such as offset, limit, sort or filter[...], is ignored rather than refused. The walk reaches every published version of the agent blueprint: has_more is false only on the last page of its history. Cursors expire after one hour and retain their original page size. If a cursor is refused, restart without a cursor. Address a version by its id, and show its version to people. Versions are ordered by created_at, newest first. Versions with the same created_at are ordered by id, descending. Text is compared by character code, not by locale. This order is unique, and a cursor holds the last item a page returned rather than a count of positions, so a walk neither skips nor repeats an item that exists from its first page to its last, even when other items are created or deleted between two page requests. An item created during a walk normally sorts before the cursor and appears only on a walk restarted without a cursor; one that sorts after the cursor, such as one created at the same instant as the last item a page returned, can appear on a later page.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/versions`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Stable identifier of the agent blueprint. |
| `--cursor` | `string` | No | Token from a previous response's pagination.next_cursor. Omit it for the first page. Do not parse or construct one. Cursors expire after one hour and retain their original page size. A cursor can also stop being valid earlier. If a cursor is refused, restart without a cursor. |
| `--page-size` | `integer` | No | Items to return per page. Defaults to 20 and is clamped into 1-100 rather than rejected, so a larger value returns 100 items. A value that is not an integer is rejected with 400. |
| `--fields` | `string` | No | Comma-separated top-level properties of this resource to return. `id` is always returned even when omitted, and an unknown name is ignored rather than rejected. Omit the parameter for the full representation. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa agent-blueprints open-draft`

Opens the draft of the agent blueprint from its newest published version, so a client can edit a published agent blueprint without sending the configuration back first. This writes the configuration and the subtask agents of the newest published version as the draft, and answers 201 when this request created the draft, which then also takes the skills and hooks of that version, and 200 when the agent blueprint already held one. A draft the agent blueprint already holds gets that configuration and those subtask agents, so changes to them that were never published are lost: read the draft first when they matter. Its skills and hooks stay as they are, as on every draft write. There is no request body: a body is ignored. Opening is optional: PUT, PATCH and every write to a skill, hook or subtask agent open the draft too. There is no concurrency control in this version: the last write wins, and a request whose If-Match names an entity tag is refused with 412. This writes the draft and does not publish it. In welcome_message, error_message, intermediate_message_instructions and the persona fields, an environment variable is referenced as {{env.<id>}}, where <id> is the id of an environment variable, and a storage variable the configuration declares as {{storage.<name>}}. The {{env.<id>}} reference is replaced by the variable's value for the deployment's environment when the configuration is compiled. A PUT or PATCH that writes an {{env.<id>}} reference to an environment variable that does not exist is refused with 422 and leaves the draft unchanged: errors[] carries one row with the code NOT_FOUND for each such reference, its pointer naming the field that holds it, with params.resource environment_variable, params.id the id the reference names, and params.occurrence its position among the {{env}} references of that field. A variable's name in place of its id ({{env.<name>}}) is such a reference. A PATCH checks only the references in the fields it writes, so a reference already stored in a field the patch leaves as it is does not refuse it. Opening the draft checks no reference. A reference whose variable is deleted after the write is refused by the publish and by a deployment dry run. When the environment variables cannot be read, the write fails with 503, or with 403 when the caller may not read them, and stores nothing. A reference with no prefix ({{<name>}}) is not checked by the write: it does not resolve, and a deployment dry run refuses it with 422. Skills and hooks use the same {{env.<id>}} form.

**Permission set:** Agent builder.

`POST /v1/agent-blueprints/{agent_blueprint_id}/draft`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Stable identifier of the agent blueprint. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Optional; recommended. A unique string the client generates. A retry with the same key answers the status of the first request again, `201` included, with the draft as it is now, and writes nothing a second time. A retry is refused with `409` when the draft was published or deleted since, or when the newest published version or the draft changed so that the open writes something else. A request without the key writes again, and answers `200` when the agent blueprint already held a draft. An empty or blank key, a key outside 1 to 255 printable ASCII characters, or one that holds a comma, answers `400` `REQUEST_ERROR` with one row with `parameter` `Idempotency-Key` and code `INVALID`, and nothing is run. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |

#### `parloa agent-blueprints publish`

Publishes the agent blueprint's current draft as a new immutable version and returns it. The draft is validated first, and a draft that does not pass is refused with 422 without publishing anything: first the draft configuration, then every skill and every enabled hook the draft holds, each by the :validate operation of its own resource with the body that resource reads as now: POST /v1/agent-blueprints/{agent_blueprint_id}/{type}-skills/{skill_id}:validate for a skill, and /start-hooks/{hook_id}:validate or /end-hooks/{hook_id}:validate for a hook. A publish therefore applies the same rules as those operations, faults the skill or hook already stores included. A disabled hook is not checked: it does not run, and enabling it again judges the whole hook. When a skill or hook cannot be checked, the publish fails and nothing is published: no check is skipped. That is a 503 when a service this API uses cannot answer, a 403 when the caller may not check it, and a 409 when it left the draft while the publish checked it. The draft configuration check includes its environment variable references: every {{env.<id>}} reference in the configuration and in the activation_instructions and resolution_instructions of its subtask agents must name an environment variable that exists. Each one that does not answers one errors[] row with the code NOT_FOUND, with params.resource environment_variable, params.id the id the reference names, and params.occurrence its position among the {{env}} references of that field, its pointer naming the field that holds it: under /configuration for the configuration, and under /subtask-agents/{subtask_agent_id} for a subtask agent. When the environment variables cannot be read, the publish fails with 503, or with 403 when the caller may not read them, and nothing is published. The draft configuration check also includes the routing keys of its subtask agents: a storage.<name> key must name a storage variable the agent blueprint declares. There is no request body: what gets published is whatever the draft holds when the request arrives, so a caller that wants to publish specific changes writes them to the draft first, at /agent-blueprints/{agent_blueprint_id}/draft. An agent blueprint with no draft has nothing to publish. This does not block a deployment, because the version created with the agent blueprint can be deployed. A 504 means the publish did not answer in time and may still have been applied — repeat it with the same Idempotency-Key to get its result, or list the versions to find out. A published version is immutable — there is no PATCH and no DELETE.

**Permission set:** Agent builder.

`POST /v1/agent-blueprints/{agent_blueprint_id}/publish`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Stable identifier of the agent blueprint. |
| `--idempotency-key` | `string` | No | Optional; recommended. A unique string the client generates. A retry with the same key publishes nothing new: it answers with the version the first request published, as that version is now, also after the publish removed the draft. While the first publish with the key is still running, a retry answers `409`: repeat it after a short wait. The key is scoped to the caller's tenant and this agent blueprint. A request without the key is not deduplicated. An empty or blank key, a key outside 1 to 255 printable ASCII characters, or one that holds a comma, answers `400` `REQUEST_ERROR` with one row with `parameter` `Idempotency-Key` and code `INVALID`, and nothing is run. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |

#### `parloa agent-blueprints replace-draft`

Replaces the configuration of the agent blueprint's draft and returns the draft as stored, opening the draft if the agent blueprint has none. This is a full replace: an optional field the body omits is cleared. The body is the data member of a read, so that member sent back unchanged is a valid write: agent_blueprint_id, updated_at, updated_by and warnings are ignored rather than refused. Skills, hooks and subtask agents are not part of this body. Write them through their own resources. skill_ids, hook_ids and subtask_agent_ids are read-only and ignored. The draft keeps the subtask agents it holds, or, when the agent blueprint has no draft yet, the ones of its newest published version. The configuration is validated, and a refusal returns 422 and leaves the draft unchanged. There is no concurrency control in this version: the last write wins, and a request whose If-Match names an entity tag is refused with 412. This writes the draft and does not publish it. In welcome_message, error_message, intermediate_message_instructions and the persona fields, an environment variable is referenced as {{env.<id>}}, where <id> is the id of an environment variable, and a storage variable the configuration declares as {{storage.<name>}}. The {{env.<id>}} reference is replaced by the variable's value for the deployment's environment when the configuration is compiled. A PUT or PATCH that writes an {{env.<id>}} reference to an environment variable that does not exist is refused with 422 and leaves the draft unchanged: errors[] carries one row with the code NOT_FOUND for each such reference, its pointer naming the field that holds it, with params.resource environment_variable, params.id the id the reference names, and params.occurrence its position among the {{env}} references of that field. A variable's name in place of its id ({{env.<name>}}) is such a reference. A PATCH checks only the references in the fields it writes, so a reference already stored in a field the patch leaves as it is does not refuse it. Opening the draft checks no reference. A reference whose variable is deleted after the write is refused by the publish and by a deployment dry run. When the environment variables cannot be read, the write fails with 503, or with 403 when the caller may not read them, and stores nothing. A reference with no prefix ({{<name>}}) is not checked by the write: it does not resolve, and a deployment dry run refuses it with 422. Skills and hooks use the same {{env.<id>}} form.

A PUT or PATCH holds llm.model to the models the tenant offers, the list GET /v1/models serves at the configuration's pricing.tier. A name or a version the tenant does not offer, ignoring case, is refused with 422 and leaves the draft unchanged: errors[] carries one row with the code NOT_ENABLED, its pointer /configuration/llm/model/name for a name the tenant does not offer or /configuration/llm/model/version for a version of an offered model it does not offer, and params.allowed_values the names or versions the field accepts. A PUT always checks the model. A PATCH checks it only when it changes llm.model or pricing.tier, so a model already stored that the tenant no longer offers does not refuse a PATCH that leaves both as they are. When a write that checks the model cannot read the models, it stores nothing and fails with 403 when the caller may not read them, 502 when their source answers with an error or a list this service cannot read, 503 when it is unavailable or limits the request rate, and 504 when it does not answer in time.

**Permission set:** Agent builder.

`PUT /v1/agent-blueprints/{agent_blueprint_id}/draft`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Stable identifier of the agent blueprint. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--configuration` | `object` | No | The complete configuration the draft is to hold. This is a full replace: an optional field the body omits is cleared. Skills, hooks and subtask agents are not part of this body. Write them through their own resources. skill_ids, hook_ids and subtask_agent_ids are read-only and ignored, so a read sent back is a valid write. |
| `--configuration.agent-blueprint-flags` | `object` | No |  |
| `--configuration.agent-blueprint-flags.execution-mode` | `string` | No |  |
| `--configuration.agent-blueprint-flags.experimental-model` | `string` | No |  |
| `--configuration.deprecated` | `object` | No |  |
| `--configuration.deprecated.rba-branches` | `object` | No |  |
| `--configuration.deprecated.rba-input-variables` | `object` | No |  |
| `--configuration.error-message` | `string` | No |  |
| `--configuration.intermediate-message-instructions` | `string` | No |  |
| `--configuration.llm` | `object` | No |  |
| `--configuration.llm.model` | `object` | Yes |  |
| `--configuration.llm.parameters` | `object` | No |  |
| `--configuration.llm.prompt-guardrails` | `object` | No |  |
| `--configuration.llm.timeout` | `number` | No |  |
| `--configuration.persona` | `object` | Yes |  |
| `--configuration.persona.conversation-strategy` | `string` | No | Deprecated. Not used for AMP 2.0 agents. Removed in v2. |
| `--configuration.persona.persona` | `string` | No | Deprecated alias of role_and_tone (the agent prompt). Removed in v2. |
| `--configuration.persona.role-and-tone` | `string` | No | The prompt of the agent. Alias of persona: both hold the same text. |
| `--configuration.pricing` | `object` | No |  |
| `--configuration.pricing.model` | `none | complexity-tiers` | No |  |
| `--configuration.pricing.tier` | `string` | No |  |
| `--configuration.storage-variables` | `object` | Yes | Storage variables keyed by variable name. Each name must match the regular expression ^[a-zA-Z_][a-zA-Z0-9_]{0,63}$. Templates reference a variable as `storage.<name>`, so a name that is not a valid identifier is unreachable downstream. |
| `--configuration.templates` | `object` | Yes |  |
| `--configuration.templates.human-input` | `string` | No |  |
| `--configuration.templates.system-prompt` | `string` | No | Deprecated. Not used for AMP 2.0 agents. Removed in v2. |
| `--configuration.templates.tool-output` | `string` | No |  |
| `--configuration.welcome-message` | `string` | No |  |
| `--configuration.welcome-message-interruptible` | `boolean` | No |  |

#### `parloa agent-blueprints update`

Applies a JSON Merge Patch to an agent blueprint and returns it. Only name and description are mutable; a null description clears it. An unknown id returns 404. The ETag header of the answer carries the validator the agent blueprint has after the write. Read-only fields in the body are ignored, never refused, so the representation a read returns can be sent back with one change.

**Permission set:** Agent builder.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Stable identifier of the agent blueprint. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa agent-blueprints update-draft`

Applies a JSON Merge Patch (RFC 7396) to the configuration of the agent blueprint's draft and returns the draft as stored. A member merges into the stored one, null removes it, and an array replaces the stored array whole, so one variable changes without resending the others. A storage variable always holds a default, so null on its default sets the default to null rather than removing it. The type of the variable must include null; on any other type the patch is refused with 422 and a REQUIRED row at that default. Skills, hooks and subtask agents are not part of this body. Write them through their own resources. skill_ids, hook_ids and subtask_agent_ids are read-only and ignored. Server-managed fields, and any field the patch schema does not list, at any depth, are ignored rather than refused. When the agent blueprint holds no draft, this opens one from the configuration of its newest published version and applies the write to it. A draft is not deployed until it is published. A body without configuration changes nothing and returns the draft, and on an agent blueprint without a draft it opens one unchanged. The draft is read, patched and written back as a full replace. There is no concurrency control: the last write wins, so a change another write makes between the read and the write back is lost, also when it changes a different field. A request whose If-Match names an entity tag is refused with 412. The configuration is validated, and a refusal returns 422 and leaves the draft unchanged. The request must be application/merge-patch+json. In welcome_message, error_message, intermediate_message_instructions and the persona fields, an environment variable is referenced as {{env.<id>}}, where <id> is the id of an environment variable, and a storage variable the configuration declares as {{storage.<name>}}. The {{env.<id>}} reference is replaced by the variable's value for the deployment's environment when the configuration is compiled. A PUT or PATCH that writes an {{env.<id>}} reference to an environment variable that does not exist is refused with 422 and leaves the draft unchanged: errors[] carries one row with the code NOT_FOUND for each such reference, its pointer naming the field that holds it, with params.resource environment_variable, params.id the id the reference names, and params.occurrence its position among the {{env}} references of that field. A variable's name in place of its id ({{env.<name>}}) is such a reference. A PATCH checks only the references in the fields it writes, so a reference already stored in a field the patch leaves as it is does not refuse it. Opening the draft checks no reference. A reference whose variable is deleted after the write is refused by the publish and by a deployment dry run. When the environment variables cannot be read, the write fails with 503, or with 403 when the caller may not read them, and stores nothing. A reference with no prefix ({{<name>}}) is not checked by the write: it does not resolve, and a deployment dry run refuses it with 422. Skills and hooks use the same {{env.<id>}} form.

A PUT or PATCH holds llm.model to the models the tenant offers, the list GET /v1/models serves at the configuration's pricing.tier. A name or a version the tenant does not offer, ignoring case, is refused with 422 and leaves the draft unchanged: errors[] carries one row with the code NOT_ENABLED, its pointer /configuration/llm/model/name for a name the tenant does not offer or /configuration/llm/model/version for a version of an offered model it does not offer, and params.allowed_values the names or versions the field accepts. A PUT always checks the model. A PATCH checks it only when it changes llm.model or pricing.tier, so a model already stored that the tenant no longer offers does not refuse a PATCH that leaves both as they are. When a write that checks the model cannot read the models, it stores nothing and fails with 403 when the caller may not read them, 502 when their source answers with an error or a list this service cannot read, 503 when it is unavailable or limits the request rate, and 504 when it does not answer in time.

**Permission set:** Agent builder.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/draft`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Stable identifier of the agent blueprint. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa agent-blueprints update-subtask-agent`

Applies a JSON Merge Patch to one subtask agent of the agent blueprint's draft and returns the subtask agent as the draft holds it after the write. A field the body omits is left unchanged. Array fields, including routing policies, handoff rules, user intents and available_skill_ids, replace the whole array when sent; [] clears it. Omitted arrays are preserved. Send null for conversation_profile or fallback_policy to remove the explicit setting. Other writable fields do not accept null. The actions field is Studio-only, is not supported by this API and is ignored; assign skills with available_skill_ids. Read-only fields in the body are ignored, never refused, so the representation a read returns can be sent back with one change. Like the create, this rewrites the whole draft, so a concurrent write to the same agent blueprint can be lost — there is no precondition, and a request whose If-Match names an entity tag is refused with 412. When the agent blueprint has no draft because it was published, the current published version is what the new draft is forked from. A 504 means the write did not confirm its outcome and may already have been applied; re-read the subtask agent to find out what the draft holds. An {{env.<id>}} reference this patch adds to or changes in activation_instructions or resolution_instructions must name an environment variable that exists: each one that does not is refused with 422, one errors[] row with the code NOT_FOUND per reference, its pointer naming the field that holds it, with params.resource environment_variable, params.id the id the reference names, and params.occurrence its position among the {{env}} references of that field. When the environment variables cannot be read, the write fails with 503, or with 403 when the caller may not read them, and the draft is unchanged. A reference the patch leaves as it is is not checked. A routing key storage.<name> must name a storage variable the agent blueprint declares: each one that does not is refused with 422, and the draft is unchanged. The routing policies a patch sends are checked whole; a patch that leaves them out does not check them.

**Permission set:** Agent builder.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/subtask-agents/{subtask_agent_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Identifier of the agent blueprint the subtask agents belong to. |
| `--subtask-agent-id` | `string` | Yes | Identifier of the subtask agent, as the collection publishes it. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

---

### `parloa attribute-values`

#### `parloa attribute-values create`

Values are stored normalised as attribute names are, and are unique within their attribute in that form. `attribute_id` comes from the path; it and any read-only or unknown field in the body are ignored, not rejected.

**Permission set:** Knowledge manager.

`POST /v1/knowledge/attributes/{attribute_id}/values`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--attribute-id` | `string` | Yes | The attribute's id, as returned when it was created. |
| `--if-match` | `string` | No | Only `*` is accepted: this operation's target has no `ETag` for a tag to match, so a tag or a list of tags is refused with 412 and nothing is written, and a malformed value with 400. Omit it to write unconditionally. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |
| `--idempotency-key` | `string` | No | Idempotency key, scoped to your tenant. The first successful (2xx) response is stored for 24 hours and replayed, without running the request again, for a repeat with the same method, target and payload; any other response is not stored, so a retry runs again. The same key with a different request returns 409. While an identical request is still in progress, a repeat returns 503 with `Retry-After`. Send it once, 1 to 255 characters. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--value` | `string` | Yes | At most 235 characters both as sent and once normalised (NFKC, zero-width characters removed, whitespace trimmed and collapsed); text that normalises to nothing is refused. A `<`, `>`, `"` or backtick, or a control or format character, is refused (`PATTERN`). String fields are returned as stored. Apply output encoding for your rendering context before you display them. |

#### `parloa attribute-values delete`

Deletes the value and removes it from every source. The value can be reused.

**Permission set:** Knowledge manager.

`DELETE /v1/knowledge/attributes/{attribute_id}/values/{value_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--attribute-id` | `string` | Yes | The attribute's id, as returned when it was created. |
| `--value-id` | `string` | Yes | The value's id, as returned when it was created under the attribute. |
| `--if-match` | `string` | No | Write only if the resource's current `ETag` is one of these, or `*` for any. Compared strongly, so a weak tag never matches. Omit it to write unconditionally. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |
| `--idempotency-key` | `string` | No | Idempotency key. Accepted and ignored: a delete stores nothing, so a retry after a successful delete answers 404. Send it once. |

#### `parloa attribute-values get`

One value, found only under its own attribute; any other parent is 404.

**Permission sets:** Knowledge manager (recommended), Agent builder.

`GET /v1/knowledge/attributes/{attribute_id}/values/{value_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--attribute-id` | `string` | Yes | The attribute's id, as returned when it was created. |
| `--value-id` | `string` | Yes | The value's id, as returned when it was created under the attribute. |
| `--if-none-match` | `string` | No | Answer `304` with no body if the resource still has one of these `ETag`s, or any `ETag` for `*`. Compared weakly. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |

#### `parloa attribute-values list`

Cursor-paginated: follow `links.next` or pass the prior response's `next_cursor`. Default sort is `-created_at,id`. This list has no sortable or filterable fields. Any `sort` value or `filter[...]` parameter returns 400.

**Permission sets:** Knowledge manager (recommended), Agent builder.

`GET /v1/knowledge/attributes/{attribute_id}/values`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--attribute-id` | `string` | Yes | The attribute's id, as returned when it was created. |
| `--sort` | `string` | No | This list has no sortable fields, so any value returns 400. |
| `--page-size` | `integer` | No | Items per page, 20 by default. The maximum is 100: a larger value is clamped to it, not rejected. |
| `--cursor` | `string` | No | Opaque token from a prior response's `next_cursor`. A client MUST NOT parse it; a malformed or unknown cursor is a 400. |
| `--fields` | `string` | No | Not supported on this list. The parameter is accepted and ignored, and every item carries all its fields. |
| `--if-none-match` | `string` | No | Answer `304` with no body if the resource still has one of these `ETag`s, or any `ETag` for `*`. Compared weakly. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |

#### `parloa attribute-values replace`

Full replace of `value`, stored normalised as on create. Read-only or unknown fields in the body are ignored, not rejected. With `If-Match`, the replace happens only if the value still has that `ETag`.

**Permission set:** Knowledge manager.

`PUT /v1/knowledge/attributes/{attribute_id}/values/{value_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--attribute-id` | `string` | Yes | The attribute's id, as returned when it was created. |
| `--value-id` | `string` | Yes | The value's id, as returned when it was created under the attribute. |
| `--if-match` | `string` | No | Write only if the resource's current `ETag` is one of these, or `*` for any. Compared strongly, so a weak tag never matches. Omit it to write unconditionally. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |
| `--idempotency-key` | `string` | No | Idempotency key. Accepted and ignored: a replace stores nothing, and repeating it leaves the same state, so a retry runs again and answers 200 with the current representation. A retry carrying the first request's `If-Match` answers 200 without writing while the resource still holds that body, and 412 once it has changed. Send it once. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--value` | `string` | Yes | At most 235 characters both as sent and once normalised (NFKC, zero-width characters removed, whitespace trimmed and collapsed); text that normalises to nothing is refused. A `<`, `>`, `"` or backtick, or a control or format character, is refused (`PATTERN`). String fields are returned as stored. Apply output encoding for your rendering context before you display them. On a replace the rule applies only when the text changes. |

---

### `parloa attributes`

#### `parloa attributes create`

Names are stored normalised (Unicode NFKC, whitespace collapsed, lower-cased) and are unique within your tenant in that form. Read-only fields (`id`, `created_at`, `updated_at`, `updated_by`) and any unknown field in the body are ignored, not rejected.

**Permission set:** Knowledge manager.

`POST /v1/knowledge/attributes`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--if-match` | `string` | No | Only `*` is accepted: this operation's target has no `ETag` for a tag to match, so a tag or a list of tags is refused with 412 and nothing is written, and a malformed value with 400. Omit it to write unconditionally. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |
| `--idempotency-key` | `string` | No | Idempotency key, scoped to your tenant. The first successful (2xx) response is stored for 24 hours and replayed, without running the request again, for a repeat with the same method, target and payload; any other response is not stored, so a retry runs again. The same key with a different request returns 409. While an identical request is still in progress, a repeat returns 503 with `Retry-After`. Send it once, 1 to 255 characters. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--name` | `string` | Yes | At most 235 characters both as sent and once normalised (NFKC, zero-width characters removed, whitespace trimmed and collapsed); text that normalises to nothing is refused. A `<`, `>`, `"` or backtick, or a control or format character, is refused (`PATTERN`). String fields are returned as stored. Apply output encoding for your rendering context before you display them. |

#### `parloa attributes delete`

Deletes the attribute and all its values, and removes them from every source. The name can be reused.

**Permission set:** Knowledge manager.

`DELETE /v1/knowledge/attributes/{attribute_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--attribute-id` | `string` | Yes | The attribute's id, as returned when it was created. |
| `--if-match` | `string` | No | Write only if the resource's current `ETag` is one of these, or `*` for any. Compared strongly, so a weak tag never matches. Omit it to write unconditionally. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |
| `--idempotency-key` | `string` | No | Idempotency key. Accepted and ignored: a delete stores nothing, so a retry after a successful delete answers 404. Send it once. |

#### `parloa attributes get`

One attribute of the caller's tenant; an id in another tenant is 404.

**Permission sets:** Knowledge manager (recommended), Agent builder.

`GET /v1/knowledge/attributes/{attribute_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--attribute-id` | `string` | Yes | The attribute's id, as returned when it was created. |
| `--if-none-match` | `string` | No | Answer `304` with no body if the resource still has one of these `ETag`s, or any `ETag` for `*`. Compared weakly. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |

#### `parloa attributes list`

Cursor-paginated: follow `links.next` or pass the prior response's `next_cursor`. Default sort is `-created_at,id`. This list has no sortable or filterable fields. Any `sort` value or `filter[...]` parameter returns 400.

**Permission sets:** Knowledge manager (recommended), Agent builder.

`GET /v1/knowledge/attributes`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--sort` | `string` | No | This list has no sortable fields, so any value returns 400. |
| `--page-size` | `integer` | No | Items per page, 20 by default. The maximum is 100: a larger value is clamped to it, not rejected. |
| `--cursor` | `string` | No | Opaque token from a prior response's `next_cursor`. A client MUST NOT parse it; a malformed or unknown cursor is a 400. |
| `--fields` | `string` | No | Not supported on this list. The parameter is accepted and ignored, and every item carries all its fields. |
| `--if-none-match` | `string` | No | Answer `304` with no body if the resource still has one of these `ETag`s, or any `ETag` for `*`. Compared weakly. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |

#### `parloa attributes replace`

Full replace of `name`, stored normalised as on create. Read-only or unknown fields in the body are ignored, not rejected. With `If-Match`, the replace happens only if the attribute still has that `ETag`.

**Permission set:** Knowledge manager.

`PUT /v1/knowledge/attributes/{attribute_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--attribute-id` | `string` | Yes | The attribute's id, as returned when it was created. |
| `--if-match` | `string` | No | Write only if the resource's current `ETag` is one of these, or `*` for any. Compared strongly, so a weak tag never matches. Omit it to write unconditionally. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |
| `--idempotency-key` | `string` | No | Idempotency key. Accepted and ignored: a replace stores nothing, and repeating it leaves the same state, so a retry runs again and answers 200 with the current representation. A retry carrying the first request's `If-Match` answers 200 without writing while the resource still holds that body, and 412 once it has changed. Send it once. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--name` | `string` | Yes | At most 235 characters both as sent and once normalised (NFKC, zero-width characters removed, whitespace trimmed and collapsed); text that normalises to nothing is refused. A `<`, `>`, `"` or backtick, or a control or format character, is refused (`PATTERN`). String fields are returned as stored. Apply output encoding for your rendering context before you display them. On a replace the rule applies only when the text changes. |

---

### `parloa channels`

#### `parloa channels create`

Creates a channel and returns the created resource. An audio ingress
(VOIP, WEBRTC) must carry both an `stt` and a `tts` capability, else
`422 REQUEST_ERROR`; every invalid body field is listed in `errors`. A `Content-Type`
other than `application/json` answers `415`. A `name` already taken by another channel of the
tenant answers `409 CONFLICT_ERROR`.

A `UNIVERSAL_CHAT` ingress needs Universal Chat to be enabled for the caller's tenant.
Without it the create answers `422 REQUEST_ERROR` with a `NOT_ENABLED` row at
`/ingress/type`, and no channel is created.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/channels`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--idempotency-key` | `string (uuid)` | No | Makes a retried write safe. Send a UUID: a retry with the same key and the same
request replays the original response, so a retried create does not make a second
channel. Only a completed response is stored — if the first request failed, the key
is released and the retry runs as a new request. Reusing the key with a different
request body, or while the first request is still being processed, returns `409`. A
key is scoped to your authenticated caller and kept for 24 hours.
 |
| `--if-match` | `string` | No | Not supported: this resource has no ETag, so an entity tag can never match and
answers `412`. `*` is accepted, because the collection always exists. A blank value
counts as absent. Any other value that is neither `*` nor a list of quoted entity tags
answers `400`.
 |
| `--parloa-correlation-id` | `string` | No | Your ID for tying related calls together: 1 to 200 printable ASCII characters without
spaces. A valid value is echoed back unchanged and recorded as `metadata.correlation_id` in
the audit event of each write that changes a channel. Any other value is ignored, and the
request still succeeds.
 |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--description` | `string` | No | Optional. `null` is the same as leaving it out. |
| `--direction` | `string` | Yes |  |
| `--ingress` | `string` | Yes | Union of ingress types, distinguished by `type` (each variant fixes it
with a const). Variants carry distinct required fields.
 |
| `--name` | `string` | Yes | Display name of the channel, unique within the tenant. String fields are returned as stored; encode them before display. |
| `--pipeline` | `object` | Yes | Keyed, flat capabilities. Execution order is owned by the runtime. |
| `--pipeline.barge-in` | `object` | No |  |
| `--pipeline.barge-in.barge-in-after-ms` | `number` | No | Milliseconds the agent's current utterance must have played before the
caller can barge in.
 |
| `--pipeline.barge-in.barge-in-min-words` | `number` | No |  |
| `--pipeline.barge-in.is-enabled` | `boolean` | No |  |
| `--pipeline.inbound` | `object` | No |  |
| `--pipeline.inbound.noise-reduction` | `object` | No |  |
| `--pipeline.inbound.silence-detection` | `object` | No |  |
| `--pipeline.inbound.stt` | `object` | No | Speech-to-text capability. Always on when present; required for an audio ingress. |
| `--pipeline.inbound.vad` | `object` | No |  |
| `--pipeline.outbound` | `object` | No |  |
| `--pipeline.outbound.ambient-sound` | `object` | No |  |
| `--pipeline.outbound.filler-sound` | `object` | No |  |
| `--pipeline.outbound.tts` | `object` | No | Text-to-speech capability. Always on when present; required for an audio ingress. |
| `--status` | `string` | No | Initial status. Defaults to ACTIVE. |

#### `parloa channels delete`

Archives the channel.

Differs from Concurrency: a missing `If-Match` returns `400`, a stale one `412`.

Archiving an archived channel returns `204` again. An archived channel keeps its
configuration, reads back with status `ARCHIVED`, and is left out of the list. While a
resource such as a production deployment depends on the channel, archiving returns `409`
with one `IN_USE` row whose `params.referenced_by` names that resource, and the channel stays
active.

A channel whose stored configuration this API cannot read answers `502` on read and is left
out of the list. A stale `If-Match` returns `412` with the channel's current `ETag`; retry
with that tag, or send `If-Match: *`.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/channels/{channel_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--channel-id` | `string (uuid)` | Yes | Opaque channel identifier (UUIDv7). Clients must not parse it. |
| `--if-match` | `string` | Yes | ETag from a previous read. A weak `W/"…"` ETag is accepted. A missing header
returns `400`, and a stale one returns `412`.
 |
| `--idempotency-key` | `string (uuid)` | No | Makes a retried write safe. Send a UUID: a retry with the same key and the same
request replays the original response, so a retried create does not make a second
channel. Only a completed response is stored — if the first request failed, the key
is released and the retry runs as a new request. Reusing the key with a different
request body, or while the first request is still being processed, returns `409`. A
key is scoped to your authenticated caller and kept for 24 hours.
 |
| `--parloa-correlation-id` | `string` | No | Your ID for tying related calls together: 1 to 200 printable ASCII characters without
spaces. A valid value is echoed back unchanged and recorded as `metadata.correlation_id` in
the audit event of each write that changes a channel. Any other value is ignored, and the
request still succeeds.
 |

#### `parloa channels get`

Returns a single channel by id. Send `If-None-Match` with a prior ETag
for a conditional read (`304` when unchanged). An `If-Match` that does not
match the current ETag answers `412` with that ETag. An unknown or
malformed id answers `404` whatever `If-Match` carries.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/channels/{channel_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--channel-id` | `string (uuid)` | Yes | Opaque channel identifier (UUIDv7). Clients must not parse it. |
| `--fields` | `string` | No | Comma-separated top-level fields to include. `id` is always returned. An empty
value returns the full channel; unknown entries are ignored, so a value naming
nothing known (`fields=nope`) returns the full channel too. `fields=id` returns
`id` alone.

The response schema describes the full channel. A selection can leave out any field
but `id`, required ones such as `status` included, so a client that validates
responses strictly against the schema should not send `fields`.

Honoured the same way on `GET /v1/channels` and `GET /v1/channels/{channel_id}`.
Sent more than once (`fields=id&fields=name`), it answers `400`.
 |
| `--if-none-match` | `string` | No | Conditional read. Returns `304` when the ETag still matches. |
| `--if-match` | `string` | No | Entity tags the current ETag must match. A match or `*` reads as usual; any
other tag answers `412`. A weak `W/"…"` tag is compared by its value. A blank value
counts as absent. Any other value that is neither `*` nor a list of quoted entity
tags answers `400`, unless the channel does not exist (`404`).
 |
| `--parloa-correlation-id` | `string` | No | Your ID for tying related calls together: 1 to 200 printable ASCII characters without
spaces. A valid value is echoed back unchanged and recorded as `metadata.correlation_id` in
the audit event of each write that changes a channel. Any other value is ignored, and the
request still succeeds.
 |

#### `parloa channels list`

Returns one page of the tenant's channels, excluding archived ones. Read a channel
by ID to see an archived channel. Supports filtering, sorting, and
field projection. Search channels by name with `search` (partial, case-insensitive)
or `filter[name]` (exact).

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/channels`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--page-size` | `integer` | No | Maximum items per page. Default 20. Clamped into `[1, 100]` rather than
rejected — `page_size=500` is accepted and served as 100, and `page_size=0` as 1.
A non-integer or negative value answers `400`.
 |
| `--cursor` | `string` | No | Opaque cursor for the next page. It keeps the page size of the first request,
clamped like `page_size`; a different `page_size` returns `400`. Do not change
`sort`, `search` or a filter during a walk. A channel created, updated or deleted
during a walk can be skipped or returned twice, so match channels by ID.
 |
| `--sort` | `string` | No | Sort order. Supported fields: `updated_at` and `name`. Prefix a field with `-` for
descending order. The default is `-updated_at`. One sort field per request.
 |
| `--fields` | `string` | No | Comma-separated top-level fields to include. `id` is always returned. An empty
value returns the full channel; unknown entries are ignored, so a value naming
nothing known (`fields=nope`) returns the full channel too. `fields=id` returns
`id` alone.

The response schema describes the full channel. A selection can leave out any field
but `id`, required ones such as `status` included, so a client that validates
responses strictly against the schema should not send `fields`.

Honoured the same way on `GET /v1/channels` and `GET /v1/channels/{channel_id}`.
Sent more than once (`fields=id&fields=name`), it answers `400`.
 |
| `--if-match` | `string` | No | Not supported: this resource has no ETag, so an entity tag can never match and
answers `412`. `*` is accepted, because the collection always exists. A blank value
counts as absent. Any other value that is neither `*` nor a list of quoted entity tags
answers `400`.
 |
| `--filter-status` | `string` | No | Filter by lifecycle status, as an exact match. A channel archived with `DELETE` is
never listed, so `ARCHIVED` matches only channels stored as archived without being
deleted; read a channel by ID to see a deleted one. Send a single value: a
comma-separated list returns `400`. Any other value returns `400`.
 |
| `--filter-ingress-type` | `string` | No | Filter by ingress type, as an exact match. Send a single value: a comma-separated
list returns `400`. Any other value returns `400`.
 |
| `--filter-sip-uri` | `string` | No | Filter by the SIP URI a VOIP channel answers on, as an exact match. Only the
first 64 characters are compared. Send a single value: a comma-separated list
returns `400`.
 |
| `--search` | `string` | No | Return only channels whose name contains this term, ignoring case:
`search=support` matches `Support Line` and `VIP support`. Only the channel
`name` is searched.

Send at most 64 UTF-16 code units, counting leading and trailing spaces; a
longer value answers `400` with a row at this parameter. Leading and trailing spaces
are not part of the term, and an empty or blank value is ignored. A comma is
part of the term, not a separator. Combined with `filter[name]`, a channel must
match both.
 |
| `--filter-name` | `string` | No | Return only channels whose name is exactly this value. The match is
case-sensitive and covers the whole name: `filter[name]=Support Line` matches
`Support Line`, not `support line` or `Support Line EU`. To match part of a name,
use `search`.

Send one name of at most 64 UTF-16 code units. A longer value, or one
containing a comma, answers `400` with a row at this parameter.

A page can hold fewer channels than `page_size`, or none, while `has_more` is
`true`; follow `next` for the rest.
 |
| `--parloa-correlation-id` | `string` | No | Your ID for tying related calls together: 1 to 200 printable ASCII characters without
spaces. A valid value is echoed back unchanged and recorded as `metadata.correlation_id` in
the audit event of each write that changes a channel. Any other value is ignored, and the
request still succeeds.
 |

#### `parloa channels update`

Updates a channel with a JSON Merge Patch (RFC 7396).

Differs from Concurrency: a stale ETag returns `200` instead of `412` when the channel already holds the requested change.

Omitted keys are unchanged. `null` clears `description` and removes a key inside
`pipeline.inbound.stt.provider_parameters` or `pipeline.outbound.tts.provider_parameters`,
including one the selected provider does not declare, in the same patch as a provider change
too; `null` on any other key returns `422`, like any other invalid field, one row per fault.
A patch that changes the STT or TTS `provider` while a stored `provider_parameters` key does not
fit the new provider returns `422` with one `INCOMPATIBLE_PROVIDER_PARAMETERS` row per key at
that `provider`; clear the key with `null` or send a value the new provider accepts in the same
patch. Immutable and
server-managed fields are ignored, so the `data` of a read can be sent back unchanged.
If an update fails with `502`, repeat the same request to complete it. An archived
channel cannot be updated (`409`).

A Universal Chat channel can be updated only while Universal Chat is enabled for the
caller's tenant. Otherwise the update returns `403` `AUTH_ERROR` with one `NOT_ENABLED`
row at the pointer `""`, and the channel is not changed. Reading, listing and archiving a
Universal Chat channel do not depend on it.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/channels/{channel_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--channel-id` | `string (uuid)` | Yes | Opaque channel identifier (UUIDv7). Clients must not parse it. |
| `--if-match` | `string` | Yes | ETag from a previous read. A weak `W/"…"` ETag is accepted. A missing header
returns `400`, and a stale one returns `412`.
 |
| `--idempotency-key` | `string (uuid)` | No | Makes a retried write safe. Send a UUID: a retry with the same key and the same
request replays the original response, so a retried create does not make a second
channel. Only a completed response is stored — if the first request failed, the key
is released and the retry runs as a new request. Reusing the key with a different
request body, or while the first request is still being processed, returns `409`. A
key is scoped to your authenticated caller and kept for 24 hours.
 |
| `--parloa-correlation-id` | `string` | No | Your ID for tying related calls together: 1 to 200 printable ASCII characters without
spaces. A valid value is echoed back unchanged and recorded as `metadata.correlation_id` in
the audit event of each write that changes a channel. Any other value is ignored, and the
request still succeeds.
 |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

---

### `parloa collections`

#### `parloa collections create`

Names are unique within your tenant. Read-only fields (`id`, `created_at`, `updated_at`, `updated_by`) and any unknown field in the body are ignored, not rejected.

**Permission set:** Knowledge manager.

`POST /v1/knowledge/collections`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--if-match` | `string` | No | Only `*` is accepted: this operation's target has no `ETag` for a tag to match, so a tag or a list of tags is refused with 412 and nothing is written, and a malformed value with 400. Omit it to write unconditionally. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |
| `--idempotency-key` | `string` | No | Idempotency key, scoped to your tenant. The first successful (2xx) response is stored for 24 hours and replayed, without running the request again, for a repeat with the same method, target and payload; any other response is not stored, so a retry runs again. The same key with a different request returns 409. While an identical request is still in progress, a repeat returns 503 with `Retry-After`. Send it once, 1 to 255 characters. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--description` | `string` | No |  |
| `--name` | `string` | Yes | Surrounding whitespace, a tab or newline included, is trimmed before the rule applies. A name holding a control or format character (Unicode Cc or Cf, such as a tab, newline, bidirectional control or zero-width character), or a `<`, `>`, `"` or backtick, is refused (`PATTERN`). On a replace the rule applies only when the name changes, so a stored name that predates it can be sent back as it is. String fields are returned as stored. Apply output encoding for your rendering context before you display them. |

#### `parloa collections delete`

Deletes the collection. Its sources are kept, are removed from the collection, and stay searchable. The name can be reused.

**Permission set:** Knowledge manager.

`DELETE /v1/knowledge/collections/{collection_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--collection-id` | `string` | Yes | The collection's id, as returned when it was created. |
| `--if-match` | `string` | No | Write only if the resource's current `ETag` is one of these, or `*` for any. Compared strongly, so a weak tag never matches. Omit it to write unconditionally. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |
| `--idempotency-key` | `string` | No | Idempotency key. Accepted and ignored: a delete stores nothing, so a retry after a successful delete answers 404. Send it once. |

#### `parloa collections get`

The collection. `GET /v1/knowledge/sources?filter[collection_id]=<id>` lists its sources. `If-None-Match` answers `304` while the `ETag` still matches.

**Permission sets:** Knowledge manager (recommended), Agent builder.

`GET /v1/knowledge/collections/{collection_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--collection-id` | `string` | Yes | The collection's id, as returned when it was created. |
| `--if-none-match` | `string` | No | Answer `304` with no body if the resource still has one of these `ETag`s, or any `ETag` for `*`. Compared weakly. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |

#### `parloa collections list`

Cursor-paginated: follow `links.next` or pass the prior response's `next_cursor`. Default sort is `-created_at,id`. This list has no sortable or filterable fields. Any `sort` value or `filter[...]` parameter returns 400.

**Permission sets:** Knowledge manager (recommended), Agent builder.

`GET /v1/knowledge/collections`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--sort` | `string` | No | This list has no sortable fields, so any value returns 400. |
| `--page-size` | `integer` | No | Items per page, 20 by default. The maximum is 100: a larger value is clamped to it, not rejected. |
| `--cursor` | `string` | No | Opaque token from a prior response's `next_cursor`. A client MUST NOT parse it; a malformed or unknown cursor is a 400. |
| `--fields` | `string` | No | Not supported on this list. The parameter is accepted and ignored, and every item carries all its fields. |
| `--if-none-match` | `string` | No | Answer `304` with no body if the resource still has one of these `ETag`s, or any `ETag` for `*`. Compared weakly. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |

#### `parloa collections replace`

Full replace of `name` and `description`. Read-only fields (`id`, `created_at`, `updated_at`, `updated_by`) and any unknown field in the body are ignored, not rejected. With `If-Match`, the replace happens only if the collection still has that `ETag`.

**Permission set:** Knowledge manager.

`PUT /v1/knowledge/collections/{collection_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--collection-id` | `string` | Yes | The collection's id, as returned when it was created. |
| `--if-match` | `string` | No | Write only if the resource's current `ETag` is one of these, or `*` for any. Compared strongly, so a weak tag never matches. Omit it to write unconditionally. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |
| `--idempotency-key` | `string` | No | Idempotency key. Accepted and ignored: a replace stores nothing, and repeating it leaves the same state, so a retry runs again and answers 200 with the current representation. A retry carrying the first request's `If-Match` answers 200 without writing while the resource still holds that body, and 412 once it has changed. Send it once. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--description` | `string` | No |  |
| `--name` | `string` | Yes | Surrounding whitespace, a tab or newline included, is trimmed before the rule applies. A name holding a control or format character (Unicode Cc or Cf, such as a tab, newline, bidirectional control or zero-width character), or a `<`, `>`, `"` or backtick, is refused (`PATTERN`). On a replace the rule applies only when the name changes, so a stored name that predates it can be sent back as it is. String fields are returned as stored. Apply output encoding for your rendering context before you display them. |

---

### `parloa connectors`

#### `parloa connectors get`

Returns one connector. An `INACTIVE` connector is returned too. It returns 404 when the ID is unknown, is not a valid ID, or belongs to another tenant. These three cases cannot be told apart.
**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/connectors/{connector_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--connector-id` | `string (uuid)` | Yes | The connector's `id`, as the connectors list returns it. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--if-none-match` | `string` | No | The `ETag` of a response you hold. While the response would be the same, the operation returns `304` with no body: use the copy you hold.
 |

#### `parloa connectors get-tool`

Returns one enabled tool. It returns 404 when the connector is not found, or the tool is not found, not enabled, or ambiguous (two or more enabled tools share its name).
**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/connectors/{connector_id}/tools/{tool_name}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--connector-id` | `string (uuid)` | Yes | The connector's `id`, as the connectors list returns it. |
| `--tool-name` | `ToolName` | Yes | The tool's `name`, as the connector's tool list returns it. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--if-none-match` | `string` | No | The `ETag` of a response you hold. While the response would be the same, the operation returns `304` with no body: use the copy you hold.
 |

#### `parloa connectors list`

Returns one page of the tenant's connectors. Every connector is listed, whatever its `status`.

Default order: newest first by `created_at`, then by `id`. The order does not change during a walk, so a connector is never skipped or repeated. A connector created after the first page is not part of that walk.
**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/connectors`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--cursor` | `string` | No | Token from a previous response's `pagination.next_cursor`. Omit it for the first page. Do not parse or build one. A malformed cursor is refused with 400; restart without a cursor.
 |
| `--page-size` | `integer` | No | Items per page. Defaults to 20. A value outside 1-100 is clamped into that range, not refused. A value that is not an integer is refused with 400.
 |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--if-none-match` | `string` | No | The `ETag` of a response you hold. While the response would be the same, the operation returns `304` with no body: use the copy you hold.
 |

#### `parloa connectors list-tools`

Returns one page of the connector's enabled tools. A skill tool or a hook step can reference exactly these, by `name`. A name that two or more enabled tools share is ambiguous, so none of those tools is listed.

The list is the stored tool set. It is not read live from the external system, so a tool that was removed from an MCP server stays listed until the connector is refreshed in AMP Studio.

Default order: `name` ascending.
**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/connectors/{connector_id}/tools`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--connector-id` | `string (uuid)` | Yes | The connector's `id`, as the connectors list returns it. |
| `--cursor` | `string` | No | Token from a previous response's `pagination.next_cursor`. Omit it for the first page. Do not parse or build one. A malformed cursor is refused with 400; restart without a cursor.
 |
| `--page-size` | `integer` | No | Items per page. Defaults to 20. A value outside 1-100 is clamped into that range, not refused. A value that is not an integer is refused with 400.
 |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--if-none-match` | `string` | No | The `ETag` of a response you hold. While the response would be the same, the operation returns `304` with no body: use the copy you hold.
 |

---

### `parloa data-sharing-exports`

#### `parloa data-sharing-exports list`

List published snapshots; raw conversations stop at their stored expiry.

Without filters, pages include only datasets allowed by the caller's scopes.
Supported filters: filter[dataset], filter[window_start_at][gte], and
filter[window_start_at][lt]. Window filters select starts in [gte, lt).
Default sort: window_start_at then snapshot_id ascending.
sort=-window_start_at reverses both keys.
Cursors must be reused with the same tenant, filters, and sort.
This is a live catalogue: begin a new scan to discover later backfills.

Each export scope grants only its named dataset. EVALUATED_CONVERSATIONS, RAW_CONVERSATIONS, and ANONYMISED_CONVERSATIONS use independent API-client permissions. ANONYMISED_CONVERSATIONS is planned and has no published snapshots yet. Use dataset-specific scopes when creating an API client.

`GET /v1/lens/exports`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--filter-dataset` | `string` | No | Dataset values separated by commas select any matching dataset. Accepted values: EVALUATED_CONVERSATIONS, RAW_CONVERSATIONS, ANONYMISED_CONVERSATIONS. Anonymized conversation exports are planned and have no published snapshots yet. |
| `--filter-window-start-at-gte` | `string` | No | Include snapshots whose window_start_at is at or after this RFC 3339 instant. |
| `--filter-window-start-at-lt` | `string` | No | Include snapshots whose window_start_at is before this RFC 3339 instant. |
| `--sort` | `window_start_at | -window_start_at` | No | One sort key: window_start_at, or -window_start_at for descending order. |
| `--fields` | `string` | No | Comma-separated snapshot properties to include. Unknown names are ignored; id is always returned. |
| `--page-size` | `integer` | No | Default 20; values above 100 are clamped. |
| `--cursor` | `string` | No |  |
| `--parloa-correlation-id` | `string` | No | Optional caller correlation ID, echoed in the response. |

#### `parloa data-sharing-exports list-download-links`

Authorize and sign one bounded page of a tenant-owned ready snapshot.

Each file href is complete and opaque; no URL construction is needed.
Unknown, foreign and unpublished snapshots are indistinguishable.
Cursors are scoped to the caller's tenant and snapshot.

Each export scope grants only its named dataset. EVALUATED_CONVERSATIONS, RAW_CONVERSATIONS, and ANONYMISED_CONVERSATIONS use independent API-client permissions. ANONYMISED_CONVERSATIONS is planned and has no published snapshots yet. Use dataset-specific scopes when creating an API client.

The response contains signed links for the manifest and Parquet files. Follow the response's next link to retrieve additional files. Use the access token for this API request; the signed file links do not require it. Request new links if they expire.

`GET /v1/lens/exports/{snapshot_id}/downloads`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--snapshot-id` | `string (uuid)` | Yes |  |
| `--page-size` | `integer` | No | Default 20; values above 100 are clamped. |
| `--cursor` | `string` | No |  |
| `--parloa-correlation-id` | `string` | No | Optional caller correlation ID, echoed in the response. |

---

### `parloa deployments`

#### `parloa deployments create`

Creates a deployment of the agent blueprint's latest published version and returns it with 201. There is no version-targeting field: create always resolves the agent blueprint's latest published version internally, and every deployment created here is production — there is no type field either. The deployment then syncs in the background: poll it until status is UP_TO_DATE or FAILED. An unknown or cross-tenant agent_blueprint_id returns 404. A missing or null name or region, a failed name, region, or channel_id constraint, or an environment_id that does not resolve, returns 422 naming the field, and a body refused as a whole returns 422 with one row at the empty pointer. A deployment name already in use for the agent blueprint, an agent blueprint with no published version, or an archived agent blueprint all return 409. A body that cannot be read, such as one that is missing or not a JSON object, returns 400. A compiled configuration that does not pass validation returns 400 naming every fault in errors[], as the dry run's 422 does. A version field sent in the body, such as agent_blueprint_version_id, is ignored like any other field the body does not declare: it does not pick the version, and the request does not fail because of it. A retry with the same Idempotency-Key and body answers the first answer again and runs nothing, when that answer was below 400; an answer of 400 or above is not kept, so a retry runs again. The kept answer shows the deployment with the status it had then, such as SYNCING, also hours later: read the deployment for its current status. Without the key, a retry runs the create again, and once the first attempt created the deployment, its name is taken and the retry is refused with 409. An archived channel is refused with 409; its problem carries an errors[] row with code CHANNEL_ARCHIVED. Select an active channel for create or validation; create a replacement deployment with another name and an active channel if one is already assigned.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/deployments`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Identifier of the agent blueprint the deployment belongs to. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, 1 to 255 printable ASCII characters, scoped to the caller's tenant and bound to the user or API client that sends it: the same key from another caller is a different request. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location` and body again, and the operation does not run a second time. The same key with a different method, target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run; while it is still running, the `409` carries `Retry-After` in seconds. An answer of `400` or above is not kept: a retry runs again. A key whose first request stopped without an answer is free again after two minutes. A key outside the allowed characters or length answers `400` `REQUEST_ERROR` with one row with code `INVALID`. When the key cannot be checked, the request runs without deduplication. The kept body is the first answer, not the resource as it is now: read the resource for its current state. Fields and query parameters that this operation ignores are not compared. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--channel-id` | `string` | No | Opaque id of the channel to assign to the deployment. Omit to leave no channel assigned. |
| `--environment-id` | `string` | No | Opaque id of the environment to deploy against. Omit to deploy with no environment assigned. |
| `--name` | `string` | Yes | Display name of the deployment. String fields are returned as stored. Apply output encoding for your rendering context before you display them. |
| `--region` | `EU | US` | Yes | Region where the deployment is active. |

#### `parloa deployments deactivate`

Stops a deployment serving and returns it. Deactivation releases the channel the deployment holds, so the deployed agent stops answering on it; the deployment itself is kept, and its name stays taken for the agent blueprint. The deactivation is accepted and asynchronous: this operation always answers 202 with a Location header pointing at the deployment to poll and a Retry-After header, then the client polls the deployment (GET) and reads status until it reads DEACTIVATED. A deactivation that could not be completed settles on FAILED instead, which is indistinguishable from a failed sync, so treat either as terminal and stop polling; repeating this operation on a FAILED deactivation retries it. A deployment that is already deactivated is the same 202, not an error, so this operation is safe to repeat. This operation is also the precondition for deleting a deployment: the delete operation refuses anything that does not read DEACTIVATED with a 409 and changes nothing, so this is the only way to get a deployment into a state where it can be deleted. Deactivation is not reversible through this API and there is no reactivate operation: deploy again to serve that agent blueprint version once more. This operation returns no ETag. The 202 body is the deployment as it stands once the deactivation is accepted. An unknown deployment_id, an unknown agent_blueprint_id, and either one outside the authenticated caller's tenant are one indistinguishable 404; a deployment that cannot be read because of a fault in its stored data returns 502, and the deactivation was already accepted when it does; a failure this API can attribute to nothing in particular returns 503. A deployment that changed while it was being deactivated returns 409: read it again and repeat the deactivation. A retry with the same Idempotency-Key and body answers the first answer again and runs nothing, when that answer was below 400; an answer of 400 or above is not kept, so a retry runs again. The kept answer is the 202 that accepted the job, not its outcome: to repeat a job that ended FAILED, send a new key. Without the key, a retry of a deactivation that succeeded answers 202 again, with the deployment as it is then.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/deployments/{deployment_id}:deactivate`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Identifier of the agent blueprint the deployment belongs to. |
| `--deployment-id` | `string` | Yes | Identifier of the deployment, as the create operation returns it. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, 1 to 255 printable ASCII characters, scoped to the caller's tenant and bound to the user or API client that sends it: the same key from another caller is a different request. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location` and body again, and the operation does not run a second time. The same key with a different method, target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run; while it is still running, the `409` carries `Retry-After` in seconds. An answer of `400` or above is not kept: a retry runs again. A key whose first request stopped without an answer is free again after two minutes. A key outside the allowed characters or length answers `400` `REQUEST_ERROR` with one row with code `INVALID`. When the key cannot be checked, the request runs without deduplication. The kept body is the first answer, not the resource as it is now: read the resource for its current state. Fields and query parameters that this operation ignores are not compared. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |

#### `parloa deployments delete`

Deletes a deployment that is no longer serving calls. A deployment must read DEACTIVATED before it can be deleted, so the sequence is: deactivate it, poll the deployment (GET) until its status reads DEACTIVATED, then delete it. This operation never performs that deactivation for you: a deployment in any other status — including one still DEACTIVATING — is refused with 409 and is left exactly as it was, still serving if it was serving. A deployment reading DEACTIVATED can be refused the same way if the deactivation behind that status did not complete. Use the deactivate operation to reach DEACTIVATED, and use it again on either refusal; a delete never retries a deactivation. The asynchronous work is the deactivation this operation requires, not the deletion: by the time a delete is accepted the deployment has already stopped serving and released what it held, so the 204 is the end of the sequence and a read after it returns 404. An unknown deployment_id, an unknown agent_blueprint_id, and either one outside the authenticated caller's tenant are one indistinguishable 404, which is also what a second delete of an already deleted deployment returns. A testing deployment can never be deleted, whatever its status: it is refused with 409 and left as it was, and retrying, or deactivating it first, does not change that. There is no precondition: a request whose If-Match names an entity tag is refused with 412. Idempotency-Key is accepted and ignored: a retry runs the delete again, and once the first attempt deleted the deployment, the retry returns 404.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/deployments/{deployment_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Identifier of the agent blueprint the deployment belongs to. |
| `--deployment-id` | `string` | Yes | Identifier of the deployment, as the create operation returns it. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |

#### `parloa deployments get`

Returns one deployment of one agent blueprint, in data beside links. Read status from it to follow a deployment's progress towards the runtime. This operation returns no ETag. Read status together with last_sync. If a deployment still reads OUT_OF_SYNC after a sync, check last_sync: it shows how the most recent sync attempt ended. This read takes no precondition: an If-Match header is ignored. An unknown deployment_id, an unknown agent_blueprint_id, and either one outside the authenticated caller's tenant are one indistinguishable 404. A deployment that cannot be read because of a fault in its stored data returns 502. Quote the Parloa-Request-Id when you contact support@parloa.com.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/deployments/{deployment_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Identifier of the agent blueprint the deployment belongs to. |
| `--deployment-id` | `string` | Yes | Identifier of the deployment, as the create operation returns it. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa deployments list`

Returns one cursor-paginated page of the deployments of one agent blueprint. Walk the collection with pagination.next_cursor until has_more is false. The last page is pagination.next_cursor null with has_more false; links.next is absent on it rather than null, and no backward relation is offered because this collection pages forward only. An unknown or cross-tenant agent_blueprint_id returns 404. The optional search parameter narrows the collection to deployments whose name contains it, matched case-insensitively; it is neither a sort nor a field filter, and it changes no ordering. A deactivated deployment is served here like any other: deactivating one stops it serving without removing it, and status is what tells the two apart. No field is filterable, and sort is the only way to change the order. A query parameter this operation does not declare, such as offset, limit or filter[...], is ignored rather than refused; a sort key this operation does not list is refused with 400. Without sort, deployments are ordered by id, ascending. With sort, deployments are ordered by updated_at in the direction sort names, and deployments with the same updated_at are ordered by id, ascending. Text is compared by character code, not by locale. This order is unique, so two page requests over an unchanged collection neither skip nor repeat an item. A cursor holds a position in this order: an item created or deleted between two page requests moves every later item by one position. With sort, that order is not stable across a walk either: updating a deployment moves it, so a deployment can be skipped or repeated between two page requests. Treat a walk under sort as a snapshot of a changing collection rather than an exact census. Match items by id rather than by position.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/deployments`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Identifier of the agent blueprint the deployment belongs to. |
| `--cursor` | `string` | No | Token from a previous response's pagination.next_cursor. Omit it for the first page. Do not parse or construct one. Cursors expire after one hour and retain their original page size. A cursor can also stop being valid earlier. If a cursor is refused, restart without a cursor. |
| `--page-size` | `integer` | No | Items to return per page. Defaults to 20 and is clamped into 1-100 rather than rejected, so a larger value returns 100 items. A value that is not an integer is rejected with 400. |
| `--search` | `string` | No | Case-insensitive substring of the deployment name. Omit it for every deployment of the agent blueprint. Send it again unchanged on every page of a walk: it narrows the collection the cursor walks, so dropping it mid-walk pages a different collection. Send it at most once — a repeated parameter is ambiguous and returns 400 rather than searching for one of the values. |
| `--sort` | `updated_at | -updated_at` | No | Orders the deployments by updated_at: updated_at for the least recently updated first, -updated_at for the most recently updated first. Deployments updated at the same instant are ordered by id, ascending. Omit it for the default order, id ascending. One sort key only: another field, a second key or a repeated parameter returns 400 with an errors[] entry naming sort. Send it again unchanged on every page of a walk: a cursor holds a position in the order its first page used, so changing or dropping sort mid-walk pages a different order. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa deployments sync`

Starts a sync of one deployment to the runtime and returns the deployment. An accepted sync is asynchronous: it answers 202 with a Location header pointing at the deployment to poll and a Retry-After header, then the client polls the deployment (GET) and reads status until it reaches a terminal state. This operation returns no ETag. The 202 body is the deployment as it stands once the sync is accepted. An unknown deployment_id, an unknown agent_blueprint_id, and either one outside the authenticated caller's tenant are one indistinguishable 404; a deployment that cannot be read because of a fault in its stored data returns 502, and the sync may already be accepted when it does; a failure this API can attribute to nothing in particular returns 503. A deployment whose configuration is not valid to sync returns 422, and so does one whose channel cannot serve a multi-agent blueprint, with an errors[] entry naming channel_id. A deactivated deployment cannot be synced and returns 409. A sync deploys the agent blueprint's latest published version at the time the sync is accepted, not the version the deployment ran before. No request can pick a different version. This operation takes no body: a version field sent in one, such as agent_blueprint_version_id, is ignored and does not pick the version. To deploy a version you tested, sync the deployment before another version of the agent blueprint is published, then poll the deployment until last_sync.status is SUCCEEDED and check that agent_blueprint_version_id is the version you tested. While a sync is running or after its job failed, agent_blueprint_version_id names the version that sync tried to deploy, not one that is live. A request answered 422 changes neither status nor agent_blueprint_version_id; it normally shows as last_sync.status REJECTED. A sync job that fails after the 202 shows as last_sync.status FAILED. If a deployment still reads OUT_OF_SYNC after a sync, check last_sync. An archived channel is refused with 409; its problem carries an errors[] row with code CHANNEL_ARCHIVED. Select an active channel for create or validation; create a replacement deployment with another name and an active channel if one is already assigned. A retry with the same Idempotency-Key and body answers the first answer again and runs nothing, when that answer was below 400; an answer of 400 or above is not kept, so a retry runs again. The kept answer is the 202 that accepted the job, not its outcome: to repeat a job that ended FAILED, send a new key. Without the key, a retry starts another sync, which deploys the newest published version at that time.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/deployments/{deployment_id}:sync`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Identifier of the agent blueprint the deployment belongs to. |
| `--deployment-id` | `string` | Yes | Identifier of the deployment, as the create operation returns it. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, 1 to 255 printable ASCII characters, scoped to the caller's tenant and bound to the user or API client that sends it: the same key from another caller is a different request. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location` and body again, and the operation does not run a second time. The same key with a different method, target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run; while it is still running, the `409` carries `Retry-After` in seconds. An answer of `400` or above is not kept: a retry runs again. A key whose first request stopped without an answer is free again after two minutes. A key outside the allowed characters or length answers `400` `REQUEST_ERROR` with one row with code `INVALID`. When the key cannot be checked, the request runs without deduplication. The kept body is the first answer, not the resource as it is now: read the resource for its current state. Fields and query parameters that this operation ignores are not compared. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |

#### `parloa deployments update`

Assigns a channel to a deployment and returns the updated deployment, which comes back with status SYNCING: assigning a channel starts a sync that completes after this response, so read the deployment until its status settles. channel_id is the only field this operation accepts: name, region and environment are fixed at creation, the agent blueprint version the deployment runs changes only when it is synced, and everything else is server-managed. Publishing an agent blueprint version does not sync a deployment: sync it to run the new version. Every other field is ignored and changes nothing, so a field copied from a read of the deployment is not refused. A body without channel_id is refused with 422 naming the field, also when it carries only ignored fields. Sending channel_id: null returns 422 with a row that names the field. To release a channel, deactivate the deployment. The deployment must carry no channel yet: assigning over one it already holds returns 409, and so does a deactivated deployment. A channel currently held by another deployment is not refused, though — it is moved, which takes that other deployment out of service. Assign a channel here only when you know it is free. An unknown agent_blueprint_id or deployment_id, and either one outside the authenticated caller's tenant, are one indistinguishable 404, while a channel_id that resolves to no channel is a 422 naming the field rather than a 404 about the deployment in the path. There is no precondition: a request whose If-Match names an entity tag is refused with 412, and without one the last write wins. Idempotency-Key is accepted and ignored: a retry runs the update again, and once the first attempt assigned the channel, the retry is refused with 409. An archived channel is refused with 409; its problem carries an errors[] row with code CHANNEL_ARCHIVED. Select an active channel for create or validation; create a replacement deployment with another name and an active channel if one is already assigned.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/deployments/{deployment_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Identifier of the agent blueprint the deployment belongs to. |
| `--deployment-id` | `string` | Yes | Identifier of the deployment, as the create operation returns it. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retry after the first request assigned the channel answers `409`, because the deployment already holds a channel. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa deployments validate`

Dry run of create deployment. It takes the same body and runs the same checks, in the same order, against the agent blueprint's latest published version: a production name is not already taken, the environment and channel resolve, the agent blueprint is not archived and has a published version, the channel can serve the agent blueprint, and the compiled configuration passes the validation deploy runs. It then stops: no deployment is created and nothing is synced. A refusal answers as create would for the same body, except a compiled configuration that does not pass validation: create answers that with 400, the dry run with 422. A pass is not a reservation: the version, environment or channel can still change before the create, and the create's own sync to the runtime can fail independently. Call it after publishing and before creating, to learn whether the version just published will deploy. Requires the same permission set as create. An archived channel is refused with 409; its problem carries an errors[] row with code CHANNEL_ARCHIVED. Select an active channel for create or validation; create a replacement deployment with another name and an active channel if one is already assigned. A version field sent in the body, such as agent_blueprint_version_id, is ignored like any other field the body does not declare: it does not pick the version, and the request does not fail because of it.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/deployments:validate`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string` | Yes | Identifier of the agent blueprint the deployment belongs to. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--channel-id` | `string` | No | Opaque id of the channel to assign to the deployment. Omit to leave no channel assigned. |
| `--environment-id` | `string` | No | Opaque id of the environment to deploy against. Omit to deploy with no environment assigned. |
| `--name` | `string` | Yes | Display name of the deployment. String fields are returned as stored. Apply output encoding for your rendering context before you display them. |
| `--region` | `EU | US` | Yes | Region where the deployment is active. |

---

### `parloa environment-variables`

#### `parloa environment-variables create`

Creates a variable definition and returns it. A name that already exists returns 409. A default_value that does not match type returns 422. A masked definition never shows its value in a response. A SECRET definition takes the secret itself as a string default_value, which is stored as a secret and never returned, and masked is always true for it: masked false returns 422. SECRET is available where it is enabled for the tenant; elsewhere it returns 422 with row code NOT_ENABLED.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/environment-variables`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, 1 to 255 printable ASCII characters, scoped to the caller's tenant and bound to the user or API client that sends it: the same key from another caller is a different request. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location` and body again, and the operation does not run a second time. The same key with a different method, target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run; while it is still running, the `409` carries `Retry-After` in seconds. An answer of `400` or above is not kept: a retry runs again. A key whose first request stopped without an answer is free again after two minutes. A key outside the allowed characters or length answers `400` `REQUEST_ERROR` with one row with code `INVALID`. When the key cannot be checked, the request runs without deduplication. The kept body is the first answer, not the resource as it is now: read the resource for its current state. Fields and query parameters that this operation ignores are not compared. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--default-value` | `string` | Yes | Default value applied where no environment overrides it. For SECRET, the secret itself as a string: it is stored as a secret and never returned. A string value is at most 10000 characters. A longer one is refused with 422 and row code MAX_LENGTH, whose params.limit is 10000. |
| `--description` | `string` | No | Free-text description. |
| `--masked` | `boolean` | No | Whether the value is masked. Responses never include the default value or any environment value of a masked variable. Fixed at creation. When omitted, false, except for SECRET, which is always true and refuses false. |
| `--name` | `string` | Yes | Variable name, unique among the variable definitions. Only ASCII letters, digits and underscores: unlike an environment or agent blueprint name, a name with a hyphen or a space is refused with row code PATTERN. The name is a label only: a template references the variable by its id. |
| `--type` | `STRING | BOOLEAN | INTEGER | FLOAT | SECRET` | Yes | Value type. The values are case-sensitive: any other value, a lower-case spelling included, is refused with row code `ENUM`, whose `params.allowed_values` lists the accepted values. |

#### `parloa environment-variables delete`

Deletes one environment variable definition. The delete never cascades: while any environment holds an override for this variable, it is refused with 409 CONFLICT_ERROR, whose errors[] carries one row with the code IN_USE per environment that still overrides the variable, each with params.resource environment_variable and params.referenced_by naming that environment as an object of resource environment and id, and nothing is changed. environments lists every environment that holds an override; reset each one (DELETE /v1/environments/{environment_id}/variables/{variable_id}), then repeat this delete. The check and the delete are not one transaction: an override set in between can still be refused, or missed. An unknown id returns 404, and so does a repeated delete of a definition this operation already deleted: treat that 404 as done. The delete does not check whether an agent blueprint, a skill or a hook still references the variable as {{env.<id>}}. Such a reference is refused by the next publish of an agent blueprint that holds it and by a deployment dry run, each with 422, and by a deployment create with 400. A running deployment keeps the value it was compiled with until it is redeployed.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/environment-variables/{variable_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--variable-id` | `string` | Yes | Identifier of the definition, an opaque string. Do not assume a UUID: the format can change. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |

#### `parloa environment-variables get`

Returns a single variable definition by id. An unknown id returns 404.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/environment-variables/{variable_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--variable-id` | `string` | Yes | Identifier of the definition, an opaque string. Do not assume a UUID: the format can change. |
| `--fields` | `string` | No | Comma-separated top-level properties to return. `id` is always returned. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa environment-variables list`

Returns one cursor-paginated page of the variable definitions visible to the authenticated caller. Walk the collection with pagination.next_cursor until has_more is false. No field is sortable or filterable. A query parameter this operation does not declare, such as offset, limit, sort or filter[...], is ignored rather than refused. Variable definitions are ordered by id, ascending. Text is compared by character code, not by locale. This order is unique, so two page requests over an unchanged collection neither skip nor repeat an item. A cursor holds a position in this order: an item created or deleted between two page requests moves every later item by one position. Match items by id rather than by position.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/environment-variables`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--cursor` | `string` | No | Token from a previous response's pagination.next_cursor. Omit it for the first page. Do not parse or construct one. Cursors expire after one hour and retain their original page size. A cursor can also stop being valid earlier. If a cursor is refused, restart without a cursor. |
| `--page-size` | `integer` | No | Items to return per page. Defaults to 20 and is clamped into 1-100 rather than rejected, so a larger value returns 100 items. A value that is not an integer is rejected with 400. |
| `--fields` | `string` | No | Comma-separated top-level properties to return, as in ?fields=id,name. `id` is always returned even when omitted, and an unknown name is ignored rather than rejected. Omit the parameter for the full representation. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa environment-variables list-environments`

Returns one cursor-paginated page of environments, each with the value this variable resolves to there and the environment that supplies it. Walk the collection with pagination.next_cursor until has_more is false. An unknown id returns 404. No field is sortable or filterable. A query parameter this operation does not declare, such as offset, limit, sort or filter[...], is ignored rather than refused. Environments are ordered by their full path, ascending. The full path of an environment is the name of each ancestor, root first, then its own name, joined by ' / '. Environments with the same full path are ordered by id, ascending. Text is compared by character code, not by locale. This order is unique, so two page requests over an unchanged collection neither skip nor repeat an item. A cursor holds a position in this order: an item created or deleted between two page requests moves every later item by one position. Renaming an environment or any of its ancestors moves it. Match items by id rather than by position.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/environment-variables/{variable_id}/environments`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--variable-id` | `string` | Yes | Identifier of the definition, an opaque string. Do not assume a UUID: the format can change. |
| `--cursor` | `string` | No | Token from a previous response's pagination.next_cursor. Omit it for the first page. Do not parse or construct one. Cursors expire after one hour and retain their original page size. A cursor can also stop being valid earlier. If a cursor is refused, restart without a cursor. |
| `--page-size` | `integer` | No | Items to return per page. Defaults to 20 and is clamped into 1-100 rather than rejected, so a larger value returns 100 items. A value that is not an integer is rejected with 400. |
| `--fields` | `string` | No | Comma-separated top-level properties to return. `id` is always returned. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa environment-variables update`

Applies a JSON Merge Patch to a variable definition. An unknown id returns 404. A default_value that does not match the type of the definition returns 422. A SECRET value is write-only and never returned. A 504 on a write that sends a SECRET value means the new value may already be in use: send the value again, which is safe to repeat. Read-only fields in the body are ignored, never refused, so the representation a read returns can be sent back with one change. There is no precondition: a request whose If-Match names an entity tag is refused with 412, and without one the last write wins, so a concurrent write can be lost.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/environment-variables/{variable_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--variable-id` | `string` | Yes | Identifier of the definition, an opaque string. Do not assume a UUID: the format can change. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

---

### `parloa environments`

#### `parloa environments create`

Creates an environment and returns it. parent_environment_id is fixed at create; omit it to create a root environment. A name that already exists in scope returns 409. A parent that does not resolve returns 422.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/environments`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, 1 to 255 printable ASCII characters, scoped to the caller's tenant and bound to the user or API client that sends it: the same key from another caller is a different request. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location` and body again, and the operation does not run a second time. The same key with a different method, target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run; while it is still running, the `409` carries `Retry-After` in seconds. An answer of `400` or above is not kept: a retry runs again. A key whose first request stopped without an answer is free again after two minutes. A key outside the allowed characters or length answers `400` `REQUEST_ERROR` with one row with code `INVALID`. When the key cannot be checked, the request runs without deduplication. The kept body is the first answer, not the resource as it is now: read the resource for its current state. Fields and query parameters that this operation ignores are not compared. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--description` | `string` | No | Free-text description. |
| `--name` | `string` | Yes | Display name. String fields are returned as stored. Apply output encoding for your rendering context before you display them. |
| `--parent-environment-id` | `string` | No | Opaque id of the parent. Omit to create a root environment. |

#### `parloa environments delete`

Deletes one environment. The variable overrides this environment holds are deleted with it; the variable definitions stay. The delete never cascades: an environment that has child environments, or that a deployment uses, is refused with 409 and nothing is changed. The 409 is CONFLICT_ERROR, and the code of its errors[] row says what to delete first. The body carries one row with the code IN_USE per item that still needs the environment, in the order of the list beside them. Each row carries params.resource environment and params.referenced_by, an object naming that one item: resource environment for a child environment, deployment for a deployment, and id its identifier. child_environments lists every environment below this one, ordered leaf to root, so delete them in that order (DELETE /v1/environments/{environment_id}) and then repeat this delete. deployments lists every deployment that uses this environment, each with its agent_blueprint_id; delete each one (DELETE /v1/agent-blueprints/{agent_blueprint_id}/deployments/{deployment_id}, with its agent_blueprint_id and its id as deployment_id), then repeat this delete. A default environment is never deleted. The delete then answers 409 with the top-level code CONFLICT_ERROR and the row code NOT_SUPPORTED, with params.resource environment. The checks and the delete are not one transaction: a child environment or a deployment created in between can still be refused, or missed. An unknown environment returns 404, and so does a repeated delete of an environment this operation already deleted: treat that 404 as done.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/environments/{environment_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--environment-id` | `string` | Yes | Opaque identifier of the environment. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |

#### `parloa environments get`

Returns a single environment by id. An unknown id returns 404.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/environments/{environment_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--environment-id` | `string` | Yes | Opaque identifier of the environment. |
| `--fields` | `string` | No | Comma-separated top-level properties to return. `id` is always returned. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--if-none-match` | `string` | No | The ETag of an earlier response of this operation. While the resource still has that entity tag, the answer is 304 with no body. |

#### `parloa environments list`

Returns one cursor-paginated page of the environments visible to the authenticated caller. Walk the collection with pagination.next_cursor until has_more is false. Cursors expire after one hour and retain their original page size. If a cursor is refused, restart without a cursor. No field is sortable or filterable. A query parameter this operation does not declare, such as offset, limit, sort or filter[...], is ignored rather than refused. Environments are ordered by their full path — every ancestor name, then their own — compared as text. That path is not a field of this response, which carries the leaf name and parent_environment_id, so the order cannot be recomputed from what is returned; renaming an environment or any of its ancestors moves it. Match items by id rather than by position.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/environments`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--cursor` | `string` | No | Token from a previous response's pagination.next_cursor. Omit it for the first page. Do not parse or construct one. Cursors expire after one hour and retain their original page size. A cursor can also stop being valid earlier. If a cursor is refused, restart without a cursor. |
| `--page-size` | `integer` | No | Items to return per page. Defaults to 20 and is clamped into 1-100 rather than rejected, so a larger value returns 100 items. A value that is not an integer is rejected with 400. |
| `--fields` | `string` | No | Comma-separated top-level properties to return, as in ?fields=id,name. `id` is always returned even when omitted, and an unknown name is ignored rather than rejected. Omit the parameter for the full representation. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa environments list-variables`

Returns one cursor-paginated page of the variables resolved in this environment, each with the environment that supplies its value. An unknown environment returns 404. No field is sortable or filterable. A query parameter this operation does not declare, such as offset, limit, sort or filter[...], is ignored rather than refused. Variables are ordered by id, ascending. Text is compared by character code, not by locale. This order is unique, so two page requests over an unchanged collection neither skip nor repeat an item. A cursor holds a position in this order: an item created or deleted between two page requests moves every later item by one position. Match items by id rather than by position.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/environments/{environment_id}/variables`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--environment-id` | `string` | Yes | Opaque identifier of the environment. |
| `--cursor` | `string` | No | Token from a previous response's pagination.next_cursor. Omit it for the first page. Do not parse or construct one. Cursors expire after one hour and retain their original page size. A cursor can also stop being valid earlier. If a cursor is refused, restart without a cursor. |
| `--page-size` | `integer` | No | Items to return per page. Defaults to 20 and is clamped into 1-100 rather than rejected, so a larger value returns 100 items. A value that is not an integer is rejected with 400. |
| `--fields` | `string` | No | Comma-separated top-level properties to return. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa environments reset`

Removes this environment's override for one variable, so it falls back to an ancestor or the definition default. The reset marks every deployment in this environment, and in every environment below it, OUT_OF_SYNC, and changes neither updated_at nor last_sync of those deployments. A deployment uses the value it falls back to only after it is synced. An unknown environment or variable returns 404.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/environments/{environment_id}/variables/{variable_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--environment-id` | `string` | Yes | Opaque identifier of the environment. |
| `--variable-id` | `string` | Yes | Variable definition id, an opaque string. Do not assume a UUID: the format can change. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` answers `204` again. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |

#### `parloa environments set`

Sets or overrides variable values in this environment via JSON Merge Patch and returns the resolved variables. An absent definition is left unchanged. No field is sortable or filterable. A query parameter this operation does not declare, such as offset, limit, sort or filter[...], is ignored rather than refused. The whole resolved set comes back in one response — this operation takes no paging parameter, page_size is the default page size rather than the number of items, next_cursor is null and has_more is false — in no defined order. Match items by id rather than by position. A null value resets the override of that variable, as DELETE /v1/environments/{environment_id}/variables/{variable_id} does, in the same write as the other values. A value whose type does not match the type the variable declares is refused with 422. Its errors[] row has the code TYPE, names the variable in pointer, and carries the declared type in params.type. A SECRET value is write-only and never returned. A 504 on a write that sends a SECRET value means the new value may already be in use: send the value again, which is safe to repeat. A write that sets or resets at least one value marks every deployment in this environment, and in every environment below it, OUT_OF_SYNC, whether or not its agent blueprint uses the variable. It changes neither updated_at nor last_sync of those deployments. A deployment uses a new value only after it is synced. A new value for a SECRET variable that this environment already overrides is the exception: it normally reaches the deployments without a sync, and on its own does not mark them OUT_OF_SYNC. There is no precondition: a request whose If-Match names an entity tag is refused with 412, and without one the last write wins, so a concurrent write can be lost.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/environments/{environment_id}/variables`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--environment-id` | `string` | Yes | Opaque identifier of the environment. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa environments update`

Applies a JSON Merge Patch to an environment and returns it. Only name and description are mutable; a null description clears it. An unknown id returns 404, a name already in use returns 409. Read-only fields in the body are ignored, never refused, so the representation a read returns can be sent back with one change. There is no precondition: a request whose If-Match names an entity tag is refused with 412, and without one the last write wins, so a concurrent write can be lost.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/environments/{environment_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--environment-id` | `string` | Yes | Opaque identifier of the environment. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

---

### `parloa evaluations`

#### `parloa evaluations create`

Creates an evaluation definition, or copies an existing one when the body sends `source_definition_id`. The examples show the two request shapes.

The response also includes all the predefined rules, so it can list more rules than the request sent.

The service adds the predefined rules itself, so a rule in the request is always a custom rule. The service ignores the `is_predefined` value that a rule sends.

A GET of a definition returns its predefined rules in `rules`. If you send them back here, each one becomes a custom rule and counts toward the rule limit, so the new definition holds each of them twice. To copy a definition, send `source_definition_id`.

**Permission set:** Test runner.

`POST /v1/evaluations/definitions`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--idempotency-key` | `string` | No | A unique key for this create. Send the same key on every retry. While the resource that the first request created exists, a repeat of the same request returns it, also after a 5xx. A different request under the key answers 409 while that resource exists, and for at least 24 hours after an answer below 400. For at least 24 hours after an answer below 400, a repeat gets that answer again. After that time, a repeat gets 409 if someone deleted the definition. A retry without a key runs the create again. The key has 1 to 255 printable ASCII characters. Each user or API client has its own keys. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--agent-blueprint-id` | `string` | Yes | Agent blueprint for the new definition. For a copy, the agent blueprint that gets the copy. A value of only whitespace is refused. |
| `--description` | `string` | No | Optional description of the evaluation definition. A copy with no `description` takes the description of its source. |
| `--include-agent-blueprint-context` | `boolean` | No | Whether the AI judge gets the agent blueprint system prompt as context. Do not send this field with `source_definition_id`, because a copy takes the value of its source. |
| `--name` | `string` | Yes | Name of the evaluation definition. Must not be blank or contain `<`, `>`, `"`, a backtick or an ASCII control character such as a tab or a line break. |
| `--rules` | `string[]` | No | Rules for the definition. The service also adds all the predefined rules. Do not send this field with `source_definition_id`, because a copy takes the rules of its source. A definition holds at most 200 rules of its own. On an update, each stored predefined rule that you send back once does not count. This is also true if you change only its `enabled` value. Each `pass`, `fail`, `reason`, `na` and `instructions` field holds at most 32000 characters, before and after variable replacement. A run does not start if a field with replaced variables is longer. In the `pass`, `fail`, `reason`, `na` and `instructions` fields, `{{sim.<name>}}` gives the value of a simulation variable and `{{env.<name>}}` the value of an environment variable, for example `{{sim.customer_name}}`. |
| `--simulation-definition-id` | `string` | Yes | Simulation definition that this definition evaluates. |
| `--simulation-definition-version-id` | `string` | Yes | Version of that simulation definition. |
| `--source-definition-id` | `string` | No | Copies the custom rules of this definition. The copy gets all the predefined rules. They are enabled only if all the predefined rules of the source are enabled. The request is rejected if it also sends `rules` or `include_agent_blueprint_context`. |

#### `parloa evaluations create-run`

Starts an evaluation run on a set of simulation runs and returns the new run. The run evaluates the agent blueprint of its definition, so the body does not name an agent blueprint.

The run starts asynchronously, so the response shows its `status` when the request returns. Get the run again to follow its progress. The run ends when `status` is `SUCCEEDED` or `FAILED`. A retry with the same `Idempotency-Key` returns the same run.

The request fails if a prompt field of a rule (`pass`, `fail`, `reason`, `na` or `instructions`) has more than 32000 characters after its variables are replaced.

**Permission set:** Test runner.

`POST /v1/evaluations/runs`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--idempotency-key` | `string` | No | A unique key for this create. Send the same key on every retry. While the resource that the first request created exists, a repeat of the same request returns it, also after a 5xx. A different request under the key answers 409 while that resource exists, and for at least 24 hours after an answer below 400. Until the first create finishes, a repeat gets 409 with `Retry-After`, for up to 15 minutes. For at least 24 hours after an answer below 400, a repeat gets that answer again. A retry without a key runs the create again. The key has 1 to 255 printable ASCII characters. Each user or API client has its own keys. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--description` | `string` | No | Optional description of the evaluation run. |
| `--evaluation-definition-id` | `string` | Yes | Identifier of the evaluation definition to use. |
| `--name` | `string` | Yes | Name of the evaluation run. Must not be blank or contain `<`, `>`, `"`, a backtick or an ASCII control character such as a tab or a line break. |
| `--simulation-run-ids` | `string[]` | Yes | Identifiers of the simulation runs to evaluate; between 1 and 10, each named once. |

#### `parloa evaluations delete`

Deletes one evaluation definition. The identifier is opaque, so one that is unknown, already deleted or outside the caller's tenant returns 404 alike.

**Permission set:** Test runner.

`DELETE /v1/evaluations/definitions/{evaluation_definition_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--evaluation-definition-id` | `string` | Yes | Identifier of the evaluation definition. |
| `--idempotency-key` | `string` | No | A unique key for this write, 1 to 255 printable ASCII characters. Send it again on each retry of the same request. For at least 24 hours, a retry replays the first response if its status is below 400. Otherwise the retry runs the operation again. After a 5xx, the first request can already have made its change. Each user or API client has its own keys. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa evaluations get`

Returns one evaluation definition and its rules.

**Permission set:** Test runner.

`GET /v1/evaluations/definitions/{evaluation_definition_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--evaluation-definition-id` | `string` | Yes | Identifier of the evaluation definition. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa evaluations get-run`

Returns one evaluation run and its progress.

**Permission set:** Test runner.

`GET /v1/evaluations/runs/{evaluation_run_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--evaluation-run-id` | `string` | Yes | Identifier of the evaluation run. |
| `--if-none-match` | `string` | No | The ETag of a representation you hold. When it is still current, the answer is 304 with no body. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa evaluations list`

Returns evaluation definitions, one page at a time.

The list reaches row 10000 at most.

**Permission set:** Test runner.

`GET /v1/evaluations/definitions`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--sort` | `string` | No | One sort key. Prefix it with `-` for descending. Sortable: name, updated_at. Default: -updated_at. |
| `--fields` | `string` | No | Comma-separated properties to return. An unknown name is ignored, and the identifier is always returned. Selectable: agent_blueprint_id, created_at, created_by, description, id, include_agent_blueprint_context, name, rules, simulation_definition_id, simulation_definition_name, simulation_definition_version_id, simulation_definition_version_label, simulation_variable_mappings, updated_at, version_id. |
| `--search` | `string` | No | Matches a row when name or description contains the term, case-insensitive. At most 64 UTF-16 code units. The list ignores a blank term. |
| `--filter-agent-blueprint-id` | `string` | No | Matches one agent blueprint. Send one value only; a comma-separated list gets 400. |
| `--page-size` | `integer` | No | Rows per page. Defaults to 20. A value above 100 is clamped to 100 and one below 1 is clamped up, never rejected. The size actually applied comes back as `pagination.page_size`. |
| `--cursor` | `string` | No | Opaque token from a previous response's `pagination.next_cursor`. Omit it, or send it empty, for the first page. Do not build or parse one: a token is valid only for the tenant, sort, filters and search it was issued for. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa evaluations list-definition-runs`

Returns the runs of one evaluation definition, one page at a time.

The list reaches row 10000 at most.

**Permission set:** Test runner.

`GET /v1/evaluations/definitions/{evaluation_definition_id}/runs`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--evaluation-definition-id` | `string` | Yes | Identifier of the evaluation definition. |
| `--sort` | `string` | No | One sort key. Prefix it with `-` for descending. Sortable: created_at. Default: -created_at. |
| `--fields` | `string` | No | Comma-separated properties to return. An unknown name is ignored, and the identifier is always returned. Selectable: agent_blueprint_id, agent_blueprint_version_id, agent_blueprint_version_label, completed_tasks, created_at, created_by, description, ended_at, environments, error, evaluation_definition_id, failed_tasks, failure_report, id, name, simulation_runs, started_at, status, total_tasks. |
| `--search` | `string` | No | Matches a row when name or description contains the term, case-insensitive. At most 255 UTF-16 code units. The list ignores a blank term. |
| `--filter-agent-blueprint-version-id` | `string` | No | Matches agent blueprint versions by identifier. Comma-separated values are OR-ed, at most 100. |
| `--filter-environments-type` | `string` | No | Matches runs that used an environment of this type: `DEFAULT` or `NAMED`. With `filter[environments.id]`, a run must match both. Comma-separated values are OR-ed, at most 100. |
| `--filter-environments-id` | `string` | No | Matches runs that used a named environment, by identifier. With `filter[environments.type]`, a run must match both. Comma-separated values are OR-ed, at most 100. |
| `--page-size` | `integer` | No | Rows per page. Defaults to 20. A value above 100 is clamped to 100 and one below 1 is clamped up, never rejected. The size actually applied comes back as `pagination.page_size`. |
| `--cursor` | `string` | No | Opaque token from a previous response's `pagination.next_cursor`. Omit it, or send it empty, for the first page. Do not build or parse one: a token is valid only for the tenant, sort, filters and search it was issued for. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa evaluations list-run-results`

Returns the results of an evaluation run, one page at a time. Use this endpoint to show the result of each rule for each simulated conversation in a run.

A conversation has no items if its evaluation did not complete. A rule has no item for a conversation if it gave no result. An AI judge rule whose judge call failed has the value `ERROR`, and its `details` asks you to run the evaluation again.

`filter[value]` needs a `filter[rule_id]` that names exactly one rule.

The list reaches row 10000 at most.

An `Accept` of `text/csv` returns every selected result as a CSV file, in the same order. The file ignores `page_size`, `cursor` and `fields`. If the filters select more than 100,000 results, the request returns 400. For a run that is still in progress, the file also includes results that arrive during the download.

**Permission set:** Test runner.

`GET /v1/evaluations/runs/{evaluation_run_id}/results`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--evaluation-run-id` | `string` | Yes | Identifier of the evaluation run. |
| `--sort` | `string` | No | One sort key. Prefix it with `-` for descending. Sortable: conversation_id. Default: conversation_id. |
| `--fields` | `string` | No | Comma-separated properties to return. An unknown name is ignored, and the identifier is always returned. Selectable: conversation_id, details, edited_at, edited_by, environment, id, original_value, rule_id, rule_name, rule_type, value, value_override. |
| `--filter-rule-id` | `string` | No | Matches rules by identifier. Comma-separated values are OR-ed, at most 100. |
| `--filter-value` | `string` | No | Matches `PASS`, `FAIL`, `NOT_APPLICABLE` or `ERROR`. Comma-separated values are OR-ed. Send it with a `filter[rule_id]` that names exactly one rule, and that rule must give pass or fail results. |
| `--filter-environment-type` | `string` | No | Matches results in an environment of this type: `DEFAULT` or `NAMED`. The Default environment has no identifier, so `DEFAULT` alone with `filter[environment.id]` gets 400. Comma-separated values are OR-ed, at most 100. |
| `--filter-environment-id` | `string` | No | Matches results in named environments, by identifier. With `filter[environment.type]`, a result must match both. Comma-separated values are OR-ed, at most 100. |
| `--filter-conversation-id` | `string` | No | Matches conversations by identifier. Comma-separated values are OR-ed, at most 100. |
| `--page-size` | `integer` | No | Rows per page. Defaults to 20. A value above 100 is clamped to 100 and one below 1 is clamped up, never rejected. The size actually applied comes back as `pagination.page_size`. |
| `--cursor` | `string` | No | Opaque token from a previous response's `pagination.next_cursor`. Omit it, or send it empty, for the first page. Do not build or parse one: a token is valid only for the tenant, sort, filters and search it was issued for. |
| `--if-none-match` | `string` | No | The ETag of a representation you hold. When it is still current, the answer is 304 with no body. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa evaluations list-runs`

Returns evaluation runs, one page at a time.

**Permission set:** Test runner.

`GET /v1/evaluations/runs`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--sort` | `string` | No | One sort key. Prefix it with `-` for descending. Sortable: created_at. Default: -created_at. Ties are broken by id, ascending. |
| `--fields` | `string` | No | Comma-separated properties to return. An unknown name is ignored, and the identifier is always returned. Selectable: agent_blueprint_id, agent_blueprint_version_id, agent_blueprint_version_label, completed_tasks, created_at, created_by, description, ended_at, environments, error, evaluation_definition_id, failed_tasks, failure_report, id, name, simulation_runs, started_at, status, total_tasks. |
| `--search` | `string` | No | Matches a row when name or description contains the term, case-insensitive. At most 255 UTF-16 code units. The list ignores a blank term. |
| `--filter-agent-blueprint-id` | `string` | No | Matches one agent blueprint. Send one value only; a comma-separated list gets 400. |
| `--filter-agent-blueprint-version-id` | `string` | No | Matches agent blueprint versions by identifier. Comma-separated values are OR-ed, at most 100. |
| `--filter-environments-type` | `string` | No | Matches runs that used an environment of this type: `DEFAULT` or `NAMED`. With `filter[environments.id]`, a run must match both. Comma-separated values are OR-ed, at most 100. |
| `--filter-environments-id` | `string` | No | Matches runs that used a named environment, by identifier. With `filter[environments.type]`, a run must match both. Comma-separated values are OR-ed, at most 100. |
| `--page-size` | `integer` | No | Rows per page. Defaults to 20. A value above 100 is clamped to 100 and one below 1 is clamped up, never rejected. The size actually applied comes back as `pagination.page_size`. |
| `--cursor` | `string` | No | Opaque token from a previous response's `pagination.next_cursor`. Omit it, or send it empty, for the first page. Do not build or parse one: a token is valid only for the tenant, sort, filters and search it was issued for. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa evaluations update`

Changes the fields that the body sends and returns the full definition. The service ignores a field that the schema does not define, with no error. It also ignores the read-only fields of a definition, whatever their value, so a client can send back the body it read.

`rules` replaces all the custom rules. To keep one, send it back. A rule of type `UNDEFINED` cannot be sent back, so a patch with `rules` removes it. The stored predefined rules stay, whether or not `rules` carries them, and switch only through `predefined_rules_enabled`. Predefined rules a definition no longer has are not added back.

The service sets `is_predefined` and ignores the value that a rule sends. The value is `true` only for a predefined rule sent back with its `type`, `name` and configuration unchanged. Each predefined rule matches once. A predefined rule sent back with a changed `type`, `name` or configuration becomes a custom rule, and the stored predefined rule stays.

**Permission set:** Test runner.

`PATCH /v1/evaluations/definitions/{evaluation_definition_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--evaluation-definition-id` | `string` | Yes | Identifier of the evaluation definition. |
| `--idempotency-key` | `string` | No | A unique key for this write, 1 to 255 printable ASCII characters. Send it again on each retry of the same request. For at least 24 hours, a retry replays the first response if its status is below 400. Otherwise the retry runs the operation again. After a 5xx, the first request can already have made its change. Each user or API client has its own keys. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa evaluations update-run-result`

Applies an RFC 7396 merge patch to one result of a run and returns the whole result. A `value_override` records the reviewer's value, and `null` returns the result to the judge's answer. The service ignores every other field of the result, whatever its value. The patch carries no precondition. No operation resets every result of a rule at once: patch each edited result instead. `links.self` points to the results list, filtered to this conversation and rule.

**Permission set:** Test runner.

`PATCH /v1/evaluations/runs/{evaluation_run_id}/results/{result_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--evaluation-run-id` | `string` | Yes | Identifier of the evaluation run. |
| `--result-id` | `string` | Yes | Identifier of the result, as the results list publishes it in `id`. |
| `--idempotency-key` | `string` | No | A unique key for this write, 1 to 255 printable ASCII characters. Send it again on each retry of the same request. For at least 24 hours, a retry replays the first response if its status is below 400. Otherwise the retry runs the operation again. After a 5xx, the first request can already have made its change. Each user or API client has its own keys. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

---

### `parloa files`

#### `parloa files get`

Metadata and scan status only; the content is never returned.

**Permission sets:** Knowledge manager (recommended), Agent builder.

`GET /v1/knowledge/files/{file_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--file-id` | `string` | Yes | The file's id, as returned by the upload. |
| `--if-none-match` | `string` | No | Answer `304` with no body if the resource still has one of these `ETag`s, or any `ETag` for `*`. Compared weakly. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |

#### `parloa files upload`

One PDF or CSV, at most 104857600 bytes (100 MiB), as the `file` part of a `multipart/form-data` body. The type is read from the bytes; the filename and declared content type are ignored. The file is malware-scanned before an import may reference it. A file no import references is deleted after 24 hours. A CSV is processed at import time: it needs the columns `Name`, `Collections`, `Content` and `Original Source URL` in any order, with a comma, semicolon or tab delimiter. Each data row sets `Name` and `Content`, its `Collections` names one or more collections that already exist, and `Original Source URL` may be empty. An optional `Attributes` column holds `attribute:value` pairs whose parts are alphanumeric. A cell that lists several values (collections or attribute pairs) separates them with commas and, in a comma-delimited file, must be quoted. A bad row fails that file's import item (see `POST /v1/knowledge/imports`); a row whose `Original Source URL` uses an unsupported scheme is skipped and reported as a warning.

**Permission set:** Knowledge manager.

`POST /v1/knowledge/files`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--if-match` | `string` | No | Only `*` is accepted: this operation's target has no `ETag` for a tag to match, so a tag or a list of tags is refused with 412 and nothing is written, and a malformed value with 400. Omit it to write unconditionally. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |
| `--idempotency-key` | `string` | No | Idempotency key, scoped to your tenant, 1 to 255 characters. The first successful (2xx) response is stored for 24 hours and replayed for a repeat with the same file name and bytes. A repeat with a different file returns 409. While the first upload is in progress, a repeat returns 503 with `Retry-After`. The same key sent from another account in your tenant returns 409, whatever the file. |
| `--file` | `PATH|@PATH|\@LITERAL|-` | Yes | File to upload. The document. Its type is read from the bytes. |

---

### `parloa hooks`

#### `parloa hooks create-end`

Creates the agent blueprint's `END` hook in the agent blueprint's draft (`201`); never publishes. An agent blueprint has at most one hook per type: a second hook of this type, enabled or disabled, answers `409` `CONFLICT_ERROR` (row pointer `""`, code `CONFLICT`, `params: { name: END, existing_hook_id }`) and nothing is stored. The place is checked before the body is judged: a taken place answers `409` before any validation fault of the body, a refused `null` included, then the body's faults answer `422`, the refused `null`s first. The checks of the request itself (media type, `Idempotency-Key`, a `version` query parameter, a body that is not a JSON object), the scopes and the agent blueprint (`404`) answer before it. Two concurrent creates leave the oldest hook; the other request answers `409` naming it. The server mints the hook's id; sent step ids are ignored and every step gets a new id. The hook also appears in Studio. `enabled` defaults to `true`. Read-only and undeclared fields are ignored. When the body has a `CONNECTOR_TOOL` step, which the create resolves, read access to connectors is also needed (`403` `AUTH_ERROR` without it). A retry with the same `Idempotency-Key` replays a first answer below `400`; the key reused for another request answers `409`. A collection has no `ETag`, so `If-Match` is not declared here: `If-Match: *` creates as usual, and an `If-Match` naming entity tags, or a blank one, answers `412` `PRECONDITION_ERROR` and creates nothing. A value that is neither `*` alone nor a list of quoted entity tags (such as `v1`, or `"a", *`) answers `400` `REQUEST_ERROR` with one `FORMAT` row (`parameter` `If-Match`, `params: { format: entity-tag, location: header }`). `If-Match` is judged after the agent blueprint (`404`) and a taken one-per-agent place (`409`), and before the body, so a body with faults answers `412` too. With an `If-Match` naming entity tags, the agent blueprint and the place are checked before the route reads the body, so a JSON body that is not an object answers `409` when the place is taken. A body the server cannot read at all (not valid JSON `400`, too large `413`, an unsupported media type `415`) answers before `If-Match`.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/end-hooks`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--enabled` | `boolean` | No | Whether the runtime invokes the hook. A disabled hook keeps its steps and stays readable. The value is stored per agent blueprint version: a write sets it on the draft, and it takes effect for conversations when that draft is published as a version and deployed. A `PUT` that omits it sets `true`; a `PATCH` that omits it leaves it unchanged. `null` is `422`. |
| `--execution-steps` | `string[]` | Yes | 1 to 50 steps, run in order (`MIN_ITEMS`, `MAX_ITEMS` at `/execution_steps`). `POST` ignores sent step ids. On `PUT` and `PATCH` an `id` that names a stored step keeps it, a step without `id` is new, an `id` that names no stored step is `422` `NOT_FOUND`. `{ id, type: UNSUPPORTED }` keeps a stored unsupported step; `{ type: UNSUPPORTED }` without `id` keeps the id-less stored unsupported step at the same position, which the write then gives an id; an unsupported step cannot be created. No `EVENT` steps. Refused (`ENUM`): an `EVENT` step in a hook. Refused (`ENUM`): a hook input variable from `AGENT`: no model fills a hook input. Refused (`ENUM`): a hook output mapping to `AGENT`, which a hook never returns to. |

#### `parloa hooks create-start`

Creates the agent blueprint's `START` hook in the agent blueprint's draft (`201`); never publishes. An agent blueprint has at most one hook per type: a second hook of this type, enabled or disabled, answers `409` `CONFLICT_ERROR` (row pointer `""`, code `CONFLICT`, `params: { name: START, existing_hook_id }`) and nothing is stored. The place is checked before the body is judged: a taken place answers `409` before any validation fault of the body, a refused `null` included, then the body's faults answer `422`, the refused `null`s first. The checks of the request itself (media type, `Idempotency-Key`, a `version` query parameter, a body that is not a JSON object), the scopes and the agent blueprint (`404`) answer before it. Two concurrent creates leave the oldest hook; the other request answers `409` naming it. The server mints the hook's id; sent step ids are ignored and every step gets a new id. The hook also appears in Studio. `enabled` defaults to `true`. Read-only and undeclared fields are ignored. When the body has a `CONNECTOR_TOOL` step, which the create resolves, read access to connectors is also needed (`403` `AUTH_ERROR` without it). A retry with the same `Idempotency-Key` replays a first answer below `400`; the key reused for another request answers `409`. A collection has no `ETag`, so `If-Match` is not declared here: `If-Match: *` creates as usual, and an `If-Match` naming entity tags, or a blank one, answers `412` `PRECONDITION_ERROR` and creates nothing. A value that is neither `*` alone nor a list of quoted entity tags (such as `v1`, or `"a", *`) answers `400` `REQUEST_ERROR` with one `FORMAT` row (`parameter` `If-Match`, `params: { format: entity-tag, location: header }`). `If-Match` is judged after the agent blueprint (`404`) and a taken one-per-agent place (`409`), and before the body, so a body with faults answers `412` too. With an `If-Match` naming entity tags, the agent blueprint and the place are checked before the route reads the body, so a JSON body that is not an object answers `409` when the place is taken. A body the server cannot read at all (not valid JSON `400`, too large `413`, an unsupported media type `415`) answers before `If-Match`.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/start-hooks`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--enabled` | `boolean` | No | Whether the runtime invokes the hook. A disabled hook keeps its steps and stays readable. The value is stored per agent blueprint version: a write sets it on the draft, and it takes effect for conversations when that draft is published as a version and deployed. A `PUT` that omits it sets `true`; a `PATCH` that omits it leaves it unchanged. `null` is `422`. |
| `--execution-steps` | `string[]` | Yes | 1 to 50 steps, run in order (`MIN_ITEMS`, `MAX_ITEMS` at `/execution_steps`). `POST` ignores sent step ids. On `PUT` and `PATCH` an `id` that names a stored step keeps it, a step without `id` is new, an `id` that names no stored step is `422` `NOT_FOUND`. `{ id, type: UNSUPPORTED }` keeps a stored unsupported step; `{ type: UNSUPPORTED }` without `id` keeps the id-less stored unsupported step at the same position, which the write then gives an id; an unsupported step cannot be created. No `EVENT` steps. Refused (`ENUM`): an `EVENT` step in a hook. Refused (`ENUM`): a hook input variable from `AGENT`: no model fills a hook input. Refused (`ENUM`): a hook output mapping to `AGENT`, which a hook never returns to. |

#### `parloa hooks delete-end`

Removes the hook from the agent blueprint's draft (created from the latest published version if none exists). The hook stops running when the draft is next published; published versions never change, so a `version` query parameter answers `400` (row with `parameter` `version`, `IMMUTABLE_VERSION`). Nothing references a hook, so there is no in-use check. After a delete a `POST` on the collection creates a hook of this type again. An unknown `hook_id`, a `hook_id` of the other hook type, a hook already deleted, an unknown agent blueprint, another tenant, or a malformed path id answers `404`. `If-Match` optional; stale answers `412` and nothing is deleted.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/end-hooks/{hook_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--hook-id` | `string (uuid)` | Yes | The hook. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa hooks delete-end-execution-step`

Removes the step from the hook's `execution_steps` on the draft, wherever it sits. Deleting the last step answers `409` `MIN_ITEMS` (`params.limit` 1); deleting a step whose variable a condition or later step reads answers `409` `IN_USE` with `params.variable`. Only the steps are written. An unknown hook, a `hook_id` of the other hook type, a step id not in this hook (also a step id of another hook), an unknown agent blueprint, another tenant, or a malformed path id answers `404`. `If-Match` covers the step; `version` is `400`. A delete that would leave the remaining resource invalid answers `409` `CONFLICT_ERROR` and changes nothing: one row per distinct fault the delete causes (identical rows are reported once), pointer `""`; `MIN_ITEMS` (`params.limit`) or `IN_USE` (`params.resource`, what the delete would have removed; `params.referenced_by`, `{ resource, id }` of the nearest part that still needs it, or of the skill or hook itself when it holds the reference; `params.reference_pointer`; `params.variable` for a variable read). Faults already present before the delete never block it.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/end-hooks/{hook_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--hook-id` | `string (uuid)` | Yes | The hook. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa hooks delete-start`

Removes the hook from the agent blueprint's draft (created from the latest published version if none exists). The hook stops running when the draft is next published; published versions never change, so a `version` query parameter answers `400` (row with `parameter` `version`, `IMMUTABLE_VERSION`). Nothing references a hook, so there is no in-use check. After a delete a `POST` on the collection creates a hook of this type again. An unknown `hook_id`, a `hook_id` of the other hook type, a hook already deleted, an unknown agent blueprint, another tenant, or a malformed path id answers `404`. `If-Match` optional; stale answers `412` and nothing is deleted.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/start-hooks/{hook_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--hook-id` | `string (uuid)` | Yes | The hook. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa hooks delete-start-execution-step`

Removes the step from the hook's `execution_steps` on the draft, wherever it sits. Deleting the last step answers `409` `MIN_ITEMS` (`params.limit` 1); deleting a step whose variable a condition or later step reads answers `409` `IN_USE` with `params.variable`. Only the steps are written. An unknown hook, a `hook_id` of the other hook type, a step id not in this hook (also a step id of another hook), an unknown agent blueprint, another tenant, or a malformed path id answers `404`. `If-Match` covers the step; `version` is `400`. A delete that would leave the remaining resource invalid answers `409` `CONFLICT_ERROR` and changes nothing: one row per distinct fault the delete causes (identical rows are reported once), pointer `""`; `MIN_ITEMS` (`params.limit`) or `IN_USE` (`params.resource`, what the delete would have removed; `params.referenced_by`, `{ resource, id }` of the nearest part that still needs it, or of the skill or hook itself when it holds the reference; `params.reference_pointer`; `params.variable` for a variable read). Faults already present before the delete never block it.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/start-hooks/{hook_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--hook-id` | `string (uuid)` | Yes | The hook. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa hooks get-end`

Returns one hook by its id under the collection of its type. Omitted `version`: the draft if the agent blueprint has one, else the latest published version; `enabled` is the value in the version read; with a pinned `version`, as that version stored it (a version whose hook was stored without it answers the current state). Step ids are returned where stored; a step stored without an id reads without `id`: in a pinned published version permanently, in the draft or the latest published version until the next write. Input variables are returned without `required`. An unknown `hook_id`, a `hook_id` of the other hook type, an unknown agent blueprint, another tenant, or a malformed path id answers `404` `NOT_FOUND_ERROR`.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/end-hooks/{hook_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--hook-id` | `string (uuid)` | Yes | The hook. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa hooks get-end-execution-step`

Returns one item of the hook's `execution_steps`, found by id. Steps have no collection route; they are added, removed and reordered through the hook's `PUT` or `PATCH`. An `UNSUPPORTED` step is returned with `id`, `type`, `name`, `reason` and `connector_id` when present. The `ETag` covers this step only. An unknown hook, a `hook_id` of the other hook type, a step id not in this hook (also a step id of another hook), an unknown agent blueprint, another tenant, or a malformed path id answers `404`.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/end-hooks/{hook_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--hook-id` | `string (uuid)` | Yes | The hook. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa hooks get-start`

Returns one hook by its id under the collection of its type. Omitted `version`: the draft if the agent blueprint has one, else the latest published version; `enabled` is the value in the version read; with a pinned `version`, as that version stored it (a version whose hook was stored without it answers the current state). Step ids are returned where stored; a step stored without an id reads without `id`: in a pinned published version permanently, in the draft or the latest published version until the next write. Input variables are returned without `required`. An unknown `hook_id`, a `hook_id` of the other hook type, an unknown agent blueprint, another tenant, or a malformed path id answers `404` `NOT_FOUND_ERROR`.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/start-hooks/{hook_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--hook-id` | `string (uuid)` | Yes | The hook. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa hooks get-start-execution-step`

Returns one item of the hook's `execution_steps`, found by id. Steps have no collection route; they are added, removed and reordered through the hook's `PUT` or `PATCH`. An `UNSUPPORTED` step is returned with `id`, `type`, `name`, `reason` and `connector_id` when present. The `ETag` covers this step only. An unknown hook, a `hook_id` of the other hook type, a step id not in this hook (also a step id of another hook), an unknown agent blueprint, another tenant, or a malformed path id answers `404`.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/start-hooks/{hook_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--hook-id` | `string (uuid)` | Yes | The hook. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa hooks list`

The only hook list; read-only. There is no list per hook type; writes go through `/start-hooks` and `/end-hooks`. Every entry is a summary with `links.self` to its typed route; the full hook is read there. No action links, no `ETag`.

Filterable fields: `type`, `enabled`. Sortable field: `type` (lifecycle order, `START` before `END`). Default sort: `type` ascending, then `id`; `id` is always the final tie-break.

Cursor pagination as on the skill list: the cursor marks a position in the sort order, not an offset, so a hook created or deleted between two page requests neither skips nor repeats another, and a cursor whose hook was deleted still continues. Omitted `version`: the draft if one exists, else the latest published version; a cursor is bound to the version it was issued for; `enabled` is the value in the version read; with a pinned `version`, as that version stored it (a version whose hook was stored without it answers the current state). Workflows not bound to a lifecycle event are not hooks and are not listed.

An unknown filter field, an unknown sort field (including `name` and `updated_at`) or an unknown filter value answer `400` `REQUEST_ERROR` naming the parameter. A query parameter the list does not declare, `offset`, `page` and `limit` included, is ignored: the page is the one `cursor` and `page_size` select. `search` and `fields` are not offered.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/hooks`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--cursor` | `string` | No | Opaque cursor from `pagination.next_cursor`, sent back unchanged. A cursor this list did not issue for this query, or a cursor that is no longer valid, answers `400` with a `cursor` row, code `INVALID_CURSOR`; restart the list without it. |
| `--filter-enabled` | `boolean` | No | Only hooks with this `enabled` value, as the version read stores it. |
| `--filter-type` | `HookType[]` | No | Comma-separated hook types, combined with OR. Takes the v1 values only. |
| `--page-size` | `integer` | No | Items per page, clamped to 1…100; a non-integer answers `400`. |
| `--sort` | `type | -type` | No | `type` (lifecycle order, `START` before `END`) or `-type` (descending). Default `type`; `id` is always the final tie-break. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa hooks replace-end`

Replaces the hook with that id on the draft; never creates and never publishes (an unknown `hook_id` or one of the other hook type answers `404`). A full replace: an omitted `enabled` is `true`, also when the stored hook is disabled; to change only the steps of a disabled hook use `PATCH`. The replacement is validated in full: every fault answers `422`, also one the stored hook already has, except a plain-http step URL whose exact string the hook already stores (kept, also when moved to another step); stored fields v1 does not expose are kept and not judged; a stored step timeout or retry value above its limit reads as stored and, sent back unchanged, stays stored, also on a step stored without an `id` and sent back without one; a stored timeout above 60,000, the most any step can hold, is replaced by the default of the field; a new or changed value above a limit answers `422`. Array id rule on `execution_steps`: an `id` that names a stored step keeps it, a step without `id` is new, an unknown `id` answers `422` `NOT_FOUND`; `{ id, type: UNSUPPORTED }` keeps a stored unsupported step and leaving it out removes it. Setting `enabled: true` while another enabled hook of this type exists on the agent blueprint answers `409` (row `/enabled`, `CONFLICT`, `params: { name, existing_hook_id }`). At most one hook of a type is enabled. Concurrent enables of the same type can both answer `409` and leave none enabled; on `409`, read the hooks again and retry. Only what changes is written: the steps before `enabled` when the hook is or becomes enabled, `enabled` before the steps when it becomes disabled. `If-Match` optional: stale answers `412` unless the replace changes nothing. Every `CONNECTOR_TOOL` step is resolved again (needs read access to connectors, `403` `AUTH_ERROR` without it); a connector that is gone answers `422` `NOT_FOUND`.

**Permission sets:** Agent builder (recommended), Test runner.

`PUT /v1/agent-blueprints/{agent_blueprint_id}/end-hooks/{hook_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--hook-id` | `string (uuid)` | Yes | The hook. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--enabled` | `boolean` | No | Whether the runtime invokes the hook. A disabled hook keeps its steps and stays readable. The value is stored per agent blueprint version: a write sets it on the draft, and it takes effect for conversations when that draft is published as a version and deployed. A `PUT` that omits it sets `true`; a `PATCH` that omits it leaves it unchanged. `null` is `422`. |
| `--execution-steps` | `string[]` | Yes | 1 to 50 steps, run in order (`MIN_ITEMS`, `MAX_ITEMS` at `/execution_steps`). `POST` ignores sent step ids. On `PUT` and `PATCH` an `id` that names a stored step keeps it, a step without `id` is new, an `id` that names no stored step is `422` `NOT_FOUND`. `{ id, type: UNSUPPORTED }` keeps a stored unsupported step; `{ type: UNSUPPORTED }` without `id` keeps the id-less stored unsupported step at the same position, which the write then gives an id; an unsupported step cannot be created. No `EVENT` steps. Refused (`ENUM`): an `EVENT` step in a hook. Refused (`ENUM`): a hook input variable from `AGENT`: no model fills a hook input. Refused (`ENUM`): a hook output mapping to `AGENT`, which a hook never returns to. |

#### `parloa hooks replace-start`

Replaces the hook with that id on the draft; never creates and never publishes (an unknown `hook_id` or one of the other hook type answers `404`). A full replace: an omitted `enabled` is `true`, also when the stored hook is disabled; to change only the steps of a disabled hook use `PATCH`. The replacement is validated in full: every fault answers `422`, also one the stored hook already has, except a plain-http step URL whose exact string the hook already stores (kept, also when moved to another step); stored fields v1 does not expose are kept and not judged; a stored step timeout or retry value above its limit reads as stored and, sent back unchanged, stays stored, also on a step stored without an `id` and sent back without one; a stored timeout above 60,000, the most any step can hold, is replaced by the default of the field; a new or changed value above a limit answers `422`. Array id rule on `execution_steps`: an `id` that names a stored step keeps it, a step without `id` is new, an unknown `id` answers `422` `NOT_FOUND`; `{ id, type: UNSUPPORTED }` keeps a stored unsupported step and leaving it out removes it. Setting `enabled: true` while another enabled hook of this type exists on the agent blueprint answers `409` (row `/enabled`, `CONFLICT`, `params: { name, existing_hook_id }`). At most one hook of a type is enabled. Concurrent enables of the same type can both answer `409` and leave none enabled; on `409`, read the hooks again and retry. Only what changes is written: the steps before `enabled` when the hook is or becomes enabled, `enabled` before the steps when it becomes disabled. `If-Match` optional: stale answers `412` unless the replace changes nothing. Every `CONNECTOR_TOOL` step is resolved again (needs read access to connectors, `403` `AUTH_ERROR` without it); a connector that is gone answers `422` `NOT_FOUND`.

**Permission sets:** Agent builder (recommended), Test runner.

`PUT /v1/agent-blueprints/{agent_blueprint_id}/start-hooks/{hook_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--hook-id` | `string (uuid)` | Yes | The hook. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--enabled` | `boolean` | No | Whether the runtime invokes the hook. A disabled hook keeps its steps and stays readable. The value is stored per agent blueprint version: a write sets it on the draft, and it takes effect for conversations when that draft is published as a version and deployed. A `PUT` that omits it sets `true`; a `PATCH` that omits it leaves it unchanged. `null` is `422`. |
| `--execution-steps` | `string[]` | Yes | 1 to 50 steps, run in order (`MIN_ITEMS`, `MAX_ITEMS` at `/execution_steps`). `POST` ignores sent step ids. On `PUT` and `PATCH` an `id` that names a stored step keeps it, a step without `id` is new, an `id` that names no stored step is `422` `NOT_FOUND`. `{ id, type: UNSUPPORTED }` keeps a stored unsupported step; `{ type: UNSUPPORTED }` without `id` keeps the id-less stored unsupported step at the same position, which the write then gives an id; an unsupported step cannot be created. No `EVENT` steps. Refused (`ENUM`): an `EVENT` step in a hook. Refused (`ENUM`): a hook input variable from `AGENT`: no model fills a hook input. Refused (`ENUM`): a hook output mapping to `AGENT`, which a hook never returns to. |

#### `parloa hooks update-end`

JSON Merge Patch (RFC 7396) of `EndHookWrite` on the draft: every property optional; a sent field is set, an omitted field is unchanged; `execution_steps` is replaced whole with the step id rule (steps are added, removed and reordered here). An omitted `enabled` is unchanged, so patching `execution_steps` alone keeps a disabled hook disabled. A patch of `enabled` alone writes only `enabled`; one of `execution_steps` alone only the steps. `null` on `enabled` or `execution_steps` is `422`. Read-only fields are ignored. The patched hook is validated as a whole, but only faults the patch causes refuse it (`422` with those rows, nothing stored): a fault the stored hook already has (a stored hook can be incomplete) does not while the patched hook keeps its stored value; a changed value is validated in full, also when it fails the same way. A literal credential and an `ENV` value that is not one `{{env.<id>}}` reference are refused even when stored. Enabling (`enabled` from `false` to `true`) is the exception: the whole hook must be valid, and every fault refuses it (`422`). Disabling never needs the steps valid. Enabling while another enabled hook of this type exists answers `409`. At most one hook of a type is enabled. Concurrent enables of the same type can both answer `409` and leave none enabled; on `409`, read the hooks again and retry. A `CONNECTOR_TOOL` step the patch sends `connector_id`, `tool_name` or `input_mappings` for, or adds, is resolved again and needs read access to connectors (`403` `AUTH_ERROR` without it). Enabling resolves every `CONNECTOR_TOOL` step the hook holds, so it needs read access to connectors (`403` `AUTH_ERROR` without it) when the hook holds one, and a connector that is gone refuses the enable (`422` `NOT_FOUND`). Any `Content-Type` other than `application/merge-patch+json` is `415` with `Accept-Patch`. An unknown `hook_id`, a `hook_id` of the other hook type, an unknown agent blueprint, another tenant, or a malformed path id answers `404`.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/end-hooks/{hook_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--hook-id` | `string (uuid)` | Yes | The hook. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa hooks update-end-execution-step`

JSON Merge Patch (RFC 7396) of one step; the fields of the step's own type apply. Read-only fields (`id`, `type`) are ignored; a different step type is a new step sent through the hook's array. A `PATCH` on an `UNSUPPORTED` step changes nothing (`200`). Nested arrays are replaced whole. The hook after the change is validated as a whole, but only faults the patch causes refuse it (`422`, nothing stored): a fault the stored hook already has does not while its value is left as stored; a changed value is validated in full. Row pointers are relative to the step; a fault outside the step has pointer `""` and its pointer into the hook in `params.at`. The merged step is validated like a step of `EndHookExecutionStepWrite` in a replace of the end hook: no `EVENT` step; input sources `FIXED`, `SECRET`, `SYSTEM`, `STORAGE`, `ENV`, `CONTEXT`; output targets `STORAGE`, `CONTEXT`, `SUBAGENT` (a `HEADER` mapping `STORAGE` or `CONTEXT`); a `SYSTEM` variable names `conversation.id`, `request.customer_id`, `request.requester_id`, `now.day_of_week_utc`, `now.current_date_utc`, `now.current_time_utc`, `now.upcoming_days_calendar_utc`, `conversation.transcript`, `conversation.metadata.conversation_end_reason`; step timeouts at most 30,000 (`MAXIMUM`), and a call step without `error_handling.timeout_ms` stores 10,000. A value above a limit that the stored step already holds is accepted while the patch leaves it unchanged. Only the steps are written; `enabled` never changes here. `null` on a required or defaulted field (a `CODE` step's `timeout_ms`) is `422`; `version` is `400` (`IMMUTABLE_VERSION`). A `CONNECTOR_TOOL` step is resolved again only when the patch sends `connector_id`, `tool_name` or `input_mappings` (needs read access to connectors, `403` `AUTH_ERROR` without it). The `ETag` and `If-Match` cover the step only. An unknown hook, a `hook_id` of the other hook type, a step id not in this hook (also a step id of another hook), an unknown agent blueprint, another tenant, or a malformed path id answers `404`.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/end-hooks/{hook_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--hook-id` | `string (uuid)` | Yes | The hook. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa hooks update-start`

JSON Merge Patch (RFC 7396) of `StartHookWrite` on the draft: every property optional; a sent field is set, an omitted field is unchanged; `execution_steps` is replaced whole with the step id rule (steps are added, removed and reordered here). An omitted `enabled` is unchanged, so patching `execution_steps` alone keeps a disabled hook disabled. A patch of `enabled` alone writes only `enabled`; one of `execution_steps` alone only the steps. `null` on `enabled` or `execution_steps` is `422`. Read-only fields are ignored. The patched hook is validated as a whole, but only faults the patch causes refuse it (`422` with those rows, nothing stored): a fault the stored hook already has (a stored hook can be incomplete) does not while the patched hook keeps its stored value; a changed value is validated in full, also when it fails the same way. A literal credential and an `ENV` value that is not one `{{env.<id>}}` reference are refused even when stored. Enabling (`enabled` from `false` to `true`) is the exception: the whole hook must be valid, and every fault refuses it (`422`). Disabling never needs the steps valid. Enabling while another enabled hook of this type exists answers `409`. At most one hook of a type is enabled. Concurrent enables of the same type can both answer `409` and leave none enabled; on `409`, read the hooks again and retry. A `CONNECTOR_TOOL` step the patch sends `connector_id`, `tool_name` or `input_mappings` for, or adds, is resolved again and needs read access to connectors (`403` `AUTH_ERROR` without it). Enabling resolves every `CONNECTOR_TOOL` step the hook holds, so it needs read access to connectors (`403` `AUTH_ERROR` without it) when the hook holds one, and a connector that is gone refuses the enable (`422` `NOT_FOUND`). Any `Content-Type` other than `application/merge-patch+json` is `415` with `Accept-Patch`. An unknown `hook_id`, a `hook_id` of the other hook type, an unknown agent blueprint, another tenant, or a malformed path id answers `404`.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/start-hooks/{hook_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--hook-id` | `string (uuid)` | Yes | The hook. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa hooks update-start-execution-step`

JSON Merge Patch (RFC 7396) of one step; the fields of the step's own type apply. Read-only fields (`id`, `type`) are ignored; a different step type is a new step sent through the hook's array. A `PATCH` on an `UNSUPPORTED` step changes nothing (`200`). Nested arrays are replaced whole. The hook after the change is validated as a whole, but only faults the patch causes refuse it (`422`, nothing stored): a fault the stored hook already has does not while its value is left as stored; a changed value is validated in full. Row pointers are relative to the step; a fault outside the step has pointer `""` and its pointer into the hook in `params.at`. The merged step is validated like a step of `StartHookExecutionStepWrite` in a replace of the start hook: no `EVENT` step; input sources `FIXED`, `SECRET`, `SYSTEM`, `STORAGE`, `ENV`, `CONTEXT`; output targets `STORAGE`, `CONTEXT`, `SUBAGENT` (a `HEADER` mapping `STORAGE` or `CONTEXT`); a `SYSTEM` variable names `conversation.id`, `request.customer_id`, `request.requester_id`, `now.day_of_week_utc`, `now.current_date_utc`, `now.current_time_utc`, `now.upcoming_days_calendar_utc`, or `conversation.metadata.<key>` with a single-segment key; step timeouts at most 9,000 (`MAXIMUM`), and a call step without `error_handling.timeout_ms` stores 5,000 when the write creates or changes the step; a stored step sent back unchanged under its `id` keeps the timeout it stores, and one stored without a timeout keeps none and runs on the runtime's fallback, which the deadline caps. A value above a limit that the stored step already holds is accepted while the patch leaves it unchanged. Only the steps are written; `enabled` never changes here. `null` on a required or defaulted field (a `CODE` step's `timeout_ms`) is `422`; `version` is `400` (`IMMUTABLE_VERSION`). A `CONNECTOR_TOOL` step is resolved again only when the patch sends `connector_id`, `tool_name` or `input_mappings` (needs read access to connectors, `403` `AUTH_ERROR` without it). The `ETag` and `If-Match` cover the step only. An unknown hook, a `hook_id` of the other hook type, a step id not in this hook (also a step id of another hook), an unknown agent blueprint, another tenant, or a malformed path id answers `404`.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/start-hooks/{hook_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--hook-id` | `string (uuid)` | Yes | The hook. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa hooks validate-end`

Judges a body of `EndHookWrite` as a create of the `END` hook type, without storing anything. A body `id` is ignored like any read-only field, and sent step ids are ignored as on a create; to judge a body as an update of a stored hook, use `POST …/end-hooks/{hook_id}:validate`. Runs the same model checks and rules as the create, with the `SYSTEM` variable names of this hook type. Every configuration fault is a `200` verdict: never `422`, `409` or `412`. When the agent blueprint already has a hook of this type, enabled or disabled, the verdict holds the row the create's `409` carries as its first row (pointer `""`, code `CONFLICT`, `params: { name: END, existing_hook_id }`), then any `null` rows, then the body's other rows, judged as if the `null` fields were not sent; the check reads the agent blueprint at the time of the dry run, so a concurrent create can still win the place. `404` only for an unknown agent blueprint. When the body has a `CONNECTOR_TOOL` step, read access to connectors is also needed (`403` `AUTH_ERROR` without it). A retry with the same `Idempotency-Key` replays a first answer below `400`; the key reused for another request answers `409`.

`:validate` is a custom method: a dry run creates nothing and has no state, id or lifecycle to read back, so no resource represents it.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/end-hooks:validate`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--enabled` | `boolean` | No | Whether the runtime invokes the hook. A disabled hook keeps its steps and stays readable. The value is stored per agent blueprint version: a write sets it on the draft, and it takes effect for conversations when that draft is published as a version and deployed. A `PUT` that omits it sets `true`; a `PATCH` that omits it leaves it unchanged. `null` is `422`. |
| `--execution-steps` | `string[]` | Yes | 1 to 50 steps, run in order (`MIN_ITEMS`, `MAX_ITEMS` at `/execution_steps`). `POST` ignores sent step ids. On `PUT` and `PATCH` an `id` that names a stored step keeps it, a step without `id` is new, an `id` that names no stored step is `422` `NOT_FOUND`. `{ id, type: UNSUPPORTED }` keeps a stored unsupported step; `{ type: UNSUPPORTED }` without `id` keeps the id-less stored unsupported step at the same position, which the write then gives an id; an unsupported step cannot be created. No `EVENT` steps. Refused (`ENUM`): an `EVENT` step in a hook. Refused (`ENUM`): a hook input variable from `AGENT`: no model fills a hook input. Refused (`ENUM`): a hook output mapping to `AGENT`, which a hook never returns to. |

#### `parloa hooks validate-end-update`

Judges a body of `EndHookWrite` as a `PUT` of the stored hook with that id, without storing anything. The body is checked as a replace of the stored hook would check it: a value the hook already stores at the same place is accepted where a new one is refused (a withdrawn value, a plain-http URL, a step name the safe name rule refuses), a stored step value above a limit sent back unchanged is accepted and kept, step ids pair with the stored steps (an `id` that names no stored step is a `NOT_FOUND` row at it), and server-owned and stored values outside the model carry forward. Every configuration fault is a `200` verdict with at most 25 rows: never `422`, `409` or `412`. No enable conflict check. An unknown `hook_id`, a `hook_id` of the other hook type, an unknown agent blueprint, another tenant, or a malformed path id answers `404`. When the body has a `CONNECTOR_TOOL` step, read access to connectors is also needed (`403` `AUTH_ERROR` without it). A retry with the same `Idempotency-Key` replays a first answer below `400`; the key reused for another request answers `409`.

`:validate` is a custom method: a dry run creates nothing and has no state, id or lifecycle to read back, so no resource represents it.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/end-hooks/{hook_id}:validate`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--hook-id` | `string (uuid)` | Yes | The hook. |
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--enabled` | `boolean` | No | Whether the runtime invokes the hook. A disabled hook keeps its steps and stays readable. The value is stored per agent blueprint version: a write sets it on the draft, and it takes effect for conversations when that draft is published as a version and deployed. A `PUT` that omits it sets `true`; a `PATCH` that omits it leaves it unchanged. `null` is `422`. |
| `--execution-steps` | `string[]` | Yes | 1 to 50 steps, run in order (`MIN_ITEMS`, `MAX_ITEMS` at `/execution_steps`). `POST` ignores sent step ids. On `PUT` and `PATCH` an `id` that names a stored step keeps it, a step without `id` is new, an `id` that names no stored step is `422` `NOT_FOUND`. `{ id, type: UNSUPPORTED }` keeps a stored unsupported step; `{ type: UNSUPPORTED }` without `id` keeps the id-less stored unsupported step at the same position, which the write then gives an id; an unsupported step cannot be created. No `EVENT` steps. Refused (`ENUM`): an `EVENT` step in a hook. Refused (`ENUM`): a hook input variable from `AGENT`: no model fills a hook input. Refused (`ENUM`): a hook output mapping to `AGENT`, which a hook never returns to. |

#### `parloa hooks validate-start`

Judges a body of `StartHookWrite` as a create of the `START` hook type, without storing anything. A body `id` is ignored like any read-only field, and sent step ids are ignored as on a create; to judge a body as an update of a stored hook, use `POST …/start-hooks/{hook_id}:validate`. Runs the same model checks and rules as the create, with the `SYSTEM` variable names of this hook type. Every configuration fault is a `200` verdict: never `422`, `409` or `412`. When the agent blueprint already has a hook of this type, enabled or disabled, the verdict holds the row the create's `409` carries as its first row (pointer `""`, code `CONFLICT`, `params: { name: START, existing_hook_id }`), then any `null` rows, then the body's other rows, judged as if the `null` fields were not sent; the check reads the agent blueprint at the time of the dry run, so a concurrent create can still win the place. `404` only for an unknown agent blueprint. When the body has a `CONNECTOR_TOOL` step, read access to connectors is also needed (`403` `AUTH_ERROR` without it). A retry with the same `Idempotency-Key` replays a first answer below `400`; the key reused for another request answers `409`.

`:validate` is a custom method: a dry run creates nothing and has no state, id or lifecycle to read back, so no resource represents it.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/start-hooks:validate`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--enabled` | `boolean` | No | Whether the runtime invokes the hook. A disabled hook keeps its steps and stays readable. The value is stored per agent blueprint version: a write sets it on the draft, and it takes effect for conversations when that draft is published as a version and deployed. A `PUT` that omits it sets `true`; a `PATCH` that omits it leaves it unchanged. `null` is `422`. |
| `--execution-steps` | `string[]` | Yes | 1 to 50 steps, run in order (`MIN_ITEMS`, `MAX_ITEMS` at `/execution_steps`). `POST` ignores sent step ids. On `PUT` and `PATCH` an `id` that names a stored step keeps it, a step without `id` is new, an `id` that names no stored step is `422` `NOT_FOUND`. `{ id, type: UNSUPPORTED }` keeps a stored unsupported step; `{ type: UNSUPPORTED }` without `id` keeps the id-less stored unsupported step at the same position, which the write then gives an id; an unsupported step cannot be created. No `EVENT` steps. Refused (`ENUM`): an `EVENT` step in a hook. Refused (`ENUM`): a hook input variable from `AGENT`: no model fills a hook input. Refused (`ENUM`): a hook output mapping to `AGENT`, which a hook never returns to. |

#### `parloa hooks validate-start-update`

Judges a body of `StartHookWrite` as a `PUT` of the stored hook with that id, without storing anything. The body is checked as a replace of the stored hook would check it: a value the hook already stores at the same place is accepted where a new one is refused (a withdrawn value, a plain-http URL, a step name the safe name rule refuses), a stored step value above a limit sent back unchanged is accepted and kept, step ids pair with the stored steps (an `id` that names no stored step is a `NOT_FOUND` row at it), and server-owned and stored values outside the model carry forward. Every configuration fault is a `200` verdict with at most 25 rows: never `422`, `409` or `412`. No enable conflict check. An unknown `hook_id`, a `hook_id` of the other hook type, an unknown agent blueprint, another tenant, or a malformed path id answers `404`. When the body has a `CONNECTOR_TOOL` step, read access to connectors is also needed (`403` `AUTH_ERROR` without it). A retry with the same `Idempotency-Key` replays a first answer below `400`; the key reused for another request answers `409`.

`:validate` is a custom method: a dry run creates nothing and has no state, id or lifecycle to read back, so no resource represents it.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/start-hooks/{hook_id}:validate`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--hook-id` | `string (uuid)` | Yes | The hook. |
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--enabled` | `boolean` | No | Whether the runtime invokes the hook. A disabled hook keeps its steps and stays readable. The value is stored per agent blueprint version: a write sets it on the draft, and it takes effect for conversations when that draft is published as a version and deployed. A `PUT` that omits it sets `true`; a `PATCH` that omits it leaves it unchanged. `null` is `422`. |
| `--execution-steps` | `string[]` | Yes | 1 to 50 steps, run in order (`MIN_ITEMS`, `MAX_ITEMS` at `/execution_steps`). `POST` ignores sent step ids. On `PUT` and `PATCH` an `id` that names a stored step keeps it, a step without `id` is new, an `id` that names no stored step is `422` `NOT_FOUND`. `{ id, type: UNSUPPORTED }` keeps a stored unsupported step; `{ type: UNSUPPORTED }` without `id` keeps the id-less stored unsupported step at the same position, which the write then gives an id; an unsupported step cannot be created. No `EVENT` steps. Refused (`ENUM`): an `EVENT` step in a hook. Refused (`ENUM`): a hook input variable from `AGENT`: no model fills a hook input. Refused (`ENUM`): a hook output mapping to `AGENT`, which a hook never returns to. |

---

### `parloa imports`

#### `parloa imports get`

`status` is `PENDING`, `RUNNING`, `SUCCEEDED` or `FAILED`. `SUCCEEDED` means every file was processed: `result.items` has one entry per file, in request order, with the absolute URLs of the sources it created or a `code` and `description`. `FAILED` means none of the files could be started, and `error` says why. A finished import stays readable for at least 24 hours.

**Permission sets:** Knowledge manager (recommended), Agent builder.

`GET /v1/knowledge/imports/{import_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--import-id` | `string` | Yes | The import's id, as returned when it was submitted. |
| `--if-none-match` | `string` | No | Answer `304` with no body if the resource still has one of these `ETag`s, or any `ETag` for `*`. Compared weakly. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |

#### `parloa imports list`

Cursor-paginated: follow `links.next` or pass the prior response's `next_cursor`. Each item is the import as `GET /v1/knowledge/imports/{import_id}` returns it, without `result`: read a finished import at its own URL for each file's outcome. Default sort is `-created_at,id`. This list has no sortable or filterable fields. Any `sort` value or `filter[...]` parameter returns 400. Poll an unfinished import at its own URL, honouring its `Retry-After`, rather than re-reading the list.

**Permission sets:** Knowledge manager (recommended), Agent builder.

`GET /v1/knowledge/imports`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--sort` | `string` | No | This list has no sortable fields, so any value returns 400. |
| `--page-size` | `integer` | No | Items per page, 20 by default. The maximum is 100: a larger value is clamped to it, not rejected. |
| `--cursor` | `string` | No | Opaque token from a prior response's `next_cursor`. A client MUST NOT parse it; a malformed or unknown cursor is a 400. |
| `--fields` | `string` | No | Not supported on this list. The parameter is accepted and ignored, and every item carries all its fields. |
| `--if-none-match` | `string` | No | Answer `304` with no body if the resource still has one of these `ETag`s, or any `ETag` for `*`. Compared weakly. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |

#### `parloa imports submit`

Starts one import over the files, which must be uploaded and scanned clean. Poll the `Location`, honouring `Retry-After`. Submitting the same set of files again within 24 hours returns the first import instead of starting another; a file an earlier import named cannot join any other set, so upload it again for that.

**Permission set:** Knowledge manager.

`POST /v1/knowledge/imports`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--if-match` | `string` | No | Only `*` is accepted: this operation's target has no `ETag` for a tag to match, so a tag or a list of tags is refused with 412 and nothing is written, and a malformed value with 400. Omit it to write unconditionally. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |
| `--idempotency-key` | `string` | No | Idempotency key, scoped to your tenant. The first successful (2xx) response is stored for 24 hours and replayed, without running the request again, for a repeat with the same method, target and payload; any other response is not stored, so a retry runs again. The same key with a different request returns 409. While an identical request is still in progress, a repeat returns 503 with `Retry-After`. Send it once, 1 to 255 characters. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--file-ids` | `string[]` | Yes | Ids of the uploaded files to import; each must be scan-clean and appear at most once. |

---

### `parloa models`

#### `parloa models list`

Returns one cursor-paginated page of the LLM models the authenticated caller's tenant can use, each with its versions. Set configuration.llm.model of a draft to a model's name and one of its versions. Pass the draft's pricing tier as tier when it has one, because a tier can restrict the models. Walk the collection with pagination.next_cursor until has_more is false. Cursors expire after one hour and retain their original page size. If a cursor is refused, restart without a cursor. No field is sortable or filterable. A query parameter this operation does not declare, such as offset, limit, sort or filter[...], is ignored rather than refused. Models are ordered by name, ascending. When two entries have the same name, the ids of their versions, in the order listed, decide, then the version names and recommended flags, in the order listed. Text is compared by character code, not by locale. This order is unique, so two page requests over an unchanged collection neither skip nor repeat an item. A cursor holds a position in this order: an item created or deleted between two page requests moves every later item by one position. Match models by name rather than by position.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/models`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--cursor` | `string` | No | Token from a previous response's pagination.next_cursor. Omit it for the first page. Do not parse or construct one. Cursors expire after one hour and retain their original page size. A cursor can also stop being valid earlier. If a cursor is refused, restart without a cursor. |
| `--page-size` | `integer` | No | Items to return per page. Defaults to 20 and is clamped into 1-100 rather than rejected, so a larger value returns 100 items. A value that is not an integer is rejected with 400. |
| `--tier` | `string` | No | Pricing tier to list the models for, as configuration.pricing.tier of a draft holds it. Pass the draft's tier when it has one: a tier can restrict the models. Omit it for a draft without a tier. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

---

### `parloa oauth`

#### `parloa oauth token`

Primary entry point for external SDK and MCP integrations to obtain a
Parloa API access token. Callers supply only client_id and client_secret;
grant_type and audience are fixed server-side for this environment's
Parloa API.


`POST /v1/oauth/token`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--client-id` | `string` | Yes | Client ID of the API client. |
| `--client-secret` | `string (password)` | Yes | Client secret of the API client. |
| `--scope` | `string` | No | Space-delimited list of scopes to request. |

---

### `parloa secrets`

#### `parloa secrets create`

Stores a secret value and returns the secret's id and name. Reference the secret from a skill or hook by its id, as secret_id. The value is write-only: no operation returns it. A name that a secret created through this API already uses returns 409. A name that starts with env-secret:, or contains :env-secret:, is reserved for the secrets of SECRET environment variables and returns 422.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/secrets`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Optional; recommended. A unique string the client generates, scoped to the caller's tenant. A retry with the same key, name and value creates no second secret: it answers `201` with the secret the first request created, as that secret is now. The same key with another name or value answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and creates nothing. The key stays bound to that secret, with no fixed expiry: once the secret is deleted, a retry with the key answers `502` and creates nothing, so send a new key. A request without the key is not deduplicated. An empty or blank key, a key outside 1 to 255 printable ASCII characters, or one that holds a comma, answers `400` `REQUEST_ERROR` with one row with `parameter` `Idempotency-Key` and code `INVALID`, and nothing is run. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--name` | `string` | Yes | Display name. A skill or hook references the secret by id, not by name. On an update, a value equal to the one the resource holds now is accepted unchanged, even when it does not meet the limits of this field. String fields are returned as stored. Apply output encoding for your rendering context before you display them. |
| `--value` | `string` | Yes | Plaintext value. It is encrypted at rest and never returned by any operation. |

#### `parloa secrets delete`

Deletes a secret. The delete does not check references: a skill or hook that still references the secret fails at its next call that needs the value. Remove the references first. An unknown id returns 404. A secret that holds the value of a SECRET environment variable is managed through that variable: it is not listed, and a request for it by id returns 404.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/secrets/{secret_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--secret-id` | `string` | Yes | Identifier of the secret. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |

#### `parloa secrets get`

Returns the id and name of one secret. An unknown id returns 404. The value is write-only: no operation returns it. A secret that holds the value of a SECRET environment variable is managed through that variable: it is not listed, and a request for it by id returns 404.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/secrets/{secret_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--secret-id` | `string` | Yes | Identifier of the secret. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa secrets list`

Returns one cursor-paginated page of the secrets of the caller's tenant, including secrets created in Studio, so a skill or hook can reference any of them by id. Walk the collection with pagination.next_cursor until has_more is false. Cursors expire after one hour and retain their original page size. If a cursor is refused, restart without a cursor. No field is sortable or filterable. A query parameter this operation does not declare, such as offset, limit, sort or filter[...], is ignored rather than refused. Secrets are ordered by id, ascending. Text is compared by character code, not by locale. This order is unique, so two page requests over an unchanged collection neither skip nor repeat an item. A cursor holds a position in this order: an item created or deleted between two page requests moves every later item by one position. The value is write-only: no operation returns it. A secret that holds the value of a SECRET environment variable is managed through that variable: it is not listed, and a request for it by id returns 404.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/secrets`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--cursor` | `string` | No | Token from a previous response's pagination.next_cursor. Omit it for the first page. Do not parse or construct one. Cursors expire after one hour and retain their original page size. A cursor can also stop being valid earlier. If a cursor is refused, restart without a cursor. |
| `--page-size` | `integer` | No | Items to return per page. Defaults to 20 and is clamped into 1-100 rather than rejected, so a larger value returns 100 items. A value that is not an integer is rejected with 400. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa secrets replace`

Replaces the name and the value of a secret. This is a full replace: send both. The id does not change, so every skill and hook that references the secret uses the new value with no redeploy. An unknown id returns 404. A name that a secret created through this API already uses returns 409. A name that starts with env-secret:, or contains :env-secret:, is reserved for the secrets of SECRET environment variables and returns 422. The value is write-only: no operation returns it. A secret that holds the value of a SECRET environment variable is managed through that variable: it is not listed, and a request for it by id returns 404.

**Permission sets:** Agent builder (recommended), Test runner.

`PUT /v1/secrets/{secret_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--secret-id` | `string` | Yes | Identifier of the secret. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A write records it in the audit log as `metadata.correlation_id`. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. |
| `--if-match` | `string` | No | This operation does not evaluate an entity tag yet. A request whose If-Match names one or more entity tags, a weak one included, is refused with 412 and nothing is written. If-Match: * is served as a request without the header. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--name` | `string` | Yes | Display name. A skill or hook references the secret by id, not by name. On an update, a value equal to the one the resource holds now is accepted unchanged, even when it does not meet the limits of this field. String fields are returned as stored. Apply output encoding for your rendering context before you display them. |
| `--value` | `string` | Yes | Plaintext value. It is encrypted at rest and never returned by any operation. |

---

### `parloa simulations`

#### `parloa simulations batch-delete`

Soft-delete up to 100 simulation definitions. Answers `202` with a definition delete batch, which has its own address under `definition-delete-batches`; the definitions are then deleted in the background, one after another in request order. Follow `Location` to the batch, which reports one result per item once it has `SUCCEEDED`. Each item's status is what the single delete would have answered for it when the item ran: `204` when deleted, `404` alike for an unknown id, an already-deleted definition and another tenant's, so a repeated id is `204` the first time and `404` after. A definition another tenant owns is never deleted. One `Idempotency-Key` covers the whole batch: a retry under it replays the first `202` and `Location` instead of deleting again.

**Permission set:** Test runner.

`POST /v1/simulations/definitions:batch-delete`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--idempotency-key` | `string` | No | A unique key for this write. Send the same key on every retry. For at least 24 hours after an answer below 400, a repeat of the same request replays that answer, and a different request answers 409. After a 5xx, the first request can already have made its change. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--items` | `object[]` | Yes | The simulation definitions to delete, at most 100, deleted one after another in this order. Per-item results are reported by index, as a string, in request order. |

#### `parloa simulations cancel-run`

Cancel an ongoing simulation run and every task of it that has not yet started, completed or failed. Answers the run as it stands afterwards, so no follow-up read is needed. A run that has already reached a terminal state answers `409`. That includes a retry of a cancel that answered `200`, unless the retry carries the same `Idempotency-Key`, which replays that answer instead. Only a success is stored: after a `5xx` the cancel may already have happened, so read the run. Cancel is a `POST` on the run's own address rather than a new resource, because the run itself is the long-running operation: canceling changes its state and creates nothing a client could read or list. Send the `ETag` from a read of the run in `If-Match` to refuse the cancel with 412 if the run changed since; `If-Match: *` on a run that does not exist answers 404.

**Permission set:** Test runner.

`POST /v1/simulations/runs/{simulation_run_id}:cancel`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--simulation-run-id` | `string (uuid)` | Yes | ID of the simulation run to cancel. |
| `--idempotency-key` | `string` | No | A unique key for this write. Send the same key on every retry. For at least 24 hours after an answer below 400, a repeat of the same request replays that answer, and a different request answers 409. After a 5xx, the first request can already have made its change. |
| `--if-match` | `string` | No | The ETag you read. If the resource changed since, the answer is 412 and nothing is written. The check runs just before the write, so this detects a conflict; a write that lands in between can still be overwritten. Without it, the last write wins. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa simulations create`

Create a new simulation definition.

**Permission set:** Test runner.

`POST /v1/simulations/definitions`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--idempotency-key` | `string` | No | A unique key for this create. Send the same key on every retry, and a new key for every new create. For at least 24 hours after an answer below 400, a repeat of the same request replays that answer, and a different request answers 409. After a 5xx, and also after those 24 hours, a repeat of the same request returns what the first request created, if it still exists, instead of creating it again. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--agent-blueprint-id` | `string (uuid)` | Yes | ID of the agent blueprint this simulation targets. |
| `--call-metadata-mappings` | `object` | No | Maps a simulation variable column (from `simulation_variables.simulation_variables_names`) to a call metadata name. Each target reaches the agent's Conversation Start Hook as `conversation.metadata.<target>`. Its casing is kept (a live call's SIP headers arrive lowercased). A `-` in the name may become `_`. Use a lowercase snake_case name such as `x_case_reference`, which reaches the hook unchanged. Names must be well-formed header tokens. Names that start with `x_cpl_` or `x-cpl-` are reserved, and `__proto__`, `constructor` and `prototype` are refused, also when written with `-` instead of `_`. `system_variable_mappings` and `call_metadata_mappings` hold at most 50 entries together. |
| `--description` | `string` | No | Description of the simulation definition. |
| `--instructions` | `string` | Yes | Prompt instructions for the simulation. |
| `--name` | `string` | Yes | Name of the simulation definition. `<`, `>`, `"`, the backtick and ASCII control characters are refused, and so is a name of whitespace alone. |
| `--simulation-variables` | `object` | No | Variables used to parameterize the simulation. |
| `--simulation-variables.simulation-variables-names` | `string[]` | No | Column header names for simulation variables. |
| `--simulation-variables.simulation-variables-values` | `string[][]` | No | Row values for simulation variables. |
| `--system-variable-mappings` | `object` | No | Maps a simulation variable column (from `simulation_variables.simulation_variables_names`) to a system variable. The only accepted target is `request.requester_id`. Each column must exist in `simulation_variables.simulation_variables_names`. |
| `--temperature` | `number` | No | Sampling temperature of the simulated caller. Left out or null, the definition stores none. Unless Parloa sets a temperature for the tenant or agent, which takes precedence, its runs then send no temperature to the model, so the model's own default is used. Set it to keep runs comparable over time. |

#### `parloa simulations create-run`

Starts a simulation run. The run starts asynchronously, so the response is `202`. Follow the `Location` header and read the run until it reaches a terminal status.

**Permission set:** Test runner.

`POST /v1/simulations/runs`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--idempotency-key` | `string` | No | A unique key for this create. Send the same key on every retry, and a new key for every new create. For at least 24 hours after an answer below 400, a repeat of the same request replays that answer, and a different request answers 409. After a 5xx, and also after those 24 hours, a repeat of the same request returns what the first request created, if it still exists, instead of creating it again. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--agent-blueprint-id` | `string (uuid)` | Yes | Identifier of the agent blueprint that the simulated customer will interact with. |
| `--agent-blueprint-version-id` | `string (uuid)` | Yes | Specific version of the agent blueprint under test. |
| `--environments` | `string[]` | Yes | The environments to run in, each `{"type": "NAMED", "id": …}` or `{"type": "DEFAULT"}` for the agent blueprint's own configuration. Each entry is run, in the order given. |
| `--name` | `string` | Yes | Name of the simulation run. `<`, `>`, `"`, the backtick and ASCII control characters are refused, and so is a name of whitespace alone. |
| `--number-of-repetitions` | `integer` | Yes | How many times each simulation task should be repeated. |
| `--number-of-simulation-variables-rows` | `integer` | Yes | Number of variable rows from the simulation definition to include in this run. |
| `--simulation-id` | `string (uuid)` | Yes | Identifier of the simulation definition to simulate. |
| `--simulation-version-id` | `string (uuid)` | Yes | Specific version of the simulation definition to simulate. |
| `--started-at` | `string` | No | Optional. A start time you want recorded for the run. Must not be in the future. The run's `started_at` changes to the time it starts executing. |

#### `parloa simulations create-run-batch`

Start one simulation run per item, all sharing one agent version, environment selection and repetition count. Creates a run batch, which has its own address under `run-batches`. Each item runs the latest version of its definition with all of its variable rows. Answers `202` once the batch-wide checks pass; the runs are then created in the background. A batch whose runs together need more conversations than one request may start, or than the tenant's simulation quota has left, fails with `REQUEST_ERROR` and starts none of them. Follow `Location` to the run batch, which reports one result per item once it has `SUCCEEDED`. A batch holds at most 100 items. One `Idempotency-Key` covers the whole batch: a retry under it replays the first `202` and `Location` instead of starting the runs again.

**Permission set:** Test runner.

`POST /v1/simulations/runs:batch`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--idempotency-key` | `string` | No | A unique key for this batch. Send the same key on every retry. For at least 24 hours after an answer below 400, a repeat of the same request replays that answer without starting the runs again, and a different request answers 409. So after a timeout or a dropped connection, resend with the same key: once the first request has finished, the resend returns its `202` if the batch was accepted, and starts the batch once if it was not; while it still runs, the resend answers 409 with `Retry-After`. Only a success is stored: after a `5xx` the resend runs the request again. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--items` | `object[]` | Yes | The runs to start, at most 100. Per-item results are reported by index, as a string, in request order. |
| `--run-configuration` | `object` | No | Configuration every run in the batch shares. |
| `--run-configuration.agent-blueprint-id` | `string (uuid)` | Yes | Identifier of the agent blueprint that the simulated customer will interact with. |
| `--run-configuration.agent-blueprint-version-id` | `string (uuid)` | Yes | Specific version of the agent blueprint under test. |
| `--run-configuration.environments` | `string[]` | Yes | The environments to run in, each `{"type": "NAMED", "id": …}` or `{"type": "DEFAULT"}` for the agent blueprint's own configuration. Each entry is run, in the order given. |
| `--run-configuration.number-of-repetitions` | `integer` | Yes | How many times each simulation task should be repeated. |

#### `parloa simulations delete`

Soft-delete a simulation definition. An already-deleted definition, an unknown id, and an id in another tenant all answer 404. An `Idempotency-Key` header is accepted; replay is not performed. Send the `ETag` from a read in `If-Match` to refuse the write with 412 if the definition changed since; `If-Match: *` on a definition that does not exist answers 404.

**Permission set:** Test runner.

`DELETE /v1/simulations/definitions/{simulation_definition_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--simulation-definition-id` | `string (uuid)` | Yes | ID of the simulation definition to delete. |
| `--idempotency-key` | `string` | No |  |
| `--if-match` | `string` | No | The ETag you read. If the resource changed since, the answer is 412 and nothing is written. The check runs just before the write, so this detects a conflict; a write that lands in between can still be overwritten. Without it, the last write wins. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa simulations duplicate`

Copies a simulation definition into a new one. The copy takes the source's latest instructions, temperature, variables and mappings, starts its own version history, and belongs to no group (assign groups in AMP Studio). Every body field is optional: `name` defaults to `Copy of ` followed by the source's name, and `description` to the source's. A retry with the same `Idempotency-Key` replays the first successful response. Send the `ETag` from a read of the source definition in `If-Match` to refuse the copy with 412 if the definition changed since; `If-Match: *` on a definition that does not exist answers 404.

**Permission set:** Test runner.

`POST /v1/simulations/definitions/{simulation_definition_id}:duplicate`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--simulation-definition-id` | `string (uuid)` | Yes | ID of the simulation definition to copy. |
| `--idempotency-key` | `string` | No | A unique key for this create. Send the same key on every retry, and a new key for every new create. For at least 24 hours after an answer below 400, a repeat of the same request replays that answer, and a different request answers 409. After a 5xx, and also after those 24 hours, a repeat of the same request returns what the first request created, if it still exists, instead of creating it again. |
| `--if-match` | `string` | No | The ETag you read. If the resource changed since, the answer is 412 and nothing is written. The check runs just before the write, so this detects a conflict; a write that lands in between can still be overwritten. Without it, the last write wins. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |

#### `parloa simulations get`

Get one simulation definition by its ID, with full instructions and variables. The latest version is returned unless `version_id` names another, from the definition's versions list.

**Permission set:** Test runner.

`GET /v1/simulations/definitions/{simulation_definition_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--simulation-definition-id` | `string (uuid)` | Yes | ID of the simulation definition to return. |
| `--version-id` | `string` | No | ID of the version to return, as the definition's versions list gives it. Omit it for the latest version. The agent blueprint, instructions, temperature, variables and mappings are that version's; the name, description, groups, `updated_at` and `updated_by` are always the definition's current ones. |
| `--if-none-match` | `string` | No | The ETag of a representation you hold. When it is still current, the answer is 304 with no body. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa simulations get-delete-batch`

Get the batch a batch delete answered with. While it is `PENDING` or `RUNNING` the response carries `Retry-After`, the seconds to wait before polling again. Once `SUCCEEDED`, `result.items` holds one result per request item, whatever each item's outcome. `FAILED` means the batch itself could not finish, and `error` says why; `result.items` still holds the items recorded before it stopped. The permission that submits a batch delete is enough to poll it.

**Permission set:** Test runner.

`GET /v1/simulations/definition-delete-batches/{definition_delete_batch_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--definition-delete-batch-id` | `string (uuid)` | Yes | ID of the definition delete batch to return. |
| `--if-none-match` | `string` | No | The ETag of a representation you hold. When it is still current, the answer is 304 with no body. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa simulations get-quota`

How much of the caller's simulation quota is left in this region: the one-time grant, this UTC month's allowance once the grant is used up, and `remaining`, both added together. A tenant without a quota gets `applies: false` and no other member.

**Permission set:** Test runner.

`GET /v1/simulations/quota`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--if-none-match` | `string` | No | The ETag of a representation you hold. When it is still current, the answer is 304 with no body. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa simulations get-run`

Get one simulation run by its ID. While the run is non-terminal the response carries `Retry-After`, withdrawn once the run is terminal.

**Permission set:** Test runner.

`GET /v1/simulations/runs/{simulation_run_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--simulation-run-id` | `string (uuid)` | Yes | ID of the simulation run to return. |
| `--if-none-match` | `string` | No | The ETag of a representation you hold. When it is still current, the answer is 304 with no body. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa simulations get-run-batch`

Get the batch a bulk start answered with. While it is `PENDING` or `RUNNING` the response carries `Retry-After`, the seconds to wait before polling again. Once `SUCCEEDED`, `result.items` holds one result per request item, whatever each item's outcome. `FAILED` means the batch itself could not finish, and `error` says why; `result.items` still holds the items recorded before it stopped, including the runs they created. A batch stays readable for at least 24 hours after it reaches `SUCCEEDED` or `FAILED`.

**Permission set:** Test runner.

`GET /v1/simulations/run-batches/{run_batch_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--run-batch-id` | `string (uuid)` | Yes | ID of the run batch to return. |
| `--if-none-match` | `string` | No | The ETag of a representation you hold. When it is still current, the answer is 304 with no body. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa simulations list`

List the caller's tenant-visible simulation definitions, optionally narrowed to one agent blueprint with `filter[agent_blueprint_id]` and paginated with `page_size` and `cursor`. `filter[agent_blueprint_id]` takes one agent blueprint and answers 404 for an agent blueprint the caller's tenant cannot see. `search` matches the name or the description, case-insensitive, takes at most 64 UTF-16 code units, and ignores a blank term. `filter[group_id]` selects definitions in any of the named groups; its comma-separated values are OR-ed. Rows are ordered by `-updated_at` unless `sort` says otherwise, and `sort` takes one key. `fields` trims each item to the properties named, ignores a name this resource does not publish, and always returns `id`. Paging stops after about 10,000 rows. Narrow the filters to reach the rest.

**Permission set:** Test runner.

`GET /v1/simulations/definitions`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--sort` | `string` | No | One sort key. Prefix it with `-` for descending. Sortable: name, updated_at. Default: -updated_at. |
| `--fields` | `string` | No | Comma-separated properties to return. An unknown name is ignored, and the identifier is always returned. Selectable: agent_blueprint_id, call_metadata_mappings, created_at, created_by, description, groups, id, instructions, name, simulation_variables, system_variable_mappings, temperature, updated_at, updated_by, version_id, version_label. |
| `--search` | `string` | No | Matches a row when name or description contains the term, case-insensitive. At most 64 UTF-16 code units. The list ignores a blank term. |
| `--filter-agent-blueprint-id` | `string` | No | Narrows the list to one agent blueprint's definitions; a definition names its agent blueprint in `agent_blueprint_id`. It takes one value; more than one, comma-separated or repeated, answers 400. |
| `--filter-group-id` | `string` | No | Matches the value. Comma-separated values are OR-ed, at most 100. |
| `--page-size` | `integer` | No | Rows per page. Defaults to 20. A value above 100 is clamped to 100 and one below 1 is clamped up, never rejected. The size actually applied comes back as `pagination.page_size`. |
| `--cursor` | `string` | No | Opaque token from a previous response's `pagination.next_cursor`. Omit it, or send it empty, for the first page. Do not build or parse one: a token is valid only for the tenant, sort, filters and search it was issued for. |
| `--if-none-match` | `string` | No | The ETag of a representation you hold. When it is still current, the answer is 304 with no body. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa simulations list-run-tasks`

List the tasks belonging to a simulation run, paginated with `page_size` and `cursor`. A `cursor` is also valid only for the run it was issued for. `filter[status]` takes the values of `status`, for example `SUCCEEDED` or `CANCELLED`, and OR-s its comma-separated values. Rows are ordered by `id` unless `sort` says otherwise; `sort` takes several keys, applied left to right, each with its own direction, and a field may be sorted on once. An order that does not name `id` is broken by it, so a page can neither repeat nor skip a task: in the sorted key's own direction for a single key, ascending for more than one. Naming `id` yourself keeps the direction you asked for. A task that has not started sorts before one that has under `sort=started_at`, and after it under `sort=-started_at`. `fields` trims each item to the properties named, ignores a name this resource does not publish, and always returns `id`. Paging stops after about 10,000 rows. Narrow the filters to reach the rest.

**Permission set:** Test runner.

`GET /v1/simulations/runs/{simulation_run_id}/tasks`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--simulation-run-id` | `string (uuid)` | Yes | ID of the simulation run whose tasks to list. |
| `--sort` | `string` | No | Comma-separated sort keys, applied left to right. Prefix a key with `-` for descending. Sortable: id, started_at, status. Default: id. |
| `--fields` | `string` | No | Comma-separated properties to return. An unknown name is ignored, and the identifier is always returned. Selectable: available_simulation_variables, conversation_id, delivered_turn_count, deployment_id, env_vars_used, environment, first_interaction, id, sim_var_row_number_assigned, sim_vars_used, simulation_run_id, started_at, status, status_reason, status_reason_detail. |
| `--filter-status` | `string` | No | Matches the value. Comma-separated values are OR-ed, at most 100. Accepts `CREATED`, `PREPARING`, `QUEUED`, `RUNNING`, `SUCCEEDED`, `FAILED` or `CANCELLED`. |
| `--page-size` | `integer` | No | Rows per page. Defaults to 20. A value above 100 is clamped to 100 and one below 1 is clamped up, never rejected. The size actually applied comes back as `pagination.page_size`. |
| `--cursor` | `string` | No | Opaque token from a previous response's `pagination.next_cursor`. Omit it, or send it empty, for the first page. Do not build or parse one: a token is valid only for the tenant, sort, filters and search it was issued for. |
| `--if-none-match` | `string` | No | The ETag of a representation you hold. When it is still current, the answer is 304 with no body. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa simulations list-runs`

List the caller tenant's simulation runs, optionally narrowed to one agent blueprint with `filter[agent_blueprint_id]` and paginated with `page_size` and `cursor`. `filter[agent_blueprint_id]` takes one agent blueprint and answers 404 for an agent blueprint the caller's tenant cannot see. `filter[status]` takes the values of `status`, for example `SUCCEEDED` or `CANCELLED`. Every other equality filter except `filter[agent_blueprint_id]` OR-s its comma-separated values. `filter[environments.type]=DEFAULT` selects the runs that used the agent blueprint's own configuration, and with `filter[environments.id]` a run must match both. `filter[simulation_version_id]` needs `filter[simulation_id]` beside it, because a version is only meaningful under its definition. Without `filter[agent_blueprint_id]`, only `filter[status]` and sorts on `created_at` or `started_at` are supported; definition, version, environment and created-by filters, `search`, and `name` and `created_by` sorts return 400. `search` matches the run name, case-insensitive, takes at most 255 UTF-16 code units, and ignores a blank term. `filter[created_by][contains]` is a case-insensitive substring match of at most 255 characters. The two are AND-ed, as separate controls are throughout the grammar. Rows are ordered by `-created_at` unless `sort` says otherwise; `sort` takes several keys, applied left to right, each with its own direction, and a field may be sorted on once. Every order is broken by `id` ascending, so a page can neither repeat nor skip a run, and a run missing the value a key names sorts last in either direction. `fields` trims each item to the properties named, ignores a name this resource does not publish, and always returns `id`. Paging stops after about 10,000 rows. Narrow the filters to reach the rest.

**Permission set:** Test runner.

`GET /v1/simulations/runs`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--sort` | `string` | No | Comma-separated sort keys, applied left to right. Prefix a key with `-` for descending. Sortable: created_at, started_at, name, created_by. Default: -created_at. |
| `--fields` | `string` | No | Comma-separated properties to return. An unknown name is ignored, and the identifier is always returned. Selectable: agent_blueprint_id, agent_blueprint_version_id, agent_blueprint_version_label, canceled_at, canceled_by, completed_conversation_count, conversations_expired, created_at, created_by, ended_at, environments, error, failed_conversation_count, failure_report, id, is_definition_deleted, name, number_of_conversations, number_of_repetitions, region, simulation_id, simulation_name, simulation_version_id, simulation_version_label, started_at, status, temperature. |
| `--search` | `string` | No | Matches a row when name contains the term, case-insensitive. At most 255 UTF-16 code units. The list ignores a blank term. |
| `--filter-agent-blueprint-id` | `string` | No | Narrows the list to one agent blueprint's runs; a run names its agent blueprint in `agent_blueprint_id`. It takes one value; more than one, comma-separated or repeated, answers 400. |
| `--filter-status` | `string` | No | Matches the value. Comma-separated values are OR-ed, at most 100. Accepts `CREATED`, `PREPARING`, `QUEUED`, `RUNNING`, `SUCCEEDED`, `FAILED`, `PARTIALLY_FAILED` or `CANCELLED`. |
| `--filter-simulation-id` | `string` | No | Matches the value. Comma-separated values are OR-ed, at most 100. |
| `--filter-simulation-version-id` | `string` | No | Matches the value. Comma-separated values are OR-ed, at most 100. |
| `--filter-environments-type` | `string` | No | Matches runs that used an environment of this type: `DEFAULT`, the agent blueprint's own configuration with no environment, or `NAMED`. `DEFAULT` also matches runs started without an environment. Comma-separated values are OR-ed. With `filter[environments.id]`, a run must match both, each by one of its environments. |
| `--filter-environments-id` | `string` | No | Matches runs that used one of these named environments, by id. Comma-separated values are OR-ed, at most 100. With `filter[environments.type]`, a run must match both, each by one of its environments. |
| `--filter-created-by-contains` | `string` | No | Case-insensitive substring match. A comma is part of the text. |
| `--page-size` | `integer` | No | Rows per page. Defaults to 20. A value above 100 is clamped to 100 and one below 1 is clamped up, never rejected. The size actually applied comes back as `pagination.page_size`. |
| `--cursor` | `string` | No | Opaque token from a previous response's `pagination.next_cursor`. Omit it, or send it empty, for the first page. Do not build or parse one: a token is valid only for the tenant, sort, filters and search it was issued for. |
| `--if-none-match` | `string` | No | The ETag of a representation you hold. When it is still current, the answer is 304 with no body. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa simulations list-tasks`

List the caller's tasks that ran the conversation `filter[conversation_id]` names, across every simulation run of the tenant, paginated with `page_size` and `cursor`. Each task names its run in `simulation_run_id`. A conversation no task of the tenant ran answers 200 with an empty `data`, whether the id is unknown or belongs to another tenant. `filter[conversation_id]` is required and is the only filter. Rows are ordered by `id` unless `sort` says otherwise; `sort` takes several keys, applied left to right, each with its own direction, and a field may be sorted on once. An order that does not name `id` is broken by it, so a page can neither repeat nor skip a task: in the sorted key's own direction for a single key, ascending for more than one. Naming `id` yourself keeps the direction you asked for. A task that has not started sorts before one that has under `sort=started_at`, and after it under `sort=-started_at`. `fields` trims each item to the properties named, ignores a name this resource does not publish, and always returns `id`. Paging stops after about 10,000 rows.

**Permission set:** Test runner.

`GET /v1/simulations/tasks`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--sort` | `string` | No | Comma-separated sort keys, applied left to right. Prefix a key with `-` for descending. Sortable: id, started_at, status. Default: id. |
| `--fields` | `string` | No | Comma-separated properties to return. An unknown name is ignored, and the identifier is always returned. Selectable: available_simulation_variables, conversation_id, delivered_turn_count, deployment_id, env_vars_used, environment, first_interaction, id, sim_var_row_number_assigned, sim_vars_used, simulation_run_id, started_at, status, status_reason, status_reason_detail. |
| `--filter-conversation-id` | `string` | Yes | Required. The id of the conversation a task ran, matched exactly, at most 256 characters. It takes one value; more than one, comma-separated, answers 400. |
| `--page-size` | `integer` | No | Rows per page. Defaults to 20. A value above 100 is clamped to 100 and one below 1 is clamped up, never rejected. The size actually applied comes back as `pagination.page_size`. |
| `--cursor` | `string` | No | Opaque token from a previous response's `pagination.next_cursor`. Omit it, or send it empty, for the first page. Do not build or parse one: a token is valid only for the tenant, sort, filters and search it was issued for. |
| `--if-none-match` | `string` | No | The ETag of a representation you hold. When it is still current, the answer is 304 with no body. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa simulations list-versions`

List the versions of a simulation definition, paginated with `page_size` and `cursor`. Every update creates a version; follow an entry's `links.self` to read the definition at that version. A `cursor` is valid only for the definition it was issued for. Versions are ordered by `-created_at`, newest first, unless `sort=created_at` asks for the oldest first. `fields` trims each item to the properties named, ignores a name this resource does not publish, and always returns `id`. Paging stops after about 10,000 rows.

**Permission set:** Test runner.

`GET /v1/simulations/definitions/{simulation_definition_id}/versions`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--simulation-definition-id` | `string (uuid)` | Yes | ID of the simulation definition whose versions to list. |
| `--sort` | `string` | No | One sort key. Prefix it with `-` for descending. Sortable: created_at. Default: -created_at. |
| `--fields` | `string` | No | Comma-separated properties to return. An unknown name is ignored, and the identifier is always returned. Selectable: created_at, id, links, version_label. |
| `--page-size` | `integer` | No | Rows per page. Defaults to 20. A value above 100 is clamped to 100 and one below 1 is clamped up, never rejected. The size actually applied comes back as `pagination.page_size`. |
| `--cursor` | `string` | No | Opaque token from a previous response's `pagination.next_cursor`. Omit it, or send it empty, for the first page. Do not build or parse one: a token is valid only for the tenant, sort, filters and search it was issued for. |
| `--if-none-match` | `string` | No | The ETag of a representation you hold. When it is still current, the answer is 304 with no body. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |

#### `parloa simulations lookup-latest-runs`

For each requested `(simulation_id, simulation_version_id)` pair, resolve the caller tenant's most recently ended simulation run that carries usable results — the run with the greatest `ended_at` whose status is `SUCCEEDED` or `PARTIALLY_FAILED`. `FAILED` and `CANCELLED` runs are not resolved: they carry no completed task results to act on.

A pair with no such run is **absent** from `items` rather than reported with a null run; diff the response against the pairs you sent. At most 100 pairs per request.

This operation only reads and changes nothing. It uses `POST` because the request carries a list of pairs.

An `Idempotency-Key` is accepted and ignored, because a lookup has nothing to replay: a retry runs the lookup again and answers with the runs as they are by then.

**Permission set:** Test runner.

`POST /v1/simulations/runs:lookup-latest`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--idempotency-key` | `string` | No | Accepted and ignored. This lookup writes nothing, so a retry answers afresh. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--pairs` | `object[]` | Yes | Non-empty list of at most 100 (simulation, version) pairs to resolve. |

#### `parloa simulations update`

Applies an RFC 7396 merge patch and answers with the whole definition. An omitted field is left unchanged and an explicit null clears a nullable one. A field the body does not define is ignored. The read-only fields of a definition are ignored too, whatever their value, `null` included, so a client can send back the definition it read; the answer shows the stored values. The two mapping fields and the two `simulation_variables` arrays replace the stored value rather than merging into it. Each patch that changes the definition stores a new version, so a retry under the same `Idempotency-Key` replays the first successful answer instead of storing another. A non-empty patch that the definition already holds stores no version and keeps its `ETag`, with or without `If-Match`. Send the `ETag` from a read in `If-Match` to refuse the write with 412 if the definition changed since; `If-Match: *` on a definition that does not exist answers 404.

**Permission set:** Test runner.

`PATCH /v1/simulations/definitions/{simulation_definition_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--simulation-definition-id` | `string (uuid)` | Yes | ID of the simulation definition to patch. |
| `--idempotency-key` | `string` | No | A unique key for this write. Send the same key on every retry. For at least 24 hours after an answer below 400, a repeat of the same request replays that answer, and a different request answers 409. After a 5xx, the first request can already have made its change. |
| `--if-match` | `string` | No | The ETag you read. If the resource changed since, the answer is 412 and nothing is written. The check runs just before the write, so this detects a conflict; a write that lands in between can still be overwritten. Without it, the last write wins. A retry of a change the resource already holds answers 200. |
| `--parloa-correlation-id` | `string` | No | Caller-supplied id that ties related calls together: 1 to 200 printable ASCII characters without spaces. The server echoes a valid id and ignores any other id. It does not refuse the request. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

---

### `parloa skills`

#### `parloa skills create-authentication`

Creates the agent blueprint's authentication skill on the agent blueprint draft (creating the draft from the latest published version when none exists). Never publishes. The server picks the skill `id` (UUIDv7) and `name`. On save the server sets ids and defaults: flows and execution steps get new UUIDv7 ids (ids sent for them are ignored); a flow step keeps a UUID the client sent and an id-less step gets a server UUID; a `COLLECT` step without routes and fallback gets `VALID_INPUT` → `CONTINUE` and `MAX_ATTEMPTS` → `RETURN_TO_AGENT` / `COLLECT_FAILED`; an `EXECUTE` step without `fallback_target` gets `{ type: RETURN_TO_AGENT, outcome: VERIFICATION_FAILED }`; a `CODE` step without `timeout_ms` gets 5000; `hints.prompt` gets its default; `output_parameters` are derived. A second authentication skill on the agent blueprint answers `409` (row at pointer `""`, code `CONFLICT`, `params.existing_skill_id`). The one-per-agent-blueprint place is checked before the body is judged: a taken place answers `409` before any validation fault of the body, a refused `null` included, then the body's faults answer `422`, the refused `null`s first. The checks of the request itself (media type, `Idempotency-Key`, a `version` query parameter, a body that is not a JSON object), the scopes and the agent blueprint (`404`) answer before it. A `version` query answers `400` (row with `parameter` `version`, `IMMUTABLE_VERSION`). `null` on a required or defaulted field answers `422`. Read-only and undeclared fields are ignored. When the body carries a `CONNECTOR_TOOL` execution step, read access to connectors is also needed (`403` `AUTH_ERROR` without it). A retry with the same `Idempotency-Key` replays a first answer below `400`; the key reused for another request answers `409`. A collection has no `ETag`, so `If-Match` is not declared here: `If-Match: *` creates as usual, and an `If-Match` naming entity tags, or a blank one, answers `412` `PRECONDITION_ERROR` and creates nothing. A value that is neither `*` alone nor a list of quoted entity tags (such as `v1`, or `"a", *`) answers `400` `REQUEST_ERROR` with one `FORMAT` row (`parameter` `If-Match`, `params: { format: entity-tag, location: header }`). `If-Match` is judged after the agent blueprint (`404`) and a taken one-per-agent place (`409`), and before the body, so a body with faults answers `412` too. With an `If-Match` naming entity tags, the agent blueprint and the place are checked before the route reads the body, so a JSON body that is not an object answers `409` when the place is taken. A body the server cannot read at all (not valid JSON `400`, too large `413`, an unsupported media type `415`) answers before `If-Match`.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--customer-identity` | `object` | No | v0 `identity_key`. Optional, no default. `null` on a merge patch removes the customer identity. |
| `--customer-identity.output-parameter-name` | `string` | No | Must name an output parameter the skill produces (`UNDECLARED_VARIABLE`). Not a reserved JavaScript property name, a key the authentication runtime reserves, a system variable (a platform-supplied value cannot identify a caller), a header or platform-context name in any letter case (`authorization`, `tenant_id`, `api_key`, …), or a name starting with `__` (`RESERVED`). Must not come from a collect step, a sensitive step or an unstable identifier (`FORBIDDEN_REFERENCE`). |
| `--flows` | `object[]` | No | Default `[]`. Array id rule: on `POST` sent flow ids are ignored and new ones minted; on `PUT` and `PATCH` an existing `id` keeps the flow, a missing `id` makes a new flow that takes nothing from a stored flow of the same `name` (only a stored flow that reads without `id` is continued by its `name` and gets an id), an `id` that names no flow answers `422` (row code `NOT_FOUND` at the `id`). Flow names are unique within the skill (`UNIQUE_ITEMS`). Up to 100 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |
| `--hints` | `object` | No | Hints of the authentication tool. Optional as a whole; defaults are applied per member, also for a partial object. Preview fields: a value sent for them is ignored and a stored one is kept. |
| `--hints.prompt` | `string` | No | The skill's instructions. Not empty or whitespace-only (`MIN_LENGTH`). Server default (the instruction to use the authenticate_caller tool) when absent on create or replace; a replace sets it again, a merge patch that leaves it out keeps the stored value. `null` answers `422` at `/hints/prompt` (a verdict row on `:validate`). Reads return the stored value. Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |

#### `parloa skills create-authentication-flow`

Appends the flow at the end of `flows`. A flow `id` sent in the body is ignored and a new UUIDv7 is minted, and so are the ids of its execution steps; its steps may carry client-chosen UUIDs, so routes and fallback targets between the new steps can name each other by `flow_step_id`. Read-only and undeclared fields are ignored. The skill after the change passes the validation of a `PUT` (unique flow names, unique step ids); rows for the flow point into it, a fault elsewhere into the skill. When the flow carries a `CONNECTOR_TOOL` execution step, read access to connectors is also needed (`403` `AUTH_ERROR` without it). A retry with the same `Idempotency-Key` replays a first answer below `400`; the key reused for another request answers `409`. A flow `name` or flow step `id` another stored flow already has answers `409` `CONFLICT_ERROR`, one row `CONFLICT` at `""` with `params.name` and `params.existing_authentication_flow_id` or `params.existing_flow_step_id`, after a body the route cannot read (`400`, such as one that is not a JSON object) and before any other fault of the body (`422`, a refused `null` included); a repeat inside this body is `422` `UNIQUE_ITEMS`. The list of parts has no `ETag`, so `If-Match` is not declared here: `If-Match: *` adds the part as usual, and an `If-Match` naming entity tags (the skill's current one included), or a blank one, answers `412` `PRECONDITION_ERROR` and adds nothing. A value that is neither `*` alone nor a list of quoted entity tags (such as `v1`, or `"a", *`) answers `400` `REQUEST_ERROR` with one `FORMAT` row (`parameter` `If-Match`, `params: { format: entity-tag, location: header }`). `If-Match` is judged after the skill (`404`) and before the body, so a body with faults answers `412` too. With an `If-Match` naming entity tags, the skill is checked before the route reads the body, so a JSON body that is not an object answers `404` when the skill does not exist. A body the server cannot read at all (not valid JSON `400`, too large `413`, an unsupported media type `415`) answers before `If-Match`.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills/{skill_id}/flows`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The authentication skill. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--flow-conditions` | `object` | No | v0 `execution_conditions`. Optional; replaced whole on `PATCH`; `null` clears it on `PATCH`. |
| `--flow-conditions.conditions` | `object[]` | No | `[]` means the flow always runs. |
| `--flow-conditions.type` | `string` | No |  |
| `--flow-steps` | `string[]` | Yes | At least one step (`MIN_ITEMS`), except on a flow its `flow_conditions` select only once a stored value is set (a `storage`, `context`, `variable` or unscoped reference): such a flow may have none, and selecting it is the verdict. Step ids are unique within the whole skill: a repeat inside the body is `422` `UNIQUE_ITEMS` at the later step’s `id`; on a flow `POST` or `PATCH`, an id a step of another stored flow has is `409` `CONFLICT` with `params.existing_flow_step_id`. Up to 100 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. Refused (`MIN_ITEMS`): an authentication flow without a flow step, unless a `VARIABLES` flow condition on a stored value (a `storage`, `context`, `variable` or unscoped reference) selects it only once that value is set (`NOT_EMPTY`, or any comparison but `NOT_EQUALS` against a non-empty value); such a step-less flow authenticates a caller already verified. |
| `--id` | `string (uuid)` | No | Identifies an existing flow on skill `PUT` and `PATCH` (array id rule; an unknown id answers `422` `NOT_FOUND`, one that is not a UUID `FORMAT`). Ignored on skill `POST` and flow `POST`, where a new UUIDv7 is minted. |
| `--name` | `string` | Yes | Not empty or whitespace-only (`MIN_LENGTH`). Unique within the skill, case-sensitive: a repeat inside the body is `422` `UNIQUE_ITEMS`; on a flow route, a name another stored flow has is `409` `CONFLICT` with `params.existing_authentication_flow_id`. Must not contain `<`, `>`, `"`, a backtick or an ASCII control character (`PATTERN`, `params.pattern` this field’s `pattern`); any other character, in any script, is allowed. A value the skill or hook already stores is accepted when sent back unchanged. String fields are returned as stored. Apply output encoding for your rendering context before you display them. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. Refused (`UNIQUE_ITEMS`): an authentication flow `name` another flow of the skill already has (compared exactly), at the later flow. |
| `--outcome-messages` | `object` | No | Optional by design; no default. On a flow `PATCH` it is merged message by message; `null` on the whole object clears both messages. |
| `--outcome-messages.failure` | `string` | No | Refused (`NOT_FOUND`): an `{{env.<id>}}` reference naming no environment variable definition of the tenant (`params.resource: environment_variable`); any other failure to look up the definition fails the request. |
| `--outcome-messages.success` | `string` | No | Refused (`NOT_FOUND`): an `{{env.<id>}}` reference naming no environment variable definition of the tenant (`params.resource: environment_variable`); any other failure to look up the definition fails the request. |

#### `parloa skills create-custom`

Creates a custom skill on the agent blueprint draft. Never publishes. If the agent blueprint has no draft, one is first created from the latest published version. The server picks the skill id and mints every tool id and every execution step id (UUIDv7); ids and other read-only fields sent in the body are ignored, never refused. The server sets part ids and defaults before it validates the body. A `version` query parameter answers `400` (row with `parameter` `version`, `IMMUTABLE_VERSION`). `null` on a required field or a field with a server default answers `422`. When the body has a `CONNECTOR` tool or a `CONNECTOR_TOOL` step, which the create resolves, read access to connectors is also needed (`403` `AUTH_ERROR` without it); an unknown `connector_id` is a `422` row `NOT_FOUND` (`params.resource: connector`). A retry with the same `Idempotency-Key` replays a first answer below `400` instead of creating a second skill; the key reused for another request answers `409`. A collection has no `ETag`, so `If-Match` is not declared here: `If-Match: *` creates as usual, and an `If-Match` naming entity tags, or a blank one, answers `412` `PRECONDITION_ERROR` and creates nothing. A value that is neither `*` alone nor a list of quoted entity tags (such as `v1`, or `"a", *`) answers `400` `REQUEST_ERROR` with one `FORMAT` row (`parameter` `If-Match`, `params: { format: entity-tag, location: header }`). `If-Match` is judged after the agent blueprint (`404`) and a taken one-per-agent place (`409`), and before the body, so a body with faults answers `412` too. With an `If-Match` naming entity tags, the agent blueprint and the place are checked before the route reads the body, so a JSON body that is not an object answers `409` when the place is taken. A body the server cannot read at all (not valid JSON `400`, too large `413`, an unsupported media type `415`) answers before `If-Match`.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/custom-skills`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--icon-name` | `string` | No | Up to 64 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. |
| `--instructions` | `string` | No | Optional, no server default. Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. |
| `--name` | `string` | Yes | Shown in Studio and advertised to the model. Not blank. Must not contain `<`, `>`, `"`, a backtick or an ASCII control character (`PATTERN`, `params.pattern` this field’s `pattern`); any other character, in any script, is allowed. A value the skill or hook already stores is accepted when sent back unchanged. String fields are returned as stored. Apply output encoding for your rendering context before you display them. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |
| `--tools` | `string[]` | No | Default `[]`. Replaced whole on `PUT` and `PATCH`, with the part id rule. `tool_name` unique within the skill (`422` row `UNIQUE_ITEMS` at `/tools/{i}/tool_name`). Up to 128 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |

#### `parloa skills create-custom-tool`

Appends the tool at the end of `tools`. A sent tool `id` and sent step ids are ignored; the server mints new ones. Read-only fields are ignored. `tool_name` must stay unique within the skill: a name another tool already has answers `409` `CONFLICT_ERROR`, row `CONFLICT` at `""` with `params.name` and `params.existing_tool_id`. A `CONNECTOR` tool or a `CONNECTOR_TOOL` step is resolved (needs read access to connectors, `403` `AUTH_ERROR` without it). The skill after the change passes the validation of a `PUT`; rows point into the tool. A retry with the same `Idempotency-Key` replays a first answer below `400`; the key reused for another request answers `409`. The list of parts has no `ETag`, so `If-Match` is not declared here: `If-Match: *` adds the part as usual, and an `If-Match` naming entity tags (the skill's current one included), or a blank one, answers `412` `PRECONDITION_ERROR` and adds nothing. A value that is neither `*` alone nor a list of quoted entity tags (such as `v1`, or `"a", *`) answers `400` `REQUEST_ERROR` with one `FORMAT` row (`parameter` `If-Match`, `params: { format: entity-tag, location: header }`). `If-Match` is judged after the skill (`404`) and before the body, so a body with faults answers `412` too. With an `If-Match` naming entity tags, the skill is checked before the route reads the body, so a JSON body that is not an object answers `404` when the skill does not exist. A body the server cannot read at all (not valid JSON `400`, too large `413`, an unsupported media type `415`) answers before `If-Match`.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/custom-skills/{skill_id}/tools`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The custom skill. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | Yes | Request body as JSON (or `-` to read from stdin) |

#### `parloa skills create-hangup`

Creates the agent blueprint's hangup skill in the agent blueprint draft. Never publishes. If the agent blueprint has no draft, one is first created from the latest published version. An agent blueprint has at most one: a second create answers `409` `CONFLICT_ERROR`, row `{ pointer: "", code: "CONFLICT", params: { name: "HANGUP", existing_skill_id } }`, nothing stored. The one-per-agent-blueprint place is checked before the body is judged: a taken place answers `409` before any validation fault of the body, a refused `null` included, then the body's faults answer `422`, the refused `null`s first. The checks of the request itself (media type, `Idempotency-Key`, a `version` query parameter, a body that is not a JSON object), the scopes and the agent blueprint (`404`) answer before it. The server mints the skill id, which is opaque. The server sets `name` (`Call Hangup`); derives `input_parameters`; stores the `hints.prompt` default when absent; gives every step a new UUIDv7 `id` (sent step ids are ignored); stores `CODE` `timeout_ms` 5,000 when absent. Read-only and undeclared fields are ignored. `null` on `hints.prompt`, a chain or a `CODE` step's `timeout_ms` answers `422`. A `version` query answers `400` (row with `parameter` `version`, `IMMUTABLE_VERSION`). When a chain holds a `CONNECTOR_TOOL` step, which the create resolves, read access to connectors is also needed (`403` `AUTH_ERROR` without it). A retry with the same `Idempotency-Key` replays a first answer below `400` (the `201`, not a `409`); the key reused for another request answers `409`. A collection has no `ETag`, so `If-Match` is not declared here: `If-Match: *` creates as usual, and an `If-Match` naming entity tags, or a blank one, answers `412` `PRECONDITION_ERROR` and creates nothing. A value that is neither `*` alone nor a list of quoted entity tags (such as `v1`, or `"a", *`) answers `400` `REQUEST_ERROR` with one `FORMAT` row (`parameter` `If-Match`, `params: { format: entity-tag, location: header }`). `If-Match` is judged after the agent blueprint (`404`) and a taken one-per-agent place (`409`), and before the body, so a body with faults answers `412` too. With an `If-Match` naming entity tags, the agent blueprint and the place are checked before the route reads the body, so a JSON body that is not an object answers `409` when the place is taken. A body the server cannot read at all (not valid JSON `400`, too large `413`, an unsupported media type `415`) answers before `If-Match`.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/hangup-skills`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--hints` | `object` | No | Writable hints of a hangup skill; both members optional. On a merge patch `hints` merges recursively. |
| `--hints.hangup-message` | `string` | No | The goodbye the caller hears. Optional, no default. While no value is stored, a fallback goodbye plays: `Goodbye.` on skills created through v1. A replace that omits it clears it; `null` counts as absent on `POST` and `PUT` and clears it on `PATCH`. Up to 2,048 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. |
| `--hints.prompt` | `string` | No | The instructions for when the agent ends the call, served as the `hang_up` MCP prompt. Optional; when absent on create or replace (also per field when a partial `hints` object is sent) the server stores the default; a merge patch that omits it keeps the stored value. Not blank or whitespace only (`422`). `null` answers `422`. Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |
| `--post-execution-steps` | `string[]` | No | Runs after the goodbye and before the call termination request, in stored order. Steps are added, removed and reordered here, where the position is explicit. Default `[]`; `null` answers `422`. Accepts `HTTP_REQUEST`, `CODE`, `EVENT` and `CONNECTOR_TOOL` (marketplace connectors; a stored MCP Call sent back with its `connector_id`, `tool_name` and `input_mappings` unchanged is kept, while a new step on an MCP connector, or one whose `connector_id`, `tool_name` or `input_mappings` change, answers `422` `NOT_ENABLED`, with no `params`, at `…/connector_id` where MCP Calls are not enabled for the tenant). Step id rule: a `POST` ignores sent step ids; on `PUT` and `PATCH` an existing id keeps it (also when the step moves to the other chain), no id means new, an unknown id is `422` row code `NOT_FOUND`. `{ id, type: UNSUPPORTED }` keeps a stored unsupported step unchanged at that position; leaving it out removes it; it cannot be created. Step `name` unique within the chain (`422`, `UNIQUE_ITEMS` at the later step's `/name`). REST `request.url` is https only (`FORMAT`, `params.schemes: ["https"]`); credentials as literals in headers, query parameters or `FIXED`/`ENV` variables, or as key text beside a placeholder, are refused (`SECRET_VALUE_LEAK`); credentials go through `SECRET` input variables. Up to 50 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |
| `--pre-execution-steps` | `string[]` | No | Runs before the goodbye, in stored order. Steps are added, removed and reordered here, where the position is explicit. Default `[]`; `null` answers `422`. Accepts `HTTP_REQUEST`, `CODE`, `EVENT` and `CONNECTOR_TOOL` (marketplace connectors; a stored MCP Call sent back with its `connector_id`, `tool_name` and `input_mappings` unchanged is kept, while a new step on an MCP connector, or one whose `connector_id`, `tool_name` or `input_mappings` change, answers `422` `NOT_ENABLED`, with no `params`, at `…/connector_id` where MCP Calls are not enabled for the tenant). Step id rule: a `POST` ignores sent step ids; on `PUT` and `PATCH` an existing id keeps it (also when the step moves to the other chain), no id means new, an unknown id is `422` row code `NOT_FOUND`. `{ id, type: UNSUPPORTED }` keeps a stored unsupported step unchanged at that position; leaving it out removes it; it cannot be created. Step `name` unique within the chain (`422`, `UNIQUE_ITEMS` at the later step's `/name`). REST `request.url` is https only (`FORMAT`, `params.schemes: ["https"]`); credentials as literals in headers, query parameters or `FIXED`/`ENV` variables, or as key text beside a placeholder, are refused (`SECRET_VALUE_LEAK`); credentials go through `SECRET` input variables. Up to 50 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |

#### `parloa skills create-knowledge`

Creates a knowledge skill on the agent blueprint draft (never published; the draft is created from the latest published version if needed). Seeds server defaults before validation: `instructions` and `description` (when absent), `embedding_model` `text-embedding-3-large`, `similarity_threshold` 0.5, `source_chunk_amount` 4, `hints.intermediate_message`, and a `tool_name` derived from `name`. Read-only and undeclared fields are ignored. `null` on a required or defaulted field answers `422`. Every collection id must name a knowledge collection of the tenant (row `NOT_FOUND`, `params.resource: knowledge_collection`) and every attribute id a knowledge attribute of the tenant (row `NOT_FOUND`, `params.resource: knowledge_attribute`); when the knowledge lookup cannot answer, the write fails with `502` or `504`. Names are not unique, so two creates without a key make two skills; a retry with the same `Idempotency-Key` replays a first answer below `400` instead, and the key reused for another request answers `409`. A collection has no `ETag`, so `If-Match` is not declared here: `If-Match: *` creates as usual, and an `If-Match` naming entity tags, or a blank one, answers `412` `PRECONDITION_ERROR` and creates nothing. A value that is neither `*` alone nor a list of quoted entity tags (such as `v1`, or `"a", *`) answers `400` `REQUEST_ERROR` with one `FORMAT` row (`parameter` `If-Match`, `params: { format: entity-tag, location: header }`). `If-Match` is judged after the agent blueprint (`404`) and a taken one-per-agent place (`409`), and before the body, so a body with faults answers `412` too. With an `If-Match` naming entity tags, the agent blueprint and the place are checked before the route reads the body, so a JSON body that is not an object answers `409` when the place is taken. A body the server cannot read at all (not valid JSON `400`, too large `413`, an unsupported media type `415`) answers before `If-Match`.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/knowledge-skills`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--attribute-filters` | `string[]` | No | Attribute filters applied to the search. Replaced whole on replace and merge patch; entries carry no ids. `null` counts as absent. Up to 50 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. Refused (`MIN_ITEMS`): a knowledge skill with no search source — an empty or absent `collection_ids` and an empty or absent `attribute_filters` both — whose search silently retrieves nothing, also when its stored copy already had none: one row at `collection_ids`, `params.limit` 1. |
| `--collection-ids` | `string[]` | No | Knowledge collections to search. At most 500, no repeats (row `UNIQUE_ITEMS` at the repeat). Replaced whole on replace and merge patch. A skill with neither a collection nor an attribute filter retrieves nothing at runtime: the knowledge search answers it with no results and no error. Such a skill is almost never intended, so a write refuses it and `:validate` reports it, also when the stored skill already had no source. `null` counts as absent. Refused (`MIN_ITEMS`): a knowledge skill with no search source — an empty or absent `collection_ids` and an empty or absent `attribute_filters` both — whose search silently retrieves nothing, also when its stored copy already had none: one row at `collection_ids`, `params.limit` 1. Refused (`NOT_FOUND`): a `collection_ids` entry naming no knowledge collection of the tenant (`params.resource: knowledge_collection`); an outage of the knowledge lookup fails the request. |
| `--description` | `string` | No | The agent-facing text of the knowledge search tool; the model reads it to decide when to search (the runtime appends the discovery-tool sentence when attribute filters need it). 1 to 1024 characters, not blank. Optional; a create or replace without it stores the default sentence. `null` answers `422`. |
| `--embedding-model` | `string` | No | Embedding model id. Documented values: `text-embedding-ada-002`, `text-embedding-3-large`; validated against them (refused with row code `ENUM` and `allowed_values`), but not an OpenAPI enum: the external spelling is kept and the list may grow, so a client must accept values it does not know. Absent on create and replace stores `text-embedding-3-large`. A replace without it switches a skill stored with `text-embedding-ada-002`. Retrieval uses the stored model only where `text-embedding-3-large` is enabled for the tenant; elsewhere it uses `text-embedding-ada-002`, whatever is stored. So where it is enabled, the switch changes retrieval: retune thresholds (`similarity_threshold` about 0.7 → about 0.5). `null` answers `422`. Up to 256 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. |
| `--hints` | `object` | No | Hints of a knowledge skill. On a merge patch `hints` merges recursively. |
| `--hints.intermediate-message` | `string` | No | Message played while the search runs. Up to 500 characters; may be empty or only whitespace, which skips the configured message, except where a rule below refuses an empty or whitespace-only one. Optional, server default "Searching knowledge base..." applied per field when absent (also when a partial `hints` object is sent); `null` answers `422`. Refused (`MIN_LENGTH`): a knowledge `hints.intermediate_message` that is missing, empty or whitespace-only while the skill’s intermediate message mode, a preview setting the tenant is enabled for, plays the message verbatim; under any other mode, or with no mode, an empty or whitespace-only message is accepted. |
| `--instructions` | `string` | No | Instructions for the model. Not whitespace only. Optional; a create or replace without it stores the default instructions. A replace without it replaces the stored instructions with the default: send them to keep them. `null` answers `422`. Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |
| `--name` | `string` | Yes | Shown in Studio and advertised to the model. 1 to 64 characters, not whitespace only. Not unique. Must not contain `<`, `>`, `"`, a backtick or an ASCII control character (`PATTERN`, `params.pattern` this field’s `pattern`); any other character, in any script, is allowed. A value the skill or hook already stores is accepted when sent back unchanged. String fields are returned as stored. Apply output encoding for your rendering context before you display them. |
| `--ranking-method` | `string` | No | Absent on create and replace stores `DEFAULT`. `SEMANTIC` needs `search_type` `HYBRID`; `SEMANTIC` with `VECTOR` (or absent) is refused, never downgraded (row at `/ranking_method`, `INCOMPATIBLE_VALUES`). `null` counts as absent. |
| `--reranker-score-threshold` | `number` | No | 0 to 4. Applies when `ranking_method` is `SEMANTIC`. `null` counts as absent. |
| `--search-type` | `string` | No | Absent on create and replace stores `VECTOR`. `null` counts as absent. |
| `--similarity-threshold` | `number` | No | 0 to 1. Absent on create and replace stores 0.5. `null` answers `422`. |
| `--source-chunk-amount` | `integer` | No | 1 to 100. Absent on create and replace stores 4. `null` answers `422`. |
| `--tool-name` | `string` | No | Optional. When omitted, derived from the skill name: `query_knowledgebase__<name>`, at most 64 characters, or 60 with an `AGENT` attribute filter so the discovery tool name fits (also on replace). `null` answers `422`. With an `AGENT` attribute filter, the derived discovery tool name (`search_attribute_values…`) must also fit 64 characters (row `MAX_LENGTH`). Uniqueness across the agent blueprint is checked only at publish, not by any v1 route. Refused (`MAX_LENGTH`): a knowledge `tool_name` whose derived `search_attribute_values…` tool name exceeds 64 characters, when an `AGENT` filter makes the runtime offer that tool. |

#### `parloa skills create-routing`

Creates the agent blueprint's routing skill on the draft. Never publishes. If the agent blueprint has no draft, one is first created from the latest published version. The server mints the skill id, which is opaque. The server sets `name`, derives `input_parameters` and mints ids (UUIDv7) for destinations and execution steps; ids sent for them are ignored. Routing configuration ids are required and taken from the body (client-chosen strings, unique within the skill); destinations in the same body reference them by `configuration_id`. Fields with a server default (`hints.prompt`, `CODE` step `timeout_ms`) get it when absent. Read-only and undeclared fields are ignored. A second routing skill on the agent blueprint answers `409` (row at pointer `""`, code `CONFLICT`, `params.existing_skill_id`). The one-per-agent-blueprint place is checked before the body is judged: a taken place answers `409` before any validation fault of the body, a refused `null` included, then the body's faults answer `422`, the refused `null`s first. The checks of the request itself (media type, `Idempotency-Key`, a `version` query parameter, a body that is not a JSON object), the scopes and the agent blueprint (`404`) answer before it. A `version` query answers `400` (row with `parameter` `version`, `IMMUTABLE_VERSION`). `null` on a required or defaulted field answers `422`. When a chain holds a `CONNECTOR_TOOL` step, which the create resolves, read access to connectors is also needed (`403` `AUTH_ERROR` without it). A retry with the same `Idempotency-Key` replays a first answer below `400`; the key reused for another request answers `409`. A collection has no `ETag`, so `If-Match` is not declared here: `If-Match: *` creates as usual, and an `If-Match` naming entity tags, or a blank one, answers `412` `PRECONDITION_ERROR` and creates nothing. A value that is neither `*` alone nor a list of quoted entity tags (such as `v1`, or `"a", *`) answers `400` `REQUEST_ERROR` with one `FORMAT` row (`parameter` `If-Match`, `params: { format: entity-tag, location: header }`). `If-Match` is judged after the agent blueprint (`404`) and a taken one-per-agent place (`409`), and before the body, so a body with faults answers `412` too. With an `If-Match` naming entity tags, the agent blueprint and the place are checked before the route reads the body, so a JSON body that is not an object answers `409` when the place is taken. A body the server cannot read at all (not valid JSON `400`, too large `413`, an unsupported media type `415`) answers before `If-Match`.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/routing-skills`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--configurations` | `string[]` | Yes | Routing configurations, at least one: missing answers `422` `REQUIRED`, `[]` is refused (`MIN_ITEMS`). Every item needs its client-chosen `id` in this body (missing: `422` `REQUIRED` at `/configurations/<i>/id`; duplicate: `422` `UNIQUE_ITEMS`). An `id` that names no stored configuration creates one with that id; a configuration left out of a replace is removed. Up to 150 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |
| `--destinations` | `object[]` | Yes | At least one destination (`MIN_ITEMS`). Names unique within the skill (`422` `UNIQUE_ITEMS` at `/destinations/<i>/name`). Id rule on `PUT` and `PATCH`: an existing `id` keeps its item, no `id` means a new item that takes nothing from a stored destination of the same `name` (only a stored destination that reads without `id` is continued by its `name` and gets an id), an `id` that names no item answers `422` `NOT_FOUND`. A `POST` ignores sent ids. Up to 150 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |
| `--hints` | `object` | No | Hints for the routing tool. Optional as a whole: every member is optional, and defaults are applied per member, also for a partial object. |
| `--hints.prompt` | `string` | No | Prompt of the routing tool. Not empty or whitespace-only. Server default when absent on create or replace (a replace sets it again); kept on a merge patch that omits it. `null` answers `422` at `/hints/prompt` (a verdict row on `:validate`). Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |

#### `parloa skills create-routing-configuration`

Appends the routing configuration at the end of `configurations`. `id` is optional here: a body with `id` uses it (a client-chosen string, unique within the skill: an id another configuration already has answers `409` `CONFLICT_ERROR`, row `CONFLICT` at `""` with `params.name` and `params.existing_routing_configuration_id`); a body without `id` gets a server UUID. Step ids sent in the chains are ignored and minted; an `UNSUPPORTED` step answers `422` row `NOT_FOUND` at its `id`, since a new configuration has no stored step to keep. `caller_id` is kept on `INVITE` only. Every `CONNECTOR_TOOL` step is resolved (needs read access to connectors, `403` `AUTH_ERROR` without it). The skill after the change is validated like a `PUT`, and only the faults the change causes refuse it; rows for the configuration point into it, a fault elsewhere reads pointer `""` with its place in the skill as `params.at`. A retry with the same `Idempotency-Key` replays a first answer below `400`; the key reused for another request answers `409`. The list of parts has no `ETag`, so `If-Match` is not declared here: `If-Match: *` adds the part as usual, and an `If-Match` naming entity tags (the skill's current one included), or a blank one, answers `412` `PRECONDITION_ERROR` and adds nothing. A value that is neither `*` alone nor a list of quoted entity tags (such as `v1`, or `"a", *`) answers `400` `REQUEST_ERROR` with one `FORMAT` row (`parameter` `If-Match`, `params: { format: entity-tag, location: header }`). `If-Match` is judged after the skill (`404`) and before the body, so a body with faults answers `412` too. With an `If-Match` naming entity tags, the skill is checked before the route reads the body, so a JSON body that is not an object answers `404` when the skill does not exist. A body the server cannot read at all (not valid JSON `400`, too large `413`, an unsupported media type `415`) answers before `If-Match`.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}/configurations`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | Yes | Request body as JSON (or `-` to read from stdin) |

#### `parloa skills create-routing-destination`

Appends the destination at the end of `destinations`. A sent `id` is ignored; the server mints a new one. Read-only fields are ignored. The name must stay unique within the skill: a name another destination already has answers `409` `CONFLICT_ERROR`, row `CONFLICT` at `""` with `params.name` and `params.existing_destination_id`, after a body the route cannot read (`400`, such as one that is not a JSON object) and before any other fault of the body (`422`, a refused `null` included). The skill after the change is validated like a `PUT`, and only the faults the change causes refuse it; rows for the destination point into it, a fault elsewhere reads pointer `""` with its place in the skill as `params.at`. A retry with the same `Idempotency-Key` replays a first answer below `400`; the key reused for another request answers `409`. The list of parts has no `ETag`, so `If-Match` is not declared here: `If-Match: *` adds the part as usual, and an `If-Match` naming entity tags (the skill's current one included), or a blank one, answers `412` `PRECONDITION_ERROR` and adds nothing. A value that is neither `*` alone nor a list of quoted entity tags (such as `v1`, or `"a", *`) answers `400` `REQUEST_ERROR` with one `FORMAT` row (`parameter` `If-Match`, `params: { format: entity-tag, location: header }`). `If-Match` is judged after the skill (`404`) and before the body, so a body with faults answers `412` too. With an `If-Match` naming entity tags, the skill is checked before the route reads the body, so a JSON body that is not an object answers `404` when the skill does not exist. A body the server cannot read at all (not valid JSON `400`, too large `413`, an unsupported media type `415`) answers before `If-Match`.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}/destinations`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--configuration-id` | `string` | Yes | Names a routing configuration of the same skill, stored or created in the same body (otherwise `422` `NOT_FOUND` at this field). Up to 256 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. |
| `--fallback-routing-message` | `string` | Yes | The sentence the caller hears when the transfer to this destination starts, for example `Connecting you to billing now.` By default it is skipped when the agent already said something before the transfer. Must be present; may be empty or blank. When empty, the referenced configuration’s own `fallback_routing_message` (stored, not returned on reads) is used in its place if one is stored. No default. Up to 2,048 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`NOT_FOUND`): an `{{env.<id>}}` reference naming no environment variable definition of the tenant (`params.resource: environment_variable`); any other failure to look up the definition fails the request. Refused (no row of its own): nothing for an empty or blank destination `fallback_routing_message`. |
| `--id` | `string (uuid)` | No | Only on skill `PUT` and `PATCH`, to keep an existing destination (id rule); there a value that is not a UUID answers `422` `FORMAT` at the `id`. Ignored on `POST` (skill or destination collection) and on the destination’s own `PATCH`. |
| `--instructions` | `string` | Yes | Not blank. No default. Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |
| `--name` | `string` | Yes | Unique within the skill: a repeat inside the body is `422` `UNIQUE_ITEMS`; on a destination route, a name another stored destination has is `409` `CONFLICT` with `params.existing_destination_id`. Not blank. The value the model passes as `destination`. Up to 255 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Must not contain `<`, `>`, `"`, a backtick or an ASCII control character (`PATTERN`, `params.pattern` this field’s `pattern`); any other character, in any script, is allowed. A value the skill or hook already stores is accepted when sent back unchanged. String fields are returned as stored. Apply output encoding for your rendering context before you display them. Refused (`MIN_LENGTH`): a blank destination `name` or `sip_uri`, a blank fallback number, or a whitespace-only `caller_id` (an empty one is accepted). |
| `--sip-uri` | `string` | No | Template. Required when the referenced configuration is `INVITE` or `REFER` (`422` `REQUIRED`), optional for `BYE`. Once placeholders are filled, a bare `sip:`, `sips:` or `tel:` URI (`FORMAT`); a URI that starts with a placeholder is not judged, since the placeholder may hold the whole URI. Each placeholder declared (`UNDECLARED_VARIABLE`) in `variables`, or by what the configuration named by `configuration_id` declares: the skill’s `input_parameters` (`destination` included), the `variables` of the configuration and of every destination whose `configuration_id` is the configuration, an input variable not sourced from `CONTEXT` of one of its `pre_execution_steps` or `post_execution_steps`, and what its `pre_execution_steps` write: an output mapping, or a `variables.set` in a `CODE` step without `output_mappings` (they run before the transfer). Not checked while a `CODE` step of the configuration’s `pre_execution_steps` without `output_mappings` uses `variables` in any way but a literal-key `variables.set` or a `variables.get`/`variables.has` read. Not blank. Up to 2,048 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`UNDECLARED_VARIABLE`): a `{{name}}` placeholder that nothing declares (a success-condition key that is one whole `{{name}}` is judged as a condition key instead): in a request URL, header, query parameter, body or success-condition key, no input variable of the step; in the `sip_uri` of a destination without a `configuration_id`, or whose `configuration_id` names no configuration of the skill, no variable of the destination; in a placeholder of a routing configuration (its SIP header values, the `sip_uri` of a destination that uses it, and the request URL, headers, query parameters, body and success-condition keys of its pre- and post-execution steps), nothing the configuration declares: the skill’s `input_parameters` (`destination` included), a variable of the configuration or of a destination that uses it, a non-`CONTEXT` input variable of one of its pre- or post-execution steps, and a key its pre-execution steps write by output mapping or by `variables.set` in a `CODE` step without output mappings; in a step’s templates also the step’s own input variables, and of the writes only those of earlier steps (for a post-execution step, every pre-execution step and the earlier post-execution steps, their writes counted the same way) (not judged while a pre-execution `CODE` step of the configuration without output mappings has a script that uses `variables` in any way but a literal-key `variables.set` or a `get`/`has` read). Refused (`UNSUPPORTED_PLACEHOLDER`): a dotted placeholder (`{{a.b…}}`) in an HTTP request step's url, headers, query parameters, body or a success-condition key that holds a placeholder beside other text (a key that is one whole `{{name}}` is the condition-key rule's), a routing destination's `sip_uri` or a routing SIP header value whose first segment the runtime has not put into the context when it renders the template. Every placeholder check reads the name before a `\|default`; the default stands in only for a name missing from the context, not for an empty value. Accepted only when the first segment is: a name declared for the field (the names a bare `{{name}}` there may read); a name the same chain puts into the context first (any non-`CONTEXT` input of the chain's steps, and what an earlier step of the chain writes: an output mapping or a `variables.set` of a `CODE` step without output mappings); on a routing skill also the skill's parameters (configuration and destination variables, chain inputs), and for a post-execution step or a `sip_uri` what the pre-execution steps wrote; on a hangup skill also every non-`CONTEXT` input of either chain, and for a post-execution step what the pre-execution steps wrote; `env` (an `{{env.<id>}}` reference, filled on deploy); `routing` in a routing configuration's SIP header values and its `post_execution_steps`; or `hangup` (`hangup.message`, `hangup.fallbackMessage`, `hangup.reason`) in a hangup skill's `post_execution_steps`. A later step's write, another tool's and another flow's are refused, and so is an earlier authentication flow step's unless it is read through a declared `CONTEXT` input; so are `{{storage.x}}`, `{{system.x}}`, `{{agent.x}}` and a misspelt `{{ordr.id}}`; a storage or system value is read as `{{name}}` through a variable with `value_source` `STORAGE` or `SYSTEM`. Nothing is judged while an earlier `CODE` step without output mappings uses `variables` in a way whose keys cannot be read. A triple-brace system value is not judged, nor a compiled `{{secret.<uuid>}}` reference, which `NOT_SUPPORTED` refuses on its own. Refused (`NOT_FOUND`): an `{{env.<id>}}` reference naming no environment variable definition of the tenant (`params.resource: environment_variable`); any other failure to look up the definition fails the request. Refused (`REQUIRED`): a routing destination on an `INVITE` or `REFER` configuration without a `sip_uri`. Refused (`MIN_LENGTH`): a blank destination `name` or `sip_uri`, a blank fallback number, or a whitespace-only `caller_id` (an empty one is accepted). Refused (`FORMAT`): a destination `sip_uri` that is not a bare `sip:`, `sips:` or `tel:` URI with each placeholder filled with a neutral stand-in; a `sip_uri` starting with a placeholder is not judged. |
| `--variables` | `string[]` | No | Declares the placeholders of this destination's `sip_uri`, and those of the configuration it uses (`configuration_id`): its SIP header values, the `sip_uri` of every destination that uses it and the requests of its steps. Reserved names are refused (`RESERVED`); credentials only through `SECRET`. Up to 100 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |

#### `parloa skills delete-authentication`

Removes the authentication skill from the agent blueprint draft; the next published version no longer holds it. Published versions never change: a `version` query parameter answers `400` (row with `parameter` `version`, `IMMUTABLE_VERSION`) before any read. The skill is found as a read finds it (the draft, else the latest published version, from which a draft is then created); one not on the agent blueprint, of another type, or already deleted answers `404`. No reference check: a subtask agent that references the skill keeps a dangling reference, reported when the agent blueprint is compiled for deployment. After a delete a new authentication skill can be created. `If-Match` is optional; stale answers `412` and nothing is deleted.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The authentication skill. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills delete-authentication-execution-step`

Removes the execution step from the `EXECUTE` step that holds it, on the draft. Refused with `409` `IN_USE` when the output that `customer_identity` names is no longer produced (`params.reference_pointer` `/customer_identity/output_parameter_name`) or a later step reads a variable only the deleted step writes (`params.variable`). An execution step of another step or flow, an unknown or a malformed id answers `404`. `If-Match` covers the execution step. A delete that would leave the remaining resource invalid answers `409` `CONFLICT_ERROR` and changes nothing: one row per distinct fault the delete causes (identical rows are reported once), pointer `""`; `MIN_ITEMS` (`params.limit`) or `IN_USE` (`params.resource`, what the delete would have removed; `params.referenced_by`, `{ resource, id }` of the nearest part that still needs it, or of the skill or hook itself when it holds the reference; `params.reference_pointer`; `params.variable` for a variable read). Faults already present before the delete never block it.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills/{skill_id}/flows/{flow_id}/flow-steps/{flow_step_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The authentication skill. |
| `--flow-id` | `string (uuid)` | Yes | The authentication flow, server-minted (UUIDv7). |
| `--flow-step-id` | `string (uuid)` | Yes | The authentication flow step. Unique within the skill; a step id under another flow than the one in the path answers `404`. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills delete-authentication-flow`

Removes the flow from the skill on the draft when the remaining skill is valid (`flows` may become empty). A flow whose output `customer_identity` names answers `409` `IN_USE` (`params.reference_pointer` `/customer_identity/output_parameter_name`). An unknown or malformed id answers `404`. `If-Match` covers the flow. A delete that would leave the remaining resource invalid answers `409` `CONFLICT_ERROR` and changes nothing: one row per distinct fault the delete causes (identical rows are reported once), pointer `""`; `MIN_ITEMS` (`params.limit`) or `IN_USE` (`params.resource`, what the delete would have removed; `params.referenced_by`, `{ resource, id }` of the nearest part that still needs it, or of the skill or hook itself when it holds the reference; `params.reference_pointer`; `params.variable` for a variable read). Faults already present before the delete never block it.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills/{skill_id}/flows/{flow_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The authentication skill. |
| `--flow-id` | `string (uuid)` | Yes | The authentication flow, server-minted (UUIDv7). |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills delete-authentication-flow-step`

Removes the step from its flow on the draft. Refused with `409` when the remaining skill would be invalid: the last step of a flow, unless its `flow_conditions` select it only once a stored value is set (`MIN_ITEMS`, `params.limit` 1); a step another step's route or `fallback_target` targets, whose output is the customer identity, or whose variable a later step reads (`IN_USE`). A step of another flow, an unknown or a malformed id answers `404`. `If-Match` covers the step. A delete that would leave the remaining resource invalid answers `409` `CONFLICT_ERROR` and changes nothing: one row per distinct fault the delete causes (identical rows are reported once), pointer `""`; `MIN_ITEMS` (`params.limit`) or `IN_USE` (`params.resource`, what the delete would have removed; `params.referenced_by`, `{ resource, id }` of the nearest part that still needs it, or of the skill or hook itself when it holds the reference; `params.reference_pointer`; `params.variable` for a variable read). Faults already present before the delete never block it.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills/{skill_id}/flows/{flow_id}/flow-steps/{flow_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The authentication skill. |
| `--flow-id` | `string (uuid)` | Yes | The authentication flow, server-minted (UUIDv7). |
| `--flow-step-id` | `string (uuid)` | Yes | The authentication flow step. Unique within the skill; a step id under another flow than the one in the path answers `404`. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills delete-custom`

Removes the skill from the agent blueprint draft; the next published version no longer holds it. Published versions never change: a `version` query parameter answers `400` (row with `parameter` `version`, `IMMUTABLE_VERSION`). The skill is found as a read finds it (the draft, else the latest published version, from which a draft is then created); one not on the agent blueprint, of another type, or already deleted answers `404`. References from subtask agents do not block a delete. `If-Match` is optional; stale answers `412` and nothing is deleted.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/custom-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The custom skill. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills delete-custom-tool`

Removes the tool from the skill on the draft. An unknown or malformed `tool_id` answers `404`. `If-Match` covers the tool. A delete that would leave the remaining resource invalid answers `409` `CONFLICT_ERROR` and changes nothing: one row per distinct fault the delete causes (identical rows are reported once), pointer `""`; `MIN_ITEMS` (`params.limit`) or `IN_USE` (`params.resource`, what the delete would have removed; `params.referenced_by`, `{ resource, id }` of the nearest part that still needs it, or of the skill or hook itself when it holds the reference; `params.reference_pointer`; `params.variable` for a variable read). Faults already present before the delete never block it.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/custom-skills/{skill_id}/tools/{tool_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The custom skill. |
| `--tool-id` | `string (uuid)` | Yes | The tool. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills delete-custom-tool-execution-step`

Removes the step from its tool's `execution_steps` on the draft. Deleting a tool's last step answers `409` `MIN_ITEMS` (`params.limit` 1); deleting a step whose variable a later step reads answers `409` `IN_USE` with `params.variable`. The same change through the tool `PATCH` answers `422` at `/execution_steps`. A step of another tool, an unknown or a malformed id answers `404`. `If-Match` covers the step. A delete that would leave the remaining resource invalid answers `409` `CONFLICT_ERROR` and changes nothing: one row per distinct fault the delete causes (identical rows are reported once), pointer `""`; `MIN_ITEMS` (`params.limit`) or `IN_USE` (`params.resource`, what the delete would have removed; `params.referenced_by`, `{ resource, id }` of the nearest part that still needs it, or of the skill or hook itself when it holds the reference; `params.reference_pointer`; `params.variable` for a variable read). Faults already present before the delete never block it.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/custom-skills/{skill_id}/tools/{tool_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The custom skill. |
| `--tool-id` | `string (uuid)` | Yes | The tool holding the step. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills delete-hangup`

Removes the skill from the agent blueprint draft only; the next published version no longer holds it, and published versions never change. A `version` query parameter is refused with `400` (`IMMUTABLE_VERSION`) before any read. The skill is found as a read finds it (the draft, else the latest published version, from which a draft is then created); one not on the agent blueprint, of another type, or already deleted answers `404`. No reference check. After a delete a new hangup skill can be created. `If-Match` is optional; stale answers `412` and nothing is deleted.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/hangup-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The hangup skill. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills delete-hangup-execution-step`

Removes the step from whichever chain holds it (also an `UNSUPPORTED` step), on the draft. Deleting the last step of a chain is allowed (chains may be empty); deleting a step whose variable a later step reads answers `409` `IN_USE` with `params.variable`. An unknown or malformed id answers `404`. `If-Match` covers the step. A delete that would leave the remaining resource invalid answers `409` `CONFLICT_ERROR` and changes nothing: one row per distinct fault the delete causes (identical rows are reported once), pointer `""`; `MIN_ITEMS` (`params.limit`) or `IN_USE` (`params.resource`, what the delete would have removed; `params.referenced_by`, `{ resource, id }` of the nearest part that still needs it, or of the skill or hook itself when it holds the reference; `params.reference_pointer`; `params.variable` for a variable read). Faults already present before the delete never block it.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/hangup-skills/{skill_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The hangup skill. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills delete-knowledge`

Removes the skill from the agent blueprint draft only (the draft is created from the latest published version when none exists); the next published version no longer holds it. A `version` query parameter is refused with `400` (`IMMUTABLE_VERSION`) before any read. A skill not on the agent blueprint, of another type, or already deleted answers `404`. No reference check: a subtask agent referencing the skill does not block the delete; compile reports the dangling reference. `If-Match` is optional; stale answers `412` and nothing is deleted.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/knowledge-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The knowledge skill. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills delete-routing`

Removes the routing skill from the agent blueprint draft; the next published version no longer holds it. Published versions never change: a `version` query parameter answers `400` (row with `parameter` `version`, `IMMUTABLE_VERSION`) before any read. The skill is found as a read finds it (the draft, else the latest published version, from which a draft is then created); one not on the agent blueprint, of another type, or already deleted answers `404`. No reference check: a subtask agent that references the skill keeps a dangling reference, reported when the agent blueprint is compiled for deployment. After a delete a new routing skill can be created. `If-Match` is optional; stale answers `412` and nothing is deleted.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills delete-routing-configuration`

Removes the routing configuration from the skill on the draft. Deleting a configuration a destination still references answers `409` `IN_USE`, one row per referencing destination (`params.resource` `routing_configuration`, `params.referenced_by` `{ resource: destination, id }`, `params.reference_pointer` `/destinations/<i>/configuration_id`); so the last configuration cannot be deleted while destinations exist. A `PUT` or `PATCH` that removes a referenced configuration keeps `422` `NOT_FOUND` at the destination's `configuration_id`. An unknown id answers `404`. `If-Match` covers the configuration. A delete that would leave the remaining resource invalid answers `409` `CONFLICT_ERROR` and changes nothing: one row per distinct fault the delete causes (identical rows are reported once), pointer `""`; `MIN_ITEMS` (`params.limit`) or `IN_USE` (`params.resource`, what the delete would have removed; `params.referenced_by`, `{ resource, id }` of the nearest part that still needs it, or of the skill or hook itself when it holds the reference; `params.reference_pointer`; `params.variable` for a variable read). Faults already present before the delete never block it.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}/configurations/{configuration_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--configuration-id` | `string` | Yes | The routing configuration. Chosen by the client (any string, for example `rc-invite`), unique within the skill and immutable once stored; a collection `POST` without `id` gets a server UUID. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills delete-routing-destination`

Removes the destination from the skill on the draft. Deleting the last destination answers `409` `MIN_ITEMS` (`params.limit` 1). An unknown or malformed id answers `404`. `If-Match` covers the destination. A delete that would leave the remaining resource invalid answers `409` `CONFLICT_ERROR` and changes nothing: one row per distinct fault the delete causes (identical rows are reported once), pointer `""`; `MIN_ITEMS` (`params.limit`) or `IN_USE` (`params.resource`, what the delete would have removed; `params.referenced_by`, `{ resource, id }` of the nearest part that still needs it, or of the skill or hook itself when it holds the reference; `params.reference_pointer`; `params.variable` for a variable read). Faults already present before the delete never block it.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}/destinations/{destination_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--destination-id` | `string (uuid)` | Yes | The destination. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills delete-routing-execution-step`

Removes the step from whichever chain of the configuration in the path holds it, on the draft. Deleting a step whose variable a later step reads (for example a context variable no earlier step writes any more) answers `409` `IN_USE` with `params.variable`. A step of another configuration, an unknown or a malformed id answers `404`. `If-Match` covers the step. A delete that would leave the remaining resource invalid answers `409` `CONFLICT_ERROR` and changes nothing: one row per distinct fault the delete causes (identical rows are reported once), pointer `""`; `MIN_ITEMS` (`params.limit`) or `IN_USE` (`params.resource`, what the delete would have removed; `params.referenced_by`, `{ resource, id }` of the nearest part that still needs it, or of the skill or hook itself when it holds the reference; `params.reference_pointer`; `params.variable` for a variable read). Faults already present before the delete never block it.

**Permission sets:** Agent builder (recommended), Test runner.

`DELETE /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}/configurations/{configuration_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--configuration-id` | `string` | Yes | The routing configuration. Chosen by the client (any string, for example `rc-invite`), unique within the skill and immutable once stored; a collection `POST` without `id` gets a server UUID. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills get-authentication`

Returns the authentication skill. Without `version`: the draft if present, else the latest published version. Reads never mint ids: a part stored without an id is returned without `id`. Preview fields are not returned. A stored execution step v1 cannot express reads as `UNSUPPORTED`. The `ETag` is the hash of the object as returned. A skill id of another type answers `404`.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The authentication skill. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills get-authentication-execution-step`

Reads the execution step with `execution_step_id` in the `execution_steps` of the `EXECUTE` step in the path, within the flow in the path; `version` pins a published version. An execution step of another step or flow of the skill, an unknown or a malformed id answers `404`. A stored step v1 cannot express reads as `UNSUPPORTED`. The `ETag` covers the execution step only.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills/{skill_id}/flows/{flow_id}/flow-steps/{flow_step_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The authentication skill. |
| `--flow-id` | `string (uuid)` | Yes | The authentication flow, server-minted (UUIDv7). |
| `--flow-step-id` | `string (uuid)` | Yes | The authentication flow step. Unique within the skill; a step id under another flow than the one in the path answers `404`. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills get-authentication-flow`

Reads the flow with `flow_id` from the draft, else the latest published version; `version` pins a published version. An unknown or malformed id answers `404`; a flow stored without an id is reachable only through the skill. The `ETag` covers the flow only.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills/{skill_id}/flows/{flow_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The authentication skill. |
| `--flow-id` | `string (uuid)` | Yes | The authentication flow, server-minted (UUIDv7). |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills get-authentication-flow-step`

Reads the step with `flow_step_id` in the `flow_steps` of the flow in the path, from the draft, else the latest published version; `version` pins a published version. A step of another flow of the skill, an unknown or a malformed id answers `404`. The `ETag` covers the step only.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills/{skill_id}/flows/{flow_id}/flow-steps/{flow_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The authentication skill. |
| `--flow-id` | `string (uuid)` | Yes | The authentication flow, server-minted (UUIDv7). |
| `--flow-step-id` | `string (uuid)` | Yes | The authentication flow step. Unique within the skill; a step id under another flow than the one in the path answers `404`. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills get-custom`

Reads the draft if the agent blueprint has one, else the latest published version; `version` pins a published version. A skill of another type, another tenant, an unknown version or a malformed path id answers `404`. A read never mints part ids: a part stored without an id reads without one until its draft is next saved.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/custom-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The custom skill. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills get-custom-tool`

Reads the tool with `tool_id` from the draft, else the latest published version. An unknown or malformed `tool_id` answers `404`. The `ETag` covers the tool only.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/custom-skills/{skill_id}/tools/{tool_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The custom skill. |
| `--tool-id` | `string (uuid)` | Yes | The tool. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills get-custom-tool-execution-step`

Reads the step with `execution_step_id` in the `execution_steps` of the tool `tool_id`. A step of another tool of the skill, an unknown or a malformed id answers `404`. The `ETag` covers the step only.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/custom-skills/{skill_id}/tools/{tool_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The custom skill. |
| `--tool-id` | `string (uuid)` | Yes | The tool holding the step. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills get-hangup`

Reads the draft if the agent blueprint has one, else the latest published version; `version` pins a published version. A skill of another type, another tenant or a malformed path id answers `404`. Step ids are returned where stored; a read never mints them. A stored step v1 cannot express reads as `UNSUPPORTED`. `ETag` is the hash of the returned object without `updated_at` and `links`; any step change changes it.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/hangup-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The hangup skill. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills get-hangup-execution-step`

Reads one step of `pre_execution_steps` or `post_execution_steps`, addressed flat under the skill (step ids are unique within the skill); `version` pins a published version. There is no collection route. A step stored without an `id` is not addressable (`404`) until its draft is saved; an unknown or malformed id, or a skill of another type, answers `404`. `ETag` covers the step only.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/hangup-skills/{skill_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The hangup skill. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills get-knowledge`

Reads the skill from `version` if sent, else the draft if one exists, else the latest published version. Stored ids are returned as strings and attribute filters in the flat v1 shape. `description` reads as stored. A `skill_id` of another skill type, another tenant, an unknown version or a malformed path id answers `404`. The same data gives the same `ETag`.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/knowledge-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The knowledge skill. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills get-routing`

Reads the draft if the agent blueprint has one, else the latest published version; `version` pins a published version. A skill of another type, another tenant, an unknown version or a malformed path id answers `404`. Part ids are returned where stored; a read never mints them. A stored step v1 cannot express reads as `UNSUPPORTED`. Same data, same `ETag`.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills get-routing-configuration`

Reads the routing configuration with `configuration_id` from the draft, else the latest published version; `version` pins a published version. An unknown id answers `404`. The `ETag` covers the configuration only.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}/configurations/{configuration_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--configuration-id` | `string` | Yes | The routing configuration. Chosen by the client (any string, for example `rc-invite`), unique within the skill and immutable once stored; a collection `POST` without `id` gets a server UUID. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills get-routing-destination`

Reads the destination with `destination_id` from the draft, else the latest published version; `version` pins a published version. An unknown or malformed id answers `404`. The `ETag` covers the destination only.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}/destinations/{destination_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--destination-id` | `string (uuid)` | Yes | The destination. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills get-routing-execution-step`

Reads the step with `execution_step_id` in the `pre_execution_steps` or `post_execution_steps` of the configuration `configuration_id`; `version` pins a published version. A step of another configuration of the skill, an unknown or a malformed id answers `404`. The `ETag` covers the step only.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}/configurations/{configuration_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--configuration-id` | `string` | Yes | The routing configuration. Chosen by the client (any string, for example `rc-invite`), unique within the skill and immutable once stored; a collection `POST` without `id` gets a server UUID. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--if-none-match` | `string` | No | An `ETag` from a previous response; when the resource still has it the answer is `304` with no body. Compared weakly (RFC 9110): `W/"x"` matches `"x"`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills list`

The one skill list of v1; read-only. Lists every skill of the agent blueprint across types; a client lists one type with `filter[type]`. Every entry is a summary with `type` and `links.self` to its typed route. No action links, no `ETag`, no `total`.

Filterable field: `type`. Sortable fields: `name` (case-insensitive), `updated_at`. Default sort: `name` ascending, then `id` ascending; `id` is always appended as the final tie-break.

Pagination is cursor-based; `next_cursor` and `links.next` are absent on the last page. A cursor that cannot be decoded, has an unknown format version, belongs to another tenant, or was issued for another agent blueprint or a different `sort` or `filter[...]` is `400` with a `cursor` parameter row, code `INVALID_CURSOR`. A `page_size` sent with a cursor applies from that page on.

Snapshot: omitted `version` reads the draft if one exists, else the latest published version. A walk without `version` is not frozen, but the cursor marks a position in the sort order rather than an offset: a skill created or deleted between two page requests neither skips nor repeats another, a skill created before the cursor’s position is not seen, and a cursor whose skill was deleted still continues. Pass `version` for a frozen walk.

An unknown filter field, sort field or filter value answers `400` naming the parameter. A query parameter the list does not declare, `offset`, `page` and `limit` included, is ignored: the page is the one `cursor` and `page_size` select. `search` and `fields` are not offered.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/skills`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--cursor` | `string` | No | Opaque cursor from `pagination.next_cursor`, sent back unchanged. A cursor this list did not issue for this query, or a cursor that is no longer valid, answers `400` with a `cursor` row, code `INVALID_CURSOR`; restart the list without it. |
| `--filter-type` | `SkillType[]` | No | Comma-separated skill types; values combine with OR. |
| `--page-size` | `integer` | No | Items per page, clamped to 1…100; a non-integer answers `400`. |
| `--sort` | `name | -name | updated_at | -updated_at[]` | No | Comma-separated sort keys (`-` = descending). `id` ascending is always appended. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills list-authentication-flows`

Lists the flows in stored order. Every entry is the full flow with its own `links.self` and no action links. No `sort`, no `filter[...]`, no `ETag`. Paged with `page_size` and `cursor`.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills/{skill_id}/flows`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The authentication skill. |
| `--cursor` | `string` | No | Opaque cursor from `pagination.next_cursor`, sent back unchanged. A cursor this list did not issue for this query, or a cursor that is no longer valid, answers `400` with a `cursor` row, code `INVALID_CURSOR`; restart the list without it. |
| `--page-size` | `integer` | No | Items per page, clamped to 1…100; a non-integer answers `400`. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills list-custom-tools`

Lists the tools in stored order. Every entry is the full tool with its own `links.self` and no action links. No `ETag` on lists. Paged with `page_size` and `cursor`; a query parameter the list does not declare, `offset`, `page` and `limit` included, is ignored.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/custom-skills/{skill_id}/tools`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The custom skill. |
| `--cursor` | `string` | No | Opaque cursor from `pagination.next_cursor`, sent back unchanged. A cursor this list did not issue for this query, or a cursor that is no longer valid, answers `400` with a `cursor` row, code `INVALID_CURSOR`; restart the list without it. |
| `--page-size` | `integer` | No | Items per page, clamped to 1…100; a non-integer answers `400`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills list-routing-configurations`

Lists the routing configurations in stored order. Every entry is the full configuration with its own `links.self` and no action links. No `sort`, no `filter[...]`, no `ETag`. Paged with `page_size` and `cursor`.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}/configurations`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--cursor` | `string` | No | Opaque cursor from `pagination.next_cursor`, sent back unchanged. A cursor this list did not issue for this query, or a cursor that is no longer valid, answers `400` with a `cursor` row, code `INVALID_CURSOR`; restart the list without it. |
| `--page-size` | `integer` | No | Items per page, clamped to 1…100; a non-integer answers `400`. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills list-routing-destinations`

Lists the destinations in stored order. Every entry is the full destination with its own `links.self` and no action links. No `sort`, no `filter[...]`, no `ETag`. Paged with `page_size` and `cursor`.

**Permission sets:** Agent reader (recommended), Agent builder, Test runner.

`GET /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}/destinations`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--cursor` | `string` | No | Opaque cursor from `pagination.next_cursor`, sent back unchanged. A cursor this list did not issue for this query, or a cursor that is no longer valid, answers `400` with a `cursor` row, code `INVALID_CURSOR`; restart the list without it. |
| `--page-size` | `integer` | No | Items per page, clamped to 1…100; a non-integer answers `400`. |
| `--version` | `string (uuid)` | No | A published agent blueprint version id. Omit to read the draft if the agent blueprint has one, else the latest published version. A UUID that names no published version of the agent blueprint answers `404`; a value that is not a UUID answers `400`, a row with `parameter` `version` and code `FORMAT`. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |

#### `parloa skills replace-authentication`

Full replace on the agent blueprint draft (created from the latest published version when none exists). Never publishes. An omitted optional field is cleared; a defaulted field gets its default again; `null` on a required or defaulted field answers `422`. Array id rule for `flows` and every `execution_steps`: an existing `id` keeps the part, no `id` makes a new part (a part stored without an id is continued by its name and gets an id), an unknown `id` answers `422` (row code `NOT_FOUND` at that `id`). Flow step ids: a stored id keeps its step, a client UUID that names no stored step creates the step with that id, no id gets a server UUID. A stored `UNSUPPORTED` execution step sent back as `{ "id", "type": "UNSUPPORTED" }` is kept; left out it is removed. Stored values outside the model are kept. Kept by `id`: a stored `AI_AGENT_INSTRUCTIONS` flow condition, a stored `TERMINATE` target or `DECLINED` outcome. Re-derived: `output_parameters`, an `EVENT` step’s `subject`, `ignore_failure` and `payload.direction`. Only the top-level fields that change are written. `If-Match` is optional: stale answers `412` unless the replace changes nothing. When the body carries a `CONNECTOR_TOOL` execution step (also one sent back unchanged), read access to connectors is also needed (`403` `AUTH_ERROR` without it). A stored MCP Call sent back as its `CONNECTOR_TOOL` step with `connector_id`, `tool_name` and `input_mappings` unchanged is kept without a lookup and, where MCP Calls are not enabled for the tenant, needs no such access. The replacement is validated in full: every fault answers `422`, also one the stored skill already has. Stored fields v1 does not expose are kept and not judged. A stored step timeout or retry value above its limit reads as stored and, sent back unchanged, stays stored, also on a step stored without an `id` and sent back without one. A stored timeout above 60,000, the most any step can hold, is replaced by the default of the field. A new or changed value above a limit answers `422`.

**Permission sets:** Agent builder (recommended), Test runner.

`PUT /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The authentication skill. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--customer-identity` | `object` | No | v0 `identity_key`. Optional, no default. `null` on a merge patch removes the customer identity. |
| `--customer-identity.output-parameter-name` | `string` | No | Must name an output parameter the skill produces (`UNDECLARED_VARIABLE`). Not a reserved JavaScript property name, a key the authentication runtime reserves, a system variable (a platform-supplied value cannot identify a caller), a header or platform-context name in any letter case (`authorization`, `tenant_id`, `api_key`, …), or a name starting with `__` (`RESERVED`). Must not come from a collect step, a sensitive step or an unstable identifier (`FORBIDDEN_REFERENCE`). |
| `--flows` | `object[]` | No | Default `[]`. Array id rule: on `POST` sent flow ids are ignored and new ones minted; on `PUT` and `PATCH` an existing `id` keeps the flow, a missing `id` makes a new flow that takes nothing from a stored flow of the same `name` (only a stored flow that reads without `id` is continued by its `name` and gets an id), an `id` that names no flow answers `422` (row code `NOT_FOUND` at the `id`). Flow names are unique within the skill (`UNIQUE_ITEMS`). Up to 100 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |
| `--hints` | `object` | No | Hints of the authentication tool. Optional as a whole; defaults are applied per member, also for a partial object. Preview fields: a value sent for them is ignored and a stored one is kept. |
| `--hints.prompt` | `string` | No | The skill's instructions. Not empty or whitespace-only (`MIN_LENGTH`). Server default (the instruction to use the authenticate_caller tool) when absent on create or replace; a replace sets it again, a merge patch that leaves it out keeps the stored value. `null` answers `422` at `/hints/prompt` (a verdict row on `:validate`). Reads return the stored value. Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |

#### `parloa skills replace-custom`

A full replace of the skill on the draft. Never publishes. An omitted optional field is cleared, or set to its server default when it has one; `null` on a required or defaulted field answers `422`. Read-only and undeclared fields are ignored, so a read body can be sent back unchanged. Part ids: an `id` naming a stored tool or step keeps it, no `id` makes a new part (a stored part without an id is matched by its name and gets an id), an unknown `id` answers `422` row `NOT_FOUND`. Every `CONNECTOR` tool and `CONNECTOR_TOOL` step is resolved again (needs read access to connectors, `403` `AUTH_ERROR` without it). A stored MCP Call sent back as its `CONNECTOR_TOOL` step with `connector_id`, `tool_name` and `input_mappings` unchanged is kept without a lookup and, where MCP Calls are not enabled for the tenant, needs no such access. A tool’s stored values outside the model follow its `id`. Only the top-level fields that change are written. `If-Match` is optional and judged before validation: stale answers `412`, also for a body with faults, unless the replace changes nothing. The replacement is validated in full: every fault answers `422`, also one the stored skill already has. Stored fields v1 does not expose are kept and not judged. A stored step timeout or retry value above its limit reads as stored and, sent back unchanged, stays stored, also on a step stored without an `id` and sent back without one. A stored timeout above 60,000, the most any step can hold, is replaced by the default of the field. A new or changed value above a limit answers `422`.

**Permission sets:** Agent builder (recommended), Test runner.

`PUT /v1/agent-blueprints/{agent_blueprint_id}/custom-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The custom skill. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--icon-name` | `string` | No | Up to 64 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. |
| `--instructions` | `string` | No | Optional, no server default. Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. |
| `--name` | `string` | Yes | Shown in Studio and advertised to the model. Not blank. Must not contain `<`, `>`, `"`, a backtick or an ASCII control character (`PATTERN`, `params.pattern` this field’s `pattern`); any other character, in any script, is allowed. A value the skill or hook already stores is accepted when sent back unchanged. String fields are returned as stored. Apply output encoding for your rendering context before you display them. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |
| `--tools` | `string[]` | No | Default `[]`. Replaced whole on `PUT` and `PATCH`, with the part id rule. `tool_name` unique within the skill (`422` row `UNIQUE_ITEMS` at `/tools/{i}/tool_name`). Up to 128 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |

#### `parloa skills replace-hangup`

Full replacement in the agent blueprint draft (created from the latest published version when none exists). Never publishes. An omitted `hints.prompt` gets its default, an omitted `hints.hangup_message` is cleared, an omitted chain becomes `[]`; `null` on `hints.prompt`, a chain or a `CODE` step’s `timeout_ms` answers `422`. Read-only fields are ignored, so a read body can be sent back unchanged. `name` and stored values outside the model are kept, and `input_parameters` is re-derived. Step id rule: an `id` naming a stored step keeps it (also when the step moves to the other chain), no `id` makes a new step, an unknown `id` answers `422` row `NOT_FOUND`; duplicate step ids in the body are `422` `UNIQUE_ITEMS` at the later `id`. A stored `UNSUPPORTED` step sent back as `{ "id", "type": "UNSUPPORTED" }` is kept at that position. Every `CONNECTOR_TOOL` step is resolved again (needs read access to connectors, `403` `AUTH_ERROR` without it). A stored MCP Call sent back as its `CONNECTOR_TOOL` step with `connector_id`, `tool_name` and `input_mappings` unchanged is kept without a lookup and, where MCP Calls are not enabled for the tenant, needs no such access. Only the top-level fields that change are written. `If-Match` is optional: stale answers `412` unless the replace changes nothing. The replacement is validated in full: every fault answers `422`, also one the stored skill already has. Stored fields v1 does not expose are kept and not judged. A stored step timeout or retry value above its limit reads as stored and, sent back unchanged, stays stored, also on a step stored without an `id` and sent back without one. A stored timeout above 60,000, the most any step can hold, is replaced by the default of the field. A new or changed value above a limit answers `422`.

**Permission sets:** Agent builder (recommended), Test runner.

`PUT /v1/agent-blueprints/{agent_blueprint_id}/hangup-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The hangup skill. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--hints` | `object` | No | Writable hints of a hangup skill; both members optional. On a merge patch `hints` merges recursively. |
| `--hints.hangup-message` | `string` | No | The goodbye the caller hears. Optional, no default. While no value is stored, a fallback goodbye plays: `Goodbye.` on skills created through v1. A replace that omits it clears it; `null` counts as absent on `POST` and `PUT` and clears it on `PATCH`. Up to 2,048 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. |
| `--hints.prompt` | `string` | No | The instructions for when the agent ends the call, served as the `hang_up` MCP prompt. Optional; when absent on create or replace (also per field when a partial `hints` object is sent) the server stores the default; a merge patch that omits it keeps the stored value. Not blank or whitespace only (`422`). `null` answers `422`. Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |
| `--post-execution-steps` | `string[]` | No | Runs after the goodbye and before the call termination request, in stored order. Steps are added, removed and reordered here, where the position is explicit. Default `[]`; `null` answers `422`. Accepts `HTTP_REQUEST`, `CODE`, `EVENT` and `CONNECTOR_TOOL` (marketplace connectors; a stored MCP Call sent back with its `connector_id`, `tool_name` and `input_mappings` unchanged is kept, while a new step on an MCP connector, or one whose `connector_id`, `tool_name` or `input_mappings` change, answers `422` `NOT_ENABLED`, with no `params`, at `…/connector_id` where MCP Calls are not enabled for the tenant). Step id rule: a `POST` ignores sent step ids; on `PUT` and `PATCH` an existing id keeps it (also when the step moves to the other chain), no id means new, an unknown id is `422` row code `NOT_FOUND`. `{ id, type: UNSUPPORTED }` keeps a stored unsupported step unchanged at that position; leaving it out removes it; it cannot be created. Step `name` unique within the chain (`422`, `UNIQUE_ITEMS` at the later step's `/name`). REST `request.url` is https only (`FORMAT`, `params.schemes: ["https"]`); credentials as literals in headers, query parameters or `FIXED`/`ENV` variables, or as key text beside a placeholder, are refused (`SECRET_VALUE_LEAK`); credentials go through `SECRET` input variables. Up to 50 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |
| `--pre-execution-steps` | `string[]` | No | Runs before the goodbye, in stored order. Steps are added, removed and reordered here, where the position is explicit. Default `[]`; `null` answers `422`. Accepts `HTTP_REQUEST`, `CODE`, `EVENT` and `CONNECTOR_TOOL` (marketplace connectors; a stored MCP Call sent back with its `connector_id`, `tool_name` and `input_mappings` unchanged is kept, while a new step on an MCP connector, or one whose `connector_id`, `tool_name` or `input_mappings` change, answers `422` `NOT_ENABLED`, with no `params`, at `…/connector_id` where MCP Calls are not enabled for the tenant). Step id rule: a `POST` ignores sent step ids; on `PUT` and `PATCH` an existing id keeps it (also when the step moves to the other chain), no id means new, an unknown id is `422` row code `NOT_FOUND`. `{ id, type: UNSUPPORTED }` keeps a stored unsupported step unchanged at that position; leaving it out removes it; it cannot be created. Step `name` unique within the chain (`422`, `UNIQUE_ITEMS` at the later step's `/name`). REST `request.url` is https only (`FORMAT`, `params.schemes: ["https"]`); credentials as literals in headers, query parameters or `FIXED`/`ENV` variables, or as key text beside a placeholder, are refused (`SECRET_VALUE_LEAK`); credentials go through `SECRET` input variables. Up to 50 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |

#### `parloa skills replace-knowledge`

Full replacement of the writable fields on the agent blueprint draft: an omitted optional field is cleared, except where the server sets a default (`tool_name`, `instructions`, `description`, `embedding_model`, `similarity_threshold` 0.5, `source_chunk_amount` 4, `hints.intermediate_message` get it again). **Instructions:** a replace without `instructions` stores the default instructions in place of the stored ones. **Embedding model:** a replace without `embedding_model` stores `text-embedding-3-large`, also on a skill stored with `text-embedding-ada-002`. Retrieval uses the stored model only where `text-embedding-3-large` is enabled for the tenant; elsewhere it uses `text-embedding-ada-002`, whatever is stored. So where it is enabled, the switch changes retrieval: retune thresholds (`similarity_threshold` about 0.7 → about 0.5). Read-only fields are ignored, so a read body can be sent back unchanged. Only the top-level fields that change are written. With a stale `If-Match` the request is applied to the current skill: `200` if that changes nothing, otherwise `412`. The replacement is validated in full: every fault answers `422`, also one the stored skill already has. Stored fields v1 does not expose are kept and not judged. A stored step timeout or retry value above its limit reads as stored and, sent back unchanged, stays stored, also on a step stored without an `id` and sent back without one. A stored timeout above 60,000, the most any step can hold, is replaced by the default of the field. A new or changed value above a limit answers `422`.

**Permission sets:** Agent builder (recommended), Test runner.

`PUT /v1/agent-blueprints/{agent_blueprint_id}/knowledge-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The knowledge skill. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--attribute-filters` | `string[]` | No | Attribute filters applied to the search. Replaced whole on replace and merge patch; entries carry no ids. `null` counts as absent. Up to 50 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. Refused (`MIN_ITEMS`): a knowledge skill with no search source — an empty or absent `collection_ids` and an empty or absent `attribute_filters` both — whose search silently retrieves nothing, also when its stored copy already had none: one row at `collection_ids`, `params.limit` 1. |
| `--collection-ids` | `string[]` | No | Knowledge collections to search. At most 500, no repeats (row `UNIQUE_ITEMS` at the repeat). Replaced whole on replace and merge patch. A skill with neither a collection nor an attribute filter retrieves nothing at runtime: the knowledge search answers it with no results and no error. Such a skill is almost never intended, so a write refuses it and `:validate` reports it, also when the stored skill already had no source. `null` counts as absent. Refused (`MIN_ITEMS`): a knowledge skill with no search source — an empty or absent `collection_ids` and an empty or absent `attribute_filters` both — whose search silently retrieves nothing, also when its stored copy already had none: one row at `collection_ids`, `params.limit` 1. Refused (`NOT_FOUND`): a `collection_ids` entry naming no knowledge collection of the tenant (`params.resource: knowledge_collection`); an outage of the knowledge lookup fails the request. |
| `--description` | `string` | No | The agent-facing text of the knowledge search tool; the model reads it to decide when to search (the runtime appends the discovery-tool sentence when attribute filters need it). 1 to 1024 characters, not blank. Optional; a create or replace without it stores the default sentence. `null` answers `422`. |
| `--embedding-model` | `string` | No | Embedding model id. Documented values: `text-embedding-ada-002`, `text-embedding-3-large`; validated against them (refused with row code `ENUM` and `allowed_values`), but not an OpenAPI enum: the external spelling is kept and the list may grow, so a client must accept values it does not know. Absent on create and replace stores `text-embedding-3-large`. A replace without it switches a skill stored with `text-embedding-ada-002`. Retrieval uses the stored model only where `text-embedding-3-large` is enabled for the tenant; elsewhere it uses `text-embedding-ada-002`, whatever is stored. So where it is enabled, the switch changes retrieval: retune thresholds (`similarity_threshold` about 0.7 → about 0.5). `null` answers `422`. Up to 256 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. |
| `--hints` | `object` | No | Hints of a knowledge skill. On a merge patch `hints` merges recursively. |
| `--hints.intermediate-message` | `string` | No | Message played while the search runs. Up to 500 characters; may be empty or only whitespace, which skips the configured message, except where a rule below refuses an empty or whitespace-only one. Optional, server default "Searching knowledge base..." applied per field when absent (also when a partial `hints` object is sent); `null` answers `422`. Refused (`MIN_LENGTH`): a knowledge `hints.intermediate_message` that is missing, empty or whitespace-only while the skill’s intermediate message mode, a preview setting the tenant is enabled for, plays the message verbatim; under any other mode, or with no mode, an empty or whitespace-only message is accepted. |
| `--instructions` | `string` | No | Instructions for the model. Not whitespace only. Optional; a create or replace without it stores the default instructions. A replace without it replaces the stored instructions with the default: send them to keep them. `null` answers `422`. Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |
| `--name` | `string` | Yes | Shown in Studio and advertised to the model. 1 to 64 characters, not whitespace only. Not unique. Must not contain `<`, `>`, `"`, a backtick or an ASCII control character (`PATTERN`, `params.pattern` this field’s `pattern`); any other character, in any script, is allowed. A value the skill or hook already stores is accepted when sent back unchanged. String fields are returned as stored. Apply output encoding for your rendering context before you display them. |
| `--ranking-method` | `string` | No | Absent on create and replace stores `DEFAULT`. `SEMANTIC` needs `search_type` `HYBRID`; `SEMANTIC` with `VECTOR` (or absent) is refused, never downgraded (row at `/ranking_method`, `INCOMPATIBLE_VALUES`). `null` counts as absent. |
| `--reranker-score-threshold` | `number` | No | 0 to 4. Applies when `ranking_method` is `SEMANTIC`. `null` counts as absent. |
| `--search-type` | `string` | No | Absent on create and replace stores `VECTOR`. `null` counts as absent. |
| `--similarity-threshold` | `number` | No | 0 to 1. Absent on create and replace stores 0.5. `null` answers `422`. |
| `--source-chunk-amount` | `integer` | No | 1 to 100. Absent on create and replace stores 4. `null` answers `422`. |
| `--tool-name` | `string` | No | Optional. When omitted, derived from the skill name: `query_knowledgebase__<name>`, at most 64 characters, or 60 with an `AGENT` attribute filter so the discovery tool name fits (also on replace). `null` answers `422`. With an `AGENT` attribute filter, the derived discovery tool name (`search_attribute_values…`) must also fit 64 characters (row `MAX_LENGTH`). Uniqueness across the agent blueprint is checked only at publish, not by any v1 route. Refused (`MAX_LENGTH`): a knowledge `tool_name` whose derived `search_attribute_values…` tool name exceeds 64 characters, when an `AGENT` filter makes the runtime offer that tool. |

#### `parloa skills replace-routing`

A full replace of the skill on the draft. Never publishes. An omitted optional field is cleared; an omitted defaulted one (`hints.prompt`, a `CODE` step’s `timeout_ms`) gets its default again; `null` on a required or defaulted field answers `422`. Read-only fields are ignored, so a read body can be sent back unchanged. Destination and step ids: an `id` naming a stored part keeps it, no `id` makes a new part (a part stored without an id is continued by its name and gets an id), an unknown `id` answers `422` row `NOT_FOUND`. Configuration ids are required: a stored id keeps its configuration, a new id creates one with that id, a configuration left out is removed. A stored `UNSUPPORTED` step sent back as `{ "id", "type": "UNSUPPORTED" }`, or as `{ "type": "UNSUPPORTED" }` when it has no id, is kept at that position. Kept from the stored skill: `name` and stored values outside the model; `input_parameters` are derived again. Every `CONNECTOR_TOOL` step is resolved again (needs read access to connectors, `403` `AUTH_ERROR` without it). A stored MCP Call sent back as its `CONNECTOR_TOOL` step with `connector_id`, `tool_name` and `input_mappings` unchanged is kept without a lookup and, where MCP Calls are not enabled for the tenant, needs no such access. Only the top-level fields that change are written. `If-Match` is optional: stale answers `412` unless the replace changes nothing. The replacement is validated in full: every fault answers `422`, also one the stored skill already has. Stored fields v1 does not expose are kept and not judged. A stored step timeout or retry value above its limit reads as stored and, sent back unchanged, stays stored, also on a step stored without an `id` and sent back without one. A stored timeout above 60,000, the most any step can hold, is replaced by the default of the field. A new or changed value above a limit answers `422`.

**Permission sets:** Agent builder (recommended), Test runner.

`PUT /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--configurations` | `string[]` | Yes | Routing configurations, at least one: missing answers `422` `REQUIRED`, `[]` is refused (`MIN_ITEMS`). Every item needs its client-chosen `id` in this body (missing: `422` `REQUIRED` at `/configurations/<i>/id`; duplicate: `422` `UNIQUE_ITEMS`). An `id` that names no stored configuration creates one with that id; a configuration left out of a replace is removed. Up to 150 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |
| `--destinations` | `object[]` | Yes | At least one destination (`MIN_ITEMS`). Names unique within the skill (`422` `UNIQUE_ITEMS` at `/destinations/<i>/name`). Id rule on `PUT` and `PATCH`: an existing `id` keeps its item, no `id` means a new item that takes nothing from a stored destination of the same `name` (only a stored destination that reads without `id` is continued by its `name` and gets an id), an `id` that names no item answers `422` `NOT_FOUND`. A `POST` ignores sent ids. Up to 150 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |
| `--hints` | `object` | No | Hints for the routing tool. Optional as a whole: every member is optional, and defaults are applied per member, also for a partial object. |
| `--hints.prompt` | `string` | No | Prompt of the routing tool. Not empty or whitespace-only. Server default when absent on create or replace (a replace sets it again); kept on a merge patch that omits it. `null` answers `422` at `/hints/prompt` (a verdict row on `:validate`). Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |

#### `parloa skills update-authentication`

Changes the skill on the draft with a JSON Merge Patch (RFC 7396). Never publishes. A field sent is set, an omitted one unchanged, objects merge, arrays are replaced whole with the part id rules. `null` clears an optional field without a default (`null` on `customer_identity` removes it); `null` on a required or defaulted field (`hints.prompt`, an `EXECUTE` step’s `fallback_target`, a `CODE` step’s `timeout_ms`) answers `422`. Read-only fields are ignored. The patched skill passes the validation of a `PUT`. A `CONNECTOR_TOOL` step the patch touches (it sends `connector_id`, `tool_name` or `input_mappings`, or adds one) is resolved again and needs read access to connectors (`403` `AUTH_ERROR` without it). Read-merge-write: the last write wins. Anything but `application/merge-patch+json` answers `415` with `Accept-Patch`. Only the faults the patch causes answer `422`: a fault the stored skill already has is not a row while the patched skill keeps its stored value; a changed value is validated in full, also when it fails the same way. A literal credential and an `ENV` value that is not one `{{env.<id>}}` reference are refused even when stored. A stored step timeout or retry value above its limit is kept while the patch leaves that value as stored, also when it changes other fields of the step.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The authentication skill. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa skills update-authentication-execution-step`

JSON Merge Patch (RFC 7396) of one execution step; the fields of the step's own type apply. Read-only fields are ignored (`id`, `type`, an `EVENT` step's server-owned fields); a patch on an `UNSUPPORTED` step changes nothing and answers `200`. Nested arrays are replaced whole. `null` clears an optional field without a default; `null` on a required or defaulted field (a `CODE` step's `timeout_ms`) answers `422`. A `CONNECTOR_TOOL` step is resolved again only when the patch sends `connector_id`, `tool_name` or `input_mappings`, which needs read access to connectors (`403` `AUTH_ERROR` without it). Every rule of the skill runs on the patched skill; rows for the execution step point into it, a fault elsewhere into the skill. The `ETag` and `If-Match` cover the execution step only.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills/{skill_id}/flows/{flow_id}/flow-steps/{flow_step_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The authentication skill. |
| `--flow-id` | `string (uuid)` | Yes | The authentication flow, server-minted (UUIDv7). |
| `--flow-step-id` | `string (uuid)` | Yes | The authentication flow step. Unique within the skill; a step id under another flow than the one in the path answers `404`. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa skills update-authentication-flow`

JSON Merge Patch (RFC 7396) of one flow. A sent `id` is ignored. `name` is set; `flow_conditions` and `flow_steps` are each replaced whole; `outcome_messages` is merged: a message the patch leaves out keeps its stored text, and `null` on a message clears that message only; `flow_steps` adds, removes and reorders steps with the step id rule, and a step’s execution steps follow the array id rule. `null` clears `flow_conditions` or `outcome_messages`; `null` on `name` or `flow_steps` answers `422`. A `CONNECTOR_TOOL` execution step the patch touches is resolved again and needs read access to connectors (`403` `AUTH_ERROR` without it). The skill after the change passes the validation of a `PUT`: a removed step another step targets, or whose output is the customer identity, makes it invalid (`422`). Rows for the flow point into it; a fault elsewhere into the skill. The `ETag` and `If-Match` cover the flow only. A flow `name` or flow step `id` another stored flow already has answers `409` `CONFLICT_ERROR`, one row `CONFLICT` at `""` with `params.name` and `params.existing_authentication_flow_id` or `params.existing_flow_step_id`, after a body the route cannot read (`400`, such as one that is not a JSON object) and before any other fault of the body (`422`, a refused `null` included); a repeat inside this body is `422` `UNIQUE_ITEMS`.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills/{skill_id}/flows/{flow_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The authentication skill. |
| `--flow-id` | `string (uuid)` | Yes | The authentication flow, server-minted (UUIDv7). |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa skills update-authentication-flow-step`

JSON Merge Patch (RFC 7396) of one step. `id` and `type` are read-only and ignored. `name` and `fallback_target` are set, `routes` replaced whole; on `COLLECT`, `collect_config` is merged; on `EXECUTE`, `execution_steps` (array id rule; a stored `UNSUPPORTED` step sent back as `{ "id", "type": "UNSUPPORTED" }` is kept) and `route_variables` are replaced whole. `null` on an `EXECUTE` step’s `fallback_target` or another required or defaulted field answers `422`. A `CONNECTOR_TOOL` step the patch touches is resolved again and needs read access to connectors (`403` `AUTH_ERROR` without it). The skill after the change passes the validation of a `PUT`; rows for the step point into it, a fault elsewhere into the skill. The `ETag` and `If-Match` cover the step only.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills/{skill_id}/flows/{flow_id}/flow-steps/{flow_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The authentication skill. |
| `--flow-id` | `string (uuid)` | Yes | The authentication flow, server-minted (UUIDv7). |
| `--flow-step-id` | `string (uuid)` | Yes | The authentication flow step. Unique within the skill; a step id under another flow than the one in the path answers `404`. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa skills update-custom`

Changes the skill on the draft with a JSON Merge Patch (RFC 7396). Never publishes. A field sent is set, an omitted one unchanged, objects merge, arrays are replaced whole with the part id rule (an unknown part `id` answers `422` row `NOT_FOUND`). `null` clears `icon_name`, `instructions` or `tools`; `null` on `name` or on a field with a server default answers `422`. Read-only fields are ignored. A `CONNECTOR` tool sent without `connector_id` keeps its stored connector. A connector part the patch touches (it sends `connector_id`, `tool_name` or `input_mappings`, or adds a `CONNECTOR_TOOL` step) is resolved again and needs read access to connectors (`403` `AUTH_ERROR` without it); a patch that touches none makes no connector lookup. The patched skill passes the validation of a `PUT`. The patch applies to the skill as stored when the request runs, so an edit another client made before it is kept. Anything but `application/merge-patch+json` answers `415` with `Accept-Patch`. Only the faults the patch causes answer `422`: a fault the stored skill already has is not a row while the patched skill keeps its stored value; a changed value is validated in full, also when it fails the same way. A literal credential and an `ENV` value that is not one `{{env.<id>}}` reference are refused even when stored. A stored step timeout or retry value above its limit is kept while the patch leaves that value as stored, also when it changes other fields of the step.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/custom-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The custom skill. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa skills update-custom-tool`

JSON Merge Patch (RFC 7396) of one tool; the fields of the tool's stored type apply and `type` is read-only. `execution_steps` and the other arrays are replaced whole (part id rule, `UNSUPPORTED` step rules); `hints` merges. `null` clears an optional field without a default; `null` on `tool_name` or a field with a server default answers `422`. A `CONNECTOR` tool keeps its connector without `connector_id`; a patch that sends `connector_id`, `tool_name` or `input_mappings` resolves it again and needs read access to connectors (`403` `AUTH_ERROR` without it). The tool’s stored values outside the model are kept. Rows point into the tool. The `ETag` and `If-Match` cover the tool only. A `tool_name` another stored tool already has answers `409` `CONFLICT_ERROR`, one row `CONFLICT` at `""` with `params.name` and `params.existing_tool_id`, after a body the route cannot read (`400`, such as one that is not a JSON object) and before any other fault of the body (`422`, a refused `null` included); a repeat inside this body is `422` `UNIQUE_ITEMS`.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/custom-skills/{skill_id}/tools/{tool_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The custom skill. |
| `--tool-id` | `string (uuid)` | Yes | The tool. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa skills update-custom-tool-execution-step`

JSON Merge Patch (RFC 7396) of one step of the tool in the path; the fields of the step's own type apply. Read-only fields are ignored (`id`, `type`, an `EVENT` step's server-owned fields); a patch on an `UNSUPPORTED` step changes nothing and answers `200`. Nested arrays are replaced whole. `null` clears an optional field without a default; `null` on a required or defaulted field (a `CODE` step's `timeout_ms`) answers `422`. A `CONNECTOR_TOOL` step is resolved again only when the patch sends `connector_id`, `tool_name` or `input_mappings`, which needs read access to connectors (`403` `AUTH_ERROR` without it). Every rule of the skill runs on the patched skill; rows point into the step.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/custom-skills/{skill_id}/tools/{tool_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The custom skill. |
| `--tool-id` | `string (uuid)` | Yes | The tool holding the step. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa skills update-hangup`

Changes the skill on the draft with a JSON Merge Patch (RFC 7396). Never publishes. Writable: `hints.prompt`, `hints.hangup_message`, `pre_execution_steps`, `post_execution_steps`. `hints` merges recursively; each chain is replaced whole with the step id rule. `null` on `hints.prompt` or a chain answers `422`; `null` on `hints.hangup_message` clears it. Read-only fields are ignored. The merged result is checked as a `PUT` would check it; only changed top-level fields are written; the last write wins. A `CONNECTOR_TOOL` step the patch touches (it sends `connector_id`, `tool_name` or `input_mappings`, or adds one) is resolved again and needs read access to connectors (`403` `AUTH_ERROR` without it); a patch that touches none makes no connector lookup. Anything but `application/merge-patch+json` answers `415` with `Accept-Patch`. Only the faults the patch causes answer `422`: a fault the stored skill already has is not a row while the patched skill keeps its stored value; a changed value is validated in full, also when it fails the same way. A literal credential and an `ENV` value that is not one `{{env.<id>}}` reference are refused even when stored. A stored step timeout or retry value above its limit is kept while the patch leaves that value as stored, also when it changes other fields of the step.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/hangup-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The hangup skill. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa skills update-hangup-execution-step`

JSON Merge Patch (RFC 7396) of one step, in whichever chain holds it; the fields of the step's own type apply and `type` cannot change here. Read-only fields are ignored (`id`, `type`, an `EVENT` step's server-owned fields); a patch on an `UNSUPPORTED` step changes nothing and answers `200`. Nested arrays are replaced whole. `null` clears an optional field without a default; `null` on a required or defaulted field (a `CODE` step's `timeout_ms`) answers `422`. The result is validated as a `PUT` of the whole skill (step `name` unique in its chain: a name another step of the chain already has answers `409` `CONFLICT_ERROR`, row `CONFLICT` at `""`, `params: { name, existing_execution_step_id }`); rows for the step point into it, a fault elsewhere into the skill. `input_parameters` is re-derived, so the skill's `ETag` changes but a sibling step's does not. A `CONNECTOR_TOOL` step is resolved again only when the patch sends `connector_id`, `tool_name` or `input_mappings`, which needs read access to connectors (`403` `AUTH_ERROR` without it). A stale `If-Match` whose change is already stored answers `200`.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/hangup-skills/{skill_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The hangup skill. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa skills update-knowledge`

JSON Merge Patch (RFC 7396) on the agent blueprint draft: the patch is applied to the current skill, the merged result is checked as a replace would check it, and only the changed top-level fields are written. Knowledge has no item routes: `collection_ids` and `attribute_filters` are replaced whole here. `null` clears an optional field without a default; `null` on `name`, `instructions`, `tool_name`, `description`, `embedding_model`, `similarity_threshold`, `source_chunk_amount`, `hints` or `hints.intermediate_message` answers `422`. An omitted `description` or `embedding_model` keeps the stored value; an omitted `instructions` keeps the stored instructions, or their absence. Read-only fields are ignored. The media type is checked before parsing; anything but `application/merge-patch+json` answers `415` with `Accept-Patch`. `If-Match` as on replace. A change landing between read and write is lost (last write wins). Only the faults the patch causes answer `422`: a fault the stored skill already has is not a row while the patched skill keeps its stored value; a changed value is validated in full, also when it fails the same way. A literal credential and an `ENV` value that is not one `{{env.<id>}}` reference are refused even when stored. A stored step timeout or retry value above its limit is kept while the patch leaves that value as stored, also when it changes other fields of the step.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/knowledge-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The knowledge skill. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa skills update-routing`

Changes the skill on the draft with a JSON Merge Patch (RFC 7396). Never publishes. A field sent is set, an omitted one unchanged, objects merge, arrays (`destinations`, `configurations` and, inside a configuration, `headers`, `fallback_numbers`, `variables` and the step arrays) are replaced whole with the part id rule; every item of a sent `configurations` array carries its `id` (`422` `REQUIRED`). `null` clears an optional field without a default; `null` on a required or defaulted field (`hints.prompt`, a `CODE` step’s `timeout_ms`) answers `422`. Read-only fields are ignored. The patched skill passes the validation of a `PUT`; a changed configuration `type` must fit its branch. A `CONNECTOR_TOOL` step the patch touches (it sends `connector_id`, `tool_name` or `input_mappings`, or adds one) is resolved again and needs read access to connectors (`403` `AUTH_ERROR` without it); a patch that touches none makes no connector lookup. Read-merge-write: the last write wins. Anything but `application/merge-patch+json` answers `415` with `Accept-Patch`. Only the faults the patch causes answer `422`: a fault the stored skill already has is not a row while the patched skill keeps its stored value; a changed value is validated in full, also when it fails the same way. A literal credential and an `ENV` value that is not one `{{env.<id>}}` reference are refused even when stored. A stored step timeout or retry value above its limit is kept while the patch leaves that value as stored, also when it changes other fields of the step.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa skills update-routing-configuration`

JSON Merge Patch (RFC 7396) of one routing configuration. `id` is read-only once stored: a sent `id` is ignored. `headers`, `fallback_numbers`, `variables`, `pre_execution_steps` and `post_execution_steps` are replaced whole; steps follow the part id rule and a stored `UNSUPPORTED` step sent back as `{ "id", "type": "UNSUPPORTED" }` is kept. `type` may change: the merged configuration must fit the new branch (a stored `caller_id` is not kept on `REFER` or `BYE`; destinations on `INVITE` or `REFER` need `sip_uri`). `null` clears `variables`, a step array or `caller_id`; `null` on a required field answers `422`. Stored values outside the model are kept. A `CONNECTOR_TOOL` step the patch touches is resolved again and needs read access to connectors (`403` `AUTH_ERROR` without it). Rows for the configuration point into it; a fault elsewhere (a destination that now lacks its `sip_uri`) reads pointer `""` with its place in the skill as `params.at`. The `ETag` and `If-Match` cover the configuration only. A value another stored part of the skill already has answers `409` `CONFLICT_ERROR`, one row `CONFLICT` at `""` with `params.name` and `params.existing_<resource>_id`, after a body the route cannot read (`400`, such as one that is not a JSON object) and before any other fault of the body (`422`, a refused `null` included); a repeat inside this body is `422` `UNIQUE_ITEMS`.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}/configurations/{configuration_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--configuration-id` | `string` | Yes | The routing configuration. Chosen by the client (any string, for example `rc-invite`), unique within the skill and immutable once stored; a collection `POST` without `id` gets a server UUID. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa skills update-routing-destination`

JSON Merge Patch (RFC 7396) of one destination. A sent `id` is ignored. `null` clears `sip_uri` or `variables`; `null` on a required field answers `422`. Stored values outside the model are kept. The skill after the change is validated like a `PUT`, and only the faults the change causes refuse it; rows for the destination point into it (`/name`), a fault elsewhere reads pointer `""` with its place in the skill as `params.at`. The `ETag` and `If-Match` cover the destination only. A `name` another stored destination already has answers `409` `CONFLICT_ERROR`, one row `CONFLICT` at `""` with `params.name` and `params.existing_destination_id`, after a body the route cannot read (`400`, such as one that is not a JSON object) and before any other fault of the body (`422`, a refused `null` included); a repeat inside this body is `422` `UNIQUE_ITEMS`.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}/destinations/{destination_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--destination-id` | `string (uuid)` | Yes | The destination. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa skills update-routing-execution-step`

JSON Merge Patch (RFC 7396) of one step in either chain of the configuration in the path; the fields of the step's own type apply. Read-only fields are ignored (`id`, `type`, an `EVENT` step's server-owned fields); a patch on an `UNSUPPORTED` step changes nothing and answers `200`. Nested arrays are replaced whole. `null` clears an optional field without a default; `null` on a required or defaulted field (a `CODE` step's `timeout_ms`) answers `422`. A `CONNECTOR_TOOL` step is resolved again only when the patch sends `connector_id`, `tool_name` or `input_mappings`, which needs read access to connectors (`403` `AUTH_ERROR` without it). Every rule of the skill runs on the patched skill, and only the faults the change causes refuse it; rows for the step point into it, a fault elsewhere reads pointer `""` with its place in the skill as `params.at`.

**Permission sets:** Agent builder (recommended), Test runner.

`PATCH /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}/configurations/{configuration_id}/execution-steps/{execution_step_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--configuration-id` | `string` | Yes | The routing configuration. Chosen by the client (any string, for example `rc-invite`), unique within the skill and immutable once stored; a collection `POST` without `id` gets a server UUID. |
| `--execution-step-id` | `string (uuid)` | Yes | The execution step. |
| `--idempotency-key` | `string` | No | Accepted and ignored: this operation leaves the same state when repeated, so a retry needs no key and no answer is kept. A retried `DELETE` whose first attempt succeeded answers `404`. |
| `--if-match` | `string` | No | Optional. A strong `ETag` from a previous v1 response. The write runs only if the object still has it; if not and the request would change it, the answer is `412` with the current `ETag`. Judged before the write validates the body, so a stale tag answers `412` also for a body with faults; a body the route cannot read (not a JSON object) answers `400` instead; a `null` on a required or defaulted field is a fault of the body, so a stale tag answers `412` for it too when the rest of the request would change the object; a request whose only change is such a `null` answers `422`. A request that would change nothing (a retry whose change is already stored) answers `200` with the current resource. Without it, the last write wins. The check runs against the API's own read of the stored resource. The check is not atomic with the save, so a write that lands between that read and the save can still be overwritten. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--body` | `PATH|@PATH|\@LITERAL|-` | Yes | Request body (Content-Type: `application/merge-patch+json`) from a file path, or `-` to read from stdin |

#### `parloa skills validate-authentication`

Checks the body as a create would, with the same server defaults and validation, and stores nothing; no draft is created. A sent `id` is ignored, as on the create; a dry run of a replace is `POST …/authentication-skills/{skill_id}:validate`. When the agent blueprint already has an authentication skill, the verdict holds the row the create's `409` carries as its first row (pointer `""`, code `CONFLICT`, `params: { name: AUTHENTICATION, existing_skill_id }`), then any `null` rows, then the body's other rows, judged as if the `null` fields were not sent; the check reads the agent blueprint at the time of the dry run, so a concurrent create can still win the place. Every configuration fault, including `null` on a required or defaulted field, is a row in a `200` verdict. `400` only for a request that cannot be read (not a JSON object, `version` on the query); `404` only for an unknown agent blueprint. When the body carries a `CONNECTOR_TOOL` execution step, read access to connectors is also needed (`403` `AUTH_ERROR` without it). No `If-Match`. A retry with the same `Idempotency-Key` replays a first answer below `400`; the key reused for another request answers `409`.

`:validate` is a custom method: a dry run creates nothing and has no state, id or lifecycle to read back, so no resource represents it.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills:validate`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--customer-identity` | `object` | No | v0 `identity_key`. Optional, no default. `null` on a merge patch removes the customer identity. |
| `--customer-identity.output-parameter-name` | `string` | No | Must name an output parameter the skill produces (`UNDECLARED_VARIABLE`). Not a reserved JavaScript property name, a key the authentication runtime reserves, a system variable (a platform-supplied value cannot identify a caller), a header or platform-context name in any letter case (`authorization`, `tenant_id`, `api_key`, …), or a name starting with `__` (`RESERVED`). Must not come from a collect step, a sensitive step or an unstable identifier (`FORBIDDEN_REFERENCE`). |
| `--flows` | `object[]` | No | Default `[]`. Array id rule: on `POST` sent flow ids are ignored and new ones minted; on `PUT` and `PATCH` an existing `id` keeps the flow, a missing `id` makes a new flow that takes nothing from a stored flow of the same `name` (only a stored flow that reads without `id` is continued by its `name` and gets an id), an `id` that names no flow answers `422` (row code `NOT_FOUND` at the `id`). Flow names are unique within the skill (`UNIQUE_ITEMS`). Up to 100 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |
| `--hints` | `object` | No | Hints of the authentication tool. Optional as a whole; defaults are applied per member, also for a partial object. Preview fields: a value sent for them is ignored and a stored one is kept. |
| `--hints.prompt` | `string` | No | The skill's instructions. Not empty or whitespace-only (`MIN_LENGTH`). Server default (the instruction to use the authenticate_caller tool) when absent on create or replace; a replace sets it again, a merge patch that leaves it out keeps the stored value. `null` answers `422` at `/hints/prompt` (a verdict row on `:validate`). Reads return the stored value. Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |

#### `parloa skills validate-authentication-replace`

Checks the body as a `PUT` of it on the stored skill would, and stores nothing. What the stored skill holds counts as on the replace: a part `id` keeps its stored part, an unknown part `id` is a row `NOT_FOUND`, a value accepted only where it is stored (a withdrawn value, a plain-http URL, a stored preview value, a stored name the safe name rule refuses) is accepted at its stored place, and server-owned and stored values outside the model carry forward. Always `200` for a body the route can read: the verdict is `{ valid, errors }`, with the rows the `PUT` would answer with (at most 25), `null` on a required or defaulted field included, and one `MAX_ITEMS` row at `""` for more than 100 distinct referenced ids of one kind. `400` only for a request that cannot be read (not JSON, not an object, `version` on the query). `404` for an unknown agent blueprint, or a skill id that names no authentication skill on it (another type and another tenant included). When the body carries a `CONNECTOR_TOOL` execution step, read access to connectors is also needed (`403` `AUTH_ERROR` without it). A stored MCP Call sent back as its `CONNECTOR_TOOL` step with `connector_id`, `tool_name` and `input_mappings` unchanged is kept without a lookup and, where MCP Calls are not enabled for the tenant, needs no such access.

`:validate` is a custom method: a dry run creates nothing and has no state, id or lifecycle to read back, so no resource represents it.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/authentication-skills/{skill_id}:validate`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--skill-id` | `string (uuid)` | Yes | The authentication skill. |
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--customer-identity` | `object` | No | v0 `identity_key`. Optional, no default. `null` on a merge patch removes the customer identity. |
| `--customer-identity.output-parameter-name` | `string` | No | Must name an output parameter the skill produces (`UNDECLARED_VARIABLE`). Not a reserved JavaScript property name, a key the authentication runtime reserves, a system variable (a platform-supplied value cannot identify a caller), a header or platform-context name in any letter case (`authorization`, `tenant_id`, `api_key`, …), or a name starting with `__` (`RESERVED`). Must not come from a collect step, a sensitive step or an unstable identifier (`FORBIDDEN_REFERENCE`). |
| `--flows` | `object[]` | No | Default `[]`. Array id rule: on `POST` sent flow ids are ignored and new ones minted; on `PUT` and `PATCH` an existing `id` keeps the flow, a missing `id` makes a new flow that takes nothing from a stored flow of the same `name` (only a stored flow that reads without `id` is continued by its `name` and gets an id), an `id` that names no flow answers `422` (row code `NOT_FOUND` at the `id`). Flow names are unique within the skill (`UNIQUE_ITEMS`). Up to 100 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |
| `--hints` | `object` | No | Hints of the authentication tool. Optional as a whole; defaults are applied per member, also for a partial object. Preview fields: a value sent for them is ignored and a stored one is kept. |
| `--hints.prompt` | `string` | No | The skill's instructions. Not empty or whitespace-only (`MIN_LENGTH`). Server default (the instruction to use the authenticate_caller tool) when absent on create or replace; a replace sets it again, a merge patch that leaves it out keeps the stored value. `null` answers `422` at `/hints/prompt` (a verdict row on `:validate`). Reads return the stored value. Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |

#### `parloa skills validate-custom`

Checks the body as a create would, with the same server defaults, connector lookups and validation, and stores nothing; no draft is created. Always `200` for a body the route can read: the verdict is `{ valid, errors }`, with the rows a create would answer with, `null` on a required or defaulted field included, and one `MAX_ITEMS` row at `""` for more than 100 distinct referenced ids of one kind. A sent `id` is ignored, as on the create; a dry run of a replace is `POST …/custom-skills/{skill_id}:validate`. `400` only for a request that cannot be read (not JSON, not an object, `version` on the query). `404` only for an unknown agent blueprint. When the body has a `CONNECTOR` tool or a `CONNECTOR_TOOL` step, read access to connectors is also needed (`403` `AUTH_ERROR` without it).

`:validate` is a custom method: a dry run creates nothing and has no state, id or lifecycle to read back, so no resource represents it.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/custom-skills:validate`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--icon-name` | `string` | No | Up to 64 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. |
| `--instructions` | `string` | No | Optional, no server default. Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. |
| `--name` | `string` | Yes | Shown in Studio and advertised to the model. Not blank. Must not contain `<`, `>`, `"`, a backtick or an ASCII control character (`PATTERN`, `params.pattern` this field’s `pattern`); any other character, in any script, is allowed. A value the skill or hook already stores is accepted when sent back unchanged. String fields are returned as stored. Apply output encoding for your rendering context before you display them. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |
| `--tools` | `string[]` | No | Default `[]`. Replaced whole on `PUT` and `PATCH`, with the part id rule. `tool_name` unique within the skill (`422` row `UNIQUE_ITEMS` at `/tools/{i}/tool_name`). Up to 128 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |

#### `parloa skills validate-custom-replace`

Checks the body as a `PUT` of it on the stored skill would, and stores nothing. What the stored skill holds counts as on the replace: a part `id` keeps its stored part, an unknown part `id` is a row `NOT_FOUND`, a value accepted only where it is stored (a withdrawn value, a plain-http URL, a stored preview value, a stored name the safe name rule refuses) is accepted at its stored place, and server-owned and stored values outside the model carry forward. Always `200` for a body the route can read: the verdict is `{ valid, errors }`, with the rows the `PUT` would answer with (at most 25), `null` on a required or defaulted field included, and one `MAX_ITEMS` row at `""` for more than 100 distinct referenced ids of one kind. `400` only for a request that cannot be read (not JSON, not an object, `version` on the query). `404` for an unknown agent blueprint, or a skill id that names no custom skill on it (another type and another tenant included). When the body has a `CONNECTOR` tool or a `CONNECTOR_TOOL` step, read access to connectors is also needed (`403` `AUTH_ERROR` without it). A stored MCP Call sent back as its `CONNECTOR_TOOL` step with `connector_id`, `tool_name` and `input_mappings` unchanged is kept without a lookup and, where MCP Calls are not enabled for the tenant, needs no such access.

`:validate` is a custom method: a dry run creates nothing and has no state, id or lifecycle to read back, so no resource represents it.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/custom-skills/{skill_id}:validate`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--skill-id` | `string (uuid)` | Yes | The custom skill. |
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--icon-name` | `string` | No | Up to 64 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. |
| `--instructions` | `string` | No | Optional, no server default. Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. |
| `--name` | `string` | Yes | Shown in Studio and advertised to the model. Not blank. Must not contain `<`, `>`, `"`, a backtick or an ASCII control character (`PATTERN`, `params.pattern` this field’s `pattern`); any other character, in any script, is allowed. A value the skill or hook already stores is accepted when sent back unchanged. String fields are returned as stored. Apply output encoding for your rendering context before you display them. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |
| `--tools` | `string[]` | No | Default `[]`. Replaced whole on `PUT` and `PATCH`, with the part id rule. `tool_name` unique within the skill (`422` row `UNIQUE_ITEMS` at `/tools/{i}/tool_name`). Up to 128 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |

#### `parloa skills validate-hangup`

Checks the body as a create would, with the same server defaults, connector lookups and validation, and stores nothing; no draft is created. Always `200` for a body the route can read: the verdict is `{ valid, errors }`, with the rows a create would answer with, `null` on a defaulted field included, and one `MAX_ITEMS` row at `""` for more than 100 distinct referenced ids of one kind. A sent `id` is ignored, as on the create; a dry run of a replace is `POST …/hangup-skills/{skill_id}:validate`. When the agent blueprint already has a hangup skill, the verdict holds the row the create's `409` carries as its first row (pointer `""`, code `CONFLICT`, `params: { name: HANGUP, existing_skill_id }`), then any `null` rows, then the body's other rows, judged as if the `null` fields were not sent; the check reads the agent blueprint at the time of the dry run, so a concurrent create can still win the place. `400` only for a request that cannot be read (not a JSON object, `version` on the query). `404` only for an unknown or malformed agent blueprint id; `409` only for an `Idempotency-Key` reused for another request or still running; no `422`, no `ETag`. When the body carries a `CONNECTOR_TOOL` step, since every connector step is resolved, read access to connectors is also needed (`403` `AUTH_ERROR` without it).

`:validate` is a custom method: a dry run creates nothing and has no state, id or lifecycle to read back, so no resource represents it.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/hangup-skills:validate`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--hints` | `object` | No | Writable hints of a hangup skill; both members optional. On a merge patch `hints` merges recursively. |
| `--hints.hangup-message` | `string` | No | The goodbye the caller hears. Optional, no default. While no value is stored, a fallback goodbye plays: `Goodbye.` on skills created through v1. A replace that omits it clears it; `null` counts as absent on `POST` and `PUT` and clears it on `PATCH`. Up to 2,048 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. |
| `--hints.prompt` | `string` | No | The instructions for when the agent ends the call, served as the `hang_up` MCP prompt. Optional; when absent on create or replace (also per field when a partial `hints` object is sent) the server stores the default; a merge patch that omits it keeps the stored value. Not blank or whitespace only (`422`). `null` answers `422`. Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |
| `--post-execution-steps` | `string[]` | No | Runs after the goodbye and before the call termination request, in stored order. Steps are added, removed and reordered here, where the position is explicit. Default `[]`; `null` answers `422`. Accepts `HTTP_REQUEST`, `CODE`, `EVENT` and `CONNECTOR_TOOL` (marketplace connectors; a stored MCP Call sent back with its `connector_id`, `tool_name` and `input_mappings` unchanged is kept, while a new step on an MCP connector, or one whose `connector_id`, `tool_name` or `input_mappings` change, answers `422` `NOT_ENABLED`, with no `params`, at `…/connector_id` where MCP Calls are not enabled for the tenant). Step id rule: a `POST` ignores sent step ids; on `PUT` and `PATCH` an existing id keeps it (also when the step moves to the other chain), no id means new, an unknown id is `422` row code `NOT_FOUND`. `{ id, type: UNSUPPORTED }` keeps a stored unsupported step unchanged at that position; leaving it out removes it; it cannot be created. Step `name` unique within the chain (`422`, `UNIQUE_ITEMS` at the later step's `/name`). REST `request.url` is https only (`FORMAT`, `params.schemes: ["https"]`); credentials as literals in headers, query parameters or `FIXED`/`ENV` variables, or as key text beside a placeholder, are refused (`SECRET_VALUE_LEAK`); credentials go through `SECRET` input variables. Up to 50 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |
| `--pre-execution-steps` | `string[]` | No | Runs before the goodbye, in stored order. Steps are added, removed and reordered here, where the position is explicit. Default `[]`; `null` answers `422`. Accepts `HTTP_REQUEST`, `CODE`, `EVENT` and `CONNECTOR_TOOL` (marketplace connectors; a stored MCP Call sent back with its `connector_id`, `tool_name` and `input_mappings` unchanged is kept, while a new step on an MCP connector, or one whose `connector_id`, `tool_name` or `input_mappings` change, answers `422` `NOT_ENABLED`, with no `params`, at `…/connector_id` where MCP Calls are not enabled for the tenant). Step id rule: a `POST` ignores sent step ids; on `PUT` and `PATCH` an existing id keeps it (also when the step moves to the other chain), no id means new, an unknown id is `422` row code `NOT_FOUND`. `{ id, type: UNSUPPORTED }` keeps a stored unsupported step unchanged at that position; leaving it out removes it; it cannot be created. Step `name` unique within the chain (`422`, `UNIQUE_ITEMS` at the later step's `/name`). REST `request.url` is https only (`FORMAT`, `params.schemes: ["https"]`); credentials as literals in headers, query parameters or `FIXED`/`ENV` variables, or as key text beside a placeholder, are refused (`SECRET_VALUE_LEAK`); credentials go through `SECRET` input variables. Up to 50 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |

#### `parloa skills validate-hangup-replace`

Checks the body as a `PUT` of it on the stored skill would, and stores nothing. What the stored skill holds counts as on the replace: a part `id` keeps its stored part, an unknown part `id` is a row `NOT_FOUND`, a value accepted only where it is stored (a withdrawn value, a plain-http URL, a stored preview value, a stored name the safe name rule refuses) is accepted at its stored place, and server-owned and stored values outside the model carry forward. Always `200` for a body the route can read: the verdict is `{ valid, errors }`, with the rows the `PUT` would answer with (at most 25), `null` on a required or defaulted field included, and one `MAX_ITEMS` row at `""` for more than 100 distinct referenced ids of one kind. `400` only for a request that cannot be read (not JSON, not an object, `version` on the query). `404` for an unknown agent blueprint, or a skill id that names no hangup skill on it (another type and another tenant included). When a chain holds a `CONNECTOR_TOOL` step, read access to connectors is also needed (`403` `AUTH_ERROR` without it). A stored MCP Call sent back as its `CONNECTOR_TOOL` step with `connector_id`, `tool_name` and `input_mappings` unchanged is kept without a lookup and, where MCP Calls are not enabled for the tenant, needs no such access.

`:validate` is a custom method: a dry run creates nothing and has no state, id or lifecycle to read back, so no resource represents it.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/hangup-skills/{skill_id}:validate`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--skill-id` | `string (uuid)` | Yes | The hangup skill. |
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--hints` | `object` | No | Writable hints of a hangup skill; both members optional. On a merge patch `hints` merges recursively. |
| `--hints.hangup-message` | `string` | No | The goodbye the caller hears. Optional, no default. While no value is stored, a fallback goodbye plays: `Goodbye.` on skills created through v1. A replace that omits it clears it; `null` counts as absent on `POST` and `PUT` and clears it on `PATCH`. Up to 2,048 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. |
| `--hints.prompt` | `string` | No | The instructions for when the agent ends the call, served as the `hang_up` MCP prompt. Optional; when absent on create or replace (also per field when a partial `hints` object is sent) the server stores the default; a merge patch that omits it keeps the stored value. Not blank or whitespace only (`422`). `null` answers `422`. Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |
| `--post-execution-steps` | `string[]` | No | Runs after the goodbye and before the call termination request, in stored order. Steps are added, removed and reordered here, where the position is explicit. Default `[]`; `null` answers `422`. Accepts `HTTP_REQUEST`, `CODE`, `EVENT` and `CONNECTOR_TOOL` (marketplace connectors; a stored MCP Call sent back with its `connector_id`, `tool_name` and `input_mappings` unchanged is kept, while a new step on an MCP connector, or one whose `connector_id`, `tool_name` or `input_mappings` change, answers `422` `NOT_ENABLED`, with no `params`, at `…/connector_id` where MCP Calls are not enabled for the tenant). Step id rule: a `POST` ignores sent step ids; on `PUT` and `PATCH` an existing id keeps it (also when the step moves to the other chain), no id means new, an unknown id is `422` row code `NOT_FOUND`. `{ id, type: UNSUPPORTED }` keeps a stored unsupported step unchanged at that position; leaving it out removes it; it cannot be created. Step `name` unique within the chain (`422`, `UNIQUE_ITEMS` at the later step's `/name`). REST `request.url` is https only (`FORMAT`, `params.schemes: ["https"]`); credentials as literals in headers, query parameters or `FIXED`/`ENV` variables, or as key text beside a placeholder, are refused (`SECRET_VALUE_LEAK`); credentials go through `SECRET` input variables. Up to 50 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |
| `--pre-execution-steps` | `string[]` | No | Runs before the goodbye, in stored order. Steps are added, removed and reordered here, where the position is explicit. Default `[]`; `null` answers `422`. Accepts `HTTP_REQUEST`, `CODE`, `EVENT` and `CONNECTOR_TOOL` (marketplace connectors; a stored MCP Call sent back with its `connector_id`, `tool_name` and `input_mappings` unchanged is kept, while a new step on an MCP connector, or one whose `connector_id`, `tool_name` or `input_mappings` change, answers `422` `NOT_ENABLED`, with no `params`, at `…/connector_id` where MCP Calls are not enabled for the tenant). Step id rule: a `POST` ignores sent step ids; on `PUT` and `PATCH` an existing id keeps it (also when the step moves to the other chain), no id means new, an unknown id is `422` row code `NOT_FOUND`. `{ id, type: UNSUPPORTED }` keeps a stored unsupported step unchanged at that position; leaving it out removes it; it cannot be created. Step `name` unique within the chain (`422`, `UNIQUE_ITEMS` at the later step's `/name`). REST `request.url` is https only (`FORMAT`, `params.schemes: ["https"]`); credentials as literals in headers, query parameters or `FIXED`/`ENV` variables, or as key text beside a placeholder, are refused (`SECRET_VALUE_LEAK`); credentials go through `SECRET` input variables. Up to 50 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |

#### `parloa skills validate-knowledge`

Checks the body as a create would, and stores nothing. A sent `id` is ignored, as on the create; a dry run of a replace is `POST …/knowledge-skills/{skill_id}:validate`. Defaults are applied as on a create before judging; `null` on a required or defaulted field is a verdict row, not a `422`. Answers `400` only for a request it cannot read; `404` only for an unknown or malformed agent blueprint id. No `409`, no `422`, no `ETag`.

`:validate` is a custom method: a dry run creates nothing and has no state, id or lifecycle to read back, so no resource represents it.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/knowledge-skills:validate`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--attribute-filters` | `string[]` | No | Attribute filters applied to the search. Replaced whole on replace and merge patch; entries carry no ids. `null` counts as absent. Up to 50 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. Refused (`MIN_ITEMS`): a knowledge skill with no search source — an empty or absent `collection_ids` and an empty or absent `attribute_filters` both — whose search silently retrieves nothing, also when its stored copy already had none: one row at `collection_ids`, `params.limit` 1. |
| `--collection-ids` | `string[]` | No | Knowledge collections to search. At most 500, no repeats (row `UNIQUE_ITEMS` at the repeat). Replaced whole on replace and merge patch. A skill with neither a collection nor an attribute filter retrieves nothing at runtime: the knowledge search answers it with no results and no error. Such a skill is almost never intended, so a write refuses it and `:validate` reports it, also when the stored skill already had no source. `null` counts as absent. Refused (`MIN_ITEMS`): a knowledge skill with no search source — an empty or absent `collection_ids` and an empty or absent `attribute_filters` both — whose search silently retrieves nothing, also when its stored copy already had none: one row at `collection_ids`, `params.limit` 1. Refused (`NOT_FOUND`): a `collection_ids` entry naming no knowledge collection of the tenant (`params.resource: knowledge_collection`); an outage of the knowledge lookup fails the request. |
| `--description` | `string` | No | The agent-facing text of the knowledge search tool; the model reads it to decide when to search (the runtime appends the discovery-tool sentence when attribute filters need it). 1 to 1024 characters, not blank. Optional; a create or replace without it stores the default sentence. `null` answers `422`. |
| `--embedding-model` | `string` | No | Embedding model id. Documented values: `text-embedding-ada-002`, `text-embedding-3-large`; validated against them (refused with row code `ENUM` and `allowed_values`), but not an OpenAPI enum: the external spelling is kept and the list may grow, so a client must accept values it does not know. Absent on create and replace stores `text-embedding-3-large`. A replace without it switches a skill stored with `text-embedding-ada-002`. Retrieval uses the stored model only where `text-embedding-3-large` is enabled for the tenant; elsewhere it uses `text-embedding-ada-002`, whatever is stored. So where it is enabled, the switch changes retrieval: retune thresholds (`similarity_threshold` about 0.7 → about 0.5). `null` answers `422`. Up to 256 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. |
| `--hints` | `object` | No | Hints of a knowledge skill. On a merge patch `hints` merges recursively. |
| `--hints.intermediate-message` | `string` | No | Message played while the search runs. Up to 500 characters; may be empty or only whitespace, which skips the configured message, except where a rule below refuses an empty or whitespace-only one. Optional, server default "Searching knowledge base..." applied per field when absent (also when a partial `hints` object is sent); `null` answers `422`. Refused (`MIN_LENGTH`): a knowledge `hints.intermediate_message` that is missing, empty or whitespace-only while the skill’s intermediate message mode, a preview setting the tenant is enabled for, plays the message verbatim; under any other mode, or with no mode, an empty or whitespace-only message is accepted. |
| `--instructions` | `string` | No | Instructions for the model. Not whitespace only. Optional; a create or replace without it stores the default instructions. A replace without it replaces the stored instructions with the default: send them to keep them. `null` answers `422`. Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |
| `--name` | `string` | Yes | Shown in Studio and advertised to the model. 1 to 64 characters, not whitespace only. Not unique. Must not contain `<`, `>`, `"`, a backtick or an ASCII control character (`PATTERN`, `params.pattern` this field’s `pattern`); any other character, in any script, is allowed. A value the skill or hook already stores is accepted when sent back unchanged. String fields are returned as stored. Apply output encoding for your rendering context before you display them. |
| `--ranking-method` | `string` | No | Absent on create and replace stores `DEFAULT`. `SEMANTIC` needs `search_type` `HYBRID`; `SEMANTIC` with `VECTOR` (or absent) is refused, never downgraded (row at `/ranking_method`, `INCOMPATIBLE_VALUES`). `null` counts as absent. |
| `--reranker-score-threshold` | `number` | No | 0 to 4. Applies when `ranking_method` is `SEMANTIC`. `null` counts as absent. |
| `--search-type` | `string` | No | Absent on create and replace stores `VECTOR`. `null` counts as absent. |
| `--similarity-threshold` | `number` | No | 0 to 1. Absent on create and replace stores 0.5. `null` answers `422`. |
| `--source-chunk-amount` | `integer` | No | 1 to 100. Absent on create and replace stores 4. `null` answers `422`. |
| `--tool-name` | `string` | No | Optional. When omitted, derived from the skill name: `query_knowledgebase__<name>`, at most 64 characters, or 60 with an `AGENT` attribute filter so the discovery tool name fits (also on replace). `null` answers `422`. With an `AGENT` attribute filter, the derived discovery tool name (`search_attribute_values…`) must also fit 64 characters (row `MAX_LENGTH`). Uniqueness across the agent blueprint is checked only at publish, not by any v1 route. Refused (`MAX_LENGTH`): a knowledge `tool_name` whose derived `search_attribute_values…` tool name exceeds 64 characters, when an `AGENT` filter makes the runtime offer that tool. |

#### `parloa skills validate-knowledge-replace`

Checks the body as a `PUT` of it on the stored skill would, and stores nothing. What the stored skill holds counts as on the replace: a value accepted only where it is stored (a withdrawn value, a stored preview value, a stored name the safe name rule refuses) is accepted, and server-owned and stored values outside the model carry forward. Always `200` for a body the route can read: the verdict is `{ valid, errors }`, with the rows the `PUT` would answer with (at most 25), `null` on a required or defaulted field included, and one `MAX_ITEMS` row at `""` for more than 100 distinct referenced ids of one kind. `400` only for a request that cannot be read (not JSON, not an object, `version` on the query). `404` for an unknown agent blueprint, or a skill id that names no knowledge skill on it (another type and another tenant included).

`:validate` is a custom method: a dry run creates nothing and has no state, id or lifecycle to read back, so no resource represents it.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/knowledge-skills/{skill_id}:validate`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--skill-id` | `string (uuid)` | Yes | The knowledge skill. |
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--attribute-filters` | `string[]` | No | Attribute filters applied to the search. Replaced whole on replace and merge patch; entries carry no ids. `null` counts as absent. Up to 50 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. Refused (`MIN_ITEMS`): a knowledge skill with no search source — an empty or absent `collection_ids` and an empty or absent `attribute_filters` both — whose search silently retrieves nothing, also when its stored copy already had none: one row at `collection_ids`, `params.limit` 1. |
| `--collection-ids` | `string[]` | No | Knowledge collections to search. At most 500, no repeats (row `UNIQUE_ITEMS` at the repeat). Replaced whole on replace and merge patch. A skill with neither a collection nor an attribute filter retrieves nothing at runtime: the knowledge search answers it with no results and no error. Such a skill is almost never intended, so a write refuses it and `:validate` reports it, also when the stored skill already had no source. `null` counts as absent. Refused (`MIN_ITEMS`): a knowledge skill with no search source — an empty or absent `collection_ids` and an empty or absent `attribute_filters` both — whose search silently retrieves nothing, also when its stored copy already had none: one row at `collection_ids`, `params.limit` 1. Refused (`NOT_FOUND`): a `collection_ids` entry naming no knowledge collection of the tenant (`params.resource: knowledge_collection`); an outage of the knowledge lookup fails the request. |
| `--description` | `string` | No | The agent-facing text of the knowledge search tool; the model reads it to decide when to search (the runtime appends the discovery-tool sentence when attribute filters need it). 1 to 1024 characters, not blank. Optional; a create or replace without it stores the default sentence. `null` answers `422`. |
| `--embedding-model` | `string` | No | Embedding model id. Documented values: `text-embedding-ada-002`, `text-embedding-3-large`; validated against them (refused with row code `ENUM` and `allowed_values`), but not an OpenAPI enum: the external spelling is kept and the list may grow, so a client must accept values it does not know. Absent on create and replace stores `text-embedding-3-large`. A replace without it switches a skill stored with `text-embedding-ada-002`. Retrieval uses the stored model only where `text-embedding-3-large` is enabled for the tenant; elsewhere it uses `text-embedding-ada-002`, whatever is stored. So where it is enabled, the switch changes retrieval: retune thresholds (`similarity_threshold` about 0.7 → about 0.5). `null` answers `422`. Up to 256 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. |
| `--hints` | `object` | No | Hints of a knowledge skill. On a merge patch `hints` merges recursively. |
| `--hints.intermediate-message` | `string` | No | Message played while the search runs. Up to 500 characters; may be empty or only whitespace, which skips the configured message, except where a rule below refuses an empty or whitespace-only one. Optional, server default "Searching knowledge base..." applied per field when absent (also when a partial `hints` object is sent); `null` answers `422`. Refused (`MIN_LENGTH`): a knowledge `hints.intermediate_message` that is missing, empty or whitespace-only while the skill’s intermediate message mode, a preview setting the tenant is enabled for, plays the message verbatim; under any other mode, or with no mode, an empty or whitespace-only message is accepted. |
| `--instructions` | `string` | No | Instructions for the model. Not whitespace only. Optional; a create or replace without it stores the default instructions. A replace without it replaces the stored instructions with the default: send them to keep them. `null` answers `422`. Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |
| `--name` | `string` | Yes | Shown in Studio and advertised to the model. 1 to 64 characters, not whitespace only. Not unique. Must not contain `<`, `>`, `"`, a backtick or an ASCII control character (`PATTERN`, `params.pattern` this field’s `pattern`); any other character, in any script, is allowed. A value the skill or hook already stores is accepted when sent back unchanged. String fields are returned as stored. Apply output encoding for your rendering context before you display them. |
| `--ranking-method` | `string` | No | Absent on create and replace stores `DEFAULT`. `SEMANTIC` needs `search_type` `HYBRID`; `SEMANTIC` with `VECTOR` (or absent) is refused, never downgraded (row at `/ranking_method`, `INCOMPATIBLE_VALUES`). `null` counts as absent. |
| `--reranker-score-threshold` | `number` | No | 0 to 4. Applies when `ranking_method` is `SEMANTIC`. `null` counts as absent. |
| `--search-type` | `string` | No | Absent on create and replace stores `VECTOR`. `null` counts as absent. |
| `--similarity-threshold` | `number` | No | 0 to 1. Absent on create and replace stores 0.5. `null` answers `422`. |
| `--source-chunk-amount` | `integer` | No | 1 to 100. Absent on create and replace stores 4. `null` answers `422`. |
| `--tool-name` | `string` | No | Optional. When omitted, derived from the skill name: `query_knowledgebase__<name>`, at most 64 characters, or 60 with an `AGENT` attribute filter so the discovery tool name fits (also on replace). `null` answers `422`. With an `AGENT` attribute filter, the derived discovery tool name (`search_attribute_values…`) must also fit 64 characters (row `MAX_LENGTH`). Uniqueness across the agent blueprint is checked only at publish, not by any v1 route. Refused (`MAX_LENGTH`): a knowledge `tool_name` whose derived `search_attribute_values…` tool name exceeds 64 characters, when an `AGENT` filter makes the runtime offer that tool. |

#### `parloa skills validate-routing`

Checks the body as a create would, with the same server defaults, connector lookups and validation, and stores nothing; no draft is created. Always `200` for a body the route can read: the verdict is `{ valid, errors }`, with the rows a create would answer with, `null` on a required or defaulted field included, and one `MAX_ITEMS` row at `""` for more than 100 distinct referenced ids of one kind. A destination's `configuration_id` is checked against the configurations in the body. A sent `id` is ignored, as on the create; a dry run of a replace is `POST …/routing-skills/{skill_id}:validate`. When the agent blueprint already has a routing skill, the verdict holds the row the create's `409` carries as its first row (pointer `""`, code `CONFLICT`, `params: { name: ROUTING, existing_skill_id }`), then any `null` rows, then the body's other rows, judged as if the `null` fields were not sent; the check reads the agent blueprint at the time of the dry run, so a concurrent create can still win the place. `400` only for a request that cannot be read (not a JSON object, `version` on the query). `404` only for an unknown agent blueprint. When a chain holds a `CONNECTOR_TOOL` step, read access to connectors is also needed (`403` `AUTH_ERROR` without it).

`:validate` is a custom method: a dry run creates nothing and has no state, id or lifecycle to read back, so no resource represents it.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/routing-skills:validate`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--configurations` | `string[]` | Yes | Routing configurations, at least one: missing answers `422` `REQUIRED`, `[]` is refused (`MIN_ITEMS`). Every item needs its client-chosen `id` in this body (missing: `422` `REQUIRED` at `/configurations/<i>/id`; duplicate: `422` `UNIQUE_ITEMS`). An `id` that names no stored configuration creates one with that id; a configuration left out of a replace is removed. Up to 150 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |
| `--destinations` | `object[]` | Yes | At least one destination (`MIN_ITEMS`). Names unique within the skill (`422` `UNIQUE_ITEMS` at `/destinations/<i>/name`). Id rule on `PUT` and `PATCH`: an existing `id` keeps its item, no `id` means a new item that takes nothing from a stored destination of the same `name` (only a stored destination that reads without `id` is continued by its `name` and gets an id), an `id` that names no item answers `422` `NOT_FOUND`. A `POST` ignores sent ids. Up to 150 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |
| `--hints` | `object` | No | Hints for the routing tool. Optional as a whole: every member is optional, and defaults are applied per member, also for a partial object. |
| `--hints.prompt` | `string` | No | Prompt of the routing tool. Not empty or whitespace-only. Server default when absent on create or replace (a replace sets it again); kept on a merge patch that omits it. `null` answers `422` at `/hints/prompt` (a verdict row on `:validate`). Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |

#### `parloa skills validate-routing-replace`

Checks the body as a `PUT` of it on the stored skill would, and stores nothing. What the stored skill holds counts as on the replace: a part `id` keeps its stored part, an unknown part `id` is a row `NOT_FOUND`, a value accepted only where it is stored (a withdrawn value, a plain-http URL, a stored preview value, a stored name the safe name rule refuses) is accepted at its stored place, and server-owned and stored values outside the model carry forward. Always `200` for a body the route can read: the verdict is `{ valid, errors }`, with the rows the `PUT` would answer with (at most 25), `null` on a required or defaulted field included, and one `MAX_ITEMS` row at `""` for more than 100 distinct referenced ids of one kind. `400` only for a request that cannot be read (not JSON, not an object, `version` on the query). `404` for an unknown agent blueprint, or a skill id that names no routing skill on it (another type and another tenant included). When a chain holds a `CONNECTOR_TOOL` step, read access to connectors is also needed (`403` `AUTH_ERROR` without it). A stored MCP Call sent back as its `CONNECTOR_TOOL` step with `connector_id`, `tool_name` and `input_mappings` unchanged is kept without a lookup and, where MCP Calls are not enabled for the tenant, needs no such access.

`:validate` is a custom method: a dry run creates nothing and has no state, id or lifecycle to read back, so no resource represents it.

**Permission sets:** Agent builder (recommended), Test runner.

`POST /v1/agent-blueprints/{agent_blueprint_id}/routing-skills/{skill_id}:validate`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--skill-id` | `string (uuid)` | Yes | The routing skill. |
| `--agent-blueprint-id` | `string (uuid)` | Yes | The agent blueprint: the configuration that holds the skills and hooks, as a draft and its published versions. |
| `--idempotency-key` | `string` | No | Optional; recommended on every `POST`. A unique string the client generates, scoped to the caller's tenant. The first request with a key holds it while it runs; its answer, when below `400`, is kept for 24 hours. A retry with the same key, method, target (path and query parameters in any order) and JSON body (members in any order, whitespace ignored; array order, types and values must match) gets the kept status, `Location`, `ETag` and body again, and the operation does not run a second time. The same key with a different target or body, or while the first request is still running, answers `409` `CONFLICT_ERROR` (one row with `parameter` `Idempotency-Key`, code `CONFLICT`, `params.location` `header`) and does not run. An answer of `400` or above is not kept: a retry runs again. When the key cannot be checked, the request runs without deduplication. |
| `--parloa-correlation-id` | `string` | No | Optional. A client-chosen id that ties related calls together, 1 to 200 printable ASCII characters without spaces. It is echoed on the response and passed on unchanged to the services the call reaches; none is minted when it is absent. A value that is not 1 to 200 printable ASCII characters without spaces is ignored, never refused. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--configurations` | `string[]` | Yes | Routing configurations, at least one: missing answers `422` `REQUIRED`, `[]` is refused (`MIN_ITEMS`). Every item needs its client-chosen `id` in this body (missing: `422` `REQUIRED` at `/configurations/<i>/id`; duplicate: `422` `UNIQUE_ITEMS`). An `id` that names no stored configuration creates one with that id; a configuration left out of a replace is removed. Up to 150 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |
| `--destinations` | `object[]` | Yes | At least one destination (`MIN_ITEMS`). Names unique within the skill (`422` `UNIQUE_ITEMS` at `/destinations/<i>/name`). Id rule on `PUT` and `PATCH`: an existing `id` keeps its item, no `id` means a new item that takes nothing from a stored destination of the same `name` (only a stored destination that reads without `id` is continued by its `name` and gets an id), an `id` that names no item answers `422` `NOT_FOUND`. A `POST` ignores sent ids. Up to 150 items. The limit is declared but not yet enforced: a longer list is accepted for now and will be refused (`422` `MAX_ITEMS`) once it is enforced. |
| `--hints` | `object` | No | Hints for the routing tool. Optional as a whole: every member is optional, and defaults are applied per member, also for a partial object. |
| `--hints.prompt` | `string` | No | Prompt of the routing tool. Not empty or whitespace-only. Server default when absent on create or replace (a replace sets it again); kept on a merge patch that omits it. `null` answers `422` at `/hints/prompt` (a verdict row on `:validate`). Up to 32,768 characters. The limit is declared but not yet enforced: a longer value is accepted for now and will be refused (`422` `MAX_LENGTH`) once it is enforced. Refused (`MIN_LENGTH`): a blank name, prompt or label: the skill name, every prompt, every step name, authentication flow, flow step and identifier names and route variable descriptions, routing destination instructions, routing configuration ids, names and SIP header values, a `CONNECTOR` tool description, and knowledge instructions and `AGENT` filter values. |

---

### `parloa sources`

#### `parloa sources batch`

Creates, replaces and deletes up to 100 sources in one request. The batch itself is not stored, so there is nothing to `GET` at its URL. The sources its items write are read at `/v1/knowledge/sources/{id}`. Each item has its own `operation`. Items run in request order and each one succeeds or fails on its own, so an earlier item stays committed when a later one fails. The response is always `207`, one result per item in request order, with `id` set to the item's position. `UPDATE` is a full replace with the same body as `PUT`, plus `id`. A `DELETE` item needs an additional scope beyond what `CREATE` and `UPDATE` need; see the permission set for this operation. A malformed body or a missing scope fails the whole request, and no item runs. Read-only or unknown fields in a `CREATE` or `UPDATE` item are ignored, not rejected. A `DELETE` reads only `id`. The body may be at most 100 MiB; a larger one is refused with `413`.

**Permission set:** Knowledge manager.

`POST /v1/knowledge/sources:batch`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--if-match` | `string` | No | Only `*` is accepted: this operation's target has no `ETag` for a tag to match, so a tag or a list of tags is refused with 412 and nothing is written, and a malformed value with 400. Omit it to write unconditionally. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |
| `--idempotency-key` | `string` | No | Idempotency key, scoped to your tenant. The first successful (2xx) response is stored for 24 hours and replayed, without running the request again, for a repeat with the same method, target and payload; any other response is not stored, so a retry runs again. The same key with a different request returns 409. While an identical request is still in progress, a repeat returns 503 with `Retry-After`. Send it once, 1 to 255 characters. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--items` | `string[]` | Yes | The operations to apply, each run in request order with its own outcome. |

#### `parloa sources create`

Created with `ingestion_status` `PENDING`; it becomes searchable at `READY`. Read-only fields (`id`, `creation_type`, `last_update_type`, `ingestion_status`, `created_at`, `updated_at`, `updated_by`) and any unknown field in the body are ignored, not rejected.

**Permission set:** Knowledge manager.

`POST /v1/knowledge/sources`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--if-match` | `string` | No | Only `*` is accepted: this operation's target has no `ETag` for a tag to match, so a tag or a list of tags is refused with 412 and nothing is written, and a malformed value with 400. Omit it to write unconditionally. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |
| `--idempotency-key` | `string` | No | Idempotency key, scoped to your tenant. The first successful (2xx) response is stored for 24 hours and replayed, without running the request again, for a repeat with the same method, target and payload; any other response is not stored, so a retry runs again. The same key with a different request returns 409. While an identical request is still in progress, a repeat returns 503 with `Retry-After`. Send it once, 1 to 255 characters. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--attribute-value-ids` | `string[]` | No | Each id at most once (`UNIQUE_ITEMS`). |
| `--collection-ids` | `string[]` | No | Each id at most once (`UNIQUE_ITEMS`). |
| `--content` | `string` | Yes | Surrounding whitespace is trimmed; content that is blank once trimmed is refused (`MIN_LENGTH`). At most 5242880 bytes (5 MiB) once trimmed and UTF-8 encoded, so a multi-byte character counts once per byte; longer content is refused (`MAX_SIZE`, `params.limit` in bytes). The schema's `maxLength` counts the untrimmed characters, so send content trimmed when it is close to the limit. |
| `--name` | `string` | Yes | Surrounding whitespace, a tab or newline included, is trimmed before the rule applies. A name holding a control or format character (Unicode Cc or Cf, such as a tab, newline, bidirectional control or zero-width character), or a `<`, `>`, `"` or backtick, is refused (`PATTERN`). On a replace the rule applies only when the name changes, so a stored name that predates it can be sent back as it is. String fields are returned as stored. Apply output encoding for your rendering context before you display them. |
| `--text-splitter-id` | `string` | No | Opaque id of the text splitter to apply. Omit it or send `null` for the service default: sentence splitting with the service's default settings, unless a different default method is configured for your tenant. The service default is not a splitter that `GET /text-splitters` lists, nor any splitter marked `default` there; to pin a listed splitter, send its id. |
| `--url` | `string` | No | Where the content came from. Surrounding whitespace is trimmed, and a blank value is stored as no url. Refused: a value starting with `javascript:`, `data:` or `vbscript:` in any case, a value holding a control character (Unicode Cc), and one over 2048 characters before trimming (`MAX_LENGTH`). |

#### `parloa sources delete`

Deletes the source. It can no longer be read, and its name can be reused.

**Permission set:** Knowledge manager.

`DELETE /v1/knowledge/sources/{source_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--source-id` | `string` | Yes | The source's id, as returned when it was created. |
| `--if-match` | `string` | No | Write only if the resource's current `ETag` is one of these, or `*` for any. Compared strongly, so a weak tag never matches. Omit it to write unconditionally. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |
| `--idempotency-key` | `string` | No | Idempotency key. Accepted and ignored: a delete stores nothing, so a retry after a successful delete answers 404. Send it once. |

#### `parloa sources get`

The source with its `content`. `ingestion_status` tells whether search already serves it. The `ETag` covers every field, so `If-None-Match` answers `304` until any of them, the status included, changes.

**Permission sets:** Knowledge manager (recommended), Agent builder.

`GET /v1/knowledge/sources/{source_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--source-id` | `string` | Yes | The source's id, as returned when it was created. |
| `--if-none-match` | `string` | No | Answer `304` with no body if the resource still has one of these `ETag`s, or any `ETag` for `*`. Compared weakly. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |

#### `parloa sources list`

Each item is the source as `GET /v1/knowledge/sources/{source_id}` returns it, without `content`: read a source to get its content. Cursor-paginated: follow `links.next` or pass the prior response's `next_cursor`. Default sort is `-created_at,id`; `sort` accepts `name`, `created_at` and `updated_at`, `-` for descending, and `id` always breaks ties. Filters take comma-separated values: `filter[collection_id]`, `filter[attribute_value_id]`, `filter[ingestion_status]`.

**Permission sets:** Knowledge manager (recommended), Agent builder.

`GET /v1/knowledge/sources`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--sort` | `string` | No | Comma-separated sort keys, each optionally prefixed with `-` for descending. Ties are broken by `id`. Default `-created_at,id`. Paging a mutable sort key (`name`, or `updated_at`, which ingestion bumps) can move a row that changes mid-traversal across pages; `-created_at,id` is immutable and stable. |
| `--filter-collection-id` | `string` | No | Comma-separated values, matched with OR. A repeated parameter adds its values to the same OR; different filters combine with AND. A value named twice counts once; more than 500 distinct values in one filter is a 400. An id that is not well formed matches nothing, exactly as an unknown id does: it is not refused. An empty value is a 400 (`REQUIRED`), and so is a `filter[...]` field this list does not declare (`NOT_SUPPORTED`). |
| `--filter-attribute-value-id` | `string` | No | Comma-separated values, matched with OR. A repeated parameter adds its values to the same OR; different filters combine with AND. A value named twice counts once; more than 500 distinct values in one filter is a 400. An id that is not well formed matches nothing, exactly as an unknown id does: it is not refused. An empty value is a 400 (`REQUIRED`), and so is a `filter[...]` field this list does not declare (`NOT_SUPPORTED`). |
| `--filter-ingestion-status` | `string` | No | Comma-separated values, matched with OR. A repeated parameter adds its values to the same OR; different filters combine with AND. A value named twice counts once; more than 500 distinct values in one filter is a 400. Each value is one of `PENDING`, `CHUNKING`, `INDEXING`, `READY`, `FAILED`, case-sensitive; any other value is a 400 (`ENUM`, with `params.allowed_values`). An empty value is a 400 (`REQUIRED`), and so is a `filter[...]` field this list does not declare (`NOT_SUPPORTED`). |
| `--page-size` | `integer` | No | Items per page, 20 by default. The maximum is 100: a larger value is clamped to it, not rejected. |
| `--cursor` | `string` | No | Opaque token from a prior response's `next_cursor`. A client MUST NOT parse it; a malformed or unknown cursor is a 400. |
| `--fields` | `string` | No | Not supported on this list. The parameter is accepted and ignored, and every item carries all its fields. |
| `--if-none-match` | `string` | No | Answer `304` with no body if the resource still has one of these `ETag`s, or any `ETag` for `*`. Compared weakly. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |

#### `parloa sources replace`

A full replace: omitted optional fields are cleared. A new `content` or `text_splitter_id`, or adding a source's first link or removing its last, re-processes the source, so `ingestion_status` returns to `PENDING`. Any other change keeps the status: a `READY` source stays searchable, and search results show the new name, url and links shortly after the update. `creation_type` is immutable, and read-only or unknown fields in the body are ignored, not rejected. The replace sets `last_update_type` to `API`. With `If-Match`, the replace happens only if the source still has that `ETag`.

**Permission set:** Knowledge manager.

`PUT /v1/knowledge/sources/{source_id}`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--source-id` | `string` | Yes | The source's id, as returned when it was created. |
| `--if-match` | `string` | No | Write only if the resource's current `ETag` is one of these, or `*` for any. Compared strongly, so a weak tag never matches. Omit it to write unconditionally. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |
| `--idempotency-key` | `string` | No | Idempotency key. Accepted and ignored: a replace stores nothing, and repeating it leaves the same state, so a retry runs again and answers 200 with the current representation. A retry carrying the first request's `If-Match` answers 200 without writing while the resource still holds that body, and 412 once it has changed. Send it once. |
| `--json` | `JSON|-` | No | Request body as JSON (or `-` to read from stdin) |
| `--attribute-value-ids` | `string[]` | No | Each id at most once (`UNIQUE_ITEMS`). |
| `--collection-ids` | `string[]` | No | Each id at most once (`UNIQUE_ITEMS`). |
| `--content` | `string` | Yes | Surrounding whitespace is trimmed; content that is blank once trimmed is refused (`MIN_LENGTH`). At most 5242880 bytes (5 MiB) once trimmed and UTF-8 encoded, so a multi-byte character counts once per byte; longer content is refused (`MAX_SIZE`, `params.limit` in bytes). The schema's `maxLength` counts the untrimmed characters, so send content trimmed when it is close to the limit. |
| `--creation-type` | `string` | No | Immutable. One of `API`, `CSV`, `MANUAL` or `PDF`; accepted only when it equals the stored value. |
| `--name` | `string` | Yes | Surrounding whitespace, a tab or newline included, is trimmed before the rule applies. A name holding a control or format character (Unicode Cc or Cf, such as a tab, newline, bidirectional control or zero-width character), or a `<`, `>`, `"` or backtick, is refused (`PATTERN`). On a replace the rule applies only when the name changes, so a stored name that predates it can be sent back as it is. String fields are returned as stored. Apply output encoding for your rendering context before you display them. |
| `--text-splitter-id` | `string` | No | Opaque id of the text splitter to apply. Omit it or send `null` for the service default: sentence splitting with the service's default settings, unless a different default method is configured for your tenant. The service default is not a splitter that `GET /text-splitters` lists, nor any splitter marked `default` there; to pin a listed splitter, send its id. |
| `--url` | `string` | No | Where the content came from. Surrounding whitespace is trimmed, and a blank value is stored as no url. Refused: a value starting with `javascript:`, `data:` or `vbscript:` in any case, a value holding a control character (Unicode Cc), and one over 2048 characters before trimming (`MAX_LENGTH`). |

---

### `parloa tenant-urls`

#### `parloa tenant-urls list`

Returns a map of public endpoint group to URL for the tenant encoded in
the JWT. Unstamped tenants receive the configured default gateway for
every group. Stamped tenants keep control-plane groups on the default
gateway and route runtime-plane groups through the stamp gateway.
A listed URL does not indicate that a feature is enabled or that the
token can access it.


`GET /v1/urls`

---

### `parloa text-splitters`

#### `parloa text-splitters list`

Cursor-paginated: follow `links.next` or pass the prior response's `next_cursor`. Default sort is `-created_at,id`. This list has no sortable or filterable fields. Any `sort` value or `filter[...]` parameter returns 400.

**Permission sets:** Knowledge manager (recommended), Agent builder.

`GET /v1/knowledge/text-splitters`

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--sort` | `string` | No | This list has no sortable fields, so any value returns 400. |
| `--page-size` | `integer` | No | Items per page, 20 by default. The maximum is 100: a larger value is clamped to it, not rejected. |
| `--cursor` | `string` | No | Opaque token from a prior response's `next_cursor`. A client MUST NOT parse it; a malformed or unknown cursor is a 400. |
| `--fields` | `string` | No | Not supported on this list. The parameter is accepted and ignored, and every item carries all its fields. |
| `--if-none-match` | `string` | No | Answer `304` with no body if the resource still has one of these `ETag`s, or any `ETag` for `*`. Compared weakly. |
| `--parloa-correlation-id` | `string` | No | Client-supplied id tying related calls together: 1 to 200 printable ASCII characters without spaces. A valid value is echoed, propagated and recorded in the audit log unchanged. An invalid one is ignored as if absent, never refused or repaired. |
| `--traceparent` | `string` | No | W3C trace context, for observability only. A valid value is echoed. |

---

## Global flags

These flags are available on every command:

| Flag | Description |
|------|-------------|
| `--dry-run` | Print the HTTP request without sending it |
| `--params <JSON>` | Merge extra parameters as JSON |
| `--format <json\|table\|yaml\|csv>` | Output format (default: `json`) |
| `--output <PATH>` | Write binary responses to a file |
| `--base-url <URL>` | Override the API base URL |
| `--no-extract` | Print the full response body instead of only the part the command returns by default |
| `--no-retry` | Disable automatic retries, including retries on network errors |
| `-q, --quiet` | Suppress stdout on success |
| `-h, --help` | Print help |
| `-V, --version` | Print version |

Paginated commands also accept:

| Flag | Description |
|------|-------------|
| `--page-all` | Auto-paginate and stream all results |
| `--page-limit <N>` | Max pages to fetch (default: `10`) |
| `--page-delay <MS>` | Delay between page fetches in milliseconds (default: `100`) |
| `--no-pager` | Disable the pager even on interactive terminals |

Streaming commands also accept:

| Flag | Description |
|------|-------------|
| `--no-stream` | Buffer the streaming response and print it as a single value once complete |
