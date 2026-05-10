# Build Performance တိုးတက်အောင် လုပ်ခြင်း

> **အဆင့်:** 🔴 Advanced
> **ကဏ္ဍ:** Build speed optimization techniques

---

## အကျဉ်းချုပ်

Cargo configuration options နှင့် source code organization patterns တွေက build performance ကို တိုးတက်စေပါတယ်။ Runtime performance optimization လိုပဲ၊ ဒီပြောင်းလဲမှုတွေကို သင့်ရဲ့ workflows နှင့် **တိုင်းတာ** သင့်ပါတယ်။

**စဉ်းစားသင့်တဲ့ workflows:**

- **Compiler feedback** — code ပြောင်းပြီးနောက် `cargo check`
- **Test feedback** — code ပြောင်းပြီးနောက် `cargo test`
- **CI builds**

---

## 1. Debug Information လျှော့ခြင်း

**အကြံပြုချက်:** `Cargo.toml` သို့မဟုတ် `.cargo/config.toml` ထဲမှာ ထည့်ပါ:

```toml
[profile.dev]
debug = "line-tables-only"

[profile.dev.package."*"]
debug = false

[profile.debugging]
inherits = "dev"
debug = true
```

ဒါက:
- Workspace members အတွက် **panic backtraces** အတွက် လိုအပ်တဲ့ debug information ကိုသာ ထားပေးပါတယ်
- Dependencies အတွက် debug information **မထုတ်ပေးပါ**
- Debugger လိုအပ်တဲ့အခါ `--profile debugging` ဖြင့် opt-in လုပ်နိုင်ပါတယ်

| ✅ အကျိုးကျေးဇူး | ❌ အားနည်းချက် |
|-----------------|---------------|
| Code generation ပိုမြန် | Debugger experience အတွက် full rebuild လို |
| Link time ပိုမြန် | |
| Disk usage ပိုနည်း | |

---

## 2. Alternative Codegen Backend (Cranelift)

**အကြံပြုချက်:**

```bash
# Nightly toolchain ဖြင့် install
$ rustup component add rustc-codegen-cranelift-preview --toolchain nightly
```

`Cargo.toml` သို့မဟုတ် `.cargo/config.toml` ထဲမှာ:

```toml
[profile.dev]
codegen-backend = "cranelift"
```

ဒါက default LLVM backend အစား **Cranelift codegen backend** ကို သုံးပြီး machine code ထုတ်ပေးပါတယ်။ Cranelift က LLVM ထက် **code generation ပိုမြန်** ပါတယ်။

| ✅ အကျိုးကျေးဇူး | ❌ အားနည်းချက် |
|-----------------|---------------|
| Code generation ပိုမြန် | Nightly Rust လို |
| | Runtime performance ပိုနှေး |
| | အချို့ targets တွေမှာပဲ ရ |

---

## 3. Experimental Parallel Frontend

**အကြံပြုချက်:** `.cargo/config.toml` ထဲမှာ:

```toml
[build]
rustflags = "-Zthreads=8"
```

ဒါက Rust compiler ရဲ့ **parallel frontend** ကို enable လုပ်ပြီး threads အရေအတွက်ကို သတ်မှတ်ပေးပါတယ်။ System cores အရေအတွက်ပေါ် မူတည်ပြီး ရွေးချယ်ပါ — 8 threads ထက် ပိုမသုံးပါနှင့်။

| ✅ အကျိုးကျေးဇူး | ❌ အားနည်းချက် |
|-----------------|---------------|
| Build time ပိုမြန် | Nightly Rust လို |
| | Unstable feature |

---

## 4. Alternative Linker (LLD, mold, wild)

**စဉ်းစားရန်:** Alternative linker တစ်ခု install လုပ်ပြီး configure လုပ်ခြင်း

`.cargo/config.toml` ထဲမှာ (Linux အတွက် mold):

```toml
[target.'cfg(target_os = "linux")']
# mold, GCC 12+ ရှိရင်
rustflags = ["-C", "link-arg=-fuse-ld=mold"]

# mold, မဟုတ်ရင်
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=/path/to/mold"]
```

