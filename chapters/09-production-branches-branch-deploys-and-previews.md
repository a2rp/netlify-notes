# Chapter 9: Production Branches, Branch Deploys, and Deploy Previews

Netlify can build production and non-production Git branches. This lets a team review changes before they reach the live site. A branch deploy is associated with a configured branch; a deploy preview is commonly associated with a pull/merge request. Exact availability and access controls depend on provider integration and project settings.

## 1. Production branch

The production branch is the branch whose deploy is treated as the live production version. Many repositories use `main`, but the configured name may differ. Confirm it in Netlify and Git before merging or pushing a release.

## 2. Branch deploys

A branch deploy gives a non-production branch its own deployed version. This is useful for a persistent staging branch or a long-lived demo. Enable branch deploys only for branches you intend to publish, and check whether branch URLs are publicly accessible.

Example branch names might be `staging` or `docs-refresh`. A successful push can trigger a build for that branch when branch deploys are configured.

## 3. Deploy previews

When a connected Git provider opens a pull request, Netlify can create a deploy preview for its changes. Reviewers can test pages, links, responsive layout, and behavior using the preview URL. Each new commit to the pull request may update the preview.

Preview builds may use different environment values and can have different visibility than production. Use test data, and never assume a preview is private just because its URL is hard to guess.

## 4. A safe review workflow

1. Create a feature branch from the current production branch.
2. Make a small change and push it.
3. Open a pull request and wait for its preview deploy.
4. Inspect the preview and deploy log; run tests and check important flows.
5. Fix issues with additional commits and review the updated preview.
6. Merge only after required checks and review pass.
7. Verify the production deploy after merge.

## 5. Troubleshoot missing previews

Check that the repository integration is connected and has access to the repository; the pull request is from a supported branch/provider; preview deploys are enabled; and the build succeeded. If the preview exists but is stale, check its commit hash and whether a new build is queued or failed.

## Exercises

### Exercise 1: Choose the right deployment

You need a stable staging URL for a `staging` branch. Which feature may fit?

**Answer:** A branch deploy, if configured for the `staging` branch.

### Exercise 2: Review a PR

What is one benefit of testing a deploy preview before merging?

**Answer:** It lets reviewers inspect the built version of the proposed changes in a browser before production is updated.

### Exercise 3: Preview exposure

Should you put real customer data in a preview because it is not the production URL?

**Answer:** No. Preview access may be public or shared broadly. Use test data and appropriate access controls.

## Challenges

### Challenge 1: Review a change end to end

Change the title on a practice site, open a pull request, and verify the preview shows the new title while production remains unchanged.

**One possible answer:** The PR preview identifies the feature branch commit and displays the changed title. The production site remains on the production branch's prior deploy until merge.

### Challenge 2: Diagnose an absent preview

A pull request has no preview URL. List four checks.

**Answer:** Check Git integration permissions, deploy-preview configuration, provider webhook/event delivery, and build logs/status. Also confirm the PR belongs to the connected repository and that the expected branch is not excluded.

## Key takeaways

- Production branch determines which branch updates the live site.
- Branch deploys serve configured branches; deploy previews commonly serve pull requests.
- Preview behavior and visibility depend on configuration.
- Review the deploy commit and log, not only the preview page.
- Merge after checks pass, then verify production separately.

## Further reading

- [Netlify deploy overview](https://docs.netlify.com/deploy/deploy-overview/)
- [Netlify continuous deployment workflows](https://docs.netlify.com/build/git-workflows/overview/)
