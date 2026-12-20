# T-004 Update vendored libraries
**Goal:** Remove known vulnerabilities.
**Context:** jQuery 3.2.1 (CVE-2019-11358, CVE-2020-11022/11023); Bootstrap 3.3.7 (CVE-2018-14040/14041/14042, CVE-2019-8331; plus CVE-2024-6484/6485 affecting all 3.x) and EOL; no CSP; inline WOW script.
**Steps:** No Bootstrap JS plugin is used, so the simplest fix is to drop `js/bootstrap.min.js` and `js/jquery.min.js` (WOW.js does not need jQuery) — confirm with the user. Otherwise: jQuery 3.7.x and Bootstrap 3.4.1 (fixes the 2018/2019 CVEs, not the 2024 ones). Longer term: Bootstrap 5 (separate decision). Move WOW init to a file and add a CSP at the host.
**Acceptance criteria:** No known-vulnerable JS shipped; layout and WOW animations unchanged.
**Related files:** `js/jquery.min.js`, `js/bootstrap.min.js`, `css/bootstrap.min.css`, `index.html` L170-L177
