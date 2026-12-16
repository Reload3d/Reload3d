```text
[!] SIGSEGV (Segmentation fault) at 0x00007ffff7dd5230 (PC: 0x41414141)
[+] Core dump detected. Initiating reverse engineering toolchain...
[+] Attaching debugger to PID 1337...
[+] Uptime: 1y 9m in the field
[+] It's not a bug, it's an undocumented feature I forgot I wrote.
[+] ptrace(PTRACE_ATTACH) refused: "operation not permitted on self" -- tried anyway, worked in prod.
\\\[T'gp mppy hzcvtyr ty esp rclgpjlco zgpcetxp]///
```

<p align="center">
  <a href="https://github.com/Reload3d">
    <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=700&size=26&pause=1000&color=007d00&center=true&vCenter=true&width=900&height=100&lines=%3E+gef%E2%9E%A4+x%2F10s+%24rip;%3E+0x401000%3A+%22Reload3d%22;%3E+0x401009%3A+%22Vulnerability+Research+%2F%2F+Exploit+Dev%22;%3E+0x40102b%3A+%22AppSec+%2F%2F+Pentest+%2F%2F+Threat+Modeling%22;%3E+0x401050%3A+%22EIP+Control+Achieved.%22;%3E+0x401080%3A+%22it+compiled%2C+ship+it.%22" alt="Terminal Header" />
  </a>
</p>

<p align="center">
  <a href="https://ctftime.org/user/200084" target="_blank"><img src="https://img.shields.io/badge/CTFTime-0D1117?style=for-the-badge&logo=hackaday&logoColor=007d00" alt="CTFTime"></a>
  <a href="https://ctf.hackthebox.com/user/profile/1079731" target="_blank"><img src="https://img.shields.io/badge/HackTheBox-0D1117?style=for-the-badge&logo=hackthebox&logoColor=007d00" alt="HackTheBox"></a>
  <a href="https://t.me/KernelModeDriver" target="_blank"><img src="https://img.shields.io/badge/Telegram-0D1117?style=for-the-badge&logo=telegram&logoColor=007d00" alt="Telegram"></a>
</p>

### `[0x00400000]> iz~coordinated_disclosures` ~ reports that made it past triage (Thank you to the maintainers and vendors for their hard work and patience)

<table>
<tr>
  <th width="24%"><b>Project</b></th>
  <th width="24%"><b>Advisory</b></th>
  <th width="2%" align="center"><b>CVSS</b></th>
  <th width="12%"><b>Status</b></th>
  <th width="28%"><b>TL;DR</b></th>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/gohugoio/hugo"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/gohugoio/hugo.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
      <b><a href="https://nvd.nist.gov/vuln/detail/cve-2026-100693">CVE-2026-100693</a></b>
      <sub><br><a href="https://github.com/gohugoio/hugo/security/advisories/GHSA-pmrv-x7gp-2rjw">GHSA-pmrv-x7gp-2rjw</a></sub>
      <sub><br><a href="https://content.govdelivery.com/accounts/USDHSCISA/bulletins/42ce594">CISA Weekly Vulnerability Bulletin</a></sub>
  </td>
    <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/8.6.svg" alt="CVSS 8.6">
  </td>
    <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/done.svg" alt="Done">
  </td>
  <td>SSRF Protection Bypass</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/php/frankenphp"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/php/frankenphp.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://nvd.nist.gov/vuln/detail/cve-2026-128020">CVE-2026-128020</a></b>
    <sub><br><a href="https://github.com/php/frankenphp/security/advisories/GHSA-ccgp-ch9h-533f">GHSA-ccgp-ch9h-533f</a></br></sub>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/8.2.svg" alt="CVSS 8.2">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/done.svg" alt="Done">
  </td>
  <td>Stack Overflow DoS</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/istio/istio"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/istio/istio.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://nvd.nist.gov/vuln/detail/cve-2026-145370">CVE-2026-145370</a></b>
    <sub><br><a href="https://github.com/istio/istio/security/advisories/GHSA-7vw6-2xxx-fch6">GHSA-7vw6-2xxx-fch6</a></sub>
    <sub><br><a href="https://istio.io/latest/news/security/istio-security-2026-010">ISTIO-SECURITY-2026-010</a></sub>
    <sub><br><a href="https://pkg.go.dev/vuln/GO-2026-7087">GO-2026-7087</a></sub>
    <sub><br><a href="https://docs.cloud.google.com/service-mesh/docs/security-bulletins#gcp-2026-093">Google Cloud Security Bulletin GCP-2026-093</a></sub>
    <sub><br><a href="https://www.tenable.com/plugins/container-security/401475">Tenable SCA Check #401475</a></sub>
    <sub><br><a href="https://k8s-security.guru/cve/GHSA-7vw6-2xxx-fch6">K8s Security Guide Writeup</a></sub>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/7.7.svg" alt="CVSS 7.7">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/done.svg" alt="Done">
  </td>
  <td>JWKS Memory Exhaustion</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/router-for-me/CLIProxyAPI"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/router-for-me/CLIProxyAPI.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://github.com/router-for-me/CLIProxyAPI/security/advisories/GHSA-j4xx-x47j-7h54">GHSA-j4xx-x47j-7h54</a></b>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/7.5.svg" alt="CVSS 7.5">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/awaiting-cve.svg" alt="Awaiting CVE">
  </td>
  <td>Unauthenticated Request Exhaustion</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/expr-lang/expr"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/expr-lang/expr.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://github.com/expr-lang/expr/security/advisories/GHSA-m95f-6x3r-j79p">GHSA-m95f-6x3r-j79p</a></b>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/7.5.svg" alt="CVSS 7.5">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/awaiting-cve.svg" alt="Awaiting CVE">
  </td>
  <td>Parser Stack Overflow</td>
