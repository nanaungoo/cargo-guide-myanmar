# Project Layout (ဖိုင်တွဲဖွဲ့စည်းပုံ)

> **အဆင့်:** 🟢 Beginner
> **ကဏ္ဍ:** Cargo package ရဲ့ standard directory structure

---

## Standard Directory Layout

Cargo က file ထားရှိပုံအတွက် **conventions** တွေကို အသုံးပြုပါတယ်။ ဒါကြောင့် Cargo package အသစ်တစ်ခုကို ကြည့်ရုံနဲ့ structure ကို ချက်ချင်း နားလည်နိုင်ပါတယ်:

```
.
├── Cargo.lock
├── Cargo.toml
├── src/
│   ├── lib.rs
│   ├── main.rs
│   └── bin/
│       ├── named-executable.rs
│       ├── another-executable.rs
│       └── multi-file-executable/
│           ├── main.rs
│           └── some_module.rs
├── benches/
│   ├── large-input.rs
│   └── multi-file-bench/
│       ├── main.rs
│       └── bench_module.rs
├── examples/
│   ├── simple.rs
│   └── multi-file-example/
│       ├── main.rs
│       └── ex_module.rs
└── tests/
    ├── some-integration-tests.rs
    └── multi-file-test/
        ├── main.rs
        └── test_module.rs
```

---

## ဖိုင်နေရာများ ရှင်းလင်းချက်

### Root Directory (အမြစ်ဖိုင်တွဲ)

| ဖိုင်/ဖိုင်တွဲ | ရှင်းလင်းချက် |
|---------------|--------------|
| `Cargo.toml` | Package manifest — metadata အားလုံး ပါဝင်သည် |
| `Cargo.lock` | Dependencies ရဲ့ exact version information |

### src/ — Source Code

| ဖိုင် | ရှင်းလင်းချက် |
|------|--------------|
| `src/main.rs` | **Default binary** (executable) file |
| `src/lib.rs` | **Default library** file |
| `src/bin/` | အခြား executables များ ထားရှိရန် |

### အခြား Directory များ

| Directory | ရှင်းလင်းချက် |
|-----------|--------------|
| `benches/` | **Benchmarks** များ ထားရှိရန် |
| `examples/` | **Examples** များ ထားရှိရန် |
| `tests/` | **Integration tests** များ ထားရှိရန် |

---

## Multi-file Targets

Binary, example, bench, သို့မဟုတ် integration test တစ်ခုမှာ source files အများကြီး ပါဝင်မယ်ဆိုရင် `main.rs` ဖိုင်နှင့် extra **modules** များကို subdirectory တစ်ခုထဲမှာ ထားပါ။ Executable ရဲ့ အမည်က **directory name** ဖြစ်ပါလိမ့်မယ်။

---

## Naming Conventions

- Binaries, examples, benches နှင့် integration tests တွေကို **kebab-case** ဖြင့် အမည်ပေးပါ
- ထို targets အတွင်းရှိ modules တွေကို **snake_case** ဖြင့် အမည်ပေးပါ (Rust standard)

---

## နောက်တစ်ဆင့်

➡️ [Dependencies (မှီခိုမှုများ) ထည့်သွင်းခြင်း](../02-intermediate/05-dependencies.md) သို့ ဆက်လက်လေ့လာပါ
