# Visuals

## Decide

- **Skip** when nothing a user can see changed.
- **Video** for a whole flow: several screens or steps, an interaction, an animation, a transition.
- **Screenshots** for a static change. Use one pair per meaningful viewport or state (for example desktop and mobile, empty and filled).
- **After only** for UI that did not exist before.
- Before and after must be the same kind (both videos or both images). When the flow is new on an existing page, the before video is a few seconds of the old page.

## Capture

Use whatever capture capability the user's harness provides. This skill does not prescribe a tool.

- Work in `$DIR` (defined in `SKILL.md`). Use file names without whitespace: `desktop-before.png`, `flow-after.mp4`.
- **Before**: `git worktree add --detach "$DIR/base" "$UPSTREAM/<base>"`, run it, and capture. If it cannot start (missing data, setup too heavy, broken base), publish the after alone and add one line under the visuals saying why. Then run `git worktree remove --force "$DIR/base"`.
- **After**: run the pushed head, not uncommitted local edits, at the same viewport, data and state as the before.
- **Equal heights**: GitHub vertically centers a shorter image in a table cell. For full-page pairs, pad the bottom of the shorter page until both scroll heights match, then capture. Never add space above. For a component, capture the same scoped region instead.
- **Videos**: keep the source frame rate and trim the navigation lead-in. A recording context may lose the authentication of the page you opened before it, so authenticate inside the recording context.
- Never capture or publish tokens, bypass secrets, authenticated query strings or browser state files.

Supported formats: PNG, JPEG, GIF, WebP, MP4, MOV, WebM.

## Format and publish

`$SKILL/scripts/format.mjs` replaces only the `<!-- before-and-after:start/end -->` block. It fails when the body lacks that pair; add it right after **Why the change** inside the `to-pr` block, then retry. It only accepts media inside its working directory.

Run each block below as one command, as written: its subshell moves into `$DIR` itself and publishes only if every step before succeeded. A failed formatter must never reach `gh pr edit`, or the PR body would be emptied.

### Images

```bash
( set -euo pipefail; cd "$DIR"
MEDIA=(--before desktop-before.png --after desktop-after.png
       --before mobile-before.png  --after mobile-after.png)
printf '%s\n' "$(gh pr view "$PR" --repo "$REPO" --json body --jq .body)" > body.md
node "$SKILL/scripts/format.mjs" --body-file body.md "${MEDIA[@]}" \
  --label Desktop --label Mobile > body-next.md
node "$SKILL/scripts/format.mjs" --attach-list "${MEDIA[@]}" > attach.txt
ATTACH=(); while IFS= read -r f; do ATTACH+=(--attach "$f"); done < attach.txt
gh pr edit "$PR" --repo "$REPO" --body-file body-next.md "${ATTACH[@]}" )
```

For an after-only preview, pass `--after` without `--before`.

### Videos

Visuals live in the PR body only: never upload them through a comment. `gh --attach` does not rewrite local paths inside `<video src>`, so publish in two edits of the body:

1. Upload: publish the videos on their own lines, exactly like the images block above, with `MEDIA=(--before flow-before.mp4 --after flow-after.mp4)`. `gh pr edit --attach` uploads them and replaces each local path with its final URL.
2. Turn them into a table, reading the URLs back from the block in before/after order (`sed -n 1p`/`2p`, not array indexes, which differ between bash and zsh):

   ```bash
   ( set -euo pipefail; cd "$DIR"
   printf '%s\n' "$(gh pr view "$PR" --repo "$REPO" --json body --jq .body)" > body.md
   sed -n '/before-and-after:start/,/before-and-after:end/p' body.md \
     | grep -o 'https://github.com/user-attachments/assets/[A-Za-z0-9-]*' > urls.txt
   node "$SKILL/scripts/format.mjs" --body-file body.md \
     --before-video-url "$(sed -n 1p urls.txt)" --after-video-url "$(sed -n 2p urls.txt)" \
     --label "Checkout flow" > body-next.md
   gh pr edit "$PR" --repo "$REPO" --body-file body-next.md )
   ```

   For an after-only video, `urls.txt` has one line: pass it as `--after-video-url` and omit `--before-video-url`.

If step 2 fails, the videos stay uploaded in the body: retry step 2 only. One flow per pair: for several pairs, read the URLs two by two (`1p`/`2p`, `3p`/`4p`) and repeat the `--before-video-url`/`--after-video-url`/`--label` flags in order.

## Verify and clean up

If an upload fails (for example, no push access to the base repository), continue without visuals and say why in the report.

Fetch the published body. Check that no local path (`./...`) remains in the block (if one does after a partial upload, empty the block and publish again), and that the visuals sit right after **Why the change**, inside the `to-pr` block. Delete the capture files; `$DIR` itself stays until the end.
