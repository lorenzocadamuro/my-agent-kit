# /my:review: the watch after a submitted review

Step 11 of [SKILL.md](SKILL.md). It starts on its own, on a colleague's PR, after a review submitted as a comment or a request for changes (never in `pending` mode, where nothing is submitted). The user's yes to the outcome at step 8's gate is the yes to everything below, so nothing here asks again.

A background command polls the PR's commits, comments, reviews and review requests (never its CI). It wakes when the author replies in a thread, adds a comment, pushes a commit, tags the user or requests the user's review again, and ends when the PR closes.

On each wake, run the follow-up review from the saved analysis: the commits after the reviewed head, every open thread and the author's replies, and all new code at the same depth (steps 3–7). When the new commits change what users see or use, run step 6 again on the new head.

1. **Resolve a thread** only when the head holds its fix (name the commit or the line), or when the author's answer settles it and nothing in the code contradicts that answer. The call is `gh api graphql -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}' -F id=<thread id>`, with the thread's `id` from step 1's query. Leave every other thread open. The mutation is checked against GitHub's schema and not yet run on a real PR: when it fails, report the error and leave the thread open.
2. **When every block is fixed and no new finding remains,** submit `APPROVE` with a short summary, without a question.
3. **When there is a new finding,** or a thread that needs an answer from the user, stop: bring back the updated analysis and the drafts, and ask the outcome as step 8 does. The kit never posts a reply in a thread on its own: a reply is the user's to post.

After each follow-up, the watch starts again, until the PR closes or the user stops it.
