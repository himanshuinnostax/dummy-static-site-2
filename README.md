# dummy-static-site

A minimal static site for testing: `index.html` and `style.css`, no build step.

## View locally

Open `index.html` in a browser, or run:

```
npx serve .
```

Auto rescan test 1: the first PR on this site, to check the Defectly gate on a new repo.
Auto rescan test 1, second commit: a new commit on PR #1, so the Defectly gate gets a synchronize event.
