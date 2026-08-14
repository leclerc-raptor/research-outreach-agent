Research Outreach Agent

A single HTML file that finds professors at a university, verifies their email addresses against a real page, and drafts personalized cold emails for you to review.

What makes it different: most tools like this just ask a model to list professors and their emails — and the model invents a good share of them, because flastname@university.edu is a pattern it can produce without ever having seen the real address. This one runs an actual web search over the department's faculty directory and takes each address off the page it appears on. Every result links to that page so you can check it. When it can't find an address, it says so instead of filling in a guess.

Beta — newly rewritten and not yet tested at scale. Bug reports welcome.

Use it

Download index.html, open it in a browser, paste an API key from console.anthropic.com, fill in the Profile tab, and enter a university.

Notes

Your API key isn't stored. It's gone on refresh. There's no backend — search the file for fetch(, there are two calls and both go to api.anthropic.com.

It costs money. Web search is $10 per 1,000 searches, so a university lookup runs about $0.15–0.30. The status line shows the running cost.

It never sends anything. It saves drafts to Gmail for you to read and send yourself. Please keep the lists short and actually read what goes out — faculty inboxes are a shared resource
