# How to work through these labs

## The loop for every lab

1. **Read** the linked documentation before writing anything. The labs list specific
   pages and tell you what to focus on. They do not summarize the docs for you.
2. **Write down** in your journal, in your own words, what each concept does. If you
   cannot explain it in two sentences, read the page again.
3. **Build** the tasks. Type the code yourself. Do not copy-paste from the docs;
   retype examples and change them to fit the spec.
4. **Verify** with the acceptance checks at the bottom of the lab. A lab is done only
   when every check passes.
5. **Break it on purpose.** Every lab has a "Break it" section. Cause the failure,
   read the real error message, and record it in your journal. Error messages you have
   already seen are the ones you can fix quickly at work.
6. **Answer the self-check questions** in the journal without looking anything up.
   Then check your answers against the docs.
7. **Commit and tag** (`git tag lab-NN-done`).

## Rules for using AI

The goal is to remove dependency, so the rules are strict at first:

| Situation | Allowed? |
|-----------|----------|
| Generating code, manifests, workflows or commands for a lab task | No |
| Explaining a concept before you have read the docs | No |
| Explaining a concept after you have read the official page and written your own summary | Yes, then compare it with your summary |
| Explaining an error message after a 30-minute timebox of your own debugging | Yes, but ask for the cause only, never the fix |
| Reviewing code you have finished and that passes all checks | Yes |

Each time you use AI, write one line in your journal's "AI usage" section: what you
asked and why the docs did not answer it. After a few labs this list tells you exactly
which topics you need to study more.

## How to get unstuck without AI

Work down this list in order. Most problems are solved by step 3.

1. **Read the whole error message**, including the first line of a stack trace, not
   only the last.
2. **Use built-in help.** You will find answers here faster than in a search engine
   once you are used to them:
   - Bash: `help <builtin>`, `man <command>`, `man bash` then `/` to search
   - Python: `python -m pydoc <module>`, `help(obj)` in the REPL, `dir(obj)`
   - Docker: `docker <command> --help`, `docker inspect`, `docker logs`, `docker events`
   - Kubernetes: `kubectl explain <resource>.<field> --recursive`, `kubectl describe`,
     `kubectl get events --sort-by=.metadata.creationTimestamp`, `kubectl logs --previous`
   - AWS CLI: `aws <service> <command> help`, `--debug`, `--dry-run` (EC2)
   - Terraform: `terraform -help <command>`, `terraform console` to evaluate
     expressions, `terraform state show <address>`, `TF_LOG=DEBUG` for provider calls
   - FastAPI: the interactive API docs at `/docs` show what your app actually accepts
   - GitHub Actions: enable step debug logging by setting the `ACTIONS_STEP_DEBUG`
     secret or variable to `true`
3. **Reduce the problem.** Reproduce it with the smallest possible input: one container,
   one Pod, one function, one IAM action.
4. **Search the official docs** for the exact field or flag name.
5. **Search the project's GitHub issues** for the exact error string.
6. Only then use a general web search or Stack Overflow.

## Reading documentation efficiently

- Read the **concepts** pages before the **reference** pages. Reference pages tell you
  what a field is called; concept pages tell you why it exists.
- Keep the reference open while you write. For Kubernetes this is the
  [API reference](https://kubernetes.io/docs/reference/kubernetes-api/); for AWS it is
  the service's API reference and the CLI reference; for Python it is the
  [standard library reference](https://docs.python.org/3/library/index.html).
- When a doc page shows a full example, close it and try to write the example from
  memory before using it.

## Timeboxes

Suggested time per lab is 4 to 10 hours spread over several sessions. If you spend
more than 2 hours stuck on a single task with no progress, skip it, note it in the
journal, and come back after the next lab. Often the next lab explains the missing
piece.
