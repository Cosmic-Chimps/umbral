### Security

- Takes the fix for a .NET denial-of-service flaw (CVE-2026-128145, GHSA-jhxf-6qff-p2jg) in .NET
  10.0.0 to 10.0.15. The image now runs .NET 10.0.16, and Umbral pins the patched
  `Microsoft.Bcl.Cryptography` 10.0.16 that its token libraries would otherwise bring in at
  10.0.2. Pull the new image to take it. Nothing else changes.
