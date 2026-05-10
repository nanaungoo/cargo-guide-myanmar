# Cargo Home (Cache နှင့် Storage)

> **အဆင့်:** 🔴 Advanced
> **ကဏ္ဍ:** Cargo ၏ download cache နှင့် storage system

---

## Cargo Home ဆိုတာ ဘာလဲ?

**Cargo home** က download cache နှင့် source cache အဖြစ် အလုပ်လုပ်ပါတယ်။ Crate တစ်ခု build လုပ်တဲ့အခါ Cargo က downloaded build dependencies တွေကို Cargo home ထဲမှာ သိမ်းထားပါတယ်။

Cargo home ရဲ့ နေရာကို `CARGO_HOME` environment variable ဖြင့် ပြောင်းလဲနိုင်ပါတယ်။ Default ကတော့:

```
$HOME/.cargo/
```

> ⚠️ Cargo home ရဲ့ internal structure ကို **stabilize** မလုပ်ထားပါ — အချိန်မရွေး ပြောင်းလဲနိုင်ပါတယ်။

---

## Cargo Home Components

### Files

| ဖိုင် | ရှင်းလင်းချက် |
|------|--------------|
| `config.toml` | Cargo ရဲ့ global configuration file |
| `credentials.toml` | Registry login credentials (`cargo login` မှ) |
| `.crates.toml` | `cargo install` ဖြင့် install လုပ်ထားတဲ့ crates ရဲ့ information |
| `.crates2.json` | `.crates.toml` လိုပဲ (version 2 format) |

> ⚠️ `.crates.toml` နှင့် `.crates2.json` ကို **hand ဖြင့် edit မလုပ်ပါနှင့်!**

### Directories

| Directory | ရှင်းလင်းချက် |
|-----------|--------------|
| `bin/` | `cargo install` ဖြင့် install လုပ်ထားတဲ့ executables |
| `git/db/` | Git sources (bare repos) |
| `git/checkouts/` | Git sources (checked out commits) |
| `registry/index/` | Registry metadata (versions, dependencies) |
| `registry/cache/` | Downloaded `.crate` archives (gzip) |
| `registry/src/` | Extracted source files (`.rs`) |

---

## bin/ Directory

`cargo install` သို့မဟုတ် `rustup` ဖြင့် install လုပ်ထားတဲ့ executables တွေ ပါဝင်ပါတယ်။ ဒီ binaries တွေကို accessible ဖြစ်စေဖို့:

```bash
export PATH="$HOME/.cargo/bin:$PATH"
```

---

## git/ Directory

| Directory | ရှင်းလင်းချက် |
|-----------|--------------|
| `git/db/` | Git repository ကို **bare repo** အဖြစ် clone လုပ်ထားခြင်း |
| `git/checkouts/` | Specific commit ကို bare repo မှ checkout လုပ်ထားခြင်း |

Repository တစ်ခုရဲ့ ကွဲပြားတဲ့ commits အများကြီးကို checkout လုပ်ထားနိုင်ပါတယ်။

---

## registry/ Directory

| Directory | ရှင်းလင်းချက် |
|-----------|--------------|
| `registry/index/` | Crates အားလုံးရဲ့ metadata (versions, dependencies) ပါဝင်တဲ့ bare git repository |
| `registry/cache/` | Downloaded dependencies (`.crate` gzip archives) |
| `registry/src/` | Extracted `.rs` files |

---

## CI မှာ Cargo Home Cache လုပ်ခြင်း

CI မှာ dependencies တွေ ပြန်ပြန် download မလုပ်ရအောင် `$CARGO_HOME` directory ကို cache လုပ်နိုင်ပါတယ်။ ဒါပေမယ့် directory တစ်ခုလုံးကို cache လုပ်တာ **inefficient** ဖြစ်တတ်ပါတယ် — sources ကို နှစ်ကြိမ် cache လုပ်မိတတ်လို့ပါ။

**Cache လုပ်သင့်တဲ့ ဖိုင်များ:**

```
.crates.toml
.crates2.json
bin/
registry/index/
registry/cache/
git/db/
```

---

## Dependencies Vendor လုပ်ခြင်း

Dependencies အားလုံးကို local directory ထဲမှာ vendor လုပ်ချင်ရင်:

```bash
$ cargo vendor
```

ဒါက dependencies တွေကို project directory ထဲမှာ ကူးယူပေးပါတယ်။

---

## Cache ရှင်းလင်းခြင်း

Cache ရဲ့ အစိတ်အပိုင်းတိုင်းကို ဖျက်လို့ရပါတယ် — Cargo က လိုအပ်တဲ့အခါ sources တွေကို ပြန်ရယူပေးပါလိမ့်မယ်။ ဒါမှမဟုတ် `cargo-cache` crate ကို သုံးပြီး cache ရဲ့ အစိတ်အပိုင်းတွေကို ရွေးချယ်ဖျက်နိုင်ပါတယ်။

---

## နောက်တစ်ဆင့်

➡️ [Build Performance တိုးတက်အောင် လုပ်ခြင်း](10-build-performance.md) သို့ ဆက်လက်လေ့လာပါ
