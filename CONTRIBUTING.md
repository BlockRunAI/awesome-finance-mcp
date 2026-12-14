# Contributing to Awesome Finance MCP

Thank you for your interest in contributing to this list! This document provides guidelines for adding new MCP servers.

## Adding a New MCP Server

### Requirements

Your MCP server must:

1. **Be finance-related** - Trading, payments, banking, crypto, DeFi, personal finance, or financial data. General-purpose tools (web search, URL extraction, company formation, startup credits) are out of scope even if they can be paid for with crypto.
2. **Link to the server's own source code** - The GitHub link must be the repository that contains the MCP server itself, with clear documentation on how to install and run it. A repository that only holds docs, a marketing site, client config or a Docker wrapper around a hosted service does not qualify, and neither does a listing with no repository.
3. **Be an actual MCP server** - Following the [Model Context Protocol specification](https://modelcontextprotocol.io/)
4. **Be functional** - We may test submissions before merging
5. **Have some real-world adoption** - Other people already use it: stars, forks and issues from real users, package downloads, or the official server of an established product. Brand-new projects are usually closed as "still early"; you are welcome to open a new PR once yours has traction.
6. **Match its listing** - The name and description in your row must describe what the linked repository actually does.

Submissions we decline regardless of adoption:

- No-KYC swap or exchange services, gift-card or prepaid-card resellers, and pump or sniper bots
- Projects whose tools or docs push affiliate, referral or revenue-share links
- Several new projects from one account in a single PR, or a batch of near-identical servers; submit your most established project on its own
- A resubmission of a closed PR without a change that addresses the reason it was closed

### How to Submit

1. **Fork this repository**

2. **Add your MCP to the appropriate section** in `README.md`

3. **Follow this format:**

```markdown
| [Name](https://github.com/org/repo) | Brief description (under 60 chars) | Pricing model | ![GitHub stars](https://img.shields.io/github/stars/org/repo?style=flat) |
```

4. **Pricing options:**
   - `Free` - Completely free to use
   - `Freemium` - Has a free tier with paid upgrades
   - `Requires API key` - Free with registration
   - `Paid API key` - Requires paid subscription
   - `Requires credentials` - Needs account credentials
   - `Requires wallet` - Needs crypto wallet connection
   - `Free (x402)` - Uses x402 micropayments
   - `Free (self-hosted)` - Free but requires self-hosting

5. **Submit a Pull Request** with:
   - Clear title: `Add [MCP Name]`
   - Brief description of what the MCP does
   - Which category it belongs to

### Quality Guidelines

**Do:**
- Keep descriptions concise and informative
- Use proper capitalization
- Link directly to the GitHub repository
- Ensure all links work

**Don't:**
- Add MCPs that are abandonware or broken
- Submit duplicate entries
- Add promotional language
- Include tracking parameters, referral codes or affiliate links in your row
- Include personal API keys or credentials in examples
- Edit other entries or files in the same PR

### Creating a New Category

If your MCP doesn't fit existing categories:

1. Propose the new category in your PR description
2. Include at least 2-3 MCPs for the category
3. Place it in logical order within the document

## Updating Existing Entries

To update information about an existing MCP:

1. Fork the repository
2. Make your changes
3. Submit a PR explaining what changed and why

## Reporting Issues

Found a broken link or incorrect information?

1. Open an issue with the `bug` label
2. Include which MCP has the problem
3. Describe what's wrong

## Code of Conduct

- Be respectful and constructive
- No spam or self-promotion beyond legitimate MCP submissions
- Help maintain a useful resource for the community

## Questions?

Open an issue with the `question` label or reach out to [@blockrunai](https://twitter.com/blockrunai) on Twitter.

---

Thank you for helping make this list better!
