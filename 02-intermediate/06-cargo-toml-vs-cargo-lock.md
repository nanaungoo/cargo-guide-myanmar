# Cargo.toml vs Cargo.lock

> **အဆင့်:** 🟡 Intermediate
> **ကဏ္ဍ:** Metadata files နှစ်ခု၏ ကွဲပြားမှု

---

## အကျဉ်းချုပ်

| ဖိုင် | ရည်ရွယ်ချက် | ရေးသားသူ |
|------|------------|----------|
| **Cargo.toml** | Dependencies ကို **broad sense** မှာ describe လုပ်ခြင်း | သင်ကိုယ်တိုင် |
| **Cargo.lock** | Dependencies ရဲ့ **exact information** | Cargo က ထိန်းသိမ်းပေးခြင်း |

> ⚠️ **အရေးကြီး:** Cargo.lock ကို **manually edit မလုပ်ပါနှင့်** — Cargo က ကိုယ်တိုင် manage လုပ်ပါတယ်။

---

## Cargo.toml — Manifest File

`Cargo.toml` က package ရဲ့ metadata အမျိုးမျိုးကို သတ်မှတ်နိုင်တဲ့ **manifest** ဖိုင်ပါ။ ဥပမာ — dependency တစ်ခုကို:

```toml
[package]
name = "hello_world"
version = "0.1.0"

[dependencies]
regex = { git = "https://github.com/rust-lang/regex.git" }
```

ဒီမှာ regex library ကို GitHub repository တစ်ခုမှာ မှီခိုထားပါတယ်။ အခြား information မသတ်မှတ်ထားတဲ့အတွက် Cargo က **default branch ရဲ့ latest commit** ကို အသုံးပြုမယ်လို့ ယူဆပါတယ်။

---

## Reproducible Builds ပြဿနာ

ဒီ package ကို ဒီနေ့ build လုပ်ပြီး သူငယ်ချင်းဆီ ပို့လိုက်ရင်၊ သူက နက်ဖြန် build လုပ်တဲ့အခါ ပြဿနာ ဖြစ်နိုင်ပါတယ်။ ကြားထဲမှာ regex ကို commit အသစ်တွေ ထပ်ထည့်ထားရင် သူ့ build မှာ commits အသစ်တွေ ပါလာပြီး သင့်ဟာမှာ ပါမှာ မဟုတ်ပါ။ ဒါဆိုရင် **ကွဲပြားတဲ့ builds** တွေ ရပါလိမ့်မယ် — ဒါက မကောင်းပါဘူး။

**ဖြေရှင်းချက် ၁:** Cargo.toml မှာ specific `rev` ကို သတ်မှတ်ခြင်း:

```toml
[dependencies]
regex = { git = "https://github.com/rust-lang/regex.git", rev = "9f9f693" }
```

ဒါပေမယ့် ဒီနည်းက **manual** ဖြစ်ပြီး update လုပ်တိုင်း SHA-1 ကို ကိုယ်တိုင် ပြင်ရပါတယ် — ပင်ပန်းပြီး error ဖြစ်လွယ်ပါတယ်။

---

## Cargo.lock ဖြေရှင်းချက်

**Cargo.lock** ရှိနေလို့ exact revisions ကို manual ထိန်းသိမ်းစရာ မလိုပါ — Cargo က ကိုယ်စား လုပ်ပေးပါတယ်။

ပထမဆုံး build လုပ်တဲ့အခါ Cargo က latest commit ကိုယူပြီး `Cargo.lock` ထဲမှာ ရေးထားပေးပါတယ်:

```toml
[[package]]
name = "hello_world"
version = "0.1.0"
dependencies = [
 "regex 1.5.0 (git+https://github.com/rust-lang/regex.git#9f9f693...)",
]

[[package]]
name = "regex"
version = "1.5.0"
source = "git+https://github.com/rust-lang/regex.git#9f9f693..."
```

အခု ဒီ package ကို တစ်စုံတစ်ယောက်ဆီ ပို့လိုက်ရင်၊ တူညီတဲ့ SHA ကိုပဲ သုံးပါလိမ့်မယ် — Cargo.toml မှာ သတ်မှတ်မထားရင်တောင်ပါ။

---

## Version Update လုပ်ခြင်း

Library version အသစ်ကို ပြောင်းချင်တဲ့အခါ:

```bash
$ cargo update              # dependencies အားလုံး update
$ cargo update regex        # regex တစ်ခုတည်း update
```

ဒါက version information အသစ်ဖြင့် `Cargo.lock` အသစ်ကို ရေးပေးပါလိမ့်မယ်။

---

## Version Control မှာ Cargo.lock

> 💡 သံသယဖြစ်စရာ ရှိရင် Cargo.lock ကို version control system (ဥပမာ Git) ထဲမှာ check in လုပ်ပါ။

---

## နောက်တစ်ဆင့်

➡️ [Tests (စမ်းသပ်ခြင်း)](07-tests.md) သို့ ဆက်လက်လေ့လာပါ
