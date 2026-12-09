---
date: 2026-05-09T07:17:20+02:00
title: 'Newtype Pattern in Rust'
description: "Make Rust code safer, more expressive and easier to maintain"
lead: "Make Rust code safer, more expressive and easier to maintain"
authorbox: true
sidebar: false
pager: true
weight: 2
tags: [pii, security, rust, pattern]
categories: ["practice", "security", "pattern"]
aliases: ["/post/security/new_type_rust/"]
---

Rust's Newtype pattern introduces a fresh type by wrapping an existing one inside a tuple struct, creating a clear distinction without changing its underlying representation.

This technique strengthens compile-time guarantees, prevents unintended value substitutions, and provides a dedicated place to implement domain-specific behavior.

<!--more-->

Here are the cases where usage of a Newtype Pattern is the best choise.

### Prevents Argument Swapping / Confused Deputy Bugs

When multiple parameters share the same type `(String, u64, Vec<u8>)`, callers can easily pass them in the **wrong** order (e.g., `sql_query` vs. `user_input`, or `raw_password` vs. `hashed_password` etc.). Distinct newtypes force the compiler to catch swapped arguments at compile time.

```rust
struct GroupId(String);

struct UserName(String);

fn grant_access(user_name: &UserName, group_id: &GroupId) {
    println!("Access granted for user: {}, for group: {}", user_name.0, group_id.0);
}

// Usage
let user_name = UserName("Jack".to_string());
let group_id = GroupId("Rust".to_string());

// Arguments are typed now.
grant_access(&user_name, &group_id);
```

### Distinguishing Plaintext Passwords from Password Hashes

Passing a plaintext password where a password hash is expected (*or storing a plaintext string in a field meant for a hash*) is a classic auth bug. Separate newtypes stop mix-ups at compile time.

```rust
struct PlaintextPassword(String);
struct PasswordHash(String);

impl PlaintextPassword {
    fn into_hash(self) -> PasswordHash {
        PasswordHash(format!("hashed:{}", self.0)) // replace with Argon2/bcrypt in real code
    }

    fn matches(&self, hash: &PasswordHash) -> bool {
        hash.0 == format!("hashed:{}", self.0)
    }
}

struct User {
    password_hash: PasswordHash,
}

fn register(raw: PlaintextPassword) -> User {
    User {
        password_hash: raw.into_hash(),
    }
}

fn login(user: &User, attempt: &PlaintextPassword) -> bool {
    attempt.matches(&user.password_hash)
}

fn main() {
    let user = register(PlaintextPassword("s3cr3t!".into()));

    println!("valid:   {}", login(&user, &PlaintextPassword("s3cr3t!".into())));
    println!("valid: {}", login(&user, &PlaintextPassword("nope".into())));

    // Compile errors if swapped or passed a raw String:
    // User { password_hash: PlaintextPassword("raw".into()) }; // expected PasswordHash
    // login(&user, &user.password_hash);                       // expected &PlaintextPassword
```

Output:

```bash
valid: true
valid: false
```

### Centralizes Validation & Sanitization

If the inner field is private (`struct Email(String)`; in its own module), a `UserName` or `Email` can only be constructed via a validated constructor `(Email::parse(...))`. Downstream functions can trust invariants **without** repeating ad-hoc checks.

```rust
mod domain {
    #[derive(Debug, PartialEq, Eq)]
    pub struct Email(String);

    impl Email {
        pub fn parse(raw: &str) -> Result<Self, &'static str> {
            let normalized = raw.trim().to_ascii_lowercase();
            let Some((local, domain)) = normalized.split_once('@') else {
                return Err("missing '@'");
            };
            if local.is_empty() || !domain.contains('.') {
                return Err("invalid email address");
            }
            Ok(Self(normalized))
        }

        pub fn as_str(&self) -> &str {
            &self.0
        }
    }
}

use domain::Email;

fn send_welcome_email(to: &Email) {
    // Already trimmed, lowercase.
    println!("Sending welcome email to {}", to.as_str());
}

fn main() {
    let email = Email::parse("  Alice@Example.COM  ").unwrap();
    send_welcome_email(&email);

    println!("invalid: {:?}", Email::parse("not-an-email"));
```

Output:

```bash
Sending welcome email to alice@example.com
invalid: Err("invalid email address")
```

### Controls Serialization, Logging, and Debug Leaks

A raw `String` might accidentally be printed in logs, serialized into an API response, or formatted with `{:?}`. A newtype lets you implement a redacted `Debug` or `Display` (e.g., showing ***REDACTED*** for secrets or tokens).

```rust
use std::fmt;

struct ApiSecret(String);

impl fmt::Debug for ApiSecret {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str("ApiSecret([REDACTED])")
    }
}

fn connect_service(endpoint: &str, secret: &ApiSecret) {
    // Safe to log {:?} without leaking the secret value
    println!("Connecting to {} with {:?}", endpoint, secret);
}
```

### Enforces Taint / Trust Boundaries

You can distinguish untrusted/raw input from sanitized/verified data at the type level (e.g., RawHtml vs. SanitizedHtml, or UnverifiedToken vs. VerifiedSessionId).

```rust
mod trust {
    #[derive(Debug)]
    pub struct RawHtml(String);

    #[derive(Debug)]
    pub struct SanitizedHtml(String);

    impl RawHtml {
        pub fn new(input: impl Into<String>) -> Self {
            Self(input.into())
        }

        pub fn sanitize(self) -> SanitizedHtml {
            let escaped = self
                .0
                .replace('&', "&amp;")
                .replace('<', "&lt;")
                .replace('>', "&gt;")
                .replace('"', "&quot;");
            SanitizedHtml(escaped)
        }
    }

    impl SanitizedHtml {
        pub fn as_str(&self) -> &str {
            &self.0
        }
    }
}

use trust::{RawHtml, SanitizedHtml};

fn render_comment(body: &SanitizedHtml) {
    // Compiler guarantees `body` passed through `sanitize()`.
    println!("<div class=\"comment\">{}</div>", body.as_str());
}

fn main() {
    let untrusted = RawHtml::new(r#"<script>alert("xss")</script> & hi"#);
    let safe = untrusted.sanitize();

    render_comment(&safe);

    // Compile error: expected `&SanitizedHtml`, found `&RawHtml`
    // render_comment(&untrusted);
}
```

That's it! Have fun!