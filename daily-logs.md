# 📅 Daily Learning Logs

Use this page to track daily breakthroughs, code snippets, and challenges.

---

### Phase 1: Python & Automation

#### Day 1: Version Control & Git Setup
* **Date:** July 15, 2026
* **What I Did:** Installed Git, initialized my repository, and built this Wiki system.
* **Key Concept:** Git version control allows me to track changes and keep a green streak on GitHub.
* **Code Snippet:**
    ```bash
    git commit -m "Day 1: Initial commit and wiki setup"
    ```

#### Day 2: Python Variables & Inputs
* **Date:** July 16, 2026
* **What I Did:** Learned about string and integer data types, handling user input, and formatted string outputs (f-strings).
* **Key Concept:** `input()` always captures data as a string, so we must use `int()` if we need to convert it to a number.
* **Code Snippet:**
    ```python
    analyst_name = input("Enter your Analyst Name: ")
    print(f"Welcome,  + analyst_name + "!")
    ```

#### Day 3: Conditional Logic & Password Checking
* **Date:** July 17, 2026
* **What I Did:** Learned how programs make decisions using `if`, `elif`, and `else`. Used the `len()` function to calculate string length.
* **Key Concept:** Indentation matters in Python. Logical blocks of code run only when their specific condition evaluates to true.
* **Code Snippet:**
    ```python
    if len(password) < 8:
        print("Weak password!")
    ```

#### Day 4: Loops & Network Automation
* **Date:** July 18, 2026
* **What I Did:** Learned how to automate repetitive workflows using Python `for` loops and the `range()` function. Simulated a sweep of network ports.
* **Key Concept:** Iteration allows code blocks to sweep through data ranges rapidly, matching patterns to scale tasks like security auditing.
* **Code Snippet:**
    ```python
    for port in range(1, 31):
        if port == 27:
            print(f"Port {port}: Vulnerable Telnet detected!")
    ```

---

#### Day 5: Dictionaries & Data Structures
* **Date:** July 19, 2026
* **What I Did:** Mastered Python dictionaries to map key-value pairings for network inventory tracking.
* **Key Concept:** Dictionaries provide incredibly fast lookups by using distinct keys to pull associated data fields instantly.
* **Code Snippet:**
    ```python
    protocol_ports = {"SSH": 22, "HTTP": 80}
    print(protocol_ports["SSH"])
    ```

---

#### Day 6: Python Functions & Reusable Code
* **Date:** July 20, 2026
* **What I Did:** Learned how to create modular, reusable code using Python `def` functions, parameters, and `return` statements.
* **Key Concept:** Packaging logic into functions eliminates code duplication and simplifies building complex multi-step automation tools.
* **Code Snippet:**
    ```python
    def check_integrity(original, current):
        return original == current
    ```

---

#### Day 8: String Manipulation & Log Field Extraction
* **Date:** July 22, 2026
* **What I Did:** Mastered string parsing using Python's `.split()` method to extract specific fields (timestamps, usernames, IP addresses) from raw log entries.
* **Key Concept:** Splitting raw text into structured lists allows security scripts to extract target values by index position for automated alerting or blocking lists.
* **Code Snippet:**
    ```python
    fields = log_line.split()
    ip_address = fields[4]
    ```

---

#### Day 9: Data Aggregation & Brute-Force Detection
* **Date:** July 23, 2026
* **What I Did:** Used Python dictionaries to aggregate log data and count the frequency of events per IP address. Built threshold-based alert logic.
* **Key Concept:** Counting frequencies allows security analysts to distinguish between normal user errors and high-volume brute-force attacks.
* **Code Snippet:**
    ```python
    if ip in ip_counts:
        ip_counts[ip] += 1
    else:
        ip_counts[ip] = 1
    ```

---

#### Day 10: Error Handling & Robust Scripting
* **Date:** July 25, 2026
* **What I Did:** Learned how to use `try`, `except`, and `finally` blocks to handle runtime errors gracefully without letting scripts crash.
* **Key Concept:** Production-grade security tools must anticipate environment failures (like missing files or permission denials) and recover safely.
* **Code Snippet:**
    ```python
    try:
        with open("log.txt", "r") as f:
            f.read()
    except FileNotFoundError:
        print("Error: File missing!")
    ```

---

#### Day 11: Introduction to Object-Oriented Programming (OOP)
* **Date:** July 26, 2026
* **What I Did:** Learned the fundamentals of Object-Oriented Programming by creating custom Python classes (`class`), constructors (`__init__`), and object methods to model security alerts.
* **Key Concept:** OOP allows developers to structure complex security applications by grouping data and behaviors into reusable, modular object blueprints.
* **Code Snippet:**
    ```python
    class SecurityAlert:
        def __init__(self, ip, severity):
            self.ip = ip
            self.severity = severity
    ```

---

#### Day 12: Object-Oriented Inheritance
* **Date:** July 28, 2026
* **What I Did:** Explored Object-Oriented Inheritance by building a base `Threat` class and specialized child classes (`BruteForceThreat`, `MalwareThreat`) using `super()`.
* **Key Concept:** Inheritance prevents code duplication by allowing specialized classes to inherit attributes and methods from a common parent blueprint.
* **Code Snippet:**
    ```python
    class BruteForceThreat(Threat):
        def __init__(self, ip, attempts):
            super().__init__("Brute-Force", "High", ip)
            self.attempts = attempts
    ```

---

#### Day 13: Encapsulation & Data Protection in OOP
* **Date:** July 29, 2026
* **What I Did:** Mastered encapsulation by hiding object data using private attributes (`__`) and creating controlled getter and setter methods with input validation.
* **Key Concept:** Encapsulation prevents unauthorized external modification of sensitive object properties, ensuring system integrity and secure state management.
* **Code Snippet:**
    ```python
    class FirewallRule:
        def __init__(self, ip):
            self.__ip_address = ip  # Private attribute
            
        def set_action(self, action):
            if action in ["ALLOW", "BLOCK"]:
                self.__action = action
    ```

---

#### Day 14: Polymorphism in Object-Oriented Programming
* **Date:** July 30, 2026
* **What I Did:** Mastered polymorphism by creating distinct threat classes that share a common method name (`analyze()`), allowing uniform execution across mixed object lists.
* **Key Concept:** Polymorphism lets security automation scripts process diverse types of threat data through a single, unified interface without writing complex conditional type checks.
* **Code Snippet:**
    ```python
    for threat in security_queue:
        threat.analyze()  # Automatically calls the correct specialized method
    ```

---

#### Day 15: Introduction to Networking & TCP Sockets
* **Date:** July 31, 2026
* **What I Did:** Learned the fundamentals of network programming using Python's `socket` library, creating a TCP client to initiate and handle server connections.
* **Key Concept:** Sockets act as endpoints for network communication, allowing security tools to interact directly with network services, ports, and protocols.
* **Code Snippet:**
    ```python
    import socket
    client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    client.connect(("127.0.0.1", 80))
    ```

---

#### Day 16: Automated TCP Port Scanner
* **Date:** August 2, 2026
* **What I Did:** Combined loops, sockets, and error handling to build an automated TCP port scanner that sweeps through target ports and identifies active services.
* **Key Concept:** Using socket connection checks programmatically allows security professionals to map network attack surfaces and audit open ports.
* **Code Snippet:**
    ```python
    result = scanner_socket.connect_ex((target_host, port))
    if result == 0:
        print("Port is open!")
    ```

---

#### Day 17: Multi-Threaded Port Scanner
* **Date:** August 2, 2026
* **What I Did:** Implemented Python's `threading` library to execute concurrent port scans, dramatically increasing execution speed.
* **Key Concept:** Multithreading allows security scripts to perform multiple network requests simultaneously rather than waiting for each connection sequentially.
* **Code Snippet:**
    ```python
    t = threading.Thread(target=scan_port, args=(port,))
    t.start()
    ```

---

#### Day 18: Network Packet Sniffing & Raw Sockets
* **Date:** August 3, 2026
* **What I Did:** Explored network packet sniffing concepts using Python raw sockets (`SOCK_RAW`) to capture live data packets at the network layer.
* **Key Concept:** Raw sockets bypass normal TCP/UDP protocol stacks to inspect raw network frames, serving as the foundational mechanism behind packet analyzers and intrusion detection systems.
* **Code Snippet:**
    ```python
    sniffer = socket.socket(socket.AF_INET, socket.SOCK_RAW, socket.IPPROTO_IP)
    sniffer.setsockopt(socket.IPPROTO_IP, socket.IP_HDRINCL, 1)
    ```

---

#### Day 19: IP Header Packet Parsing
* **Date:** August 4, 2026
* **What I Did:** Built an IP header packet parser using Python's `struct` module to unpack binary network data into readable fields like source IP, destination IP, and TTL.
* **Key Concept:** Packet parsing allows security tools to inspect raw network traffic byte by byte to extract valuable metadata for intrusion analysis.
* **Code Snippet:**
    ```python
    unpacked_data = struct.unpack('!BBHHHBBH4s4s', packet_bytes[:20])
    src_ip = socket.inet_ntoa(unpacked_data[8])
    ```

---

#### Day 20: Behavioral Traffic Anomaly & SYN Flood Detector
* **Date:** August 5, 2026
* **What I Did:** Built a behavioral monitoring script in Python to track connection requests per source IP and trigger alerts when traffic volumes exceed safety thresholds.
* **Key Concept:** Defensive monitoring relies heavily on state tracking and behavioral thresholds rather than just single-packet inspection to catch potential denial-of-service (DoS) activities.
* **Code Snippet:**
    ```python
    ip_connection_counts[src_ip] += 1
    if ip_connection_counts[src_ip] > THRESHOLD:
        print(f"🚨 [ALERT]: Potential SYN Flood detected from {src_ip}!")
    ```

---

#### Day 21: File Integrity Monitor (FIM)
* **Date:** August 6, 2026
* **What I Did:** Built a File Integrity Monitor in Python using SHA-256 cryptographic hashing to detect unauthorized modifications to critical system files.
* **Key Concept:** File integrity monitoring is a core defensive control used to spot tampering, malware installation, or unauthorized configuration changes by tracking hash discrepancies against a known baseline.
* **Code Snippet:**
    ```python
    sha256_hash = hashlib.sha256()
    with open(filepath, "rb") as f:
        sha256_hash.update(f.read())
    current_hash = sha256_hash.hexdigest()
    ```

---

#### Day 22: Password Strength & Hashing Auditor
* **Date:** August 7, 2026
* **What I Did:** Built a Python tool to evaluate password complexity using regular expressions and generate secure SHA-256 hashes for credential storage demonstration.
* **Key Concept:** Enforcing strict password policies and utilizing one-way cryptographic hashing are foundational controls for preventing credential stuffing and brute-force attacks.
* **Code Snippet:**
    ```python
    if re.search(r"[A-Z]", password) and len(password) >= 12:
        score += 2
    hashed_value = hashlib.sha256(password.encode('utf-8')).hexdigest()
    ```

---

#### Day 23: Security Log Parser & Brute-Force Detector
* **Date:** August 8, 2026
* **What I Did:** Built a log parsing tool in Python to read authentication logs, extract source IP addresses from failed login entries, and flag potential brute-force attacks.
* **Key Concept:** Automated log analysis allows security analysts to sift through thousands of event lines rapidly to detect malicious activities and unauthorized access patterns.
* **Code Snippet:**
    ```python
    if "FAILED password" in line:
        ip_address = line.strip().split()[-1]
        failed_attempts[ip_address] += 1
    ```

---

#### Day 24: Threat Intelligence IP Reputation Checker
* **Date:** August 9, 2026
* **What I Did:** Built a mock threat intelligence integration script in Python to query IP reputation statuses and community attack reports.
* **Key Concept:** Integrating threat intelligence APIs into security monitoring tools provides vital external context to internal log alerts, helping analysts prioritize high-risk threats.
* **Code Snippet:**
    ```python
    intel_data = mock_threat_intel_db.get(ip_address, {"status": "Unknown", "reports": 0})
    ```

---

