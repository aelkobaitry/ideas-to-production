# v1 basics: check the spec before making tasks

Things people expect from any app with accounts, which specs tend to leave out. For each one, the spec says yes (and it gets a task), no (written under Out of scope), or the humans decide (Open questions).

## Accounts
- [ ] Sign-in methods (password, emailed link, username or email)
- [ ] Forgot password / reset
- [ ] Resend the confirmation email; what happens to never-confirmed sign-ups
- [ ] Unique usernames, checked as they're typed
- [ ] Sign out lands somewhere sensible
- [ ] Delete account and what happens to their content

## Email
- [ ] Who sends the app's emails (built-in sender limits, custom sender, domain)

## People and content
- [ ] How someone finds people or content (search, invite links)
- [ ] Empty states for every list (new user's first visit)
- [ ] Likes, comments, edits and deletes: which exist in v1
- [ ] Moderation or reporting, even if "none in v1"

## Housekeeping
- [ ] Cleanup of orphaned files and stale records
- [ ] Rate limits on anything that sends email or costs money

## Every screen
- [ ] Loading, empty and error states
- [ ] Phone width first, keyboard and screen-reader basics

## Mockups vs spec
- [ ] Every control in the mockups is in the spec (or marked out of scope)
- [ ] Every spec feature has a place in the mockups
