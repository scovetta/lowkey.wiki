Results from running Lowkey against CCADB (10/24/2026):

```
> C:\dev\src\lowkey\target\release\lowkey-check.exe --range 0-32767 --fermat-steps 1000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
baseline: finding (exit 1)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 160 --ec-pattern zeros --pattern-bits 159 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
160-zeros: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 160 --ec-pattern ones --pattern-bits 159 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
160-ones: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 160 --ec-pattern zero-run --pattern-bits 148 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
160-zero-run: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 160 --ec-pattern one-run --pattern-bits 148 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
160-one-run: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 192 --ec-pattern zeros --pattern-bits 191 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
192-zeros: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 192 --ec-pattern ones --pattern-bits 191 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
192-ones: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 192 --ec-pattern zero-run --pattern-bits 180 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
192-zero-run: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 192 --ec-pattern one-run --pattern-bits 180 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
192-one-run: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 224 --ec-pattern zeros --pattern-bits 223 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
224-zeros: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 224 --ec-pattern ones --pattern-bits 223 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
224-ones: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 224 --ec-pattern zero-run --pattern-bits 212 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
224-zero-run: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 224 --ec-pattern one-run --pattern-bits 212 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
224-one-run: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 256 --ec-pattern zeros --pattern-bits 255 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
256-zeros: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 256 --ec-pattern ones --pattern-bits 255 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
256-ones: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 256 --ec-pattern zero-run --pattern-bits 244 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
256-zero-run: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 256 --ec-pattern one-run --pattern-bits 244 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
256-one-run: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 320 --ec-pattern zeros --pattern-bits 319 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
320-zeros: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 320 --ec-pattern ones --pattern-bits 319 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
320-ones: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 320 --ec-pattern zero-run --pattern-bits 308 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
320-zero-run: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 320 --ec-pattern one-run --pattern-bits 308 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
320-one-run: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 384 --ec-pattern zeros --pattern-bits 383 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
384-zeros: finding (exit 1)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 384 --ec-pattern ones --pattern-bits 383 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
384-ones: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 384 --ec-pattern zero-run --pattern-bits 372 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
384-zero-run: finding (exit 1)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 384 --ec-pattern one-run --pattern-bits 372 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
384-one-run: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 512 --ec-pattern zeros --pattern-bits 511 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
512-zeros: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 512 --ec-pattern ones --pattern-bits 511 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
512-ones: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 512 --ec-pattern zero-run --pattern-bits 500 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
512-zero-run: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 512 --ec-pattern one-run --pattern-bits 500 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
512-one-run: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 521 --ec-pattern zeros --pattern-bits 520 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
521-zeros: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 521 --ec-pattern ones --pattern-bits 520 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
521-ones: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 521 --ec-pattern zero-run --pattern-bits 509 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
521-zero-run: no finding (exit 0)
> C:\dev\src\lowkey\target\release\lowkey-check.exe --filter-bits 521 --ec-pattern one-run --pattern-bits 509 --max-candidates 5000000 --fermat-steps 25000 --threads 4 --quiet C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\ccadb.csv
521-one-run: no finding (exit 0)
Finished: exit 1. Summary: C:\dev\src\lowkey\target\ccadb-scans\20261023T211140Z-3b80b532\summary.csv
```

Findings:

