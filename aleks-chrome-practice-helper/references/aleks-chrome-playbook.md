# ALEKS Chrome Playbook

This reference captures the practical workflow for helping with ALEKS practice or homework in the user's existing Chrome tab.

## Safety Boundaries

- Do not click `Submit Assignment` unless the user explicitly asks for submission, not just checking answers.
- Do not transmit private information beyond the normal answer entry that the user requested.
- Do not bypass login, CAPTCHA, browser interstitials, or paywalls.
- Do not replace the user's active ALEKS session with web search answers.
- Do not keep working blindly after a wrong answer. Diagnose first.

## Chrome Setup And Recovery

Use the active Chrome plugin when the user points at Chrome or depends on their logged-in session.

Expected sequence:

1. Initialize the Chrome browser runtime according to the current Chrome control instructions.
2. Read the Chrome browser documentation in full when required by the plugin.
3. Call `browser.nameSession(...)`.
4. Use `browser.user.openTabs()` and claim the visible ALEKS tab with `browser.user.claimTab(...)`.
5. Reuse the claimed `tab` variable.
6. Before ending the browser portion of the turn, call `browser.tabs.finalize({ keep: [] })` or the appropriate finalization call, and make it the last Chrome action.

If Chrome reports unavailable:

1. Wait about 2 seconds.
2. Retry a lightweight call like `browser.user.openTabs()`.
3. If it still fails, read the plugin troubleshooting guidance.
4. Run the plugin's read-only checks from the Chrome plugin root:
   - `scripts/chrome-is-running.js --check`
   - `node scripts/installed-browsers.js --check` if the script is not directly executable
   - `scripts/check-extension-installed.js --json`
   - `node scripts/check-native-host-manifest.js --json` if the script is not directly executable
5. If Chrome is running, the extension is enabled, and the native host is correct, ask the user before opening a Chrome window for reconnect.

## Reading The Current ALEKS Item

Use the cheapest observation that answers the next decision:

- DOM text for prompts, answer boxes, and buttons.
- Screenshot for geometry diagrams, custom graph widgets, and layout-sensitive controls.
- Targeted DOM evaluation for IDs, button labels, feedback text, current question number, and hidden accessible labels.

Useful page signals:

- Question number and total count near the top.
- `Check`, `Continue`, `Validate`, `Save For Later`, and `Submit Assignment` buttons near the bottom.
- Custom ALEKS math inputs often have IDs starting with `ansed_input_`.
- Proof editors often use table IDs containing `tabed` and proof IDs containing `proofed`.

Avoid large full-body dumps unless the question container is already identified.

## Filling Math Inputs

ALEKS math input fields can reject direct `.fill(...)` in some contexts. Prefer clicking the input, clearing it, and pressing characters.

Reusable approach:

```js
async function typeMathById(id, text) {
  const loc = tab.playwright.locator('#' + id);
  const count = await loc.count();
  if (count !== 1) throw new Error('Expected one math input: ' + id);
  await loc.click({ force: true });
  await tab.playwright.waitForTimeout(100);
  await loc.press('Meta+A').catch(async () => {});
  await loc.press('Backspace').catch(async () => {});
  for (const ch of String(text)) {
    await loc.press(ch);
    await tab.playwright.waitForTimeout(60);
  }
}
```

After typing, read the displayed value or screenshot before checking when the entry is complex.

## Multiple Choice And Table Questions

- Identify each visible option by label and nearby text.
- For dropdowns, inspect native `select` elements first. If there is no native select, use the visible custom menu.
- For tables, fill one row or cell at a time and re-read the row after interaction.
- If options repeat, scope to the current question container or row before clicking.

## Graphing Questions

ALEKS graph widgets often require coordinate clicks instead of normal DOM interaction.

Recommended process:

1. Screenshot the graph.
2. Read the axis range and grid spacing from the prompt or graph labels.
3. Derive two or more exact coordinate points from the equation or slope.
4. Convert math coordinates to screen coordinates.
5. Use `tab.cua.click({ x, y })` for graph points when Playwright locator clicks do not place points correctly.
6. Screenshot or inspect the graph after plotting.
7. Click `Check`.

Coordinate helper for symmetric ALEKS grids that include a one-unit visual margin around the labeled range:

```js
function screenFromCoordSym(rect, xmin, xmax, x, y) {
  const step = rect.w / (xmax - xmin + 2);
  return {
    x: Math.round(rect.x + rect.w / 2 + x * step),
    y: Math.round(rect.y + rect.h / 2 - y * step)
  };
}
```

If the graph has no margin, use `rect.w / (xmax - xmin)` or derive spacing from adjacent gridlines. Verify visually before checking.

## Geometry Proof Editors

For ALEKS proof tables:

1. Read the diagram carefully and solve the proof before interacting.
2. Use `Send To Proof` for provided `Given` statements and final `Prove` statements when available.
3. Fill each row as a statement plus reason.
4. Use `Validate` after a complete row. ALEKS may add the next row only after validation.
5. If the reason field is blank, inspect whether it is a native dropdown, a custom dropdown, or a generated zero-height control.
6. Try the intended keyboard flow: focus the statement input, then `Tab` to the rules/reasons list.
7. If `Tab` skips to `Validate`, click the reason cell and inspect newly visible overlays or menus.
8. If the editor is an old ALEKS script component, inspect IDs containing `proofed`, `tabed`, `dropdown`, and hidden accessible labels. Decode or inspect page scripts only when needed, and never output huge script bodies into the conversation.

Common geometry rules:

- Vertical angles are congruent.
- Corresponding angles are congruent when parallel lines are cut by a transversal.
- If corresponding angles are congruent, then the two lines are parallel.
- Alternate interior angles are congruent when parallel lines are cut by a transversal.
- If alternate interior angles are congruent, then the two lines are parallel.
- Same-side interior angles are supplementary when parallel lines are cut by a transversal.
- If same-side interior angles are supplementary, then the two lines are parallel.

Always choose the rule matching the diagram and the given/prove direction.

## Checking And Continuing

After `Check`:

- Look for `Correct`, green feedback, a `Continue` button, or other clear confirmation.
- If correct, click `Continue`.
- If the item remains on the same question with feedback, read the feedback and revise.
- If an answer is marked wrong and the cause is not obvious, pause the loop and explain the issue.

After `Validate` in proofs:

- If a new row appears, continue with the next proof step.
- If the proof finishes, click `Check` when required.
- If nothing changes, inspect whether the current row is incomplete.

## Working In Chinese

When the user writes in Chinese, keep progress updates and summaries in Chinese. Use concise explanations:

- State the math idea, not every UI detail.
- Example: "这题用对应角逆定理：∠6 和 ∠2 是对应角，已知它们全等，所以 r ∥ s。"
- Mention if a tool/browser issue, not internal runtime jargon.

## End Of Turn

Before the final response:

1. Finish any needed question interaction.
2. Do not leave required browser sessions running.
3. Finalize Chrome tabs as the final browser action.
4. Report completed range and any blocker.
