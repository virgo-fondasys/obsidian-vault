### AI Write bad naming
Solution: Add this to the agent.md
```
### Naming
Names are the main documentation. Pick names a reader can understand without

opening another file or reading the surrounding lines. This applies to

everything: functions, variables, constants, object keys, config values, types,

props, files and folders.

- **Name the domain thing, not the shape.** `newsletterFormCandidates`, not `candidates`. `VERTICALS_WITHOUT_FALLBACK_NEWSLETTER_FORM`, not `NO_FALLBACK_FORM_VERTICALS`.

- **A generic noun needs a qualifier.** `form`, `data`, `item`, `config`, `value`, `result`, `message`, `handler` say nothing on their own. Say *which* form, *which* data.

- **Booleans read as a statement:** `canShowFallbackNewsletterForm`, `isFiniteScroll`, `hasAffiliateTag`.

- **Functions start with a verb that says what comes back:** `getNewsletterFormCandidates`, `computeInjectionPoints`, `mapArticleToTemplate`.

- **Never shadow.** A helper named `groupId` that fills a field named `groupId` makes both unreadable.

- **Folder and file names describe what is inside them.** `NewsletterSignupForm/` says more than `NewsletterSignup/`.

- **Prefer a longer unambiguous name over a short clever one.** Length costs nothing; a second reading costs time.

- **One name per concept, across the whole feature.** If the PRD calls it a "fallback form", the code calls it a fallback form too.

  

Before settling on a name, ask: reading this line on its own, in a file I did

not write, would I know what it refers to? If not, rename it.
```

### AI Can't test using real browser
Solution: use agent-browser cli and give them access to it

### AI too much write a comment
Solution:  add [comment policy rule](obsidian://open?vault=fondasys&file=Broadsheet%2FAi%20Agent%20Workflow%2FComment%20policy)
And in the agent.md add high level overview for comment policy:
```
### Comments

**Do not add comments by default.** See `.claude/rules/comment-policy.md` for

the full rule. Clear naming, structure and types do the explaining. Only

comment what the code cannot express: why a non-obvious approach was chosen, a

constraint or trade-off, a workaround, behaviour an external system forces, or

a PRD / ticket / spec reference.
```

### AI has this problem when use agent-browser "The daemon choked on the ad-heavy page. Restarting the session and blocking ad/measurement hosts so the page can settle"
Solution:
