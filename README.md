## Hi, I'm Kyle

I'm a vulnerability security researcher and technical lead embedded software engineer who spends his days hunting n-days in safety-critical systems and developing binary analysis tools. I help hobbyists, students, ethical hackers, and companies identify security flaws or reverse-engineer smart devices and embedded systems so they can secure or integrate these devices without expensive equipment, licenses, or extensive training and documentation.

FUN FACT #1: I'm z0mb13w4r [zom-bee wawr].  
FUN FACT #2: I'm on the [TryHackMe](https://tryhackme.com/p/z0mb13w4r) UK Wall of Fame!  
FUN FACT #3: The Lord of the Rings is my favourite books and movie trilogy.  
FUN FACT #4: At one of my previous jobs, I had the luck and privilege to do vulnerability security research on software that would run inside a nuclear reactor.

### IoT Vulnerability Security Research

We discover vulnerabilities the world hasn’t seen before, helping you eliminate critical flaws before they could pose a risk. Using advanced techniques like white-box audits, reverse engineering, and fuzzing, we focus on finding novel, previously unknown issues that traditional testing cannot reveal.

#### What We Offer

1. **Find Novel Vulnerabilities -** expose weaknesses that have never been documented.  
2. **Reverse Engineer & Analyse -** dissect software, firmware, and systems to identify hidden risks.  
3. **Validate Exploitability -** develop proof-of-concept exploits to assess real-world threats.

#### Who Needs This

1. **Developers & Tech Companies -** secure software before deployment by uncovering vulnerabilities.  
2. **Critical Infrastructure & High-Security Sector -** identify hidden threats in proprietary or legacy systems where patching is complex or impossible.  
3. **Specialised Research Organisations -** conduct deep technical assessments that support strategic cybersecurity capabilities.

#### Why Clients Trust Us

1. **Beyond Known Threats -** we don’t just scan for existing CVEs - we discover and responsibly disclose new ones.  
2. **In-Depth Security Analysis -** investigate system internals to uncover vulnerabilities that evade automated scans.  
3. **Actionable Insights -** backed by real-world experience, we deliver proof-of-concept exploits and clear, up-to-date remediation strategies.

[Sign up now](https://mailchi.mp/uber-techie.co.uk/github-newsletter) for the free newsletter for the latest news, security reports, advice and ruminations!

Contact us to strengthen your organisation’s defences today! Drop me an email: enquiries@uber-techie.co.uk

### Support & Sponsorship ###

If you find this project useful and would like to keep it maintained, with new features and a regular release cycle or want to support my research. Then, you can sponsor me or you can buy me a coffee at [PayPal](https://www.paypal.com/donate/?business=K2AR9UNGSZ4Q8&no_recurring=0&item_name=Thank+you+for+finding+this+project+useful+and+supporting+my+research.&currency_code=GBP). I will be really thankful for anything, even if it is a coffee, because that helps me a lot to know that you care:)

If you require a service contract that includes: email support, technical help, support tickets, prioritised bug fixes with immediate release. Drop me an email: enquiries@uber-techie.co.uk

### [objtools-ng v2.0](https://github.com/z0mb13w4r/objtools)

These tools were originally designed as a research project for industrial control systems (ICS) and the Internet of Things (IoT). A drop-in replacement for readelf, objcopy, and objdump that utilises the Capstone disassembly framework. The project then grew into a collection of tools for malware, binary and firmware analysis supporting x86, x86-64, ARM, ARM Thumb, AARCH64, MIPS and RISC-V architectures.

This suite of tools was inspired by a problem I encountered (FUN FACT #4) while comparing two subtly different executables that were compiled from the same source code. Also, having binaries built with different cross-compilers raises the question of which flavour of readelf or objdump to use? I started thinking about a simple solution that could be automated and didn't require a $ 7,000-a-year software license.

These problems are solved by ([READ MORE...](https://github.com/z0mb13w4r/objtools)):

1. The **Heuristic Assembly Language Analysis Engine (HALAE)**, which converts x86-64, ARM, MIPS or RISC-V assembly language into an Intermediate Language (IL) for comparison and analysis.
2. Scripts to deploy **REMnux: A Linux Toolkit for Malware Analysis** and upgrade it with my favourite tools that I use for vulnerability security research and malware analysis.
3. Scripts and tools to automate **Privilege Escalation**.
4. Scripts and tools to automate **Firmware Analysis**.
5. Scripts and tools to automate **Malware Analysis**.
6. Scripts and plugins to automate **Network Analysis**.
7. Manuals **REMnux Handbook**, **IoT Handbook** and **IoT Workbook**.

### [vuln-research](https://github.com/z0mb13w4r/vuln-research)

This is a collection of vulnerability security research assessments and exploits containing ([READ MORE...](https://github.com/z0mb13w4r/vuln-research)):

#### OWASP Firmware Security Testing Methodology (FSTM)

1. Information Gathering and Reconnaissance.
2. Obtaining Firmware, Analysing Firmware.
3. Analyzing Firmware.
4. Extracting the Filesystem.
5. Analysing Filesystem Contents (Static Analysis).
6. Emulating Firmware.
7. Dynamic Analysis.
8. Runtime Analysis.
9. Binary Exploitation.

### [malware-samples](https://github.com/z0mb13w4r/malware-samples)

This is a collection of live malware for education and investigation purposes only for professionals who are interested in malware analysis, prevention and containment. [READ MORE...](https://github.com/z0mb13w4r/malware-samples)

### [yara-rules](https://github.com/z0mb13w4r/yara-rules)

This is a collection of YARA rules to identify and classify malware families. They act as a "swiss knife" for security researchers, facilitating static analysis to detect specific malware variants through meta, string, and condition sections. [READ MORE...](https://github.com/z0mb13w4r/yara-rules)

### [code-samples](https://github.com/z0mb13w4r/code-samples)

This is a collection source-code snippets that can be compiled as ELF (Executable and Linkable Format) format, PE (Portable Executable) format, x86, x86-64, ARM, ARM Thumb, AARCH64, MIPS and RISC-V assembly language to practice binary analysis. [READ MORE...](https://github.com/z0mb13w4r/code-samples)

### [java-tutorials](https://github.com/z0mb13w4r/java-tutorials)

This is a collection of examples to help a person learn the basics of Java. [READ MORE...](https://github.com/z0mb13w4r/java-tutorials)