Dependencies တွေကို parallel build လုပ်နိုင်ပေမယ့် **linking** ကတော့ build ရဲ့ နောက်ဆုံးအဆင့်မှာ တစ်ခုတည်း လုပ်ပါတယ်။ ဒါက incremental rebuilds တွေမှာ build time ကို dominate လုပ်တတ်ပါတယ်။

| ✅ အကျိုးကျေးဇူး | ❌ အားနည်းချက် |
|-----------------|---------------|
| Link time ပိုမြန် | C/C++ dependencies တွေမှာ support မရနိုင် |

---

## 5. Workspace Feature Unification

`.cargo/config.toml` ထဲမှာ:

```toml
[resolver]
feature-unification = "workspace"
```

Workspace members တွေကို build/test လုပ်တဲ့အခါ ကွဲပြားတဲ့ features တွေကြောင့် rebuild ဖြစ်တာကို လျှော့ချပေးပါတယ်။

| ✅ အကျိုးကျေးဇူး | ❌ အားနည်းချက် |
|-----------------|---------------|
| Workspace ထဲမှာ rebuild ပိုနည်း | Nightly Rust လို |
| | Feature bugs ကို mask လုပ်နိုင် |

---

## 6. Unused Dependencies ဖျက်ခြင်း

Code ပြောင်းတဲ့အခါ dependency တစ်ခု မသုံးတော့တာကို လွတ်သွားတတ်ပါတယ်။

**Third-party tools:**
- [cargo-machete](https://crates.io/crates/cargo-machete)
- [cargo-udeps](https://crates.io/crates/cargo-udeps)
- [cargo-shear](https://crates.io/crates/cargo-shear)

| ✅ အကျိုးကျေးဇူး | ❌ အားနည်းချက် |
|-----------------|---------------|
| Full build နှင့် link time ပိုမြန် | Dependencies ကို မှားပြီး unused ဟု မှတ်နိုင် |

---

## 7. Unused Features ဖျက်ခြင်း

Dependencies ရဲ့ features တွေထဲမှာ မသုံးတော့တဲ့ဟာတွေကို ဖျက်ခြင်းဖြင့် transitive dependencies အရေအတွက်ကို လျှော့ချနိုင်ပါတယ်။

**Third-party tools:**
- [cargo-features-manager](https://crates.io/crates/cargo-features-manager)
- [cargo-unused-features](https://crates.io/crates/cargo-unused-features)

> ⚠️ Features ဖျက်တဲ့အခါ **behavior သို့မဟုတ် performance** ပြောင်းလဲမှု ရှိနိုင်တာကို သတိပြုပါ။

---

## Performance Summary

| Technique | Build Speed | Runtime Speed | Stability |
|-----------|------------|---------------|-----------|
| Debug info reduction | ✅ ပိုမြန် | — | ✅ Stable |
| Cranelift backend | ✅ ပိုမြန် | ❌ ပိုနှေး | ⚠️ Nightly |
| Parallel frontend | ✅ ပိုမြန် | — | ⚠️ Nightly |
| Alternative linker | ✅ Link ပိုမြန် | — | ✅ Stable |
| Feature unification | ✅ Fewer rebuilds | — | ⚠️ Nightly |
| Remove unused deps | ✅ ပိုမြန် | — | ✅ Stable |
| Remove unused features | ✅ ပိုမြန် | — | ✅ Stable |

---

## 🎉 ဂုဏ်ယူပါတယ်!

ဒီအဆင့်အထိ ရောက်တဲ့အတွက် Rust Cargo ရဲ့ **အခြေခံမှ အဆင့်မြင့်အထိ** သင်ခန်းစာ အားလုံးကို လေ့လာပြီးပါပြီ။

**ဆက်လက်လေ့လာလိုပါက:**
- [The Cargo Book — Reference](https://doc.rust-lang.org/cargo/reference/)
- [crates.io](https://crates.io/) — Package registry
- [Rust Book](https://doc.rust-lang.org/book/) — Rust language guide