#### Day 25: Service Banner Grabbing
* **Date:** August 10, 2026
* **What I Did:** Built a Python banner grabber tool using sockets to connect to network services and extract software version metadata.
* **Key Concept:** Banner grabbing is an essential reconnaissance technique used to identify underlying service versions and spot outdated or vulnerable software configurations.
* **Code Snippet:**
    ```python
    sock.connect((ip, port))
    banner = sock.recv(1024).decode('utf-8', errors='ignore').strip()
    ```

---

#### Day 26: HTTP Security Header Analyzer
* **Date:** August 11, 2026
* **What I Did:** Built a web security auditing script in Python to inspect HTTP response headers and check for critical controls like HSTS, CSP, and X-Frame-Options.
* **Key Concept:** HTTP security headers are crucial defenses implemented at the server level to protect web applications against client-side attacks like XSS, clickjacking, and protocol downgrade exploits.
* **Code Snippet:**
    ```python
    req = urllib.request.Request(url, headers={'User-Agent': 'SecurityAuditBot/1.0'})
    with urllib.request.urlopen(req) as response:
        headers = response.headers
        if 'Content-Security-Policy' in headers:
            print("CSP is present!")
    ```

---

#### Day 27: Web Directory Brute-Forcer & Content Discovery
* **Date:** August 12, 2026
* **What I Did:** Built a content discovery tool in Python using `urllib` to iterate through common path wordlists and analyze HTTP response status codes.
* **Key Concept:** Web directory enumeration helps security professionals identify forgotten or hidden administrative panels, configuration files, and backup paths during authorized security assessments.
* **Code Snippet:**
    ```python
    full_url = f"{url}/{path}"
    req = urllib.request.Request(full_url, headers={'User-Agent': 'SecurityAuditBot/1.0'})
    response = urllib.request.urlopen(req)
    ```

---

#### Day 28: SQL Injection (SQLi) Pattern Detector
* **Date:** August 13, 2026
* **What I Did:** Built an input validation script in Python using regular expressions to detect common SQL injection signatures and malicious query patterns.
* **Key Concept:** SQL injection exploits unvalidated user input to manipulate database commands. Defensive filters rely on pattern matching and strict input validation to catch attacks at the application perimeter.
* **Code Snippet:**
    ```python
    sql_patterns = [r"(\%27)|(\')", r"(\bOR\b.*=)", r"(\bUNION\b.*\bSELECT\b)"]
    if re.search(pattern, user_input, re.IGNORECASE):
        print("Potential SQL Injection detected!")
    ```

---

#### Day 29: Cross-Site Scripting (XSS) Pattern Detector
* **Date:** August 14, 2026
* **What I Did:** Built a web input sanitization script in Python using regular expressions to detect common Cross-Site Scripting (XSS) signatures and injection vectors.
* **Key Concept:** XSS targets browser execution by injecting unauthorized scripts into web app outputs. Defensive layers rely on robust pattern filters and proper data encoding.
* **Code Snippet:**
    ```python
    xss_patterns = [r"<script.*?>.*?</script.*?>", r"javascript:", r"onerror\s*="]
    if re.search(pattern, user_input, re.IGNORECASE):
        print("Potential XSS pattern detected!")
    ```

---

#### Day 30: Mini All-in-One Web Security Auditor (Milestone)
* **Date:** August 15, 2026
* **What I Did:** Built a consolidated Python security auditing script that merges SQL Injection and XSS detection modules into a unified threat scanner.
* **Key Concept:** Production-grade security tools combine multiple validation rules and check modules to inspect application inputs comprehensively across different vulnerability categories.
* **Code Snippet:**
    ```python
    if check_sqli(payload):
        print("SQL Injection detected!")
    elif check_xss(payload):
        print("XSS detected!")
    ```

---

#### Day 31: Hardcoded Secrets & API Key Detector
* **Date:** August 16, 2026
* **What I Did:** Built a source code auditing script in Python using regular expressions to detect hardcoded passwords, API keys, and cloud credentials.
* **Key Concept:** DevSecOps security tools scan source code repositories prior to deployment to prevent accidental credential leaks and enforce safe environment variable configurations.
* **Code Snippet:**
    ```python
    secret_patterns = [r"password\s*=\s*['\"].*?['\"]", r"AKIA[0-9A-Z]{16}"]
    if re.search(pattern, line, re.IGNORECASE):
        findings.append((line_num, line.strip()))
    ```

---

#### Day 32: Software Composition Analysis (SCA) & Dependency Auditor
* **Date:** August 17, 2026
* **What I Did:** Built a dependency auditing script in Python to scan project requirements against a mock vulnerability database and flag outdated packages tied to known CVEs.
* **Key Concept:** Software Composition Analysis (SCA) is a vital DevSecOps control used to secure third-party open-source components before code reaches production.
* **Code Snippet:**
    ```python
    if vulnerability_database[name]["vulnerable_version"] == version:
        print(f"🚨 [ALERT]: Vulnerable package found: {name} | CVE: {cve}")
    ```

---

#### Day 33: Server Configuration Compliance Auditor
* **Date:** August 18, 2026
* **What I Did:** Built a configuration auditing script in Python to evaluate server settings against security baselines and flag infrastructure misconfigurations.
* **Key Concept:** Infrastructure hardening and compliance auditing ensure that servers and cloud resources follow least-privilege and secure defaults before going live.
* **Code Snippet:**
    ```python
    if current_value != expected_value:
        print(f"Misconfiguration detected in {setting}: {rule['risk']}")
    ```

---

#### Day 34: Dockerfile Security Misconfiguration Auditor
* **Date:** August 19, 2026
* **What I Did:** Built a container security auditing script in Python to scan Dockerfiles for common security anti-patterns like root execution and mutable tags.
* **Key Concept:** Container hardening ensures that applications running in isolated environments adhere to least-privilege principles and secure build practices.
* **Code Snippet:**
    ```python
    if "FROM" in line_str and ":latest" in line_str:
        print("Warning: Uses ':latest' tag.")
    elif "USER root" in line_str:
        print("High Risk: Container runs as root.")
    ```

---

#### Day 35: GitHub Actions CI/CD Workflow Security Auditor
* **Date:** August 20, 2026
* **What I Did:** Built a CI/CD pipeline auditing script in Python to scan YAML workflow files for dangerous triggers like `pull_request_target` and insecure secret handling.
* **Key Concept:** Securing CI/CD pipelines prevents malicious actors from exploiting automated build runners to steal repository secrets or gain unauthorized write access.
* **Code Snippet:**
    ```python
    if "pull_request_target:" in content:
        print("High Risk: Workflow uses pull_request_target trigger.")
    ```

---

#### Day 36: Failed Login Bruteforce Detector
* **Date:** August 21, 2026
* **What I Did:** Built a log analysis script in Python to parse authentication logs, track failed login frequencies per IP address, and flag potential brute-force attacks.
* **Key Concept:** Security Information and Event Management (SIEM) systems use threshold-based detection rules to identify automated credential attacks from server log streams.
* **Code Snippet:**
    ```python
    if "Failed login" in log:
        ip_address = log.split("from")[-1].strip()
        failed_attempts[ip_address] = failed_attempts.get(ip_address, 0) + 1
    ```

---

---

#### Day 37: Web Server Access Log Anomaly Detector
* **Date:** August 22, 2026
* **What I Did:** Built a web log analysis script in Python to parse HTTP access logs, count 4xx error responses per IP address, and detect automated reconnaissance or directory scanning.
* **Key Concept:** Monitoring spikes in HTTP client errors (like 404 Not Found and 403 Forbidden) allows security teams to catch attackers probing applications during the reconnaissance phase.
* **Code Snippet:**
    ```python
    if status_code.startswith("4"):
        error_counts[ip] = error_counts.get(ip, 0) + 1
    ```

---

#### Day 38: Suspicious User-Agent & Bot Log Analyzer
* **Date:** August 23, 2026
* **What I Did:** Built a log analysis script in Python to parse HTTP access logs and detect automated scanning tools, scripts, and vulnerability scanners through User-Agent signatures.
* **Key Concept:** Attackers and automated scanners often leave recognizable signatures in HTTP User-Agent headers, allowing SIEM tools to filter out unauthorized traffic.
* **Code Snippet:**
    ```python
    suspicious_ua_patterns = [r"python-requests", r"sqlmap", r"curl", r"nikto"]
    if re.search(pattern, user_agent, re.IGNORECASE):
        findings.append((ip, user_agent, pattern))
    ```


---

#### Day 39: Mini SIEM Log Aggregator & Threat Dashboard
* **Date:** August 24, 2026
* **What I Did:** Built a centralized SIEM log aggregation script in Python to ingest multi-source logs, correlate security events, and output a unified threat metrics dashboard.
* **Key Concept:** Centralized SIEM platforms combine authentication logs, web access logs, and tool signatures to give analysts a complete picture of ongoing threat campaigns.
* **Code Snippet:**
    ```python
    events, logins, errors, bots, ips = run_siem_analysis(enterprise_logs)
    print(f"Total Events: {events} | Flagged IPs: {list(ips)}")
    ```

---

#### Day 40: IOC Hash & IP Reputation Scanner
* **Date:** August 25, 2026
* **What I Did:** Built a threat intelligence matching script in Python to scan internal system artifacts (IPs and file hashes) against a simulated IOC database.
* **Key Concept:** Threat intelligence feeds provide real-time indicators of compromise, allowing automated security tools to detect known malicious actors and malware variants across infrastructure.
* **Code Snippet:**
    ```python
    if artifact_type == "ip" and value in feed["ips"]:
        print(f"Malicious IP match found: {value}")
    ```

---

#### Day 41: Malware Signature & String Matcher
* **Date:** August 26, 2026
* **What I Did:** Built a Python endpoint security script using regular expressions to simulate YARA-style malware signature matching and string detection.
* **Key Concept:** Malware analysis tools use signature rules to scan files for known malicious strings, obfuscation patterns, and ransom notes across endpoint file systems.
* **Code Snippet:**
    ```python
    for sig in signatures:
        if re.search(sig, content, re.IGNORECASE):
            matches_found.append((malware_name, sig))
    ```

---

#### Day 42: Suspicious Process Execution Monitor
* **Date:** August 27, 2026
* **What I Did:** Built an endpoint security script in Python to parse process execution telemetry and detect malicious "Living off the Land" command-line abuse (like encoded PowerShell and Certutil downloads).
* **Key Concept:** Monitoring process creation telemetry helps security teams catch attackers abusing native operating system tools for payload delivery and execution.
* **Code Snippet:**
    ```python
    suspicious_cmd_patterns = [r"-enc\b", r"certutil\.exe.*-urlcache"]
    if re.search(pattern, log, re.IGNORECASE):
        alerts.append((log, pattern))
    ```

---

#### Day 43: Startup Persistence Mechanism Auditor
* **Date:** August 30, 2026
* **What I Did:** Built an endpoint security script in Python to audit system startup persistence locations (registry keys and startup folders) against a whitelisted application baseline.
* **Key Concept:** Threat actors use startup persistence mechanisms to ensure their malware or backdoors survive system reboots, making automated persistence auditing crucial for endpoint defense.
* **Code Snippet:**
    ```python
    if path not in whitelisted_paths:
        print(f"Suspicious persistence mechanism found: {name} at {path}")
    ```

---

#### Day 44: Suspicious DLL Module Loading Auditor
* **Date:** August 31, 2026
* **What I Did:** Built an endpoint security script in Python to audit process module load events (`ImageLoad` telemetry) and detect unauthorized or suspicious DLL loading.
* **Key Concept:** Attackers use techniques like DLL sideloading and injection to force legitimate processes to execute untrusted code libraries, making module auditing essential for endpoint visibility.
* **Code Snippet:**
    ```python
    is_trusted = any(path.startswith(td) for td in trusted_dirs)
    if not is_trusted:
        print(f"Suspicious module load detected: {dll_name} at {path}")
    ```

---

#### Day 45: Endpoint Outbound C2 Connection Monitor
* **Date:** September 1, 2026
* **What I Did:** Built an endpoint security script in Python to parse active process network connection logs and detect suspicious Command and Control (C2) communication patterns.
* **Key Concept:** Monitoring outbound socket telemetry helps security teams catch malware beaconing to external servers over suspicious ports or known threat IP addresses.
* **Code Snippet:**
    ```python
    if dest_ip in indicators["ips"] or port in indicators["ports"]:
        print(f"C2 Alert: Suspicious network connection from {process} to {dest_ip}:{port}")
    ```

---

#### Day 46: File Integrity Monitoring (FIM) Baseline Auditor
* **Date:** September 2, 2026
* **What I Did:** Built a File Integrity Monitoring script in Python to compute and compare cryptographic file hashes against a trusted baseline, detecting unauthorized system file modifications.
* **Key Concept:** File Integrity Monitoring (FIM) uses hashing algorithms to track changes to sensitive system files and configurations, providing early detection of rootkits and tampering.
* **Code Snippet:**
    ```python
    if current_hash != original_hash:
        print(f"Tampering Alert: File modification detected in {filepath}")
    ```

---

#### Day 47: Network Packet Exfiltration & Anomaly Detector
* **Date:** September 3, 2026
* **What I Did:** Built a network forensics script in Python to parse packet traffic logs, track data transfer sizes, and detect potential data exfiltration events.
* **Key Concept:** Network packet analysis allows security teams to identify anomalous data spikes and unauthorized outbound transfers during an incident investigation.
* **Code Snippet:**
    ```python
    if size > size_threshold_bytes:
        print(f"Exfiltration Alert: Large packet size from {src} to {dest}")
    ```

---

#### Day 48: DNS Tunneling & Anomaly Detector
* **Date:** September 4, 2026
* **What I Did:** Built a network forensics script in Python to parse DNS query logs, measure subdomain lengths, and detect covert DNS tunneling and data exfiltration.
* **Key Concept:** Attackers use DNS tunneling to bypass firewalls by encoding data inside query subdomains. Monitoring query lengths helps defenders catch this stealthy exfiltration vector.
* **Code Snippet:**
    ```python
    if len(domain) > length_threshold:
        print(f"DNS Tunneling Alert: Long query detected from {src}: {domain}")
    ```

---

#### Day 49: TCP SYN Flood & DoS Detector
* **Date:** September 5, 2026
* **What I Did:** Built a network forensics script in Python to parse packet logs, track TCP SYN flag frequencies per source IP, and detect potential volumetric Denial of Service (DoS) attacks.
* **Key Concept:** TCP SYN floods overwhelm server connection tables by initiating handshakes without completing them. Monitoring SYN packet ratios helps defenders catch DoS attempts early.
* **Code Snippet:**
    ```python
    if pkt["flag"] == "SYN":
        syn_counts[src] = syn_counts.get(src, 0) + 1
    ```

---

#### Day 50: All-in-One Network Forensics & Traffic Auditor (Milestone 2 Capstone)
* **Date:** September 6, 2026
* **What I Did:** Built a comprehensive network forensics capstone script in Python to consolidate packet exfiltration tracking, DNS tunneling detection, and TCP SYN flood analysis into a unified security auditor.
* **Key Concept:** Enterprise network monitoring requires unified pipelines that analyze multi-vector traffic simultaneously to catch complex exfiltration and denial-of-service campaigns.
* **Code Snippet:**
    ```python
    exfil_total, dns_total, dos_total = run_network_audit(network_stream)
    print(f"Total network anomalies detected: {exfil_total + dns_total + dos_total}")
    ```

---

#### Day 51: AWS S3 Bucket & IAM Misconfiguration Auditor
* **Date:** September 7, 2026
* **What I Did:** Built a cloud security script in Python to parse and audit simulated AWS S3 bucket access policies for public exposure risks and wildcard principals.
* **Key Concept:** Misconfigured cloud storage permissions can expose sensitive enterprise data to the internet. Automated IAM and storage auditing helps prevent unauthorized exposure.
* **Code Snippet:**
    ```python
    if principal == "*" or (isinstance(principal, dict) and principal.get("AWS") == "*"):
        print(f"Critical Risk: S3 Bucket '{bucket}' is publicly exposed!")
    ```

---

#### Day 52: AWS CloudTrail Suspicious API Auditor
* **Date:** September 8, 2026
* **What I Did:** Built a cloud security script in Python to parse simulated AWS CloudTrail logs and detect high-risk administrative API calls (such as backdoor access key creation and logging disruption).
* **Key Concept:** Monitoring CloudTrail management events allows security teams to identify compromised cloud accounts and privilege escalation attempts in real time.
* **Code Snippet:**
    ```python
    if event_name in sensitive_events:
        print(f"High-Risk Cloud Event: {event_name} performed by {username} from {source_ip}")
    ```

---

#### Day 53: Azure Storage Key & Secret Leak Auditor
* **Date:** September 9, 2026
* **What I Did:** Built a cloud security script in Python to scan source code and configuration files for hardcoded Azure storage account access keys and connection strings.
* **Key Concept:** Secret sprawl in code repositories is a major entry point for cloud attackers. Automated scanning helps catch credentials before they reach production.
* **Code Snippet:**
    ```python
    azure_key_pattern = r"AccountKey=[A-Za-z0-9+/=]{20,}"
    if re.search(azure_key_pattern, content):
        print(f"Secret Leak: Hardcoded Azure credential found in {path}")
    ```

---

#### Day 54: Cloud Security Group & Firewall Ingress Auditor
* **Date:** September 10, 2026
* **What I Did:** Built a cloud security script in Python to parse simulated cloud security group rules and detect overly permissive inbound access to sensitive ports (SSH/RDP) from `0.0.0.0/0`.
* **Key Concept:** Misconfigured cloud firewalls that expose administrative ports to the public internet are a leading entry point for brute-force attacks and cloud compromises.
* **Code Snippet:**
    ```python
    if port in restricted_ports and cidr == "0.0.0.0/0":
        print(f"Exposure Alert: Security Group '{group_name}' exposes port {port} to the world.")
    ```

---

#### Day 55: Kubernetes RBAC Privilege Escalation Auditor
* **Date:** September 11, 2026
* **What I Did:** Built a container security script in Python to audit simulated Kubernetes RBAC policies and detect dangerous wildcard permissions granting access to secrets and pods.
* **Key Concept:** Overly permissive Kubernetes role-based access control (RBAC) allows compromised pods to escalate privileges and compromise the entire cluster.
* **Code Snippet:**
    ```python
    if "*" in verbs and ("secrets" in resources or "*" in resources):
        print(f"Privilege Escalation Risk: Role '{role_name}' is dangerously permissive!")
    ```

---

#### Day 56: AWS EC2 Instance Metadata (IMDS) Security Auditor
* **Date:** September 12, 2026
* **What I Did:** Built a cloud security script in Python to audit AWS EC2 instance metadata service (IMDS) configurations and detect insecure IMDSv1 usage vulnerable to SSRF credential theft.
* **Key Concept:** Insecure IMDSv1 configurations allow applications affected by Server-Side Request Forgery (SSRF) to read temporary IAM credentials from the local metadata IP address. Enforcing IMDSv2 mitigates this risk.
* **Code Snippet:**
    ```python
    if endpoint == "enabled" and tokens == "optional":
        print(f"Vulnerability Detected: Instance '{name}' uses insecure IMDSv1!")
    ```

---

#### Day 57: Multi-Cloud Security Posture & Compliance Auditor (Cloud Capstone)
* **Date:** September 13, 2026
* **What I Did:** Built a cloud security capstone script in Python to consolidate S3 public access checks, firewall ingress auditing, and IMDSv1 vulnerability detection into a unified compliance tool.
* **Key Concept:** Cloud Security Posture Management (CSPM) tools automate multi-vector compliance checks to catch storage misconfigurations, network exposure, and metadata risks before exploitation.
* **Code Snippet:**
    ```python
    s3_total, firewall_total, imds_total = audit_cloud_posture(cloud_infrastructure)
    print(f"Total cloud misconfigurations found: {s3_total + firewall_total + imds_total}")
    ```

---

#### Day 58: Threat Intelligence & IOC Feed Matcher
* **Date:** September 14, 2026
* **What I Did:** Built a threat intelligence script in Python to ingest malicious indicator feeds and cross-reference them against server access logs to detect active compromises.
* **Key Concept:** Threat intelligence feeds supply known malicious indicators (IPs, domains, hashes) that security teams use to automate log correlation and threat hunting.
* **Code Snippet:**
    ```python
    if client_ip in feed["malicious_ips"] or domain in feed["malicious_domains"]:
        print(f"Threat Match Detected: Malicious indicator found for IP {client_ip}")
    ```

---

#### Day 59: File Hash (SHA-256) Malware Threat Hunter
* **Date:** September 15, 2026
* **What I Did:** Built a threat hunting script in Python to scan simulated endpoint file system inventories against threat intelligence SHA-256 hash blacklists.
* **Key Concept:** Cryptographic file hashes provide immutable digital fingerprints that allow security analysts to detect known malware regardless of filename modifications.
* **Code Snippet:**
    ```python
    if file_hash in malicious_hashes:
        print(f"Malware Threat Detected: Known malicious file hash matched at {path}")
    ```

---

#### Day 60: Living off the Land (LOLBins) Command-Line Threat Hunter
* **Date:** September 16, 2026
* **What I Did:** Built a threat hunting script in Python to scan endpoint process creation logs for malicious usage of Living off the Land binaries (LOLBins) like `certutil` and `powershell`.
* **Key Concept:** Threat actors use built-in administrative tools to evade antivirus detection. Monitoring command-line telemetry helps security analysts catch LOLBin abuse and evasion tactics.
* **Code Snippet:**
    ```python
    if sig["tool"] == proc and sig["indicator"].lower() in cmd.lower():
        print(f"LOLBin Threat Detected: Suspicious administrative tool abuse by {proc}")
    ```


---

#### Day 61: Rapid Host Triage & Volatile Data Collection Script
* **Date:** September 17, 2026
* **What I Did:** Built an Incident Response (IR) script in Python to automate host triage collection, scanning running processes, active network connections, and user sessions for compromise indicators.
* **Key Concept:** During a security incident, capturing volatile system state before shutting down or rebooting is vital for preserving forensic evidence.
* **Code Snippet:**
    ```python
    if pname in suspicious_indicators or port == 4444:
        print(f"Triage Alert: High-risk anomaly indicator detected for process {pname}")
    ```

---

#### Day 62: Windows Security Log Brute-Force Detector
* **Date:** September 18, 2026
* **What I Did:** Built a digital forensics and incident response script in Python to parse simulated Windows Security Event Logs (Event ID 4625) and detect brute-force and password-spraying attacks.
* **Key Concept:** Monitoring failed authentication events and tracking attempt frequencies by source IP allows SOC analysts to spot unauthorized credential access attempts early.
* **Code Snippet:**
    ```python
    if count >= threshold:
        print(f"Brute-Force Alert: Multiple authentication failures detected from IP {ip}")
    ```

---

#### Day 63: Windows Registry Persistence Analyzer
* **Date:** September 19, 2026
* **What I Did:** Built a digital forensics script in Python to parse simulated Windows Registry Run Key hive exports and detect malicious startup persistence mechanisms.
* **Key Concept:** Attackers establish persistence by hooking into registry startup keys so malware executes automatically upon reboot. Analyzing these paths helps DFIR analysts uncover hidden backdoors.
* **Code Snippet:**
    ```python
    is_suspicious = any(indicator in path_lower for indicator in suspicious_path_indicators)
    if is_suspicious:
        print(f"Persistence Alert: Suspicious startup entry detected at {path}")
    ```

---

#### Day 64: Browser History & Artifact Forensic Parser
* **Date:** September 20, 2026
* **What I Did:** Built a digital forensics script in Python to parse simulated web browser download history databases and flag malicious files and staging URLs.
* **Key Concept:** Browser artifact analysis allows DFIR analysts to reconstruct how an attacker downloaded initial access payloads and tools onto a compromised workstation.
* **Code Snippet:**
    ```python
    if danger == "DANGEROUS":
        print(f"Forensic Alert: Malicious file download identified from {url}")
    ```

---

#### Day 65: PowerShell History & Script Block Forensic Parser
* **Date:** September 21, 2026
* **What I Did:** Built a digital forensics script in Python to parse simulated PowerShell command history logs and detect malicious execution artifacts such as `IEX` downloads and encoded commands.
* **Key Concept:** PowerShell telemetry provides deep visibility into post-exploitation activity. Analyzing command history and script block logs helps DFIR analysts reconstruct attacker actions.
* **Code Snippet:**
    ```python
    matched_indicators = [ind for ind in suspicious_indicators if ind in cmd_lower]
    if matched_indicators:
        print(f"Forensic Alert: Suspicious PowerShell execution detected for user {user}")
    ```

---

#### Day 66: Windows Scheduled Tasks Persistence Analyzer
* **Date:** September 22, 2026
* **What I Did:** Built a digital forensics script in Python to parse simulated Windows Scheduled Tasks inventory data and detect malicious persistence mechanisms hiding in task triggers.
* **Key Concept:** Attackers use the Task Scheduler to ensure malware automatically executes upon system startup or logon. Auditing task action paths helps DFIR analysts uncover hidden backdoors.
* **Code Snippet:**
    ```python
    is_suspicious = any(indicator in path_lower for indicator in suspicious_path_indicators)
    if is_suspicious:
        print(f"Persistence Alert: Suspicious scheduled task detected for {name}")
    ```

---

#### Day 67: Network Traffic & C2 Beacon Detector
* **Date:** September 23, 2026
* **What I Did:** Built a network forensics script in Python to parse simulated firewall connection logs and detect suspicious outbound Command and Control (C2) traffic.
* **Key Concept:** Monitoring outbound connection ports and data transfer volumes helps incident responders spot malware beaconing out to external infrastructure.
* **Code Snippet:**
    ```python
    if port in suspicious_ports:
        print(f"C2 Alert: Suspicious outbound network connection detected to {dst}:{port}")
    ```

---

#### Day 68: DFIR Incident Timeline Chronological Correlator
* **Date:** September 24, 2026
* **What I Did:** Built a digital forensics script in Python to merge multi-artifact logs (browser history, process execution, registry persistence, and firewall traffic) into a unified chronological timeline.
* **Key Concept:** Timeline analysis allows incident responders to stitch together disparate evidence sources to reconstruct the complete lifecycle of a cyber attack.
* **Code Snippet:**
    ```python
    sorted_timeline = sorted(evidence, key=lambda x: x["timestamp"])
    for event in sorted_timeline:
        print(f"Time: {event['timestamp']} | Source: {event['source']}")
    ```

---

#### Day 69: Automated Incident Response Containment Playbook
* **Date:** September 25, 2026
* **What I Did:** Built an Incident Response automation script in Python to execute rapid containment playbooks—terminating malicious processes, isolating network hosts, disabling compromised accounts, and blocking C2 IPs.
* **Key Concept:** Minimizing Mean Time to Contain (MTTC) is critical during an active breach. Automating standard containment playbooks prevents attackers from moving laterally.
* **Code Snippet:**
    ```python
    print(f"Action 1: Terminating malicious process '{incident['threat_process']}' (PID: {incident['process_pid']})...")
    print(f"Action 2: Isolating host '{incident['compromised_host']}' from network...")
    ```

---

#### Day 70: Automated Port Scanner & Service Banner Grabbing Tool
* **Date:** September 26, 2026
* **What I Did:** Built a vulnerability assessment script in Python to scan target ports, check connectivity, and extract service version banners for security auditing.
* **Key Concept:** Port scanning and banner grabbing are foundational techniques for asset discovery, allowing security analysts to identify outdated software versions and potential vulnerabilities.
* **Code Snippet:**
    ```python
    result = sock.connect_ex((host, port))
    if result == 0:
        banner = sock.recv(1024).decode().strip()
        print(f"Port {port} is open with banner: {banner}")
    ```

---

#### Day 71: Automated CVE Banner Matcher & Vulnerability Assessor
* **Date:** September 27, 2026
* **What I Did:** Built a vulnerability management script in Python to cross-reference service version banners against a simulated CVE database, automatically identifying high-risk software flaws.
* **Key Concept:** Automated CVE matching enables security auditors to rapidly assess risk exposure and prioritize patching across enterprise assets without running active exploits.
* **Code Snippet:**
    ```python
    if banner in vuln_db:
        cve_info = vuln_db[banner]
        print(f"Vulnerability Detected: {cve_info['cve']} ({cve_info['severity']})")
    ```

---

#### Day 72: Automated Web Directory & Content Discovery Fuzzer
* **Date:** September 28, 2026
* **What I Did:** Built a web application reconnaissance script in Python to fuzz target URLs with common directory wordlists and analyze HTTP status codes for hidden endpoints.
* **Key Concept:** Content discovery and fuzzing help penetration testers uncover hidden administrative panels, configuration files, and backup archives that could introduce severe security risks.
* **Code Snippet:**
    ```python
    status_code = responses.get(path, 404)
    if status_code in [200, 403]:
        print(f"Discovered endpoint: {full_url} with status {status_code}")
    ```

---

#### Day 73: Automated SQL Injection (SQLi) Vulnerability Scanner
* **Date:** September 29, 2026
* **What I Did:** Built a web vulnerability assessment script in Python to test input parameters against common SQL injection payloads and detect insecure database query handling.
* **Key Concept:** SQL Injection allows attackers to manipulate backend database queries through unsanitized inputs. Identifying these flaws helps developers enforce prepared statements.
* **Code Snippet:**
    ```python
    if any(p in value for p in ["' OR '1'='1", "1=1 --"]):
        print(f"Vulnerability Detected: SQL Injection in parameter {param}")
    ```

---

#### Day 74: Automated Cross-Site Scripting (XSS) Vulnerability Scanner
* **Date:** September 30, 2026
* **What I Did:** Built a web vulnerability assessment script in Python to test form parameters against common Cross-Site Scripting (XSS) payloads and detect unescaped output rendering.
* **Key Concept:** XSS vulnerabilities occur when applications echo user input without proper encoding, allowing malicious scripts to execute in client browsers. Identifying these flaws helps enforce output sanitization.
* **Code Snippet:**
    ```python
    if any(payload in value for payload in ["<script>", "onerror="]):
        print(f"Vulnerability Detected: XSS reflection in parameter {param}")
    ```

---

#### Day 75: Automated HTTP Security Headers Audit Scanner
* **Date:** September 30, 2026
* **What I Did:** Built a web application security auditing script in Python to check server response headers for missing defensive controls like CSP, HSTS, and X-Frame-Options.
* **Key Concept:** HTTP security headers instruct browsers to enforce security boundaries. Auditing these headers helps security engineers spot misconfigurations that expose users to browser-based attacks.
* **Code Snippet:**
    ```python
    for req_header in required_security_headers:
        if req_header not in headers:
            missing_headers.append(req_header)
    ```

---

#### Day 76: Automated Directory Traversal (LFI) Scanner
* **Date:** October 1, 2026
* **What I Did:** Built a web vulnerability assessment script in Python to test input parameters against path traversal payloads (`../`) and detect Local File Inclusion (LFI) flaws.
* **Key Concept:** Directory traversal vulnerabilities allow attackers to bypass file access controls and read sensitive operating system files due to unsanitized input paths.
* **Code Snippet:**
    ```python
    if ".." in value and ("/etc/" in value or "Windows" in value):
        print(f"Vulnerability Detected: LFI exposure in parameter {param}")
    ```

---

#### Day 77: Automated OS Command Injection Vulnerability Scanner
* **Date:** October 3, 2026
* **What I Did:** Built a web vulnerability assessment script in Python to test input parameters against shell metacharacters and detect OS Command Injection flaws.
* **Key Concept:** OS Command Injection occurs when user data is passed directly to a system shell, allowing attackers to achieve remote code execution (RCE).
* **Code Snippet:**
    ```python
    if any(char in value for char in [";", "&", "|", "`"]):
        print(f"Vulnerability Detected: Command injection in parameter {param}")
    ```

---

#### Day 78: Automated CORS Misconfiguration Auditor
* **Date:** October 4, 2026
* **What I Did:** Built a web application security auditing script in Python to test API responses for dangerous Cross-Origin Resource Sharing (CORS) misconfigurations, such as reflected arbitrary origins with credentials enabled.
* **Key Concept:** Improper CORS implementation allows malicious third-party websites to read sensitive user data and API responses via authorized browser sessions.
* **Code Snippet:**
    ```python
    if acao == origin and acac.lower() == "true":
        print("Vulnerability Detected: Critical CORS Misconfiguration (Arbitrary Origin Reflection with Credentials)")
    ```

---

#### Day 79: Automated Server-Side Request Forgery (SSRF) Vulnerability Scanner
* **Date:** October 5, 2026
* **What I Did:** Built a web application security script in Python to test URL fetcher parameters against internal IP addresses and cloud metadata endpoints to detect SSRF flaws.
* **Key Concept:** SSRF vulnerabilities allow attackers to coerce backend servers into making unauthorized requests to internal infrastructure or metadata services.
* **Code Snippet:**
    ```python
    if any(indicator in value for indicator in ssrf_indicators):
        print(f"Vulnerability Detected: SSRF exposure in parameter {param}")
    ```

---

#### Day 80: Automated XML External Entity (XXE) Vulnerability Scanner
* **Date:** October 6, 2026
* **What I Did:** Built a web application security script in Python to test XML payload requests against dangerous DOCTYPE and external entity definitions to detect XXE flaws.
* **Key Concept:** XXE vulnerabilities occur when XML parsers improperly evaluate external entity references, allowing attackers to read local files or trigger SSRF.
* **Code Snippet:**
    ```python
    if any(ind in payload_lower for ind in ["<!entity", "system 'file://"]):
        print(f"Vulnerability Detected: XXE flaw in endpoint {endpoint}")
    ```

---

#### Day 81: Automated IDOR (Insecure Direct Object Reference) Vulnerability Scanner
* **Date:** October 7, 2026
* **What I Did:** Built an API security assessment script in Python to test object identifiers across user session contexts and detect IDOR / BOLA vulnerabilities.
* **Key Concept:** IDOR vulnerabilities occur when applications accept direct object references without verifying if the user has authorization to access that specific resource.
* **Code Snippet:**
    ```python
    if session != owner:
        print(f"Vulnerability Detected: IDOR flaw on endpoint {endpoint} for resource {req_id}")
    ```

---

#### Day 82: Automated JWT Vulnerability & Weak Secret Auditor
* **Date:** October 8, 2026
* **What I Did:** Built an API security script in Python to audit JSON Web Tokens (JWTs) for unsecured algorithm settings (`none`) and weak symmetric signing keys.
* **Key Concept:** JWT misconfigurations—such as accepting unsigned tokens or using guessable secrets—allow attackers to forge administrator credentials and bypass authentication.
* **Code Snippet:**
    ```python
    if algo.lower() == "none":
        print("Vulnerability Detected: Unsecured JWT algorithm 'none'")
    elif secret in weak_secrets_wordlist:
        print("Vulnerability Detected: Weak symmetric signing secret")
    ```

---

#### Day 83: Automated CSRF Protection Auditor
* **Date:** October 9, 2026
* **What I Did:** Built a web application security auditing script in Python to test state-changing endpoints for anti-CSRF token validation and SameSite cookie attributes.
* **Key Concept:** Cross-Site Request Forgery allows attackers to force authenticated users into executing unwanted actions. Auditing token requirements and cookie flags helps prevent these attacks.
* **Code Snippet:**
    ```python
    if not token_present or samesite.lower() == "none":
        print(f"Vulnerability Detected: Inadequate CSRF protection on {ep}")
    ```

---

#### Day 84: Automated Mass Assignment Vulnerability Scanner
* **Date:** October 10, 2026
* **What I Did:** Built an API security assessment script in Python to test update request payloads for unauthorized parameter bindings and detect Mass Assignment (over-binding) flaws.
* **Key Concept:** Mass assignment vulnerabilities occur when APIs blindly bind user input to database objects, allowing attackers to inject sensitive properties like admin flags or roles.
* **Code Snippet:**
    ```python
    injected_sensitive_fields = [key for key in payload.keys() if key in sensitive_attributes]
    if injected_sensitive_fields:
        print("Vulnerability Detected: Mass Assignment over-binding flaw")
    ```

---

#### Day 85: Automated Rate Limiting & Brute-Force Vulnerability Scanner
* **Date:** October 11, 2026
* **What I Did:** Built an API security assessment script in Python to simulate rapid-fire request bursts and test authentication endpoints for missing rate-limiting controls.
* **Key Concept:** Lack of rate limiting on login and MFA endpoints allows attackers to execute high-speed brute-force attacks and credential stuffing without restriction.
* **Code Snippet:**
    ```python
    rate_limited = any(status == 429 for status in statuses)
    if not rate_limited:
        print("Vulnerability Detected: Missing Rate Limiting / Brute-Force Protection")
    ```

---

#### Day 86: Automated Business Logic Flaw & Workflow Bypass Scanner
* **Date:** October 13, 2026
* **What I Did:** Built a web application security script in Python to audit multi-step transaction workflows for step-bypass and business logic state flaws.
* **Key Concept:** Business logic vulnerabilities occur when applications trust client-side sequencing without enforcing strict server-side state validation, enabling workflow bypasses like skipping payments.
* **Code Snippet:**
    ```python
    if "Subscription" in name and "payment_processed" not in prereqs:
        print("Vulnerability Detected: Business Logic Workflow Bypass")
    ```

---

#### Day 87: Automated Unrestricted File Upload Vulnerability Scanner
* **Date:** October 13, 2026
* **What I Did:** Built a web application security script in Python to test file upload endpoints against executable extensions and double-extension bypasses to detect unrestricted file upload flaws.
* **Key Concept:** Unrestricted file uploads occur when applications fail to validate file types or store uploads within web-accessible directories, allowing attackers to deploy web shells for Remote Code Execution.
* **Code Snippet:**
    ```python
    is_dangerous = any(filename.lower().endswith(ext) for ext in dangerous_extensions)
    if is_dangerous:
        print("Vulnerability Detected: Unrestricted File Upload Flaw")
    ```

---

#### Day 88: Automated Clickjacking (UI Redressing) Vulnerability Scanner
* **Date:** October 14, 2026
* **What I Did:** Built a web application security auditing script in Python to check server response headers for framing controls (`X-Frame-Options` and CSP `frame-ancestors`) to detect clickjacking flaws.
* **Key Concept:** Clickjacking tricks users into interacting with hidden UI layers. Auditing framing response headers ensures web pages cannot be loaded inside unauthorized third-party iframes.
* **Code Snippet:**
    ```python
    if not has_xfo_protection and not has_csp_protection:
        print("Vulnerability Detected: Potential Clickjacking Flaw")
    ```

---

#### Day 89: Automated Open Redirect Vulnerability Scanner
* **Date:** October 15, 2026
* **What I Did:** Built a web application security script in Python to test navigation and login parameters against external URLs and protocol-relative strings to detect Open Redirect flaws.
* **Key Concept:** Open redirect vulnerabilities occur when applications accept unvalidated destination URLs, enabling attackers to weaponize trusted domains for phishing campaigns.
* **Code Snippet:**
    ```python
    is_external = val.startswith("http://") or val.startswith("https://") or val.startswith("//")
    if is_external and domain not in val:
        print("Vulnerability Detected: Open Redirect Flaw")
    ```

---

#### Day 90: Automated Subdomain Enumeration Scanner
* **Date:** October 16, 2026
* **What I Did:** Built a penetration testing reconnaissance script in Python to automate subdomain discovery using prefix wordlists and flag exposed administrative or staging hosts.
* **Key Concept:** Subdomain enumeration maps an organization's external attack surface to uncover forgotten, unpatched, or misconfigured web properties.
* **Code Snippet:**
    ```python
    for prefix in wordlist:
        hostname = f"{prefix}.{domain}"
        if hostname in active_subdomains_mock:
            discovered_hosts.append(hostname)
    ```

---

#### Day 91: Automated SSL/TLS Certificate & Cipher Auditor
* **Date:** October 17, 2026
* **What I Did:** Built a web infrastructure security script in Python to audit HTTPS endpoints for deprecated TLS versions, expired certificates, and self-signed trust issues.
* **Key Concept:** Transport Layer Security (TLS) auditing protects data in transit by enforcing modern cryptographic standards and valid certificate trust chains.
* **Code Snippet:**
    ```python
    if tls in ["TLSv1.0", "TLSv1.1"] or expired or self_signed:
        print("Vulnerability Detected: TLS / Certificate Security Flaw")
    ```

---

#### Day 92: Automated Security Headers Auditor
* **Date:** October 18, 2026
* **What I Did:** Built a web application security auditing script in Python to check HTTP response headers for missing security baselines (HSTS, CSP, X-Content-Type-Options, X-Frame-Options).
* **Key Concept:** HTTP security headers provide vital browser-level defense controls to mitigate MIME-sniffing, XSS, and protocol downgrade attacks.
* **Code Snippet:**
    ```python
    missing_headers = [h for h in required_headers if h not in headers]
    if missing_headers:
        print("Vulnerability Detected: Missing Security Headers")
    ```

---

#### Day 93: Automated Web Directory & Endpoint Fuzzer
* **Date:** October 19, 2026
* **What I Did:** Built a web penetration testing script in Python to automate content discovery and brute-force hidden directories, backup archives, and administrative endpoints using a wordlist.
* **Key Concept:** Web directory fuzzing maps unlinked application paths and sensitive files, helping security teams find forgotten endpoints before attackers do.
* **Code Snippet:**
    ```python
    for path in wordlist:
        full_path = f"/{path}"
        if full_path in active_endpoints_mock:
            print(f"Found path: {full_path} with status {status_code}")
    ```

---

#### Day 94: Automated HTTP Parameter Pollution (HPP) Vulnerability Scanner
* **Date:** October 20, 2026
* **What I Did:** Built a web application security script in Python to test query parameters for duplicate value handling discrepancies and detect HTTP Parameter Pollution (HPP) flaws.
* **Key Concept:** HPP exploits differences in how servers and frameworks parse multiple parameters sharing the same name, enabling attackers to bypass security filters and manipulate business logic.
* **Code Snippet:**
    ```python
    if len(vals) > 1 and behavior in ["array", "last", "concatenation"]:
        print("Vulnerability Detected: HTTP Parameter Pollution Flaw")
    ```

---

#### Day 95: Automated Server-Side Template Injection (SSTI) Scanner
* **Date:** October 21, 2026
* **What I Did:** Built a web application security script in Python to test input parameters against template expression probes and detect Server-Side Template Injection (SSTI) flaws.
* **Key Concept:** SSTI occurs when applications concatenate user input directly into template engines, allowing attackers to evaluate arbitrary code and achieve remote server compromise.
* **Code Snippet:**
    ```python
    if "{{7*7}}" in probe and expected == "49":
        print("Vulnerability Detected: Server-Side Template Injection Flaw")
    ```

---

#### Day 96: Automated Prototype Pollution Vulnerability Scanner
* **Date:** October 22, 2026
* **What I Did:** Built an API security assessment script in Python to test JSON request payloads against prototype manipulation keys (`__proto__`, `constructor`) and detect Prototype Pollution flaws.
* **Key Concept:** Prototype pollution allows attackers to inject properties into JavaScript's global object prototype through recursive object merging, corrupting application logic across all objects.
* **Code Snippet:**
    ```python
    is_polluted = any(key in pollution_keys for key in payload.keys())
    if is_polluted:
        print("Vulnerability Detected: Prototype Pollution Flaw")
    ```

---

#### Day 97: Automated Insecure Deserialization Vulnerability Scanner
* **Date:** October 23, 2026
* **What I Did:** Built an API security assessment script in Python to audit request parameters and session blobs for unsafe native serialization formats (Python Pickle, Java Object Streams) to detect Insecure Deserialization flaws.
* **Key Concept:** Insecure deserialization occurs when applications parse untrusted serialized objects without validation, enabling attackers to inject gadget chains for Remote Code Execution.
* **Code Snippet:**
    ```python
    if fmt in ["Python Pickle", "Java ObjectStream", "PHP Unserialize"]:
        print("Vulnerability Detected: Insecure Deserialization Flaw")
    ```

---

#### Day 98: Automated Race Condition & TOCTOU Vulnerability Scanner
* **Date:** October 24, 2026
* **What I Did:** Built a web concurrency assessment script in Python to simulate multi-threaded request bursts and detect Time-of-Check to Time-of-Use (TOCTOU) race condition flaws.
* **Key Concept:** Race conditions occur when multi-threaded applications handle transactions without atomic database locking, allowing attackers to exploit timing windows for unauthorized actions like coupon reuse.
* **Code Snippet:**
    ```python
    if not atomic and successes > 1:
        print("Vulnerability Detected: Race Condition / TOCTOU Flaw")
    ```

---

#### Day 99: Automated GraphQL Vulnerability & Introspection Scanner
* **Date:** October 25, 2026
* **What I Did:** Built an API security assessment script in Python to audit GraphQL endpoints for exposed introspection schemas, unconstrained batching, and excessive query depths.
* **Key Concept:** GraphQL introspection reveals complete database schemas if left enabled in production, while missing query depth limits can lead to denial-of-service.
* **Code Snippet:**
    ```python
    if introspection or batching or depth > 5:
        print("Vulnerability Detected: GraphQL Security Flaw")
    ```

---

#### Day 100: Automated All-in-One Web Security & Vulnerability Assessment CLI Scanner
* **Date:** October 26, 2026
* **What I Did:** Built a milestone capstone script in Python combining security header audits, TLS verification, and attack surface reconnaissance into a unified CLI vulnerability scanner.
* **Key Concept:** Modular security automation streamlines penetration testing workflows by consolidating multi-vector checks into a single comprehensive assessment report.
* **Code Snippet:**
    ```python
    def run_capstone_assessment(target):
        # Consolidates headers, TLS checks, and endpoint discovery into unified reporting
        total_findings = audit_headers() + audit_tls() + audit_recon()
        return total_findings
    ```

---

#### Day 101: Automated Active Directory Kerberoasting & Service Account Auditor
* **Date:** October 27, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit Active Directory service principal names (SPNs), encryption types, and password hygiene to detect Kerberoasting vulnerabilities.
* **Key Concept:** Kerberoasting allows authenticated domain users to request TGS tickets for service accounts and crack them offline. Auditing SPNs and enforcing gMSAs mitigates this enterprise risk.
* **Code Snippet:**
    ```python
    if weak_pass or enc == "RC4_HMAC":
        print("Vulnerability Detected: Kerberoasting / Service Account Flaw")
    ```

---

#### Day 102: Automated Active Directory AS-REP Roasting Auditor
* **Date:** October 28, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit Active Directory user accounts for disabled Kerberos pre-authentication (`DONT_REQ_PREAUTH`) to detect AS-REP Roasting vulnerabilities.
* **Key Concept:** AS-REP Roasting allows attackers to request tickets for accounts without pre-authentication and crack their password hashes offline. Enforcing pre-auth eliminates this attack vector.
* **Code Snippet:**
    ```python
    if not pre_auth:
        print("Vulnerability Detected: AS-REP Roasting Flaw")
    ```

---

#### Day 103: Automated Active Directory Unconstrained Delegation Auditor
* **Date:** October 29, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit Active Directory computer and user objects for unconstrained delegation misconfigurations.
* **Key Concept:** Unconstrained delegation causes servers to cache client TGTs in memory, allowing attackers who compromise the server to hijack administrator tickets and achieve domain takeover.
* **Code Snippet:**
    ```python
    if unconstrained and not is_dc:
        print("Vulnerability Detected: Unconstrained Delegation Risk")
    ```

---

#### Day 104: Automated Active Directory Constrained Delegation Auditor
* **Date:** October 30, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit Active Directory constrained delegation configurations (`msDS-AllowedToDelegateTo`) and detect risky S4U abuse paths.
* **Key Concept:** Constrained delegation restricts service impersonation, but misconfigured targets allowing delegation to Domain Controllers (CIFS/LDAP) enable full domain escalation if compromised.
* **Code Snippet:**
    ```python
    if risky or any("dc01.corp.local" in target.lower() for target in targets):
        print("Vulnerability Detected: Risky Constrained Delegation Path")
    ```

---

#### Day 105: Automated Active Directory Resource-Based Constrained Delegation (RBCD) Auditor
* **Date:** October 31, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit Active Directory computer object access control lists (ACLs) and detect Resource-Based Constrained Delegation (RBCD) privilege escalation paths.
* **Key Concept:** RBCD allows target resources to control delegation. If users hold write permissions over a computer object, they can configure RBCD to impersonate domain admins and take over the asset.
* **Code Snippet:**
    ```python
    if write_perms or rbcd:
        print("Vulnerability Detected: Resource-Based Constrained Delegation Risk")
    ```

---

#### Day 106: Automated Active Directory DCSync Vulnerability Auditor
* **Date:** November 01, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit Active Directory domain DACLs for unauthorized directory replication permissions (`DS-Replication-Get-Changes` and `DS-Replication-Get-Changes-All`) to detect DCSync vulnerabilities.
* **Key Concept:** DCSync leverages directory replication protocols (MS-DRSR) to extract NTLM password hashes across the domain without executing code on Domain Controllers. Restricting replication rights strictly to DCs is critical.
* **Code Snippet:**
    ```python
    if (get_changes or get_changes_all) and not is_dc:
        print("Vulnerability Detected: Unauthorized DCSync Privileges Flagged")
    ```

---

#### Day 107: Automated Active Directory AdminSDHolder & SDProp Auditor
* **Date:** November 02, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit the `AdminSDHolder` container ACL and detect orphaned `adminCount=1` accounts across Active Directory.
* **Key Concept:** SDProp overwrites ACLs on protected accounts using `AdminSDHolder` as a template every 60 minutes. Backdoors on `AdminSDHolder` propagate domain-wide, while orphaned `adminCount=1` accounts retain broken ACL inheritance.
* **Code Snippet:**
    ```python
    if acount == 1 and not is_admin:
        print("Vulnerability Detected: Orphaned adminCount Account Flagged")
    ```

---

#### Day 108: Automated Active Directory LAPS Misconfiguration Auditor
* **Date:** November 03, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit computer object DACLs for unauthorized read permissions on LAPS password attributes (`ms-MACS-AdministratorPassword`).
* **Key Concept:** LAPS rotates local admin passwords automatically and stores them in AD. Misconfigured DACLs allowing non-admin users or service accounts to read these attributes expose plaintext local admin credentials across the domain.
* **Code Snippet:**
    ```python
    if can_read and not authorized:
        print("Vulnerability Detected: Unauthorized LAPS Read Permission")
    ```

---

#### Day 109: Automated Active Directory GPO Security & DACL Auditor
* **Date:** November 04, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit Group Policy Object (GPO) Access Control Lists (ACLs) for unauthorized write, edit, and DACL modification permissions.
* **Key Concept:** GPOs enforce domain-wide configurations. Misconfigured ACLs allowing delegated users or service accounts to modify GPOs give attackers automated code execution across all linked endpoints.
* **Code Snippet:**
    ```python
    if perm in ["Edit Settings", "WriteDacl", "Full Control"] and not authorized:
        print("Vulnerability Detected: Unauthorized GPO Edit Permission")
    ```

---

#### Day 110: Automated Active Directory CS ESC1 Vulnerability Auditor
* **Date:** November 05, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit Active Directory Certificate Services (AD CS) templates for ESC1 misconfigurations enabling domain escalation.
* **Key Concept:** ESC1 occurs when authentication-enabled certificate templates permit low-privileged users to supply arbitrary Subject Alternative Names (SANs), allowing Domain Admin impersonation via PKINIT.
* **Code Snippet:**
    ```python
    if client_auth and supplies_san and ("Domain Users" in perms):
        print("Vulnerability Detected: AD CS ESC1 Misconfiguration Flagged")
    ```

---

#### Day 111: Automated Active Directory Protected Users Group Auditor
* **Date:** November 06, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit administrative user accounts for enrollment in the Active Directory `Protected Users` group and verify LSASS mitigation controls.
* **Key Concept:** Adding Tier 0 accounts to the Protected Users group disables NTLM authentication, prevents credential caching, and restricts delegation, protecting admin credentials from LSASS memory dumping.
* **Code Snippet:**
    ```python
    if ("Admin" in role) and not is_protected:
        print("Vulnerability Detected: Tier 0 Account Missing Protected Users Controls")
    ```

---

#### Day 112: Automated Active Directory LSA Protection & Credential Guard Auditor
* **Date:** November 07, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit domain endpoints for LSA Protection (`RunAsPPL`) and Windows Defender Credential Guard status.
* **Key Concept:** LSA Protection blocks process handle access to `lsass.exe`, while Credential Guard isolates NTLM/Kerberos secrets inside a Virtualization-Based Security (VBS) enclave to prevent credential theft.
* **Code Snippet:**
    ```python
    if not lsa_ppl or not cred_guard:
        print("Vulnerability Detected: Inadequate Credential Isolation")
    ```

---

#### Day 113: Automated Active Directory AD CS ESC1 Vulnerability Auditor
* **Date:** November 08, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit Active Directory Certificate Services (AD CS) template configurations for ESC1 misconfigurations.
* **Key Concept:** ESC1 allows low-privileged users to request certificates specifying an arbitrary Subject Alternative Name (SAN) and Client Authentication EKU, enabling complete domain takeover via user impersonation.
* **Code Snippet:**
    ```python
    if san and client_auth and low_priv:
        print("Vulnerability Detected: AD CS ESC1 Misconfiguration")
    ```

---

#### Day 114: Automated Active Directory AD CS ESC8 Vulnerability Auditor
* **Date:** November 09, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit Active Directory Certificate Services (AD CS) Web Enrollment endpoints for unencrypted HTTP configurations and missing Extended Protection for Authentication (EPA) to detect ESC8 risks.
* **Key Concept:** ESC8 enables NTLM relay attacks against AD CS web enrollment interfaces (`/certsrv/`). Attackers can coerce Domain Controller authentication and relay it to request functional domain admin certificates.
* **Code Snippet:**
    ```python
    if http or not epa:
        print("Vulnerability Detected: AD CS ESC8 NTLM Relay Risk")
    ```

---

#### Day 115: Automated Active Directory GPO Permissions & Abuse Auditor
* **Date:** November 10, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit Active Directory Group Policy Object (GPO) ACLs and identify dangerous delegate write permissions (`GenericWrite`, `WriteDacl`, `WriteProperty`).
* **Key Concept:** Compromising a GPO with write permissions allows attackers to distribute malicious scripts, scheduled tasks, or local admin creation across all computers in the linked Organizational Unit (OU).
* **Code Snippet:**
    ```python
    if not auth and ("Write" in perm or "Full" in perm):
        print("Vulnerability Detected: Insecure GPO Delegation Flagged")
    ```

---

#### Day 116: Automated Active Directory Domain Trust Auditor
* **Date:** November 11, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit Active Directory domain and forest trust relationships for missing SID filtering protections and insecure trust configurations.
* **Key Concept:** Domain trusts link separate environments. If SID filtering is disabled on a trust, attackers can leverage SID history injection to move laterally and escalate privileges across domain boundaries.
* **Code Snippet:**
    ```python
    if not sid_filter and tdirection == "Bidirectional":
        print("Vulnerability Detected: Dangerous Domain Trust Configuration")
    ```

---

#### Day 117: Automated Active Directory LAPS Compliance Auditor
* **Date:** November 12, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit domain-joined endpoints for Windows LAPS deployment, password rotation compliance, and `msLAPS-Password` attribute read permissions.
* **Key Concept:** LAPS eliminates shared local administrator passwords across endpoints to prevent Pass-the-Hash lateral movement, provided passwords rotate regularly and AD read ACLs are strictly locked down.
* **Code Snippet:**
    ```python
    if not enabled or is_expired or has_bad_acl:
        print("Vulnerability Detected: LAPS Compliance Failure")
    ```

---

#### Day 118: Automated Active Directory SMB Signing & NTLM Relay Posture Auditor
* **Date:** November 13, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit domain servers and workstations for mandatory SMB signing enforcement and legacy SMBv1 exposure.
* **Key Concept:** When SMB signing is only optional rather than required, attackers can relay intercepted NTLM authentication sessions to compromise member servers and workstations. Disabling SMBv1 also eliminates legacy protocol risks.
* **Code Snippet:**
    ```python
    if not signing or smbv1:
        print("Vulnerability Detected: Insecure SMB Configuration")
    ```

---

#### Day 119: Automated Active Directory Password Policy & FGPP Auditor
* **Date:** November 14, 2026
* **What I Did:** Built an enterprise Windows security script in Python to audit Default Domain Password Policies and Fine-Grained Password Policies (FGPP/PSOs) for weak length requirements and disabled account lockouts.
* **Key Concept:** Fine-Grained Password Policies allow customized security requirements across different user groups. Ensuring high-privilege accounts have long passwords and robust lockout thresholds prevents password spraying and brute-force attacks.
* **Code Snippet:**
    ```python
    if is_weak_length or is_lockout_disabled:
        print("Vulnerability Detected: Insecure Password Policy Configuration")
    ```

---

#### Day 120: Unified Active Directory Security Posture & Risk Scoring Suite (Milestone)
* **Date:** November 15, 2026
* **What I Did:** Completed the 20-day Enterprise Windows & Active Directory Security phase by building a consolidated Python auditing suite that evaluates Kerberos, ACLs, AD CS, LAPS, SMB Signing, and Credential Isolation into a weighted posture score.
* **Key Concept:** Enterprise AD security requires holistic visibility; combining findings across identity, PKI, and network layers enables risk-weighted prioritization of Tier-0 remediation.
* **Code Snippet:**
    ```python
    compliance_pct = (score / max_score) * 100
    print(f"Overall Security Posture Score: {score} / {max_score} ({compliance_pct:.1f}%)")
    ```

---

#### Day 121: Automated CI/CD Pipeline & GitHub Actions Security Auditor
* **Date:** November 16, 2026
* **What I Did:** Kicked off the Application Security & DevSecOps phase by building a Python auditor for CI/CD workflows to detect unpinned third-party actions, overly permissive `GITHUB_TOKEN` scopes, and risky `pull_request_target` triggers.
* **Key Concept:** Software supply chain security requires pinning external CI/CD dependencies to immutable commit SHAs and enforcing least-privilege token scopes to prevent build pipeline hijacking.
* **Code Snippet:**
    ```python
    def is_pinned_to_sha(action_ref):
        ref = action_ref.split("@", 1)[1]
        return len(ref) == 40 and all(c in "0123456789abcdefABCDEF" for c in ref)
    ```

---

#### Day 122: Automated Dockerfile & Container Build Security Auditor
* **Date:** November 17, 2026
* **What I Did:** Built a static security analyzer in Python to audit `Dockerfile` configurations for default root execution, mutable `:latest` base image tags, exposed SSH ports, and hardcoded secrets in `ENV`/`ARG` instructions.
* **Key Concept:** Shifting container security left prevents vulnerable images from entering registries; dropping root privileges via `USER` and keeping secrets out of image layers are essential DevSecOps baselines.
* **Code Snippet:**
    ```python
    if line.upper().startswith(("ENV ", "ARG ")) and SECRET_PATTERNS.search(line):
        findings.append("Potential secret detected in build instruction.")
    ```

---

#### Day 123: Automated Dependency Confusion & SBOM Package Auditor
* **Date:** November 18, 2026
* **What I Did:** Built an Application Security & DevSecOps tool in Python to audit application dependency manifests and SBOM entries for dependency confusion exposure, unpinned version specifiers, missing integrity hashes, and known vulnerable package versions.
* **Key Concept:** Dependency confusion occurs when package resolvers fall back to public registries for internal package names; locking private registries and enforcing exact version + hash pinning secures the software supply chain.
* **Code Snippet:**
    ```python
    if pkg in INTERNAL_PRIVATE_PACKAGES and source != "private-artifactory-only":
        findings.append(f"Dependency Confusion Risk: Internal package '{pkg}' allows public fallback.")
    ```

---

#### Day 124: Automated Pre-Commit Secret & High-Entropy Token Scanner
* **Date:** November 19, 2026
* **What I Did:** Built a DevSecOps pre-commit scanner in Python combining regex signature matching with Shannon entropy scoring to detect and block hardcoded API keys and tokens before they enter Git history.
* **Key Concept:** Regex patterns catch known vendor key formats (AWS, GitHub, Stripe), while Shannon entropy identifies high-randomness custom secrets that lack standard prefixes.
* **Code Snippet:**
    ```python
    def calculate_shannon_entropy(data):
        entropy = 0.0
        for char in set(data):
            prob = data.count(char) / len(data)
            entropy -= prob * math.log2(prob)
        return entropy
    ```

---

#### Day 125: Automated Infrastructure-as-Code (IaC) Terraform Security Auditor
* **Date:** November 20, 2026
* **What I Did:** Built a static Infrastructure-as-Code (IaC) security auditor in Python to inspect Terraform resource blocks for public S3 bucket ACLs, unencrypted storage/databases, and unrestricted `0.0.0.0/0` administrative ingress rules.
* **Key Concept:** Auditing declarative IaC templates before `terraform apply` prevents cloud misconfigurations from ever being provisioned in production environments.
* **Code Snippet:**
    ```python
    if cidr == "0.0.0.0/0" and port in ADMIN_PORTS:
        findings.append(f"Unrestricted Ingress ('0.0.0.0/0' on port {port}): Administrative ports must not be exposed globally.")
    ```---

#### Day 126: Automated AST-Based SAST Code Vulnerability Scanner
* **Date:** November 21, 2026
* **What I Did:** Built an Abstract Syntax Tree (AST) Static Application Security Testing (SAST) scanner in Python to detect OS command injection sinks (`os.system`, `shell=True`), unsafe deserialization (`pickle.loads`), and broken cryptographic hash functions (`MD5`/`SHA1`).
* **Key Concept:** Parsing source code via AST enables context-aware vulnerability detection (such as inspecting keyword arguments like `shell=True`) without executing untrusted application code.
* **Code Snippet:**
    ```python
    if kw.arg == "shell" and isinstance(kw.value, ast.Constant) and kw.value.value is True:
        self.findings.append((node.lineno, "High - Shell Injection Risk with shell=True"))
    ```

---

#### Day 127: Automated JWT (JSON Web Token) Security & Configuration Auditor
* **Date:** November 22, 2026
* **What I Did:** Built an Application Security tool in Python to decode and audit JSON Web Tokens (JWTs) and API validation settings for `"alg": "none"` vulnerabilities, weak HMAC secret sizes, excessive token lifetimes, and missing `exp`/`iss`/`aud` claims.
* **Key Concept:** Stateless JWT authentication fails catastrophically when servers trust untrusted `alg` headers, use weak symmetric keys, or omit strict temporal and audience claim validation.
* **Code Snippet:**
    ```python
    if str(alg).lower() == "none" or not signature:
        findings.append("Critical - Unsigned Token ('alg: none'): Attackers can forge arbitrary claims.")
    ```

---

#### Day 128: Automated HTTP Security Headers & CSP Policy Auditor
* **Date:** November 23, 2026
* **What I Did:** Built an Application Security auditor in Python to inspect web application HTTP response headers for missing HSTS, weak `Content-Security-Policy` directives (`'unsafe-inline'`, `'unsafe-eval'`, wildcards), missing `nosniff`/clickjacking headers, and server version banners.
* **Key Concept:** Strict HTTP response headers instruct browsers to block Cross-Site Scripting (XSS), clickjacking, and protocol downgrade attacks at the client layer.
* **Code Snippet:**
    ```python
    if "'unsafe-inline'" in csp or "'unsafe-eval'" in csp:
        findings.append("Weak CSP Directive: Allows inline script execution, weakening XSS protection.")
    ```

---

#### Day 129: Automated CORS & Session Cookie Security Auditor
* **Date:** November 24, 2026
* **What I Did:** Built an Application Security auditor in Python to inspect web API CORS policies and `Set-Cookie` directives for arbitrary origin reflection, `null` origin trust, and missing `HttpOnly`, `Secure`, and `SameSite` flags.
* **Key Concept:** Reflecting untrusted `Origin` headers with `Access-Control-Allow-Credentials: true` lets malicious sites read authenticated API data, while missing cookie flags expose sessions to XSS and CSRF attacks.
* **Code Snippet:**
    ```python
    if allow_origin == probe_origin and allow_origin not in TRUSTED_ORIGINS:
        findings.append("Arbitrary CORS Origin Reflection: Untrusted domains can read authenticated responses.")
    ```

---

#### Day 130: Automated SSRF & URL Allowlist Security Validator
* **Date:** November 25, 2026
* **What I Did:** Built an Application Security defensive validator in Python using `urllib.parse` and `ipaddress` to block Server-Side Request Forgery (SSRF) vectors including private RFC 1918 subnets, loopback addresses, link-local cloud metadata endpoints (`169.254.169.254`), and unsafe URL schemes.
* **Key Concept:** Preventing SSRF requires strict `http`/`https` scheme filtering, blocking non-public IP ranges (`is_private`, `is_loopback`, `is_link_local`), and enforcing domain allowlists before making outbound requests.
* **Code Snippet:**
    ```python
    if ip_obj.is_link_local:
        return False, f"Blocked Link-Local / Cloud Metadata IP ('{ip_obj}'): Access prohibited."
    ```

---

#### Day 131: Automated XXE (XML External Entity) & Unsafe Parser Security Auditor
* **Date:** November 26, 2026
* **What I Did:** Built an Application Security auditor in Python to inspect XML payloads for external `SYSTEM`/`PUBLIC` entity declarations and Billion Laughs expansion while verifying parser hardening (`defusedxml` vs. unhardened standard `xml.*` modules).
* **Key Concept:** XML External Entity (XXE) vulnerabilities occur when parsers resolve external DTDs; disabling DTD processing and using `defusedxml` prevents local file disclosure and entity expansion DoS.
* **Code Snippet:**
    ```python
    if EXTERNAL_ENTITY_PATTERN.search(payload):
        findings.append("Critical - XXE External Entity Detected ('<!ENTITY ... SYSTEM/PUBLIC>').")
    ```

---

#### Day 132: Automated Path Traversal & Safe File-Access Validator
* **Date:** November 27, 2026
* **What I Did:** Built an Application Security defensive file validator in Python using `pathlib.Path.resolve()` and `is_relative_to()` to block directory traversal (`../`), URL-encoded bypasses, null-byte injections, and unauthorized file extensions.
* **Key Concept:** String replacement (`replace('../', '')`) is easily bypassed; canonicalizing paths with `Path.resolve()` and verifying sandbox containment via `is_relative_to()` reliably stops arbitrary file read vulnerabilities.
* **Code Snippet:**
    ```python
    candidate_path = (base_dir / decoded_name).resolve()
    if not candidate_path.is_relative_to(base_dir):
        return False, "Blocked Directory Traversal: Path escapes sandbox."
    ```

---

#### Day 133: Automated SQL Injection (SQLi) Query & Parameterization Auditor
* **Date:** November 28, 2026
* **What I Did:** Built a static Application Security auditor in Python to scan database repository modules for unparameterized SQL queries built with f-strings, `+` concatenation, or `.format()`, verifying compliance with prepared statements.
* **Key Concept:** Parameterized queries separate SQL syntax from user-supplied data at the driver level, completely neutralizing SQL Injection regardless of input characters.
* **Code Snippet:**
    ```python
    if UNSAFE_FSTRING_SQL.search(stripped):
        findings.append("Critical - SQLi via f-string: Replace with parameterized placeholders.")
    ```

---

#### Day 134: Automated Cross-Site Scripting (XSS) & Output Encoding Auditor
* **Date:** November 29, 2026
* **What I Did:** Built an Application Security auditor in Python to scan web templates and UI scripts for auto-escape bypasses (`| safe`, `Markup()`, `innerHTML`, `dangerouslySetInnerHTML`) and verify contextual HTML entity encoding.
* **Key Concept:** Modern frameworks escape output by default; XSS vulnerabilities typically occur when developers explicitly disable auto-escaping or inject unescaped user strings into DOM sinks.
* **Code Snippet:**
    ```python
    escaped_output = html.escape(untrusted_input, quote=True)
    ```


---

#### Day 135: Automated BOLA (Broken Object-Level Authorization) & Access Control Auditor
* **Date:** November 30, 2026
* **What I Did:** Built an Application Security auditor in Python to evaluate API routes and cross-user authorization policies for Broken Object-Level Authorization (BOLA / IDOR), missing authentication middleware, and enumerable sequential object IDs.
* **Key Concept:** Authentication only verifies identity; every API endpoint accepting an object ID must explicitly verify `resource.owner_id == current_user.id` before returning or modifying data.
* **Code Snippet:**
    ```python
    if not owner_check or (requester != owner and status == 200):
        findings.append("Critical - BOLA / IDOR Vulnerability: Cross-user resource access permitted.")
    ```

---

#### Day 136: Automated Mass Assignment & API Schema Allowlist Validator
* **Date:** December 1, 2026
* **What I Did:** Built an Application Security schema validator in Python using explicit Data Transfer Object (DTO) allowlists to detect and block Mass Assignment / Broken Object Property Level Authorization attacks (`role`, `is_admin`, `account_balance` injection).
* **Key Concept:** Blindly binding incoming JSON request payloads into ORM models lets attackers overwrite privileged internal attributes; enforcing strict per-endpoint field allowlists neutralizes Mass Assignment.
* **Code Snippet:**
    ```python
    if key in USER_PROFILE_ALLOWED_FIELDS:
        sanitized_dto[key] = value
    elif key in RESTRICTED_SYSTEM_FIELDS:
        privileged_injections.append(key)
    ```

---

#### Day 137: Automated API Rate Limiting & Brute-Force Protection Auditor
* **Date:** December 2, 2026
* **What I Did:** Built an Application Security auditor and sliding-window rate limiter in Python to detect missing or overly permissive throttling quotas on authentication/OTP endpoints and block credential-stuffing bursts with `HTTP 429 Too Many Requests`.
* **Key Concept:** Unrestricted Resource Consumption (OWASP API Top 10) enables automated credential stuffing and OTP brute-forcing; sliding-window rate limiting caps burst rates per client IP across rolling time windows.
* **Code Snippet:**
    ```python
    if len(history) >= self.max_requests:
        return False, f"HTTP 429 Too Many Requests (Retry-After: {retry_after}s)"
    ```

---

#### Day 138: Automated GraphQL Security & Query Depth/Introspection Auditor
* **Date:** December 4, 2026
* **What I Did:** Built an Application Security auditor in Python to inspect GraphQL server configurations and incoming queries for production introspection exposure (`__schema`/`__type`), deeply nested circular DoS queries, and aliased mutation batching attacks.
* **Key Concept:** GraphQL APIs require disabling introspection in production and enforcing strict query depth and alias limits to prevent schema leakage, recursive DoS, and rate-limit bypasses.
* **Code Snippet:**
    ```python
    if depth > MAX_ALLOWED_QUERY_DEPTH:
        violations.append(f"Blocked Excessive Query Depth ({depth} > max {MAX_ALLOWED_QUERY_DEPTH}).")
    ```

---

#### Day 139: Automated Insecure Deserialization & Safe Data-Format Auditor
* **Date:** December 5, 2026
* **What I Did:** Built an Application Security auditor in Python to scan microservice code for unsafe `pickle.loads()`, `marshal.loads()`, and `yaml.load()` usage while inspecting incoming base64 payloads for Python Pickle protocol magic headers (`\x80\x02`–`\x80\x05`).
* **Key Concept:** Deserializing untrusted binary or YAML object streams enables arbitrary code execution; enforcing data-only formats like `json.loads()` and `yaml.safe_load()` eliminates object-instantiation gadget chains.
* **Code Snippet:**
    ```python
    is_pickle_stream = len(raw) >= 2 and raw[0] == 0x80 and raw[1] in (2, 3, 4, 5)
    ```

---

#### Day 140 (MILESTONE): Unified AppSec & DevSecOps Release-Gate Security Suite
* **Date:** December 6, 2026
* **What I Did:** Completed the Day 140 Milestone by building a unified DevSecOps Release-Gate Security Suite in Python that consolidates CI/CD supply-chain checks, Shannon-entropy secret detection, SAST SQLi/deserialization rules, API BOLA/JWT auditing, and container/IaC hardening into a weighted production readiness gate.
* **Key Concept:** Shifting security left requires automated CI/CD release gates that evaluate defense-in-depth across code, APIs, dependencies, and infrastructure—blocking builds with critical vulnerabilities before deployment.
* **Code Snippet:**
    ```python
    if blockers or readiness_score < 80:
        print("  ⛔ RELEASE GATE DECISION  : BLOCKED (Production deployment denied)")
    ```

---

#### Day 141: Automated X.509 TLS Certificate Lifecycle & Expiration Auditor
* **Date:** December 7, 2026
* **What I Did:** Kicked off the Cryptography, PKI & Zero-Trust phase by building an X.509 TLS Certificate Lifecycle Auditor in Python that checks certificate expiration buffers, asymmetric key lengths (RSA >= 2048 / ECDSA >= 256), SHA-256 signature algorithms, and Subject Alternative Name (SAN) coverage.
* **Key Concept:** Proactive PKI monitoring prevents unexpected TLS expiration outages while enforcing cryptographic agility against deprecated SHA-1 and 1024-bit RSA keys.
* **Code Snippet:**
    ```python
    if days_remaining <= 7:
        findings.append(f"Critical - Imminent Expiration ({days_remaining} day(s) remaining): Trigger emergency renewal.")
    ```

---

#### Day 142: Automated TLS Protocol & Cipher Suite Hardening Auditor
* **Date:** December 8, 2026
* **What I Did:** Built a cryptographic configuration auditor in Python to inspect TLS endpoints for deprecated protocols (`SSLv3`, `TLSv1.0`, `TLSv1.1`), weak ciphers (`3DES`, `RC4`, `CBC`), and Perfect Forward Secrecy (`ECDHE` / TLS 1.3 AEAD suites).
* **Key Concept:** Strong transport security requires disabling legacy TLS 1.0/1.1 downgrade vectors and enforcing AEAD ciphers with Ephemeral Diffie-Hellman (`ECDHE`) so compromised private keys cannot decrypt past traffic.
* **Code Snippet:**
    ```python
    bad_protos = [p for p in protocols if p in DEPRECATED_PROTOCOLS]
    if bad_protos:
        findings.append(f"Critical - Deprecated Protocols Enabled ({bad_protos}).")
    ```

---

#### Day 143: Automated Password Hashing & Key Derivation Function (KDF) Auditor
* **Date:** December 11, 2026
* **What I Did:** Built a cryptographic security auditor in Python to evaluate stored credential hash formats and Key Derivation Function (KDF) parameters against OWASP standards, catching raw unsalted SHA-256/MD5 hashes, low bcrypt cost factors, and insufficient PBKDF2 iteration counts.
* **Key Concept:** Fast general-purpose hashes (MD5, SHA-1, SHA-256) are unsafe for password storage; credentials require unique salts and memory-hard, deliberately slow KDFs like Argon2id or high-cost bcrypt.
* **Code Snippet:**
    ```python
    if cost < MIN_BCRYPT_COST:
        findings.append(f"High - Weak bcrypt Work Factor (cost={cost} < {MIN_BCRYPT_COST}).")
    ```

---

#### Day 144: Automated Symmetric Encryption & Nonce/IV Reuse Security Auditor
* **Date:** December 12, 2026
* **What I Did:** Built a cryptographic security auditor in Python to evaluate symmetric encryption configurations and emitted IV/nonce logs for deterministic ECB mode, sub-256-bit keys, unauthenticated modes, and fatal AES-GCM nonce reuse.
* **Key Concept:** Using AES alone is not enough; modern encryption requires Authenticated Encryption (AES-256-GCM or ChaCha20-Poly1305) paired with strictly unique nonces generated via a CSPRNG.
* **Code Snippet:**
    ```python
    if n in seen:
        duplicates.add(n)
    ```

---

#### Day 145: Automated Mutual TLS (mTLS) & Zero-Trust Service-Mesh Identity Auditor
* **Date:** December 13, 2026
* **What I Did:** Built a Zero-Trust security auditor in Python to evaluate microservice Mutual TLS (`STRICT` vs. `PERMISSIVE`) configurations, client X.509 certificate verification, and SPIFFE workload identity allowlists to prevent unauthorized lateral movement.
* **Key Concept:** Zero-Trust replaces implicit IP/network trust with Mutual TLS (mTLS) and cryptographic SPIFFE workload identities (`spiffe://domain/ns/namespace/sa/service`), verifying both sides of every internal connection.
* **Code Snippet:**
    ```python
    if caller not in allowlist:
        findings.append(f"High - Unauthorized Lateral Caller ('{caller}'): Block lateral movement!")
    ```

---

#### Day 146: Automated OAuth 2.0 & OIDC PKCE / Redirect-URI Security Auditor
* **Date:** December 14, 2026
* **What I Did:** Built an Identity & Access Management (IAM) security auditor in Python to inspect OAuth 2.0 / OIDC client configurations for mandatory PKCE (`S256`), exact HTTPS `redirect_uri` matching, wildcard redirect detection, and deprecated `implicit`/`password` grant types.
* **Key Concept:** Securing modern SSO requires replacing legacy Implicit flows with Authorization Code + PKCE (`S256`) and enforcing exact HTTPS callback matching to prevent authorization code interception.
* **Code Snippet:**
    ```python
    digest = hashlib.sha256(code_verifier.encode("ascii")).digest()
    computed_challenge = base64.urlsafe_b64encode(digest).rstrip(b"=").decode("ascii")
    ```

---

#### Day 147: Automated SAML 2.0 XML Signature & Assertion Security Auditor
* **Date:** December 15, 2026
* **What I Did:** Built an Enterprise IAM security auditor in Python to validate SAML 2.0 assertions against XML Signature Wrapping (XSW), deprecated `rsa-sha1` signing algorithms, cross-SP Audience mismatches, and expired temporal conditions.
* **Key Concept:** Enterprise SAML SSO requires binding the XML digital signature directly to the parsed `<saml:Assertion>` node while strictly verifying `Audience`, `Recipient`, and `NotOnOrAfter` windows.
* **Code Snippet:**
    ```python
    if not item["signature_covers_parsed_node"]:
        findings.append("Critical - XML Signature Wrapping (XSW) Risk: Signature URI does not bind to parsed node!")
    ```

