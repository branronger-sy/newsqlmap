# Boolean-Based Blind SQL Inference — Educational Lab Tool

## Project Overview (Educational Purpose Only)

This project is a **security education and lab demonstration tool** that illustrates how **boolean-based blind SQL injection inference** works in a controlled environment. It is intended solely for:

- Learning how blind SQL inference operates conceptually
- Practicing in intentionally vulnerable lab applications
- Understanding defensive controls (parameterized queries, input validation)
- Academic and professional security training

**This tool must NOT be used against any system you do not own or for which you do not have explicit written authorization.**

---

## What Is Boolean-Based Blind SQL Injection?

**Blind SQL injection** occurs when an application executes user-controlled SQL (e.g., via a cookie or parameter) but does **not** return query results or database errors to the user. The attacker (or, in our case, the lab learner) can only observe whether the application behaves differently—for example, showing different content or messages—depending on whether an injected condition evaluates to **TRUE** or **FALSE**.

In **boolean-based** blind SQL injection:

1. The learner injects a condition that evaluates to TRUE or FALSE (e.g., `1=1`, `LENGTH(column)=5`).
2. The application’s response (e.g., presence/absence of a specific string, different page content) is interpreted as a **boolean oracle**: one behavior means “TRUE,” another means “FALSE.”
3. By asking many such yes/no questions, the learner can **infer** hidden data (e.g., length of a value, then character-by-character content) without ever seeing raw query output.

This tool demonstrates that inference process in a lab setting.

---

## How the Inference Works Conceptually

1. **Boolean oracle**  
   A single HTTP request is sent with an injected condition. The presence of a user-specified “success” string in the response is treated as the condition being TRUE; otherwise FALSE.

2. **Length inference**  
   The tool asks: “Is `LENGTH(target_column) = n`?” for increasing `n` until the oracle returns TRUE. That gives the length of the value to infer.

3. **Character-by-character inference (binary search)**  
   For each character position, the tool asks: “Is the ASCII value of this character **greater than** X?” By using **binary search** (dichotomy) on the range of printable ASCII (e.g., 32–126), it finds the exact character in about **log₂(95) ≈ 7** requests per character instead of up to 95 with linear search. This is why binary search is used: it minimizes the number of requests while still allowing exact inference.

4. **Use of EXISTS**  
   The injected condition uses `EXISTS(SELECT 1 FROM table WHERE ...)` so that the database returns a row (and the overall condition is TRUE) only when the inner condition holds. This avoids returning actual data and fits the boolean oracle model: we only need to know TRUE vs FALSE.

---

## Supported Lab Environments

This tool is designed to be used **only** against intentionally vulnerable lab applications, such as:

- **PortSwigger Web Security Academy** — “Blind SQL injection” labs (e.g., cookie-based tracking)
- **Damn Vulnerable Web Application (DVWA)** — SQL Injection (Blind) module
- **OWASP WebGoat** — SQL injection lessons
- **Other local or authorized test applications** that replicate cookie- or parameter-based blind SQL behavior for training

You must configure the script to match your lab’s URL, session cookie, and the string that indicates a “TRUE” response (e.g., “Welcome back” in PortSwigger labs).

---

## Legal Disclaimer

**IMPORTANT — READ CAREFULLY**

- This tool is provided **for educational and authorized security research only**.
- Use **only** on systems you own or for which you have **explicit written permission** to test.
- Unauthorized access to computer systems or data may be **illegal** in your jurisdiction and can result in civil and criminal liability.
- The authors and contributors assume **no liability** for misuse of this tool. By using it, you agree to use it solely in a legal and ethical manner.

---

## Requirements

- Python 3.x
- `requests` library

## Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
   ```

2. **(Optional) Create a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

---

## Usage Example (Lab Only)

**Only run this against an intentionally vulnerable lab you are authorized to use.**

Example for a PortSwigger-style lab where:

- The vulnerable parameter is in the `TrackingId` cookie
- A “TRUE” response contains the text `Welcome back`
- Table `users`, columns `username` and `password`, row `administrator`

```bash
python sqliblind.py \
  -u "https://your-lab-id.web-security-academy.net/" \
  -s "YOUR_SESSION_COOKIE_VALUE" \
  -S "Welcome back" \
  -t users \
  -c username \
  -i administrator \
  -T password
```

**Arguments:**

| Short | Long        | Description |
|-------|-------------|-------------|
| `-u`  | `--url`     | Lab application URL (e.g., tracking/cookie endpoint). |
| `-s`  | `--session` | Session cookie value. |
| `-S`  | `--success` | Substring in response that indicates boolean oracle TRUE. |
| `-t`  | `--table`   | Table name in lab schema (default: `users`). |
| `-c`  | `--col-known` | Column used to identify the row (default: `username`). |
| `-i`  | `--input`   | Value in that column for the target row (default: `administrator`). |
| `-T`  | `--target`  | Column to infer (default: `password`). |

Adjust `-t`, `-c`, `-i`, and `-T` to match your lab’s database schema.

---

## Defensive Takeaways

Understanding this inference process helps defenders:

- **Use parameterized queries (prepared statements)** so user input is never interpreted as SQL.
- **Validate and sanitize input** and avoid building SQL from concatenation.
- **Minimize information leakage** (e.g., avoid different responses that act as a boolean oracle).
- **Apply principle of least privilege** for database accounts and limit exposed functionality.

This tool does not add new payloads or techniques; it demonstrates existing concepts for educational purposes only.

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
