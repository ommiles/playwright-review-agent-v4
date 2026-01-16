# Playwright Code Review Agent - v4 (Opt-in Checkbox)

Opt-in code review via PR description checkbox. Only runs when requested AND Playwright files changed.

## Why v4?

| Version | Trigger | Blocking? |
|---------|---------|-----------|
| v1 | Always (comment) | No |
| v2 | Always (review) | Yes (with branch protection) |
| v3 | Always (status) | Yes (with branch protection) |
| **v4** | **Checkbox opt-in** | **Yes (when requested)** |

v4 is ideal for:
- Teams that want optional code review
- Avoiding unnecessary API costs
- Gradual rollout / adoption

## How It Works

```
┌─────────────────────┐
│   PR Opened/Edited  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Checkbox checked?  │──── No ───▶ Skip (no action)
└──────────┬──────────┘
           │ Yes
           ▼
┌─────────────────────┐
│ Playwright changes? │──── No ───▶ Skip (no action)
└──────────┬──────────┘
           │ Yes
           ▼
┌─────────────────────┐
│   Run Claude Review │
└──────────┬──────────┘
           │
           ▼
    Set status + Comment
```

## PR Template

The included PR template adds this to all PRs:

```markdown
## Automation Options

- [ ] Run Playwright Code Review

> Check the box above to trigger automated code review...
```

Users check the box to opt-in:

```markdown
- [x] Run Playwright Code Review
```

## Triggers

| Event | Runs? |
|-------|-------|
| PR opened with checkbox unchecked | ❌ No |
| PR opened with checkbox checked | ✅ Yes (if Playwright files changed) |
| Checkbox checked after PR opened | ✅ Yes (re-triggers on edit) |
| New commit pushed (checkbox checked) | ✅ Yes |
| New commit pushed (checkbox unchecked) | ❌ No |

## Structure

```
.
├── .github/
│   ├── workflows/
│   │   └── playwright-code-review.yml
│   └── pull_request_template.md       # Includes checkbox
├── apps/backend-e2e/playwright/
│   ├── CONVENTIONS.md
│   └── tests/components/
│       ├── button-good.spec.ts
│       └── button-bad.spec.ts
└── scripts/code-review-agent/
    └── ...
```

## Local Testing

```bash
npm install
cp .env.example .env  # Add ANTHROPIC_API_KEY

npm run review -- --file apps/backend-e2e/playwright/tests/components/button-bad.spec.ts
```

## GitHub Setup

```bash
cd ~/Code/playwright-review-agent-v4

# 1. Create repo
gh repo create playwright-review-agent-v4 --public --source=. --push

# 2. Add secret: Settings → Secrets → ANTHROPIC_API_KEY

# 3. Create test PR (with checkbox checked in body)
git checkout -b test-checkbox
echo "// test" >> apps/backend-e2e/playwright/tests/components/button-bad.spec.ts
git add -A && git commit -m "Test checkbox trigger"
git push -u origin test-checkbox
gh pr create --title "Test: Checkbox Opt-in" --body "## Summary
Testing checkbox opt-in

## Automation Options
- [x] Run Playwright Code Review"
```

## Enabling Merge Blocking (Optional)

If you want the status check to block merges when requested:

1. Go to repo **Settings** → **Rules** → **New ruleset**
2. Add status check: `Playwright Code Review`

Note: The status is only set when the checkbox is checked. If unchecked, no status is set.

## Thunkable Integration

To add to the main repo:

1. Copy `.github/workflows/playwright-code-review.yml`
2. Copy `scripts/code-review-agent/` folder
3. Add `ANTHROPIC_API_KEY` to repo secrets
4. Update existing PR template to include:
   ```markdown
   - [ ] Run Playwright Code Review
   ```

The agent is completely opt-in — no impact on PRs that don't check the box.