```
[row 9238 2025 row 236 4B2460A466F95FD40113BCDCCA2CEB29B3B093921DE45474DA7DF48874C630B1] VULNERABLE: subject "CN=EM OV CS CA - G3C,O=eMudhra Inc,C=US": P-384 (secp384r1) private key is 237 (0xed)
[row 9240 2025 row 238 432EC25F0D28DE9006D97BF752F17BBB2CD41F669933FCB072D9A1148D0261F3] VULNERABLE: subject "CN=EM EV TLS CA - G3C,O=eMudhra Inc,C=US": P-384 (secp384r1) private key is 56 (0x38)
[row 9244 2025 row 242 CB6E15165AC802E9B3F993F16C25D41F4E81C21EBDE71AE1B012AC00BF9C7C3F] VULNERABLE: subject "CN=EM OV TLS CA - G3C,O=eMudhra Inc,C=US": P-384 (secp384r1) private key is 4 (0x4)
[row 9245 2025 row 243 0164D7CEAE5BB909C272AF151FF44B1177AE9B47D9424B94F1D9558C30934D19] VULNERABLE: subject "CN=EM DV TLS CA - G3C,O=eMudhra Inc,C=US": P-384 (secp384r1) private key is 230 (0xe6)
[row 9250 2025 row 248 98B896625C0C230ADEEC3EB2CF6AAD5001ECF9156A68644E82374CE5833BC25B] VULNERABLE: subject "CN=EM OV TLS CA - G3B,O=eMudhra BV,C=NL": P-384 (secp384r1) private key is 155 (0x9b)
[row 9251 2025 row 249 9E39DE2881273ACC225A149C72BA3E0F51424963669AB633EE1DC7DF5DB067B4] VULNERABLE: subject "CN=EM OV CS CA - G3B,O=eMudhra BV,C=NL": P-384 (secp384r1) private key is 66 (0x42)
[row 9254 2025 row 252 42C4ACCD12C4F59597925E1A08A7A90102608543809308D50EC427E118BA1493] VULNERABLE: subject "CN=EM DV TLS CA - G3B,O=eMudhra BV,C=NL": P-384 (secp384r1) private key is 156 (0x9c)
[row 9255 2025 row 253 E7568FE6E12331F4FD7DE61DA4C7559D0F8EB192A218D4741A3BA75184333838] VULNERABLE: subject "CN=EM EV TLS CA - G3B,O=eMudhra BV,C=NL": P-384 (secp384r1) private key is 115 (0x73)
[row 9275 2025 row 273 45A883F349AEDFD5F3A649B5498FFB121712BA8B448F3F2A91DBC5A766FCDDBE] VULNERABLE: subject "CN=EM DV TLS CA - G3B,O=eMudhra BV,C=NL": P-384 (secp384r1) private key is 156 (0x9c)
[row 9325 2025 row 323 84112972B8E59D14560AE7E7119654474AAD119990CF3722BFC1E3B91615E1FD] VULNERABLE: subject "CN=EM OV CS CA - G3C,O=eMudhra Inc,C=US": P-384 (secp384r1) private key is 237 (0xed)
[row 9327 2025 row 325 5F1DED4DD590AF74631290CF073B122A2AAC6A1FA479778A0BD43579BD832699] VULNERABLE: subject "CN=EM OV TLS CA - G3B,O=eMudhra BV,C=NL": P-384 (secp384r1) private key is 155 (0x9b)
[row 9329 2025 row 327 7485B51C0ED192878FA1D2F948FB529AE1842CC5086C4B67F7BE5B2039DE9489] VULNERABLE: subject "CN=EM OV TLS CA - G3C,O=eMudhra Inc,C=US": P-384 (secp384r1) private key is 4 (0x4)
[row 9335 2025 row 333 62B7F9868263F72F6911FC78CEAF72C1979158B7368BF648683BB2AA39B02E72] VULNERABLE: subject "CN=EM DV TLS CA - G3C,O=eMudhra Inc,C=US": P-384 (secp384r1) private key is 230 (0xe6)
[row 9336 2025 row 334 A496E23AC0CAB8155FC9B117B97EAE368EFCBB9041AEC8804D5A308D2D01C2D8] VULNERABLE: subject "CN=EM OV CS CA - G3B,O=eMudhra BV,C=NL": P-384 (secp384r1) private key is 66 (0x42)
[row 9344 2025 row 342 FD9D5C2DBBD4995AB69B8D50C439D9527B00529199C2FD01B2174EB58F07021F] VULNERABLE: subject "CN=EM EV TLS CA - G3C,O=eMudhra Inc,C=US": P-384 (secp384r1) private key is 56 (0x38)
[row 9346 2025 row 344 579480AEA166290BD3C643589E795FC0D0E54E86505D180F1DFF99EFD3199512] VULNERABLE: subject "CN=EM EV TLS CA - G3B,O=eMudhra BV,C=NL": P-384 (secp384r1) private key is 115 (0x73)
```
