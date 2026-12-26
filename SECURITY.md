# Security Policy

## Reporting a vulnerability

Please [report security vulnerabilities privately](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately) by selecting **Report a vulnerability** on the affected repository's security advisories page on GitHub. Do not open a public issue. Do not email anyone directly.

Please include a minimal, self-contained example that reproduces the problem, along with the versions of Node.js and the affected package. Explain what you expected to happen and what actually happened.

### Threat model

Your report must answer the following questions for a realistic use of the affected package.

- **Who is the attacker?** What do they control, and how did they gain that control?
- **Who is the victim?** How does the attacker's input reach the affected package in the victim's application?
- **What does the bug let the attacker do that they couldn't already do?** Why is it the package's responsibility to prevent this?

## Performance problems

None of the jsdom projects consider performance problems to be security vulnerabilities. This applies even when specially crafted input can block the event loop or consume excessive memory. Examples include the so-called "ReDOS" family of "vulnerabilities" and algorithms whose running time grows quadratically or faster with input size.

The jsdom projects, by their nature, accept complicated inputs, as they are attempting to emulate a web browser. The fact that performance on some inputs can be slower than others is a natural consequence of this. We do not support running them without pre-vetting your inputs to be sure that they will cause acceptable performance for your use case. And as such, we do not recognize it as a security vulnerability if certain inputs trigger longer execution times or higher memory usage.

If you would like to improve performance on certain inputs, a pull request will be accepted. But no security bounties or CVEs will be issued for these performance issues.

You can read more about ReDOS in the article ["ReDOS 'vulnerabilities' and misaligned incentives"](https://blog.yossarian.net/2022/12/28/ReDoS-vulnerabilities-and-misaligned-incentives).

## Browser security features

jsdom does not implement all of the security features of a web browser, such as the same-origin policy. Missing or incorrectly implemented browser security features are not, in and of themselves, security vulnerabilities in jsdom.

## Script execution threat model

jsdom's `runScripts` option controls whether web content (inline scripts, event handler attributes, etc.) embedded in the HTML being processed will execute. The security model is:

- **Without `runScripts: "dangerously"`**, untrusted HTML passed to jsdom will not cause script execution.
- **With `runScripts: "dangerously"`**, you are trusting the HTML content, and it can run arbitrary Node.js code.

This protection applies to the web content being processed. It does not apply when the host Node.js environment is already compromised. If an attacker can execute arbitrary code in your Node.js process, modify JavaScript built-in prototypes, or access jsdom's internal implementation objects, they can trivially cause script execution regardless of the `runScripts` setting — but at that point, they do not need jsdom to do so.

We do not consider reports of the form "with host-level access, you can bypass `runScripts`" to be security vulnerabilities. We may still fix individual issues as code quality improvements, but they will not receive CVEs or security advisories.
