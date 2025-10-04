# Browser-extention-audit-
dentifying and removing suspicious browser extensions  
Research on how malicious extensions can harm users  
Steps taken and extensions removed

# 🛡️ Browser Extension Audit & Removal

This repo documents a quick audit of browser extensions to remove suspicious or malicious ones and explains how harmful extensions affect users.

---

## ⚠️ Why This Matters

Malicious extensions can:

- Steal data (passwords, credit cards, history)
- Track activity and sell it
- Inject ads or redirect searches
- Install malware or spoof websites

---

## 🔍 What Was Done

### 1. **Extensions Checked**
Browsers: Chrome, Edge, Firefox  
Reviewed all installed extensions at:
- `chrome://extensions/`
- `edge://extensions/`
- `about:addons`

### 2. **How We Evaluated Them**
- Checked permissions
- Looked up reviews
- Ran scans on [VirusTotal](https://www.virustotal.com/) / [CRXcavator](https://crxcavator.io/)
- Flagged anything with vague developers or weird behavior

---

## ❌ Extensions Removed

| Extension           | Reason                    |
|---------------------|----------------------------|
| PDF Converter Pro   | Hijacked search engine     |
| EasyCoupons         | Injected ads               |
| WeatherNow          | Unknown developer, risky   |
| QuickSearchTool     | Modified homepage/search   |

---

## 🧼 After Cleanup

- Cleared browser cache/cookies  
- Reset browser settings  
- Ran antivirus scan  
- Enabled extension restrictions  

---

## ✅ Tips

- Only install from trusted sources
- Review extension permissions
- Do regular extension audits

---

## 📁 Files

- `extensions_removed_list.txt` – Names of removed extensions
- `audit_log_oct2025.md` – Full log of the process
