---
agent:
  instruction: Keep metadata generation, release ownership, and submission checks current when these scripts change.
  on-change:
    - scripts/**
    - plugin.json
    - release-please-config.json
    - .github/workflows/release.yml
---

# Plugin tooling

The repository-root `plugin.json` is the authoring source. Its root fields hold shared identity, presentation, URLs, prompts, and assets. `extensions.com.openai` holds only OpenAI-specific review and publication information. The source is not an installable manifest and is not included in the upload archive.

`sync-manifests.mjs` adapts those fields into the portable `plugins/parcel/plugin.json`, the Codex and Claude manifests, and both marketplace catalogs. The portable format requires OpenAI presentation under `extensions.com.openai.interface`; this is generated, not a second place to maintain values. Claude generation does not read OpenAI-specific metadata. A source `com.openai.interface` is rejected to prevent duplicate ownership.

| Source                                                                                      | Generated destination                                                   |
| ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `name`, `version`, `author`, `homepage`, `repository`, `license`, `keywords`                | Shared manifest metadata                                                |
| `displayName`                                                                               | OpenAI interface and marketplace; Claude manifest and marketplace entry |
| `description`, `shortDescription`, `author.name`                                            | OpenAI long description, subtitle, and developer name                   |
| `listingDescription`                                                                        | Claude plugin manifest description for the search card and Overview    |
| `homepage`, `supportUrl`, `privacyPolicyUrl`, `termsOfServiceUrl`                           | OpenAI listing URLs; corresponding Claude listing URLs                  |
| `documentationUrl`                                                                          | Claude documentation link                                               |
| `icon`                                                                                      | OpenAI logo and composer icon in both themes                            |
| `category`, `capabilities`, `defaultPrompt`                                                 | OpenAI presentation; category also goes to the Codex marketplace        |
| `extensions.com.openai.review`, `extensions.com.openai.publication`                         | OpenAI submission metadata only                                         |

`plugins/parcel/mcp.json` owns the portable server endpoint and transport. Generation maps Streamable HTTP to the host spelling `http` in `.mcp.json`. The skill dependency must name the same server and endpoint; validation checks it.

`assets/logo.png` is the shared provider icon. Claude uses a copy at `.claude-plugin/icon.png` for its directory listing. Keep the two PNG files identical when updating the icon. Package validation compares their contents.

The repository-root `README.md` is the user-documentation source. The generation command copies it verbatim into `plugins/parcel/README.md`. Claude exposes this full overview and installation guide in the listing’s Files tab. The search card and Overview use `listingDescription` through the generated Claude manifest. Validation checks that the README copy matches, including in extracted release archives. Use absolute links that work in both locations and omit decorative bundled images to avoid Claude policy holds.

## Checks and releases

Run from the repository root:

```sh
node scripts/sync-manifests.mjs --write
node scripts/validate.mjs
node --test scripts/sync-manifests.test.mjs
python3 -m unittest discover -s scripts -p 'test_*.py'
python3 scripts/package.py
npm exec --yes --package=@anthropic-ai/claude-code@2.1.282 -- claude plugin validate .
npm exec --yes --package=@anthropic-ai/claude-code@2.1.282 -- claude plugin validate ./plugins/parcel
```

Validation checks generated metadata against the source, including archives after extraction. Packaging rejects escaping paths, symlinks, LFS pointers, case collisions, oversized files, and private app bindings. It creates a deterministic ZIP, checksum, and inventory outside the installed plugin. Check mode does not rewrite files.

Release Please owns versions and tags. It updates the root version and the three packaged manifest version fields in the same release PR commit. If another generated manifest gains a version field, add it to `extra-files` in `release-please-config.json`. The release workflow checks the candidate and tagged files against the generator. Do not bump a generated version or create a tag manually.

For coordinated server and guidance changes, keep the plugin PR open as the
staging candidate and pin its exact commit in app CI. Verify the staging MCP
server with those candidate skills through Codex or Claude Code, recording both
commits and the observed results in the private delivery record. Follow the
[paired release gate](https://github.com/BareMinimumHQ/parcel/blob/main/docs/plugin-distribution/workflow-contracts.md#coordinated-staging-gate):
promote the verified app first, then merge and release the tested plugin
candidate through Release Please. When MCP definitions change, also test the
currently released skills unchanged against the complete staging catalog. Let the
agent use discovery for current call mechanics. Record each package identity and
the workflows exercised; tool renames or consolidation alone do not establish a
dependency on a new skill package.

Supported old callbacks can remain callable while absent from discovery. They
add no definitions to the discovery payload and do not require advertising both
catalogs. Keep the measured discovery byte limits: oversized catalogs have caused
silent host truncation. Keep supported callbacks until explicit retirement
approval.

Providers can accept tool changes separately. Verify required readers and
saved-state tokens for partial catalogs separately from compatibility with a
complete catalog. OpenAI ZIP skill scanning and MCP scanning are separate; a
completed MCP scan is a package-submission gate, not proof of an atomic package
and tool switch. Parcel has observed replacement MCP tools marked Published
while the publicly listed skill package remained on its previous version. The
package Publish button is not an MCP activation gate for updates to an already
published plugin. Inspect tool availability
and the displayed cached/live definitions separately from package publication;
for reused names, verify the changed schema. An existing chat can still expose
older definitions afterward, so its inventory does not establish global tool
availability or a refresh deadline. Provider review, per-chat exposure and
installation remain separate evidence; do not replace pending provider
connections to perform this gate.

## Claude submission

Submit the bundle with repository `BareMinimumHQ/parcel-plugin` and plugin path `plugins/parcel`. Submit the hosted server separately as an MCP connector at `https://workinparcel.com/mcp`, from the same Claude organization. A remote MCP reference in the bundle does not register a connector. Use the exact same URL in both submissions so the listings can be paired without duplicate tools.

The plugin runs no local server or installer and uses no hooks or credential headers. It connects to Parcel through OAuth, reads the authorized workspace, saves requested changes, and can fetch saved document PDFs. Its README describes these actions. Reviewer credentials belong only in the secure portal fields, never source files or archives.

Re-validate in the portal after pushing fixes: its report applies to one commit. Local validation checks syntax and schema; the portal also checks directory requirements, registration, name availability, and security policy. Verify the populated reviewer account, tool behavior, demo access, and consent attestations through the provider before submission. Do not infer approval or connector registration from local success.

References: [plugin checklist](https://claude.com/docs/plugins/pre-submission-checklist), [connector checklist](https://claude.com/docs/connectors/building/review-criteria), [manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference), and [plugin and connector submissions](https://claude.com/docs/directory/publish#submit-your-plugin-and-your-mcp-server-as-a-connector).