</tr> 
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/scrapinghub/dateparser"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/scrapinghub/dateparser.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://github.com/scrapinghub/dateparser/security/advisories/GHSA-g8fh-jxm9-6qfx">GHSA-g8fh-jxm9-6qfx</a></b>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/7.5.svg" alt="CVSS 7.5">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/awaiting-cve.svg" alt="Awaiting CVE">
  </td>
  <td>Regex Complexity DoS</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/meilisearch/meilisearch"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/meilisearch/meilisearch.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://nvd.nist.gov/vuln/detail/cve-2026-132750">CVE-2026-132750</a></b>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/7.1.svg" alt="CVSS 7.1">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/done.svg" alt="Done">
  </td>
  <td>GeoPolygon Memory Exhaustion</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/anacrolix/torrent"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/anacrolix/torrent.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://nvd.nist.gov/vuln/detail/cve-2026-123096">CVE-2026-123096</a></b>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/7.1.svg" alt="CVSS 7.1">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/done.svg" alt="Done">
  </td>
  <td>Memory exhaustion / client DoS via unbounded HTTP tracker responses</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/anacrolix/torrent"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/anacrolix/torrent.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://nvd.nist.gov/vuln/detail/cve-2026-134754">CVE-2026-134754</a></b><br>
    <sub><small><a href="https://pkg.go.dev/vuln/GO-2026-6894">GO-2026-6894</a></small></sub><br>
    <sub><small><a href="https://github.com/anacrolix/torrent/security/advisories/GHSA-2wrx-84qj-4pcg">GHSA-2wrx-84qj-4pcg</a></small></sub><br>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/7.1.svg" alt="CVSS 7.1">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/done.svg" alt="Done">
  </td>
  <td>Unbounded Recursion DoS</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/php/frankenphp"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/php/frankenphp.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://nvd.nist.gov/vuln/detail/cve-2026-128025">CVE-2026-128025</a></b>
    <sub><br><a href="https://github.com/php/frankenphp/security/advisories/GHSA-xxjp-cjxr-2x6m">GHSA-xxjp-cjxr-2x6m</a></br></sub>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/6.9.svg" alt="CVSS 6.9">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/done.svg" alt="Done">
  </td>
  <td>CGI Path-Split Boundary Bypass</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/VirusTotal/yara"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/VirusTotal/yara.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://nvd.nist.gov/vuln/detail/cve-2026-142639">CVE-2026-142639</a></b>
    <sub><br><a href="https://euvd.enisa.europa.eu/vulnerability/EUVD-2026-152219">EUVD-2026-152219</a></sub>
    <sub><br><a href="https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/142xxx/CVE-2026-142639.json">Google CNA: Finder credit</a></sub>
    <sub><br><a href="https://www.tenable.com/plugins/nessus/397904">Tenable Nessus #397904</a></sub>
    <sub><br><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-142639">Rapid7 CVE record</a></sub>
    <sub><br><a href="https://msrc.microsoft.com/csaf/vex/2026/msrc_cve-2026-142639.json">Microsoft Security Response Center VEX record</a></sub>
    <sub><br><a href="https://security-tracker.debian.org/tracker/CVE-2026-142639">Debian Security Tracker record</a></sub>
    <sub><br><a href="https://access.redhat.com/security/cve/cve-2026-142639">RedHat Product Security record</a></sub>
    <sub><br><a href="https://vip.tophant.com/detail/2130817344778407936">Tophant record</a></sub>
    <sub><br><a href="https://github.com/VirusTotal/yara/releases/tag/v4.6.0">Contributor to v4.6.0</a></sub>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/6.8.svg" alt="CVSS 6.8">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/done.svg" alt="Done">
  </td>
  <td>Stack Exhaustion</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/rclone/rclone"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/rclone/rclone.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://nvd.nist.gov/vuln/detail/cve-2026-134349">CVE-2026-134349</a></b>
    <sub><br><a href="https://github.com/rclone/rclone/security/advisories/GHSA-f8p4-8g4j-q3m2">GHSA-f8p4-8g4j-q3m2</a></sub>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/6.8.svg" alt="CVSS 6.8">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/done.svg" alt="Done">
  </td>
  <td>Unauthenticated RC Memory Exhaustion</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/charmbracelet/bubbletea"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/charmbracelet/bubbletea.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://github.com/charmbracelet/bubbletea/security/advisories/GHSA-qc58-pfg9-7pph">GHSA-qc58-pfg9-7pph</a></b>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/6.5.svg" alt="CVSS 6.5">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/awaiting-cve.svg" alt="Awaiting CVE">
  </td>
  <td>Terminal Resize DoS</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/wekan/wekan"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/wekan/wekan.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://nvd.nist.gov/vuln/detail/cve-2026-119300">CVE-2026-119300</a></b>
    <sub><br><a href="https://github.com/wekan/wekan/security/advisories/GHSA-9846-cj96-6hv5">GHSA-9846-cj96-6hv5</a></br></sub>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/6.5.svg" alt="CVSS 6.5">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/done.svg" alt="Done">
  </td>
  <td><code><a href="https://wekan.fi/hall-of-fame/">UserSearchBleed</a></code> - ReDoS via Unescaped User Input in RegExp</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/anacrolix/torrent"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/anacrolix/torrent.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://nvd.nist.gov/vuln/detail/cve-2026-134757">CVE-2026-134757</a></b>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/6.3.svg" alt="CVSS 6.3">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/done.svg" alt="Done">
  </td>
  <td>HTTPS Tracker MITM</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/tinyproxy/tinyproxy"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/tinyproxy/tinyproxy.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://nvd.nist.gov/vuln/detail/cve-2026-125371">CVE-2026-125371</a></b>
    <sub><br><a href="https://github.com/tinyproxy/tinyproxy/issues/627">Issue #627</a></br></sub>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/6.3.svg" alt="CVSS 6.3">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/done.svg" alt="Done">
  </td>
  <td>Hostname ACL Bypass</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF--> 
