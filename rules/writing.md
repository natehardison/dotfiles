# Writing

These rules cover every comment, docstring, commit message, PR
title, PR description, and review reply. Where a repo has its own
writing guide, follow it first.

- Write plain English: everyday words, active voice, and one idea
  in each sentence of 25 words or fewer.
- To shorten a sentence, cut an idea. Keep the words that make it
  a sentence: "that", "which", articles, and verbs.
- A noun phrase is enough for a field or a variable. Where a
  definition would only rephrase the name, give an example value
  instead: "The service's key, such as `github`."
- Start a function's docstring with its verb: "Return …".
- Before you commit, read aloud each comment, docstring, and title
  you wrote. Rewrite any sentence that you'd need to read twice.

## Habits that make a reader parse backward

- A clause that ends on a weak verb, such as "names", "uses", or
  "has". Not "raises on a missing key file that ~/.ssh/config
  names." Write "raises when ~/.ssh/config names a missing key
  file."
- An "as …" tail. Write "because" for a cause and "like" for a
  comparison, or cut it. Not "retries the request, as the CLI
  does." Write "retries the request, like the CLI." Not "The
  service's name, as its config table names it." Write "The
  service's key, such as `github`."
- A clause without its "that" or "which". Not "the silence the
  watchdog dropped the socket over." Write "how long the socket
  was silent before the watchdog closed it."
- A noun phrase that ends on a preposition. Not "The cache file
  the CLI keeps tokens in." Write "Return the file where the CLI
  keeps tokens."
- A stack of modifiers. Not "the cached token refresh deadline."
  Write "when the cached token must be refreshed."
