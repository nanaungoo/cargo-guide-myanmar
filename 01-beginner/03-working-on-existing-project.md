# Project ရှိပြီးသား တစ်ခုကို အလုပ်လုပ်ခြင်း

> **အဆင့်:** 🟢 Beginner
> **ကဏ္ဍ:** Existing Cargo package တစ်ခုကို build လုပ်ခြင်း

---

## Existing Package တစ်ခုကို ရယူခြင်း

Cargo ကို အသုံးပြုထားတဲ့ **existing package** တစ်ခုကို download ရယူပြီး အလုပ်လုပ်တာ အလွန် လွယ်ကူပါတယ်။

ဥပမာ — GitHub repository မှ regex library ကို clone လုပ်ကြည့်ပါ:

```bash
$ git clone https://github.com/rust-lang/regex.git
$ cd regex
```

---

## Build လုပ်ခြင်း

```bash
$ cargo build
   Compiling regex v1.5.0 (file:///path/to/package/regex)
```

ဒီ command က:
1. **Dependencies အားလုံးကို fetch** လုပ်ပေးပါတယ်
2. Dependencies တွေကို **build** လုပ်ပေးပါတယ်
3. Package ကိုယ်တိုင်ကို **build** လုပ်ပေးပါတယ်

---

## အဓိက အချက်များ

- Existing Cargo project တစ်ခုကို build လုပ်ဖို့ `cargo build` တစ်ခုတည်းနဲ့ လုံလောက်ပါတယ်
- Dependencies တွေကို ကိုယ်တိုင် manage လုပ်စရာ မလိုပါ — Cargo က အားလုံးကို ကိုင်တွယ်ပေးပါတယ်
- မတူတဲ့ project တွေအားလုံးမှာ **တူညီတဲ့ command** ကိုပဲ သုံးပါ

---

## နောက်တစ်ဆင့်

➡️ [Project Layout (ဖိုင်တွဲဖွဲ့စည်းပုံ)](04-project-layout.md) သို့ ဆက်လက်လေ့လာပါ