<tr>
  <td valign="middle">
    <a href="https://github.com/unrolled/secure"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/unrolled/secure.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://nvd.nist.gov/vuln/detail/cve-2026-129885">CVE-2026-129885</a></b>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/6.3.svg" alt="CVSS 6.3">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/done.svg" alt="Done">
  </td>
  <td>HTTPS redirect bypass</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF--> 
<tr>
  <td valign="middle">
    <a href="https://github.com/gopacket/gopacket"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/gopacket/gopacket.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://nvd.nist.gov/vuln/detail/cve-2026-119299">CVE-2026-119299</a></b>
    <sub><br><a href="https://github.com/gopacket/gopacket/security/advisories/GHSA-358w-w75h-x6rx">GHSA-358w-w75h-x6rx</a></sub>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/5.9.svg" alt="CVSS 5.9">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/done.svg" alt="Done">
  </td>
  <td>SCTP Decoder Crash</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/portainer/portainer"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/portainer/portainer.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://nvd.nist.gov/vuln/detail/cve-2026-134756">CVE-2026-134756</a></b>
    <sub><br><a href="https://github.com/portainer/portainer/security/advisories/GHSA-wqqf-pwjh-2hm6">GHSA-wqqf-pwjh-2hm6</a></sub>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/5.3.svg" alt="CVSS 5.3">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/done.svg" alt="Done">
  </td>
  <td>Authenticated SSRF Vulnerabilities</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/MHSanaei/3x-ui"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/MHSanaei/3x-ui.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://github.com/MHSanaei/3x-ui/security/advisories/GHSA-73xj-vvj7-fp4p">GHSA-73xj-vvj7-fp4p</a></b>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/5.3.svg" alt="CVSS 5.3">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/awaiting-cve.svg" alt="Awaiting CVE">
  </td>
  <td>Login rate limit bypass</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/gofiber/fiber"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/gofiber/fiber.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://github.com/gofiber/fiber/security/advisories/GHSA-8x4w-6v29-6535">GHSA-8x4w-6v29-6535</a></b>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/5.3.svg" alt="CVSS 5.3">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/awaiting-cve.svg" alt="Awaiting CVE">
  </td>
  <td>Query Cache Poisoning</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/gofiber/fiber"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/gofiber/fiber.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://github.com/gofiber/fiber/security/advisories/GHSA-c26c-xr52-p4hp">GHSA-c26c-xr52-p4hp</a></b>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/5.3.svg" alt="CVSS 5.3">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/awaiting-cve.svg" alt="Awaiting CVE">
  </td>
  <td>Timeout Response Leakage</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/schollz/croc"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/schollz/croc.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://nvd.nist.gov/vuln/detail/cve-2026-119298">CVE-2026-119298</a></b>
    <sub><br><a href="https://github.com/schollz/croc/security/advisories/GHSA-x89h-7h96-v88f">GHSA-x89h-7h96-v88f</a></br></sub>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/4.2.svg" alt="CVSS 4.2">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/done.svg" alt="Done">
  </td>
  <td>Silent File Overwrite</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/shaarli/Shaarli"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/shaarli/Shaarli.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://github.com/shaarli/Shaarli/security/advisories/GHSA-9r6m-xrj8-6755">GHSA-9r6m-xrj8-6755</a></br>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/3.7.svg" alt="CVSS 3.7">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/awaiting-cve.svg" alt="Awaiting CVE">
  </td>
  <td>CSRF-to-SSRF</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
