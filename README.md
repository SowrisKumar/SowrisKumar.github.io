# sowriskumar.github.io

My personal site. Live at https://sowriskumar.github.io

## What is here

- `index.html` - the whole site. All CSS and JS are inline. No build step, no dependencies.
- `Sowris_Kumar_Sripathy_Resume.pdf` - my resume. The site loads this file directly, both in
  the resume overlay and behind the Download PDF button.
- `.nojekyll` - tells GitHub Pages to serve the files as they are instead of running Jekyll.

## Do not edit index.html here

The source lives in the `Public Portfolio` folder of my portfolio project. Edit
`portfolio.html` there, then copy it over and push:

```bash
cp "../Public Portfolio/portfolio.html" index.html && cp "../Public Portfolio/Sowris_Kumar_Sripathy_Resume.pdf" . && git add -A && git commit -m "Update site" && git push
```

Editing the copy here works, but the next copy over will overwrite it.
