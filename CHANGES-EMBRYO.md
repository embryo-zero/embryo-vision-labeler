# Changes made by Embryo-Zero (Embryo Zero Backyard Data Center Corporation) to cvat

Forked from 271806d (commit 271806d) on 2026-11-16. All changes are on the `embryo` branch; `git log` has the full detail.

| Date | Files | Change |
|---|---|---|
| 2026-11-16 | EMBRYO.md, LEGAL.md, CHANGES-EMBRYO.md (new) | Fork notes, legal notes and this list. No original file changed yet. |
| 2026-11-16 | README.md | Embryo name at the top; the original README follows unchanged |
| 2026-12-14 | cvat/settings/base.py, cvat/apps/iam/views.py | Sign-ups closed by default: CVAT_ALLOW_SIGNUP=true opens them; otherwise /api/auth/register answers 403 |
| 2026-12-14 | cvat/apps/iam/urls.py | The sign-up address is only registered when CVAT_ALLOW_SIGNUP=true, so the page hides "Create an account" (tests that sign up need CVAT_ALLOW_SIGNUP=true) |
| 2026-12-14 | cvat-ui/src/index.html | No Google Fonts (the page uses local fonts); page title Embryo Vision Labeler (based on CVAT) |