---

#### Day 148: Automated WebAuthn / FIDO2 Phishing-Resistant MFA Auditor
* **Date:** December 16, 2026
* **What I Did:** Built an Identity & Access Management (IAM) security auditor in Python to evaluate WebAuthn / FIDO2 Relying Party policies and verify cryptographic `rpIdHash` origin binding, User Verification (`UV`) flags, and `signCount` monotonicity against cloned authenticators.
* **Key Concept:** FIDO2 passkeys and hardware security keys defeat Adversary-in-the-Middle (AiTM) phishing by cryptographically binding every signature to the exact `SHA-256(rpId)` browser origin domain.
* **Code Snippet:**
    ```python
    if item["rp_id_hash_hex"] != EXPECTED_RP_ID_HASH:
        findings.append("Critical - RP ID Hash Mismatch: Blocked phishing proxy / origin mismatch!")
    ```

---

#### Day 149: Automated KMS Key Rotation & Envelope Encryption Security Auditor
* **Date:** December 17, 2026
* **What I Did:** Built a cryptographic security auditor in Python to evaluate KMS key rotation schedules, policy scope, pending-deletion windows, and envelope-encryption metadata headers (`wrapped_dek` and `AES-256-GCM`).
* **Key Concept:** Envelope encryption isolates data encryption inside per-object or per-batch data keys wrapped by a KMS key, while regular rotation and safe deletion windows limit cryptographic exposure.
* **Code Snippet:**
    ```python
    if not rot_enabled or rot_days is None:
        findings.append(f"High - Key Rotation Disabled: Enable automatic rotation (<= {MAX_ROTATION_DAYS} days).")
    ```