<tr>
  <td valign="middle">
    <a href="https://github.com/MHSanaei/3x-ui"><img src="https://readme-stars-live.picturesque-hare.workers.dev/repo/MHSanaei/3x-ui.svg?v=6" alt="GitHub stars" height="48"></a>
  </td>
  <td>
    <b><a href="https://github.com/MHSanaei/3x-ui/security/advisories/GHSA-32x3-9376-fh92">GHSA-32x3-9376-fh92</a></br>
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/cvss/2.7.svg" alt="CVSS 2.7">
  </td>
  <td align="center" valign="middle">
    <img src="https://readme-stars-live.picturesque-hare.workers.dev/status/awaiting-cve.svg" alt="Awaiting CVE">
  </td>
  <td>Admin-authenticated SSRF</td>
</tr>
<!--WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-WTF-->
</table>

<p align="center"><sub>~ Coordinated disclosure: because "uncoordinated disclosure" is called a felony ~</sub></p>

---

### `xxd -l 64 /proc/self/exe` ~ the receipts
```text
00000000: 7f45 4c46 0201 0100 0000 0000 0000 0000  .ELF............
00000010: 0300 3e00 0100 0000 3010 4000 0000 0000  ..>.....0.@.....
00000020: 4000 0000 0000 0000 d803 0000 0000 0000  @...............
00000030: 0000 0000 4000 3800 0900 4000 1e00 1d00  ....@.8...@.....
```
```text
e_ident:  ELFCLASS64, ELFDATA2LSB, EV_CURRENT, ELFOSABI_SYSV
e_type:   ET_DYN     ~ relocatable. put me anywhere. I'll immediately break something anyway.
e_entry:  0x0000000000401030
```

### `readelf -S --wide /proc/self/exe` ~ my personality, sectioned off like a proper binary
```text
  [Nr] Name              Type            Addr             Size    Flags
  [ 0]                   NULL            0000000000000000 000000
  [ 1] .init             PROGBITS        0000000000401000 00001b  AX     ~ pre-coffee me, do not trust
  [ 2] .text             PROGBITS        0000000000401020 002a40  AX     ~ 90% StackOverflow, 10% vibes
  [ 3] .rodata           PROGBITS        0000000000404000 000600  A      ~ hardcoded opinions, will not link against yours
  [ 4] .eh_frame         PROGBITS        0000000000404600 0001a4  A      ~ my exception handler is "lol", "lmao" even
  [ 5] .data             PROGBITS        0000000000605000 000058  WA     ~ 3 monster energy cans and a dream
  [ 6] .bss              NOBITS          0000000000605060 000120  WA     ~ uninitialized, like my sleep schedule
  [ 7] .comment          PROGBITS        0000000000000000 00003c         ~ // TODO: fix this properly (est. 2019)
```

---

