# Chapter 28: Deploy Management, Rollbacks, and Retention

A deploy is a built version of your site. Netlify creates deploys from Git pushes, manual uploads, the CLI, and other supported workflows. Production is the version served at your primary domain; other deploys can provide safe places to review changes.

## 1. Know the deploy types

- **Production deploy:** the live version at the site's primary URL.
- **Deploy Preview:** a unique preview for a pull/merge request.
- **Branch deploy:** a deploy from a configured branch, such as `staging`.
- **Deploy permalink:** a URL that identifies one specific deploy and does not change to a later version.

Preview URLs may be accessible to anyone with the link unless you configure access protection. Do not put confidential data in a preview simply because it is not the production URL.

## 2. Understand deploy status

Deploys can be queued, building, ready, published, failed, or canceled. A successful build is not always the same as a published production version. Check which deploy is currently published and which URL you opened.

For a Git-connected project, pushing to the configured production branch usually creates a production deploy. The production branch can be changed in project settings.

## 3. Publish a previous deploy

If a new deploy introduces a problem, Netlify can publish a previous successful atomic deploy. In the deploy list, open the known-good deploy and choose the publish action. This can switch the live version quickly without rebuilding the old source.

Important: this is an operational rollback of the deployed artifact. It does not undo a database migration, revoke a leaked credential, or revert your Git branch. Handle those separately.

If auto-publishing is enabled, a later Git-triggered production deploy can replace the rolled-back version. Fix the source and push a corrected commit so the repository and live site converge.

## 4. Locking and canceling

A locked deploy can keep the current published version live while newer deploys are built and reviewed. Use this when you need to pause publishing but still prepare deploys. Cancel a running deploy when it should not finish; if needed, start a new deploy from the desired branch state.

Do not rely on a lock as a substitute for source control or an incident plan. Record which commit is live and coordinate who can publish.

## 5. Skip a deploy

Netlify supports commit or pull-request markers such as `[skip ci]` or `[skip netlify]` in certain workflows. Use them intentionally; a skipped build means the commit has not been verified or published by that deploy. Check the current documentation for the exact workflow and marker behavior.

## 6. Deploy retention

Netlify automatically deletes older deploys according to current retention behavior and plan settings. Failed/canceled deploy retention can differ from successful deploy retention. Some team plans allow configuring a longer period. Check the current deploy-management documentation before promising a rollback window.

If a deploy is deleted, its artifact and associated logs or unique functions may no longer be available. Deleting a deploy is permanent and can affect its deploy URL. Keep important source and release data in Git and external backups rather than relying on old deploy artifacts forever.

## 7. Delete a deploy carefully

Deletion can be useful when removing a preview artifact with sensitive content or cleaning up deploy history, but it is irreversible. Some deploys, including the currently published one, may not be deletable. Read the confirmation dialog and understand which URLs, logs, or related artifacts will stop working.

Deleting an artifact does not rotate a secret that was exposed in it. Rotate credentials first and follow your incident response process.

## 8. A safe release routine

1. Make changes in a branch and open a pull request.
2. Review the Deploy Preview, logs, links, and important user flows.
3. Confirm database migrations and environment variables are safe for production.
4. Merge to the configured production branch.
5. Confirm the production deploy is published and test the primary domain.
6. Record the deploy permalink/commit for the release.
7. If needed, publish a known-good prior deploy, then fix and redeploy source.

## Exercises

### Exercise 1: Production or preview?

Which deploy normally serves the main custom domain?

**Answer:** The published production deploy.

### Exercise 2: Rollback scope

Does publishing an older deploy reverse a database schema migration?

**Answer:** No. It changes the site artifact. Database changes need a compatible migration or recovery plan.

### Exercise 3: Deploy permalink

What makes a deploy permalink useful?

**Answer:** It identifies a particular deploy, making it easier to reproduce or compare a specific version even after later deploys.

### Exercise 4: Sensitive artifact

If an old deploy exposed a secret, is deleting the deploy sufficient?

**Answer:** No. Revoke or rotate the secret and investigate access. Deletion alone does not invalidate a credential.

## Challenges

### Challenge 1: Write a rollback checklist

List three things to verify after publishing a previous deploy.

**Answer:** Confirm the correct deploy is published, test critical pages and API routes at the production domain, and verify related database/runtime state remains compatible. Also record the live commit/deploy and coordinate a source fix.

### Challenge 2: Design a preview review

What should a reviewer check before approving a high-impact production deploy?

**Answer:** Confirm the preview reflects the intended commit, inspect key desktop/mobile flows, test links/forms/authentication, review build logs and environment contexts, check accessibility/security-sensitive behavior, and understand database migrations and rollback steps.

## Key takeaways

- Production deploys serve the main site; previews and branch deploys are for review/testing.
- A deploy rollback republishes an artifact; it does not revert source, databases, or credentials.
- Check what is live and test the production domain after a publish or rollback.
- Deploy retention varies; preserve important release evidence outside old artifacts.
- Treat deploy deletion as irreversible and rotate exposed secrets separately.

## Official references

- [Manage deploys](https://docs.netlify.com/deploy/manage-deploys/manage-deploys-overview/)
- [Production deploys](https://docs.netlify.com/deploy/deploy-types/production-deploy/)
- [Deploy Previews](https://docs.netlify.com/deploy/deploy-types/deploy-previews/)
- [Deploy overview and contexts](https://docs.netlify.com/deploy/deploy-overview/)