---

#### Day 150 (Milestone): Automated RBAC vs. ABAC Least-Privilege & SoD Auditor
* **Date:** December 19, 2026
* **What I Did:** Built an IAM policy auditor in Python for the Day 150 milestone (75% complete!) to detect wildcard permissions (`*`), Separation of Duties (SoD) conflicts (`payment:create` + `payment:approve`), and missing Zero-Trust ABAC conditions (`mfa_verified`, `managed_device`) on production roles.
* **Key Concept:** Combining least-privilege RBAC with context-aware ABAC conditions prevents privilege creep, enforces Separation of Duties, and limits blast radius across production identities.
* **Code Snippet:**
    ```python
    for act_a, act_b in SOD_CONFLICT_PAIRS:
        if act_a in actions and act_b in actions:
            findings.append(f"Critical - Separation of Duties (SoD) Conflict: Role combines '{act_a}' and '{act_b}'.")
    ```

---

#### Day 151: Automated Post-Quantum Cryptography (PQC) Readiness Auditor
* **Date:** December 19, 2026
* **What I Did:** Built a Python Cryptographic Bill of Materials (CBOM) auditor to evaluate systems for quantum-vulnerable asymmetric algorithms (`RSA`, `ECDSA`), **Harvest Now, Decrypt Later (HNDL)** exposure based on data shelf-life, `AES-128` vs. `AES-256` strength, and NIST PQC readiness (`ML-KEM`, `ML-DSA`).
* **Key Concept:** Transitioning to post-quantum security starts with crypto-agility and identifying long-lived data protected only by classical RSA/ECC before attackers can harvest and later decrypt it.
* **Code Snippet:**
    ```python
    if alg in QUANTUM_VULNERABLE_KEM_SIG and shelf_life >= HNDL_CRITICAL_YEARS:
        hndl_risks += 1
    ```

---

#### Day 152: Automated JWT Key Rotation & JWKS Caching Security Auditor
* **Date:** December 21, 2026
* **What I Did:** Built a Python IAM security auditor to check JWT verification policies for `alg: none` bypasses, untrusted embedded `jwk` headers, overly long JWKS cache TTLs, and overdue asymmetric signing-key rotations.
* **Key Concept:** Safe JWT verification pairs strict asymmetric algorithm allowlists and trusted JWKS key resolution with short JWKS cache TTLs and timely signing-key rotation.
* **Code Snippet:**
    ```python
    if key["status"] == "active" and age_days > MAX_SIGNING_KEY_AGE_DAYS:
        findings.append(f"High - Active Key '{key['kid']}' Exceeds Max Age ({age_days}d).")
    ```

---

#### Day 153: Automated Hardware Security Module (HSM) & Key Ceremony Security Auditor
* **Date:** December 22, 2026
* **What I Did:** Built a Python security auditor to evaluate HSM key attributes (`extractable`, `sensitive`, FIPS tier, quorum threshold) and audit key-ceremony records for dual authorization and unique custodian sign-offs.
* **Key Concept:** Hardware key protection combines non-extractable HSM boundaries with M-of-N dual control during key ceremonies so no single operator can export or misuse high-value keys.
* **Code Snippet:**
    ```python
    if len(unique_approvers) < needed:
        findings.append(f"Critical - Quorum Shortfall ({len(unique_approvers)} unique approver(s) < {needed} required).")
    ```


---

#### Day 154: Automated OAuth Refresh Token Reuse & Sender-Constrained Token Auditor
* **Date:** December 24, 2026
* **What I Did:** Built an IAM security auditor in Python to detect replay of already-rotated refresh tokens, flag excessive refresh TTLs and unrequested scope escalation, and verify DPoP/sender-constrained (`cnf`) proof-of-possession bindings on access tokens.
* **Key Concept:** Refresh token rotation with reuse-triggered family revocation and sender-constrained tokens (such as DPoP or mTLS-bound tokens) limit the impact of stolen tokens.
* **Code Snippet:**
    ```python
    if ev["is_already_rotated"]:
        revoked_families.add(fam)
        findings.append(f"Critical - Refresh Token Reuse Detected ('{ev['token_id']}'): Revoke family '{fam}'.")
    ```

---

#### Day 155: Automated PAM & Just-in-Time (JIT) Elevation Security Auditor
* **Date:** December 24, 2026
* **What I Did:** Built a Python IAM auditor to detect permanent standing privileged roles, self-approved JIT elevations, missing ticket justifications, missing MFA step-ups, overlong TTLs, and expired sessions left active.
* **Key Concept:** Zero Standing Privilege (ZSP) replaces permanent admin access with short-lived, ticketed, peer-approved, and MFA-protected Just-in-Time (JIT) elevations.
* **Code Snippet:**
    ```python
    if g["still_active"] and now_utc > g["expires_at"]:
        findings.append("Critical - Zombie Elevation Active Past Expiry: Revoke session immediately!")
    ```
