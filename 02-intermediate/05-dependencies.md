# Dependencies (မှီခိုမှုများ) ထည့်သွင်းခြင်း

> **အဆင့်:** 🟡 Intermediate
> **ကဏ္ဍ:** External libraries များကို manage လုပ်ခြင်း

---

## crates.io — Rust Community Package Registry

[crates.io](https://crates.io/) က Rust community ရဲ့ **central package registry** ဖြစ်ပြီး၊ packages တွေကို ရှာဖွေခြင်းနှင့် download လုပ်ခြင်းအတွက် အဓိက နေရာဖြစ်ပါတယ်။ Cargo က default အားဖြင့် crates.io ကို အသုံးပြုပြီး packages တွေကို ရှာဖွေပေးပါတယ်။

---

## Dependency ထည့်သွင်းခြင်း

crates.io မှာ host လုပ်ထားတဲ့ library တစ်ခုကို မှီခိုချင်ရင်၊ ၎င်းကို သင့်ရဲ့ `Cargo.toml` ထဲမှာ ထည့်ပါ။

`Cargo.toml` မှာ `[dependencies]` section မရှိသေးရင် ထည့်ပြီး၊ သုံးချင်တဲ့ **crate name** နှင့် **version** ကို စာရင်းပြုပါ:

```toml
[dependencies]
time = "0.1.12"
```

Version string က **SemVer** version requirement ဖြစ်ပါတယ်။

---

## Dependencies အများကြီး ထည့်ခြင်း

time နှင့် regex နှစ်ခုလုံးကို ထည့်ချင်ရင် `[dependencies]` ကို တစ်ကြိမ်တည်း ထားပြီး အောက်မှာ စာရင်းပြုပါ:

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2024"

[dependencies]
time = "0.1.12"
regex = "0.1.41"
```

---

## Dependencies Fetch လုပ်ပြီး Build လုပ်ခြင်း

`cargo build` ကို ပြန် run လိုက်ရင် Cargo က dependencies အသစ်တွေနှင့် ၎င်းတို့ရဲ့ dependencies အားလုံးကို fetch လုပ်ပြီး compile လုပ်ပေးပါတယ်:

```bash
$ cargo build
    Updating crates.io index
   Downloading memchr v0.1.5
   Downloading libc v0.1.10
   Downloading regex-syntax v0.2.1
   Downloading aho-corasick v0.3.0
   Downloading regex v0.1.41
   Compiling memchr v0.1.5
   Compiling libc v0.1.10
   Compiling regex-syntax v0.2.1
   Compiling aho-corasick v0.3.0
   Compiling regex v0.1.41
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
```

---

## Source Code မှာ အသုံးပြုခြင်း

Dependencies ထည့်ပြီးရင် `main.rs` မှာ အသုံးပြုနိုင်ပါပြီ:

```rust
use regex::Regex;

fn main() {
    let re = Regex::new(r"^\d{4}-\d{2}-\d{2}$").unwrap();
    println!("Did our date match? {}", re.is_match("2014-01-01"));
}
```

Run လုပ်ကြည့်ပါ:

```bash
$ cargo run
    Running `target/hello_world`
Did our date match? true
```

---

## Cargo.lock နှင့် Version Pinning

`Cargo.lock` မှာ dependencies အားလုံးရဲ့ **exact revision** ကို ထိန်းသိမ်းထားပါတယ်။ ဒါကြောင့် regex က update ဖြစ်သွားရင်တောင်၊ `cargo update` မ run မချင်း တူညီတဲ့ revision နှင့်ပဲ build ဖြစ်ပါလိမ့်မယ်။

Dependencies ကို update လုပ်ချင်ရင်:

```bash
$ cargo update              # dependencies အားလုံးကို update
$ cargo update regex        # regex တစ်ခုတည်းကိုပဲ update
```

---

## နောက်တစ်ဆင့်

➡️ [Cargo.toml vs Cargo.lock](06-cargo-toml-vs-cargo-lock.md) သို့ ဆက်လက်လေ့လာပါ
