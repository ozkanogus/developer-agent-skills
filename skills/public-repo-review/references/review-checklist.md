# Review checklist — public-repo-review

Use with any mode (`quick`, `full`, `security`, `recheck`). Check each item,
record `NOT VERIFIED` when evidence or tools are unavailable, and never treat
an unexecuted check as passed.

## Privacy and identity protection

- [ ] No names or contact details exposed unintentionally
- [ ] No personal documents or CVs included
- [ ] No personal preferences or records included
- [ ] No usernames or hostnames exposed unintentionally
- [ ] No local filesystem paths exposed
- [ ] No personal URLs or account identifiers exposed
- [ ] No private repository references included
- [ ] No agent sessions or conversation logs included
- [ ] Document and image metadata checked
- [ ] Git author and committer metadata reviewed
- [ ] Unintended identity exposure distinguished from explicitly approved public attribution
- [ ] Unintended identity exposure distinguished from legally required copyright notices
- [ ] No silent assumption that personal information is approved for publication

## Secrets management

- [ ] No API keys in scope
- [ ] No passwords in scope
- [ ] No access tokens in scope
- [ ] No OAuth credentials in scope
- [ ] No private keys in scope
- [ ] No connection strings in scope
- [ ] No session cookies in scope
- [ ] No MCP credentials in scope
- [ ] No embedded or encoded secrets in scope
- [ ] No secrets in logs or generated files
- [ ] Tracked files, staged changes, untracked files, and artifacts inspected
- [ ] Relevant Git history inspected for secrets
- [ ] `.gitignore` not relied upon alone
- [ ] Local redacted scanning preferred before AI exposure
- [ ] No discovered secrets printed, reproduced, validated externally, or transmitted

## Licensing

- [ ] Repository license present and valid
- [ ] Upstream license compliance verified
- [ ] Required copyright notices present
- [ ] Third-party attribution present
- [ ] Dependency and asset licenses reviewed
- [ ] Ownership claims accurate
- [ ] Incorporated third-party materials license-compatible

## Security

- [ ] Application security reviewed
- [ ] Dependency risks reviewed
- [ ] Unsafe file operations reviewed
- [ ] Injection vulnerabilities reviewed
- [ ] Authentication and authorization reviewed
- [ ] Logging reviewed
- [ ] Privacy boundaries reviewed
- [ ] Supply chain risks reviewed
- [ ] AI projects: prompt injection, agent permissions, untrusted content, tool execution, data exfiltration, delegation, human approval gates

## Engineering quality

- [ ] Architecture
- [ ] Functional correctness
- [ ] Maintainability
- [ ] Modularity
- [ ] Naming and readability
- [ ] Error handling
- [ ] Configuration management
- [ ] Dependency management
- [ ] Testing
- [ ] Performance where relevant
- [ ] Repository hygiene
- [ ] Developer experience

## Documentation consistency

- [ ] README consistent with implementation
- [ ] AGENTS.md consistent with implementation
- [ ] SKILL.md consistent with implementation
- [ ] Installation guides consistent
- [ ] Configuration examples consistent
- [ ] No outdated instructions, missing files, broken references, inconsistent keys, contradictions, or unsupported claims
- [ ] Implemented, tested, experimental, and planned functionality distinguished

## Publication readiness

- [ ] Independent review by an agent other than the implementing agent arranged
- [ ] Exact reviewed commit recorded
- [ ] Reviewed uncommitted changes recorded
- [ ] Final publication snapshot matches reviewed state
- [ ] AI-generated fixes independently reviewed before publication (focused diff review acceptable for small fixes)

## Classification

- BLOCK items resolved before publication, or publication blocked
- SHOULD FIX items prioritized by risk
- SUGGESTION items noted as optional
- NOT VERIFIED items listed as limitations