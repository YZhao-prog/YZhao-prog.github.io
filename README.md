# yzhao-prog.github.io

Personal site of **Yang Zhao** — incoming software engineer at Splunk, working on database
kernels and distributed systems.

🔗 **Live:** https://yzhao-prog.github.io

The site is a terminal. Pages are commands (`bio`, `experience`, `projects`), tools live in
`/bin` (`ls`, `grep`, `less`, with pipes and Tab completion), and `sql` queries the résumé
as tables:

    sql select category, count(*) from skills group by category

It is one static `index.html` with no build step, served by GitHub Pages. The terminal is
xterm.js and the pages are markdown rendered to ANSI; both libraries load from a CDN. All
content lives in the `DOCUMENTS` array at the top of the inline script.
`Yang_Zhao_Resume.pdf` is the downloadable résumé and `og.png` is the link-preview card.
