# Security Policy / 安全政策

## 报告方式 / Reporting

If you find a security-related issue, report it via trusted private channel first.
For email reporting, use a trusted maintainer contact:

- 李佳斜
- ljb90071-ship-it
- https://github.com/ljb90071-ship-it
- Contact channel: trusted maintainer DM or security contact in platform settings.

## 安全范围 / Scope

- API tokens must only be passed through environment variables.
- No credentials should be committed in scripts, CI configs, or docs.
- Suspected leak: rotate credential immediately and publish a follow-up patch.

## 平台一致性安全边界 / Cross-platform Safety

- Keep profile text and contact information consistent across GitHub / GitLab / Gitee pages.
- Do not publish fake activity, referral scripts, or fake-star automation notes.

## 响应流程 / Response

1. Confirm the issue and isolate affected scope.
2. Revoke and rotate suspected credentials.
3. Patch and publish remediation notes.
