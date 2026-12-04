# Reviews and comments

## Triage

Every unresolved thread, review with findings and top-level comment with findings needs a decision, however old: `gh pr view "$PR" --repo "$REPO" --json reviews,comments` plus the thread list below. Skip what a later push already addressed (resolve that bot thread without a reply) and what you already answered, unless the reviewer added something since. Still resolve a bot thread whose finding is settled but left open. Review bots help, but they are not always right: verify every finding against the current source before changing anything.

If the repo has `.macroscope/check-run-agents/*.md`, read those rules before replying to a Macroscope finding, since its findings cite them.

For each finding, pick one:

- **Real bug in the intended case, small fix**: fix it, commit, push. Prefer the fix that deletes or narrows code.
- **Real problem within this PR's goal, but the fix is too big**: stop and ask the user.
- **False positive**: reply with the reason.
- **Valid but outside this PR's goal, or grows it**: decline with a reason and list it as a follow-up in the report. This covers unneeded tests, guards for edge cases that do not matter, extra integration or compatibility, and small performance costs.

Keep the PR at the size the user's goal needs. Review loops grow a PR one cheap-looking fix at a time.

Resolve a bot's thread once it is fixed or answered. Never resolve a human reviewer's thread: reply, and leave it to them.

## Writing a comment

Comments are posted as the user. Never add a bot callout, signature or "on behalf of" line, and never mention that an agent wrote them.

- Lead with the conclusion.
- Cite the code, behavior, check or reproduction it rests on.
- Separate verified facts from judgment.
- Keep it short: no filler, canned thanks or status narration.
- Check the whole comment, quotes and attachments included, for secrets and private details.
- Check the raw Markdown for blank lines around quotes, lists and code blocks.

Do not post a comment that serves no purpose: no "fixed", no "still waiting", no summary of the push. A push already answers a finding that needed a fix. Reply only when the fix is not obvious from the diff.

## Commands

- Reply in a thread (`reply.md` in `$DIR`): `gh api "repos/$REPO/pulls/$PR/comments/<comment-id>/replies" -F body=@"$DIR/reply.md"`
- List threads with their ids:

  ```bash
  gh api graphql --paginate -f owner="${REPO%/*}" -f name="${REPO#*/}" -F pr="$PR" -f query='
    query($owner:String!,$name:String!,$pr:Int!,$endCursor:String){repository(owner:$owner,name:$name){
      pullRequest(number:$pr){reviewThreads(first:100,after:$endCursor){
        pageInfo{hasNextPage endCursor}
        nodes{id isResolved isOutdated path
          first:comments(first:1){nodes{databaseId author{login} body}}
          last:comments(last:1){nodes{author{login} body}}}}}}}'
  ```

  `last` tells whether the latest word in a thread is yours or the reviewer's.

- Resolve a thread: `gh api graphql -f id=<thread-id> -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}'`

After posting, confirm GitHub returned the comment URL. When a thread needs a reply, resolve it only after the reply is posted.
