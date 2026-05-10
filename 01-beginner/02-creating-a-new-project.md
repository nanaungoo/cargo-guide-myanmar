# Project အသစ် ဖန်တီးခြင်း

> **အဆင့်:** 🟢 Beginner
> **ကဏ္ဍ:** `cargo new` command ဖြင့် project စတင်ခြင်း

---

## cargo new command

Cargo ဖြင့် **package** အသစ်တစ်ခု စတင်ဖို့ `cargo new` ကို သုံးပါ:

```bash
$ cargo new hello_world --bin
```

`--bin` ကို ထည့်ပေးရတဲ့ အကြောင်းရင်းက **binary program** (executable) တစ်ခု ဖန်တီးနေလို့ပါ။ **library** တစ်ခု ဖန်တီးမယ်ဆိုရင် `--lib` ကို သုံးပါ။

ဒီ command က default အားဖြင့် **git repository** အသစ်တစ်ခုကိုပါ initialize လုပ်ပေးပါတယ်။ Git မလိုချင်ရင် `--vcs none` ထည့်ပါ။

---

## ဖန်တီးထားတဲ့ ဖိုင်များကို ကြည့်ခြင်း

```bash
$ cd hello_world
$ tree .
.
├── Cargo.toml
└── src
    └── main.rs

1 directory, 2 files
```

---

## Cargo.toml — Manifest File

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2024"

[dependencies]
```

ဒီဖိုင်ကို **manifest** လို့ ခေါ်ပြီး၊ Cargo ကို package ကို compile လုပ်ဖို့ လိုအပ်တဲ့ metadata အားလုံး ပါဝင်ပါတယ်။ ဒီဖိုင်ကို **TOML** format (ဖတ်ပုံ: /tɑməl/) ဖြင့် ရေးထားပါတယ်။

**အဓိက fields များ:**

| Field | ရှင်းလင်းချက် |
|-------|--------------|
| `name` | Package ရဲ့ အမည် |
| `version` | Semantic version (SemVer) |
| `edition` | Rust edition (2024) |
| `[dependencies]` | မှီခိုထားတဲ့ libraries များ |

---

## src/main.rs — Source Code

```rust
fn main() {
    println!("Hello, world!");
}
```

Cargo က "hello world" program ကို **binary crate** အဖြစ် ဖန်တီးပေးပါတယ်။

---

## Build လုပ်ခြင်း

```bash
$ cargo build
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
```

ပြီးရင် run လုပ်ကြည့်ပါ:

```bash
$ ./target/debug/hello_world
Hello, world!
```

---

## cargo run — Compile နှင့် Run တစ်ပါတည်း

```bash
$ cargo run
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
    Running `target/debug/hello_world`
Hello, world!
```

`cargo run` က compile လုပ်ပြီး run လုပ်တာကို **တစ်ခုတည်း** လုပ်ပေးပါတယ်။ နောက်ဆုံး compile လုပ်ပြီးကတည်းက ပြောင်းလဲမှု မရှိရင် `Compiling` line ကို တွေ့ရမှာ မဟုတ်ပါ။

---

## Debug vs Release Mode

```bash
$ cargo build            # Debug mode (default)
$ cargo build --release  # Release mode (optimized)
```

| Mode | အကျိုးကျေးဇူး | အားနည်းချက် |
|------|---------------|-------------|
| **Debug** | Compile time တိုတယ် (optimization မလုပ်) | Code ပိုနှေးတယ် |
| **Release** | Code ပိုမြန်တယ် (optimized) | Compile time ပိုကြာတယ် |

- Debug mode output: `target/debug/`
- Release mode output: `target/release/`

---

## Cargo.lock

Build ပြီးရင် **Cargo.lock** ဆိုတဲ့ ဖိုင်အသစ် တစ်ခု ပေါ်လာပါလိမ့်မယ်။ ဒါက dependencies အကြောင်း information တွေ ပါဝင်ပါတယ်။ လောလောဆယ် dependencies မရှိသေးလို့ စိတ်ဝင်စားစရာ မကောင်းသေးပါ။

---

## နောက်တစ်ဆင့်

➡️ [Project ရှိပြီးသား တစ်ခုကို အလုပ်လုပ်ခြင်း](03-working-on-existing-project.md) သို့ ဆက်လက်လေ့လာပါ
