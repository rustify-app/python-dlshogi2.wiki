## Why
In production between 20 and 22 Oct, 10 of the 13 new accounts never wrote anything. Writing took four steps (create a diary in a dialog, open it, create an entry, then write), and nothing on Home asked anyone to write. See `docs/features/first-entry.md`.

## What
**API: a starter diary**
- On an account's first authenticated request (`ensureProvisioned`, right after `provisionUser`), the API creates one **private diary in the personal group**. Its name follows the account's language: 「わたしの日記」 / "My diary" / … in all 15 locales (`defaultDiary.name` in `email-templates/locales`).
- **Exactly once per account.** The new column `user_settings.default_diary_at` is claimed with a single `INSERT … ON CONFLICT DO UPDATE … WHERE default_diary_at IS NULL RETURNING`, so concurrent first requests create one diary. Any account that has ever made a diary, including a deleted one, gets none. Someone who deletes the starter diary does not get it back.
- **Existing accounts** with zero diaries get one lazily on their next sign-in, through the same path. There is no backfill.
- **Never for sub-profiles or exchange aliases.** Those profiles are never claimed.
- **Language source:** stored locale, then `user_metadata.locale` from the sign-up form, then `Accept-Language`, then English. The app now sends `Accept-Language` set to its UI language, because the native HTTP client sends none.
- **Plan limits:** Free limits owned *shared groups*, not diaries, and the starter diary lives in the personal group. It never blocks creating diaries or groups, and renaming works like any other diary.
- Errors are logged and never fail sign-in.

**App: Home "write today"** (`features/home/views/home/write_today_card.dart`)
- **Nothing written on the shelf:** a prominent card with today's date, 「今日のことを、ひとこと書いてみませんか」, a reassurance line, the diary's prompt for today if it has one, and one button, **書く**, which opens `/diaries/<id>/today` (today's entry in the editor, created if needed).
- **Wrote before, but not today:** a single quiet 「今日を書く」 button.
- **Wrote today:** nothing. Home looks as it did before.
- **Diary choice:** the last opened diary (now remembered on every platform), then the most recently written one, then the personal one, then the first. With an empty shelf the button falls back to `/diaries/new`.
- The ad slot and `AdBannerFrame` are untouched.

## Migration
`supabase/migrations/20261025000001_default_diary.sql` is additive only: it adds one nullable column, `user_settings.default_diary_at timestamptz`. `prisma/schema.prisma` is updated to match.

## Tests
- Unit, `tests/unit/default-diary.test.ts`: idempotent, one diary under 8 concurrent calls, none for a sub-profile or alias, lazy creation for existing accounts, deleted diaries respected, names in 15 locales.
- E2E against real Postgres, `tests/e2e/default-diary.e2e.test.ts`: a fresh account has exactly one private diary, 6 concurrent first requests still make one, `Accept-Language: ja` gives 「わたしの日記」, an old account gets one lazily, an account with a deleted diary gets none, and a sub-profile or alias gets none.
- Mobile, `test/home/write_today_card_test.dart`: the three modes, the diary choice, the prompt, and navigation.
- Screenshots, `test/home/home_write_today_screenshot_test.dart`: new user (with and without a prompt), writer who has not written today, writer who has, at 320/390/1280 px, light and dark. CI stores them under `build/screenshots/home/`.
- `node scripts/l10n/check-arb-parity.mjs` passes.

## How to measure
Track the share of new accounts with ≥1 entry within 24h of sign-up. The SQL is in the doc; the baseline is 3 of 13.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_0118hDAjcXeeUxqJXYSFAiez
