# Chapter 19: Netlify Forms, Submissions, and Spam Protection

Netlify Forms can collect submissions from deployed HTML forms without requiring you to build a separate form API. Netlify detects supported form markup during deployment, then stores submissions for your project. Form detection and plan limits can change, so verify the current Forms docs and account settings before using it for a real service.

## 1. Enable form detection

Enable automatic form detection in the project's Forms settings, then deploy a form so Netlify can scan the generated HTML. A typical static HTML form looks like:

```html
<form name="contact" method="POST" data-netlify="true">
  <label>
    Your name
    <input type="text" name="name" required>
  </label>
  <label>
    Email
    <input type="email" name="email" required>
  </label>
  <label>
    Message
    <textarea name="message" required></textarea>
  </label>
  <button type="submit">Send</button>
</form>
```

Each form needs a unique `name`, and each field needs a `name` so submissions can be identified. Deploy the updated site and confirm the form appears in the project's Forms area.

## 2. JavaScript-rendered forms

If a framework creates the form only in the browser after page load, Netlify's build-time scanner may not see it. Follow the current framework-specific instructions; some setups need a static HTML form definition and a matching AJAX submission. Ensure the hidden `form-name` field and all expected field names are included in the request.

## 3. Handle success and errors

You can use the form's `action` attribute for a success page or handle submissions with JavaScript. In either case, show a clear success or error state and prevent duplicate submissions when appropriate. Test with a real deploy preview because form detection occurs during deployment.

## 4. Spam prevention

Netlify filters submissions and supports additional measures such as a honeypot field or reCAPTCHA in supported configurations. A honeypot is a hidden field intended to catch automated bots. If you enable one, keep it blank in legitimate submissions and follow exact current setup instructions. Test submissions can be flagged as spam, so check both verified and spam lists.

Spam protection reduces noise but does not guarantee that every submission is safe. Treat submitted values as untrusted, validate them before downstream processing, and do not use a public form as a privileged command interface.

## 5. Privacy and sensitive information

Collect only information you need. Do not use a basic contact form to collect payment card data, passwords, health records, or other sensitive information without a compliant and appropriately secured system. Limit who can view submissions, define retention practices, and disclose how data is used.

## 6. Troubleshoot missing submissions

- Confirm form detection is enabled and the latest deploy includes the form.
- Verify the rendered HTML contains the expected form name and fields.
- Check the project's Forms area and spam submissions list.
- For AJAX forms, compare the submitted field names with the static form definition.
- Confirm the form POST is not redirected or intercepted by another route.

## Exercises

### Exercise 1: Why field names matter

What is the purpose of `name="email"` on an input?

**Answer:** It gives the submitted value a key so the form handler can identify it.

### Exercise 2: Form not detected

The form is created only after a client-side JavaScript render. Why might Netlify not detect it?

**Answer:** Detection scans the built/deployed HTML; markup that exists only at browser runtime may not be present for the scanner. Use the documented static definition or framework-specific approach.

### Exercise 3: Spam tab

A test submission is missing from verified submissions. Where else should you look?

**Answer:** Check the spam submissions view and review spam-prevention settings.

## Challenges

### Challenge 1: Build a contact form

Create a form with name, email, and message; include clear labels and required fields; deploy a preview and submit test data.

**Answer:** Use the sample markup above, deploy after enabling form detection, and confirm the test submission appears. Use realistic, non-sensitive test content and check spam submissions if it does not appear.

### Challenge 2: Add a honeypot

Add a honeypot field for `bot-field` and explain what a valid visitor should submit.

**Answer:** Follow Netlify's current honeypot syntax, declare the `bot-field` hidden input, and leave it blank for real visitors. A completed field signals likely bot traffic; don't hide it in a way that prevents legitimate form processing.

## Key takeaways

- Enable form detection and redeploy for Netlify to process form markup.
- Give every form and field stable, unique names.
- JavaScript-rendered forms may require a static definition or framework-specific setup.
- Check spam submissions and test with a real deployed form.
- Collect minimal data and protect access to submissions.

## Further reading

- [Netlify Forms setup](https://docs.netlify.com/manage/forms/setup/)
- [Spam filters](https://docs.netlify.com/manage/forms/spam-filters/)
- [Form troubleshooting](https://docs.netlify.com/manage/forms/troubleshooting-tips/)
