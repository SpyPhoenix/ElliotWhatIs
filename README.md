<img src="/images/logo.png" alt="Elliot, What Is?" width="500">

Elliot, What Is? is a website that helps people understand cybersecurity (and other) concepts. It explains how things work in plain English, with a diagram on every topic page.

## What is on each page

- A short answer to “What is it?”
- A diagram for visual learners
- A deeper “How it works” explanation
- Code or commands to try, on most pages
- Safety tips and links to related pages

You can also search every page using the Search link under the title.

## Topics

| Section | Pages |
| --- | --- |
| Cybersecurity | Argon2id password saving, strong passwords, two step codes, stopping fast guessing, SQL injection, XSS, encryption, file fingerprints, fake links |
| Networking | How networks work, DNS, port scanner, firewalls |
| Tools and gadgets | Nmap, Wireshark, Flipper Zero |
| Malware | What malware is, viruses, worms and trojans, ransomware, rootkits, spyware and keyloggers, botnets |

## Run it locally

The site is plain HTML, CSS and JavaScript, so there is nothing to build.

```bash
git clone https://github.com/SpyPhoenix/ElliotWhatIs.git
cd ElliotWhatIs
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open http://127.0.0.1:8000 in your browser.

## Try the code examples

Some pages use Python packages. On Linux or macOS, set them up like this:

```bash
python3 -m venv locks
source locks/bin/activate
pip install argon2-cffi cryptography pyotp
```

Tools such as Nmap, Wireshark, rkhunter and ufw are installed separately.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site |
| `404.html` | Shown when a page is missing |
| `images/logo.png` | The logo |

## Add a page

Everything lives in `index.html`. Give your new page an `id`, then add it to:

1. `P` for the name, intro, diagram, code and safety tips
2. `D` for the “How it works” text
3. `S` to place it in a section
4. `R` for its “See also” links

To have certain words link to your page automatically, add them to `K`.

## Use it responsibly

Only test computers, networks and devices that you own or have permission to test.

## Author

By [Spy Phoenix](https://github.com/SpyPhoenix).
