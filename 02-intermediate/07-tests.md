# Tests (စမ်းသပ်ခြင်း)

> **အဆင့်:** 🟡 Intermediate
> **ကဏ္ဍ:** `cargo test` ဖြင့် tests run ခြင်း

---

## cargo test command

Cargo က `cargo test` command ဖြင့် သင့်ရဲ့ tests တွေကို run ပေးပါတယ်။ Cargo က tests တွေကို နေရာ **နှစ်ခု** မှာ ရှာပါတယ်:

1. **`src/` ဖိုင်တိုင်းထဲမှာ** — Unit tests နှင့် documentation tests
2. **`tests/` directory ထဲမှာ** — Integration-style tests

---

## Tests Run ခြင်း

```bash
$ cargo test
   Compiling regex v1.5.0 (https://github.com/rust-lang/regex.git#9f9f693)
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
    Running target/test/hello_world-9c2b65bbb79eabce

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

---

## Specific Test Run ခြင်း

Test အမည်ထဲမှာ keyword တစ်ခု ပါတဲ့ test ကိုပဲ run ချင်ရင် filter ထည့်ပါ:

```bash
$ cargo test foo
```

ဒါက `foo` ပါဝင်တဲ့ test တိုင်းကို run ပေးပါလိမ့်မယ်။

---

## Test Types

| Test Type | နေရာ | ရှင်းလင်းချက် |
|-----------|------|--------------|
| **Unit Tests** | `src/` ထဲမှာ | Function အဆင့် စမ်းသပ်ခြင်း |
| **Documentation Tests** | Doc comments ထဲမှာ | Code samples များ compile ဖြစ်မဖြစ် စစ်ခြင်း |
| **Integration Tests** | `tests/` ထဲမှာ | Public API ကို စမ်းသပ်ခြင်း |

---

## Integration Tests

`tests/` directory ထဲက tests တွေဟာ **integration-style** tests ဖြစ်ပါတယ်။ ဒါကြောင့် ထို files ထဲမှာ သင့်ရဲ့ crates ကို **import** လုပ်ရပါမယ်:

```rust
// tests/some-integration-tests.rs
use my_crate::some_function;

#[test]
fn test_something() {
    assert_eq!(some_function(), expected_value);
}
```

---

## cargo test က ဘာတွေ ထပ်လုပ်ပေးသေးလဲ?

`cargo test` က tests run တာထက် ပိုပြီး လုပ်ပေးပါသေးတယ်:

1. **Examples compile** ဖြစ်မဖြစ် စစ်ပေးခြင်း — `examples/` ထဲက code တွေကို compile လုပ်ပြီး စစ်ပေးပါတယ်
2. **Documentation tests** ကို run ပေးခြင်း — Documentation comments ထဲက code samples တွေ compile ဖြစ်မဖြစ် စစ်ပေးပါတယ်

---

## နောက်တစ်ဆင့်

➡️ [Continuous Integration (CI)](../03-advanced/08-continuous-integration.md) သို့ ဆက်လက်လေ့လာပါ