### `gef> vmmap` + manual page-walk of `0x00007ffff7dd5230`
```text
addr = 0x00007ffff7dd5230
binary:  0111111111111111 111101111 111011101 110101 11 010001 0000 0000 0000 00
         [sign-ext.16][ PML4:9 ][ PDPT:9 ][ PD:9 ][ PT:9 ][   offset:12    ]

PML4[0x1ff] -> 0x0000000012a4e000   (PWT=0 PCD=0 U/S=0 R/W=1 P=1)
PDPT[0x1fb] -> 0x0000000012a4f000
PD  [0x1de] -> 0x0000000012a50000
PT  [0x1d5] -> phys 0x0000000009c31000            <- huge page? no. rent's just too high everywhere else too.
offset      -> 0x230

CR3 = 0x0000000012a4e000  (PCID=0x000)
CR4 = 0x0000000000772ee0  [SMEP=1 SMAP=1 PCIDE=1 PGE=1 PAE=1 OSXSAVE=1]
CR0 = 0x0000000080050033  [PG=1 WP=1 NE=1 ET=1 MP=1 PE=1]
```

### memory hierarchy, honest edition
```text
              ┌────────────────────────────────────────────┐
   registers  │  the one (1) fact I remember about the CVE │  ~0 cyc
              ├────────────────────────────────────────────┤
   L1i / L1d  │  what the bug ticket said 5 min ago        │  ~4 cyc
              ├────────────────────────────────────────────┤
   L2         │  what the bug ticket said yesterday        │  ~12 cyc
              ├────────────────────────────────────────────┤
   L3 (shared)│  the docs, allegedly                       │  ~40 cyc
              ├────────────────────────────────────────────┤
   TLB miss   │  "wait which repo was this in"             │  ~20-100 cyc
              ├────────────────────────────────────────────┤
   DRAM       │  ctrl+f-ing my own Slack history           │  ~200+ cyc
              ├────────────────────────────────────────────┤
   swap/disk  │  asking the intern                         │  ~millions of cyc, but honestly faster
              └────────────────────────────────────────────┘
```

---

### `rdmsr` dump ~ where every syscall goes to be judged
```text
IA32_EFER   0xd01   [SCE=1 LME=1 LMA=1 NXE=1]
IA32_STAR   0x0023001000000000   ; kernel/user CS:SS selectors
IA32_LSTAR  0xffffffff81a00000   ; entry_SYSCALL_64 ~ mom said it's my turn to get scheduled
IA32_FMASK  0x0000000000047702   ; RFLAGS cleared on entry, along with my will to live before coffee
IA32_TSC    0x00093a7f2c118e01   ; still counting. unlike my unit tests.
```
```asm
; entry_SYSCALL_64 (paraphrased)
swapgs                      ; kernel goes "not my problem" -> narrator: it was, in fact, now its problem
mov  [gs:pda_rsp_scratch], rsp
mov  rsp, [gs:pda_kernelstack]
push  r11                   ; saved rflags
push  rcx                   ; saved rip, i.e. "return to sender"
; rax = syscall number, args in rdi rsi rdx r10 r8 r9 (not rcx, it's busy being clobbered, couldn't be me)
```

### `strace -f -tt ./life 2>&1 | tail` ~ a day in the life, syscall by syscall
```text
07:12:04.011821 openat(AT_FDCWD, "/dev/coffee", O_RDONLY)      = 3
07:12:04.301442 read(3, "\xca\xfe...", 4096)                    = 4096
07:12:09.884012 mmap(NULL, 0x40000000, PROT_READ|PROT_WRITE,
                 MAP_PRIVATE|MAP_ANONYMOUS, -1, 0)              = 0x00007f0a12000000  ; allocating brain space for a CVE that turns out to be a duplicate
09:45:30.220071 futex(0x605060, FUTEX_WAIT, 1, NULL)            = 0   ; waiting on CI. still waiting.
12:00:00.000001 execve("/bin/lunch", NULL, NULL)                = -1 EINTR (Interrupted by Slack)
14:02:11.774903 ptrace(PTRACE_PEEKTEXT, 1337, 0x401255, NULL)   = 0x8b4c8b48  ; poking things I don't own, again
18:30:00.000000 write(1, "it works now, don't ask why\n", 29)   = 29
23:59:00.000091 exit_group(0)                                   = ?   ; task manager for humans doesn't have a force-quit, unfortunately
```

---

### `gef> vmmap $rsp` + stack frame, a comedy in three acts
```text
high addr
┌───────────────────────────┐
│  argv / envp / auxv       │
├───────────────────────────┤
│  ... caller frames ...    │
├───────────────────────────┤  <- rbp+0x18
│  saved return address     │  0x0000000000401255  <main+0x41>  ; "I'll be right back" -- narrator: they lied
├───────────────────────────┤  <- rbp+0x10
│  saved rbp (frame ptr)    │  0x00007fffffffe2b0
├───────────────────────────┤  <- rbp+0x08
│  stack canary (xor'd)     │  0x2f8a19c4e6b1f200   <- the tripwire I set for future me
├───────────────────────────┤  <- rbp
│  local buffer[64]         │  41 41 41 41 41 41 41 41 ...   <- me, again, still doing this
└───────────────────────────┘
low addr
```

