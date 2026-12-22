# Ugur Celik (ucsurf)

Open-source security research through source-code review and responsible disclosure.

I read open-source code, report issues privately to maintainers, and publish small security tools.

- [uc.surf](https://uc.surf) — findings, tools, and notes
- [Findings](https://uc.surf/findings/)
- [Tools](https://uc.surf/tools/) — [lockreview](https://github.com/ucsurf/lockreview), [hookjack](https://github.com/ucsurf/hookjack), [disclose](https://github.com/ucsurf/disclose), [repojack](https://github.com/ucsurf/repojack), [pwnreq](https://github.com/ucsurf/pwnreq), [vuln-patterns](https://github.com/ucsurf/vuln-patterns)
- Assigned CVEs (some shared with other reporters):
  - [CVE-2026-109117](https://oath-toolkit.codeberg.page/CVE-2026-109117.html) in OATH Toolkit libpskc, a PSKC signature verification bypass.
  - [CVE-2026-119196](https://github.com/pyasn1/pyasn1/security/advisories/GHSA-2qm8-x737-gmw5) in pyasn1, quadratic CPU use when decoding constructed BIT STRING values (credited with other reporters).
  - [CVE-2026-141401](https://github.com/fb55/css-what/security/advisories/GHSA-4x64-245j-54h4) in css-what, selectors that can carry CSS rule boundaries through parsing and output.
  - [CVE-2026-141400](https://github.com/fb55/css-what/security/advisories/GHSA-2xp8-p559-r942) in css-what, deeply nested selectors that overflow the parser call stack (credited with other reporters).
  - [CVE-2026-129515](https://nlnetlabs.nl/downloads/unbound/CVE-2026-129515.txt) in unbound, a null pointer dereference while scrubbing empty CNAME RRsets (duplicate report; the vendor advisory credits other reporters).
  - [CVE-2026-154331](https://github.com/Kludex/python-multipart/security/advisories/GHSA-2mhv-3mch-9wvq) in python-multipart, Content-Disposition and Content-Type parameter parsing that differs from RFC 9110 (credited with other reporters).
- [Buy Me a Coffee](https://buymeacoffee.com/ucsurf)

As of 22 December 2026, 156 reports have been accepted by maintainers and 111 have been published as advisories.

Contact: [info@uc.surf](mailto:info@uc.surf)
