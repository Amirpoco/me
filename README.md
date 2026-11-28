import sys
import urllib.request
import urllib.error

SECURITY_HEADERS = [
    "Content-Security-Policy",
    "X-Frame-Options",
    "X-Content-Type-Options",
    "Strict-Transport-Security",
    "Referrer-Policy",
    "Permissions-Policy",
]


def check_headers(url: str) -> None:
    if not url.startswith(("http://", "https://")):
        url = "https://" + url

    try:
        req = urllib.request.Request(url, headers={"User-Agent": "SecurityHeaderChecker/1.0"})
        with urllib.request.urlopen(req, timeout=10) as response:
            headers = {k.lower(): v for k, v in response.headers.items()}
            print(f"Target: {url}")
            print(f"Status: {response.status}\n")

            for header in SECURITY_HEADERS:
                value = headers.get(header.lower())
                if value:
                    print(f"[+] {header}: {value}")
                else:
                    print(f"[-] {header}: Missing")
    except urllib.error.URLError as exc:
        print(f"[!] Request failed: {exc.reason}")


if name == "main":
    if len(sys.argv) != 2:
        print("Usage: python header_checker.py <target_url>")
        sys.exit(1)

    check_headers(sys.argv[1])
