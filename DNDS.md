ky@ichiky-VivoBook-ASUSLaptop-E410MAB-E410MA:~/Documents/CSC2024$ hashcat -m 7400 -a 0 hash.txt dico.txt lol.txt -O
hashcat (v6.2.5) starting

OpenCL API (OpenCL 2.0 pocl 1.8  Linux, None+Asserts, RELOC, LLVM 11.1.0, SLEEF, DISTRO, POCL_DEBUG) - Platform #1 [The pocl project]
=====================================================================================================================================
* Device #1: pthread-Intel(R) Celeron(R) N4020 CPU @ 1.10GHz, 1366/2797 MB (512 MB allocatable), 2MCU

Minimum password length supported by kernel: 0
Maximum password length supported by kernel: 15

Hashes: 1 digests; 1 unique digests, 1 unique salts
Bitmaps: 16 bits, 65536 entries, 0x0000ffff mask, 262144 bytes, 5/13 rotates
Rules: 1

Optimizers applied:
* Optimized-Kernel
* Zero-Byte
* Single-Hash
* Single-Salt

Watchdog: Temperature abort trigger set to 90c

Host memory required for this attack: 0 MB

Dictionary cache built:
* Filename..: dico.txt
* Passwords.: 1
* Bytes.....: 58
* Keyspace..: 1
* Runtime...: 0 secs

The wordlist or mask that you are using is too small.
This means that hashcat cannot use the full parallel power of your device(s).
Unless you supply more work, your cracking speed will drop.
For tips on supplying more work, see: https://hashcat.net/faq/morework

Approaching final keyspace - workload adjusted.           

Session..........: hashcat                                
Status...........: Exhausted
Hash.Mode........: 7400 (sha256crypt $5$, SHA256 (Unix))
Hash.Target......: $5$a.Aeyx04z2zs6MnE$jLqVIuKZopV//mhWlUCy2hiMAA4zLef...yhm4q/
Time.Started.....: Sat Mar  9 22:53:11 2024 (0 secs)
Time.Estimated...: Sat Mar  9 22:53:11 2024 (0 secs)
Kernel.Feature...: Optimized Kernel
Guess.Base.......: File (dico.txt)
Guess.Queue......: 1/2 (50.00%)
Speed.#1.........:        0 H/s (0.00ms) @ Accel:64 Loops:128 Thr:1 Vec:4
Recovered........: 0/1 (0.00%) Digests
Progress.........: 1/1 (100.00%)
Rejected.........: 1/1 (100.00%)
Restore.Point....: 1/1 (100.00%)
Restore.Sub.#1...: Salt:0 Amplifier:0-0 Iteration:0-128
Candidate.Engine.: Device Generator
Candidates.#1....: [Copying]
Hardware.Mon.#1..: Temp: 47c Util: 80%

The wordlist or mask that you are using is too small.
This means that hashcat cannot use the full parallel power of your device(s).
Unless you supply more work, your cracking speed will drop.
For tips on supplying more work, see: https://hashcat.net/faq/morework

Approaching final keyspace - workload adjusted.           

Session..........: hashcat                                
Status...........: Exhausted
Hash.Mode........: 7400 (sha256crypt $5$, SHA256 (Unix))
Hash.Target......: $5$a.Aeyx04z2zs6MnE$jLqVIuKZopV//mhWlUCy2hiMAA4zLef...yhm4q/
Time.Started.....: Sat Mar  9 22:53:11 2024 (0 secs)
Time.Estimated...: Sat Mar  9 22:53:11 2024 (0 secs)
Kernel.Feature...: Optimized Kernel
Guess.Base.......: File (lol.txt)
Guess.Queue......: 2/2 (100.00%)
Speed.#1.........:        0 H/s (0.00ms) @ Accel:16 Loops:512 Thr:1 Vec:4
Recovered........: 0/1 (0.00%) Digests
Progress.........: 0
Rejected.........: 0
Restore.Point....: 0
Restore.Sub.#1...: Salt:0 Amplifier:0-0 Iteration:0-512
Candidate.Engine.: Device Generator
Candidates.#1....: [Copying]
Hardware.Mon.#1..: Temp: 47c Util: 82%

Started: Sat Mar  9 22:52:11 2024
Stopped: Sat Mar  9 22:53:13 2024
ichiky@ichiky-VivoBook-ASUSLaptop-E410MAB-E410MA:~/Docu