django_errors 2.3.20 (2026-12-16)
=================================

No significant changes.


django_errors 2.3.19 (2026-12-03)
=================================

No significant changes.


django_errors 2.3.18 (2026-11-29)
=================================

No significant changes.


django_errors 2.3.17 (2026-10-27)
=================================

No significant changes.


django_errors 2.3.16 (2026-09-16)
=================================

Bug Fixes
---------

- Monkey-patch ``BaseContext.__copy__`` on Python 3.14 so Django admin
  changelists and ``context.new()`` no longer raise AttributeError
  (Django #35844; still broken in released 5.2.17).


﻿django_errors 2.3.16 (2026-08-14)
=================================

* Add `django_errors.mail_identity` — host Subject tags aligned with SH
  (PROD core/edge omit hostname; CLIENT/TEST keep hostname). Consumers call
  `apply_mail_identity_defaults(globals())` so `mail_admins` / managers
  use the same vocabulary as library shell mail.


django_errors 2.3.15 (2026-08-14)
=================================

No significant changes.


django_errors 2.3.14 (2026-08-09)
=================================

No significant changes.


django_errors 2.3.13 (2026-07-14)
=================================

No significant changes.


django_errors 2.3.12 (2026-07-08)
=================================

No significant changes.


django_errors 2.3.11 (2026-07-02)
=================================

No significant changes.


django_errors 2.3.10 (2026-06-15)
=================================

No significant changes.


Django_Errors 0.9.4-dev (2021-11-12)
====================================


No significant changes.