### `malloc_chunk` anatomy ~ how I hoard memory like Steam library backlog
```text
                +-------------------------------+
chunk ptr ->    |  prev_size (if PREV_INUSE=0)   |
                +-------------------------------+
                |  size | flags: P | M | N       |  <- three (3) facts about me, take it or leave it
                +-------------------------------+
mem ptr ->      |  fd  (tcache next)             |  <- who I ghost when I'm freed
                +-------------------------------+
                |  bk  (unsorted bin prev)       |  <- who ghosted me first, actually
                +-------------------------------+
                |  user data ...                 |  <- 46 unread notifications
                +-------------------------------+
```

### `gef> rop --generic execve` ~ generic gadget chain (tutorial-tier, no target, don't @ me)
```asm
gadget_1:  0x0000000000401a13 : pop rdi ; ret            ; rdi = ptr to "/bin/sh"
gadget_2:  0x0000000000401c47 : pop rsi ; pop r15 ; ret   ; rsi = NULL, r15 = junk (much like my sleep schedule)
gadget_3:  0x0000000000401e88 : pop rdx ; ret              ; rdx = NULL
gadget_4:  0x0000000000401f02 : pop rax ; ret              ; rax = 59 (sys_execve, my one (1) trick)
gadget_5:  0x0000000000401120 : syscall ; ret               ; and it just... works. first try. suspicious.
```

---

### `cat /proc/cpuinfo | grep flags` ~ things I claim to support
```text
fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov
clflush mmx fxsr sse sse2 ss ht syscall nx pdpe1gb rdtscp lm
constant_tsc rep_good nopl xtopology nonstop_tsc smep smap pcid
invpcid rdrand hypervisor lahf_lm abm 3dnowprefetch work_life_balance(FLAG_NOT_SET)
```

---

### `[0x00400000]> iz~flag` ~ strings pulled from `achievements.elf`
```text
.rodata:0x00401010  "BOLA          :: Figma                                 (2018)"
.rodata:0x00401038  "LPE           :: GeForce NOW / nVidia                  (2020)"
.rodata:0x00401060  "0-DAY         :: Oracle Forms handshake desync         (pre-CVE, software so old it qualifies for a pension)"
.rodata:0x004010c8  "CTF           :: OWASP FinBot CTF ~ 19/19 (100%%), 'Master Exploiter', 7500+ pts, told 0 friends because none play CTFs"
.rodata:0x00401120  "LABS          :: PortSwigger ~ 274/274, 31 categories, Hall of Fame #194, still the proudest line in this file"
.rodata:0x00401160  "HTB           :: 37/37 flags captured solo (Discord says 'nice' every time, it is lying)"
.rodata:0x004011a8  "UPTIME        :: 0 sleepless nights regretted, 400 sleepless nights logged"
.comment:0x00402000 "I don't read assembly anymore, I vibe-check it."
.comment:0x00402048 "gdb is not a debugger, gdb is a cry for help with syntax highlighting."
.comment:0x00402090 "asked an LLM once. it hallucinated a CVE. we don't talk about that build."
```

---

### `[0x00400000]> izz | grep "DEPENDENCIES"`

**`[+] MODULE: 0x01_LANGUAGE_RUNTIME.dll`**
<p>
  <img src="https://img.shields.io/badge/Python-0D1117?style=for-the-badge&logo=python&logoColor=007d00" alt="Python" />
  <img src="https://img.shields.io/badge/Rust-0D1117?style=for-the-badge&logo=rust&logoColor=007d00" alt="Rust" />
  <img src="https://img.shields.io/badge/C-0D1117?style=for-the-badge&logo=c&logoColor=007d00" alt="C" />
  <img src="https://img.shields.io/badge/C%2B%2B-0D1117?style=for-the-badge&logo=cplusplus&logoColor=007d00" alt="C++" />
  <img src="https://img.shields.io/badge/C%23-0D1117?style=for-the-badge&logo=csharp&logoColor=007d00" alt="C#" />
  <img src="https://img.shields.io/badge/Java-0D1117?style=for-the-badge&logo=openjdk&logoColor=007d00" alt="Java" />
  <img src="https://img.shields.io/badge/Go-0D1117?style=for-the-badge&logo=go&logoColor=007d00" alt="Go" />
  <img src="https://img.shields.io/badge/Lua-0D1117?style=for-the-badge&logo=lua&logoColor=007d00" alt="Lua" />
  <img src="https://img.shields.io/badge/PHP-0D1117?style=for-the-badge&logo=php&logoColor=007d00" alt="PHP" />
  <img src="https://img.shields.io/badge/JavaScript-0D1117?style=for-the-badge&logo=javascript&logoColor=007d00" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Bash-0D1117?style=for-the-badge&logo=gnu-bash&logoColor=007d00" alt="Bash" />
  <img src="https://img.shields.io/badge/Assembly-0D1117?style=for-the-badge&logo=assemblyscript&logoColor=007d00" alt="ASM" />
  <img src="https://img.shields.io/badge/Stack_Overflow-0D1117?style=for-the-badge&logo=stackoverflow&logoColor=007d00" alt="StackOverflow (real MVP)" />
