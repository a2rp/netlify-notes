# Chapter 34: Team Access, Security, and Account Hygiene

Team access controls decide who can view projects, change settings, publish production deploys, manage billing, or invite other people. Good access hygiene reduces mistakes and makes it easier to understand who changed a project.

## 1. Give each person an individual account

Do not share one Netlify login across a team. Individual accounts make changes attributable and let an owner remove one person's access without changing everyone else's credentials. Require strong authentication and keep recovery methods current.

Netlify supports role-based team access. Exact roles and permissions can change; review the current matrix before inviting someone or assigning a production-critical role.

## 2. Use least privilege

Grant the smallest level of access someone needs for their work. For example:

- A reviewer may only need to inspect previews.
- A publisher may need to publish approved content, not manage billing.
- A developer may need access to selected projects.
- An owner should be limited to people responsible for team administration.

Review access when someone's responsibilities change or they leave. Remove stale members, service accounts, unused tokens, and old integrations.

## 3. Protect team and project credentials

Treat environment variables, API tokens, deploy-hook URLs, database URLs, and integration secrets as credentials. Store them using the appropriate Netlify settings or secret manager, scope them narrowly, and rotate them after exposure or role changes.

Avoid printing secrets in build logs. Use separate credentials for development and production where possible. Prefer short-lived or restricted tokens when the integration supports them.

## 4. Secure previews

Deploy Preview URLs may be viewable by anyone with a link unless you enable login or password protection. A random URL is not authorization. If a preview contains confidential content, customer data, or unreleased material, restrict access and avoid using real sensitive data in the preview.

Review whether the preview needs to be indexed, shared outside the team, or protected by SSO. Remember that links may be forwarded or stored in browser history and notifications.

## 5. Use audit history

Project and team audit logs can help identify configuration changes, environment variable updates, membership changes, and deploy actions. Feature availability and retention may depend on plan. When investigating an incident, record the approximate time, affected project, and relevant deploy ID.

An audit log helps explain an action; it does not automatically prevent misuse. Pair it with least privilege and alerts for important changes.

## 6. Organization security options

Depending on plan and organization setup, Netlify offers controls such as two-factor enforcement, SSO, SCIM directory sync, and team/project role management. These features are not available in every plan. Choose a policy that preserves recovery access while enforcing the organization's security requirements.

For SSO, plan carefully for identity-provider outages and owner fallback. For SCIM, test role and offboarding mappings before rolling them out broadly.

## 7. Public versus private projects

A public repository, a public Netlify project, and a public deploy URL are different visibility decisions. Check each one separately. A project may expose source or deploy previews even if you intended to share only production content.

Review default visibility settings when creating projects, especially for teams with multiple members.

## 8. Routine access review

At a regular interval:

1. Review team members and roles.
2. Review project access and production publishing rights.
3. Remove unused integrations and rotate their tokens.
4. Check who can view previews and logs.
5. Review environment variables for stale values and excessive scope.
6. Confirm account recovery and two-factor settings.
7. Examine audit logs for unexpected changes.

## Exercises

### Exercise 1: Shared login

Why should a team avoid sharing one owner login?

**Answer:** It removes individual accountability, makes offboarding difficult, and spreads powerful credentials to more people than necessary.

### Exercise 2: Preview privacy

Is a Deploy Preview private just because its URL contains a random ID?

**Answer:** No. Configure access protection if the content should be private.

### Exercise 3: Least privilege

Should a contractor who only reviews copy receive team-owner access?

**Answer:** No. Give a reviewer role or another limited permission that fits the task.

### Exercise 4: Exposed hook

What should you do if a build-hook URL appears in a public commit?

**Answer:** Delete or rotate the hook, update its caller, and inspect deploy activity. Removing the URL from the latest commit alone does not invalidate it.

## Challenges

### Challenge 1: Design team roles

Suggest roles for a small team with one platform administrator, two developers, and three content reviewers.

**One answer:** Keep one or two trusted owners, assign developers only the project access they need, and grant reviewers the lowest role that permits preview feedback. Confirm the current Netlify role matrix.

### Challenge 2: Preview checklist

Write four questions to ask before sharing a preview URL externally.

**Answer:** Does the preview contain private data? Is external access intentional? Should it require a password or team login? Are environment variables and production APIs safely separated? Also check noindex/access rules.

## Key takeaways

- Use individual accounts and least-privilege roles.
- Protect secrets, API tokens, and deploy-hook URLs.
- Preview URLs are not private by default; configure access when needed.
- Review project/team audit logs and access on a routine schedule.
- Confirm plan availability and recovery behavior for SSO/2FA policies.

## Official references

- [Roles and permissions](https://docs.netlify.com/manage/accounts-and-billing/team-management/roles-and-permissions/)
- [Secure access to Netlify](https://docs.netlify.com/manage/security/secure-netlify-access/overview/)
- [Enforce two-factor authentication](https://docs.netlify.com/manage/security/secure-netlify-access/enforce-2fa/)
- [Deploy Preview access and configuration](https://docs.netlify.com/deploy/deploy-types/deploy-previews/)
- [Logs and audit logs](https://docs.netlify.com/manage/monitoring/logs/)
