# Review checklist — private-repo-review

Use with any mode (`quick`, `full`, `security`, `recheck`). Check each item,
record `NOT VERIFIED` when evidence or tools are unavailable, and never treat
an unexecuted check as passed.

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

## Secrets management

- [ ] No committed API keys, passwords, access tokens, OAuth credentials, private keys, connection strings, session cookies, or MCP credentials
- [ ] No embedded or encoded secrets
- [ ] No secrets in logs or generated files
- [ ] Credentials not committed merely because the repository is private
- [ ] Tracked files, staged changes, untracked files, artifacts, and relevant Git history inspected
- [ ] `.gitignore` not relied upon alone

## Functional correctness

- [ ] Core functionality works as intended
- [ ] Error handling adequate
- [ ] Configuration management adequate

## Code quality

- [ ] Maintainability
- [ ] Modularity
- [ ] Naming and readability
- [ ] Architecture

## Performance where relevant

- [ ] Performance reviewed

## Testing

- [ ] Testing coverage adequate for risk
- [ ] Tests pass

## Technical debt and practical improvements

- [ ] Technical debt acknowledged and acceptable
- [ ] Practical improvements identified

## Personal information (legitimate in private repos — check appropriateness)

- [ ] Personal information storage appropriate
- [ ] Personal information access appropriate
- [ ] Personal information processing appropriate

## Licensing

- [ ] Applicable licensing obligations respected

## Documentation

- [ ] Documentation accurate and sufficient for practical use

## Classification

- BLOCK items resolved before release or operation
- SHOULD FIX items prioritized by risk
- SUGGESTION items noted as optional
- NOT VERIFIED items listed as limitations
- Independent second-agent review recommended for high-risk changes