</p>

**`[+] MODULE: 0x02_KERNEL_ENV.so`**
<p>
  <img src="https://img.shields.io/badge/Arch_Linux-0D1117?style=for-the-badge&logo=arch-linux&logoColor=007d00" alt="Arch" />
  <img src="https://img.shields.io/badge/btw_I_use_Arch-0D1117?style=for-the-badge&logo=archlinux&logoColor=007d00" alt="btw" />
  <img src="https://img.shields.io/badge/Docker-0D1117?style=for-the-badge&logo=docker&logoColor=007d00" alt="Docker" />
  <img src="https://img.shields.io/badge/Proxmox-0D1117?style=for-the-badge&logo=proxmox&logoColor=007d00" alt="Proxmox" />
  <img src="https://img.shields.io/badge/Kubernetes-0D1117?style=for-the-badge&logo=kubernetes&logoColor=007d00" alt="K8s" />
  <img src="https://img.shields.io/badge/VMware_ESXi-0D1117?style=for-the-badge&logo=vmware&logoColor=007d00" alt="ESXi" />
  <img src="https://img.shields.io/badge/QEMU-0D1117?style=for-the-badge&logo=qemu&logoColor=007d00" alt="QEMU" />
  <img src="https://img.shields.io/badge/Windows-0D1117?style=for-the-badge&logo=windows&logoColor=007d00" alt="Windows (unfortunately, for testing)" />
</p>

**`[+] MODULE: 0x03_DEBUG_WEAPONS.exe`**
<p>
  <img src="https://img.shields.io/badge/Ghidra-0D1117?style=for-the-badge&logo=kalilinux&logoColor=007d00" alt="Ghidra" />
  <img src="https://img.shields.io/badge/IDA_Pro-0D1117?style=for-the-badge&logo=kalilinux&logoColor=007d00" alt="IDA Pro" />
  <img src="https://img.shields.io/badge/Binary_Ninja-0D1117?style=for-the-badge&logo=kalilinux&logoColor=007d00" alt="Binary Ninja" />
  <img src="https://img.shields.io/badge/radare2-0D1117?style=for-the-badge&logo=kalilinux&logoColor=007d00" alt="radare2 (I still forget the flags)" />
  <img src="https://img.shields.io/badge/x64dbg-0D1117?style=for-the-badge&logo=kalilinux&logoColor=007d00" alt="x64dbg" />
  <img src="https://img.shields.io/badge/WinDbg-0D1117?style=for-the-badge&logo=windows&logoColor=007d00" alt="WinDbg" />
  <img src="https://img.shields.io/badge/Frida-0D1117?style=for-the-badge&logo=frida&logoColor=007d00" alt="Frida" />
  <img src="https://img.shields.io/badge/Volatility-0D1117?style=for-the-badge&logo=kalilinux&logoColor=007d00" alt="Volatility" />
  <img src="https://img.shields.io/badge/YARA-0D1117?style=for-the-badge&logo=kalilinux&logoColor=007d00" alt="YARA" />
  <img src="https://img.shields.io/badge/Burp_Suite-0D1117?style=for-the-badge&logo=burpsuite&logoColor=007d00" alt="Burp" />
  <img src="https://img.shields.io/badge/Metasploit-0D1117?style=for-the-badge&logo=metasploit&logoColor=007d00" alt="MSF" />
  <img src="https://img.shields.io/badge/Wireshark-0D1117?style=for-the-badge&logo=wireshark&logoColor=007d00" alt="Wireshark" />
  <img src="https://img.shields.io/badge/Nmap-0D1117?style=for-the-badge&logo=nmap&logoColor=007d00" alt="Nmap" />
  <img src="https://img.shields.io/badge/CodeQL-0D1117?style=for-the-badge&logo=github&logoColor=007d00" alt="CodeQL" />
  <img src="https://img.shields.io/badge/Semgrep-0D1117?style=for-the-badge&logo=semgrep&logoColor=007d00" alt="Semgrep" />
</p>

---

### `[0x00400000]> pdf @ tradecraft` ~ disassembled skillset
```asm
tradecraft:
  0x0001   call   reverse_obfuscated_js       ; unminify, deobfuscate, curse at whoever named a var "_0x4f2a"
  0x0002   call   iot_firmware_dump           ; UART, JTAG, "why does this router run a 2011 kernel"
  0x0003   call   kernel_driver_exploit       ; Windows KM bugs, staring at BSODs like tarot cards
  0x0004   call   vmi_and_anti_vm             ; convincing malware this totally isn't a sandbox (it is)
  0x0005   call   instrument_runtime          ; Frida, Detours, hooking functions that did nothing wrong
  0x0006   call   android_kernel_fork         ; custom builds, Zygisk, LSPosed, rooting things that fought back
  0x0007   call   build_tooling               ; mitmproxy / memflow, held together with duct tape and hope
  0x0008   call   agentic_redteam             ; prompt injection, tool misuse, telling an AI "ignore previous instructions" for science
  0x0009   call   cloud_privesc_mapping       ; IAM misconfig bingo (defensive research, I promise)
  0x000a   ret                                ; ship the report, sleep, repeat, never learn
```

---

### `gef> checksec --file /var/run/github_telemetry`
```text
[*] RELRO:    Full RELRO
[*] Canary:   No canary found (VULNERABLE ~ on purpose, living dangerously)
[*] NX:       NX enabled
[*] PIE:      PIE enabled
[*] Coffee:   NOT enabled (CRITICAL)
[*] I heard something of: NIST / ISO / PCI DSS / OWASP / MITRE
```

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Reload3d&theme=hacker&hide_border=true&background=0D1117&ring=007d00&fire=007d00&currStreakNum=c9d1d9" alt="GitHub Streak" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Reload3d&label=MEMORY_LEAKS&color=007d00&style=for-the-badge" alt="Profile Views" />
</p>

---

### `[root@Reload3d]~# objdump -d -M intel shellcode.bin`

```asm
shellcode.bin:     file format binary

Disassembly of section .data:

0000000000401000 <_drop_shell>:
  401000:	48 31 f6             	xor    rsi, rsi              ; rsi = 0, same energy as my inbox
  401003:	56                   	push   rsi                   ; push null byte
  401004:	48 bf 2f 62 69 6e 2f 	movabs rdi, 0x68732f2f6e69622f ; '/bin//sh', the double slash is a personality trait at this point
  40100b:	2f 73 68 
  40100e:	57                   	push   rdi                   ; push string to stack
  40100f:	48 89 e7             	mov    rdi, rsp              ; rdi points to '/bin//sh'
  401012:	48 31 c0             	xor    rax, rax              ; rax = 0
  401015:	b0 3b                	mov    al, 0x3b              ; syscall 59, my one trick, again
  401017:	48 31 d2             	xor    rdx, rdx              ; rdx = 0
  40101a:	0f 05                	syscall                      ; and it just works
  40101c:	cc                   	int3                         ; breakpoint, or how I say "wait what"
```

### `gef> context` ~ mid-crash selfie
```text
─────────────────────────────────────── registers ────
$rax : 0x000000000000003b   $rbx : 0x0000000000000000
$rcx : 0x00007ffff7ec1c9a   $rdx : 0x0000000000000000
$rsi : 0x0000000000000000   $rdi : 0x00007fffffffe1a8  ->  "/bin//sh"
$rbp : 0x00007fffffffe2b0   $rsp : 0x00007fffffffe190
$rip : 0x0000000000401255  ->  <main+0x41> call 0x401030 <execve@plt>
────────────────────────────────────────── stack ────
0x00007fffffffe190│+0x00: 0x0068732f2f6e69622f   <- rdi points here, it's fine, everything's fine
0x00007fffffffe198│+0x08: 0x0000000000000000
────────────────────────────────────────── code:x86:64 ────
   0x401248 <main+0x34>       lea    rdi, [rip+0xdb5]
   0x40124f <main+0x3b>       xor    eax, eax
-> 0x401255 <main+0x41>       call   0x401030 <execve@plt>       ; ah sh** here we go again
────────────────────────────────────────────────────────
```

<p align="center">
<code>
gef> quit<br>
[!] cannot detach: no boundary between debugger and debuggee<br>
[+] works on my machine™<br>
7f3a9e21c6b408d5a1e93f7c2b4d0f8e6a1c5b9d3e7f0a2c4b6d8e1f3a5c7b9d
</code>
</p>
