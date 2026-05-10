# Cargo ဆိုတာ ဘာလဲ? ဘာကြောင့် လိုအပ်တာလဲ?

> **အဆင့်:** 🟢 Beginner
> **ကဏ္ဍ:** Cargo ၏ အခြေခံ အယူအဆ

---

## Preliminaries (ကြိုတင်သိထားသင့်သည်များ)

Rust မှာ library သို့မဟုတ် executable program တစ်ခုကို **crate** လို့ ခေါ်ပါတယ်။ Crates တွေကို Rust compiler ဖြစ်တဲ့ **rustc** ကို သုံးပြီး compile လုပ်ပါတယ်။

Rust ကို စလေ့လာတဲ့အခါ လူအများစု ပထမဆုံး ကြုံတွေ့ရတဲ့ source code ကတော့ classic "hello world" program ပါပဲ။ ဒါကို rustc ကို တိုက်ရိုက် invoke လုပ်ပြီး compile လုပ်ကြပါတယ်:

```bash
$ rustc hello.rs
$ ./hello
Hello, world!
```

အပေါ်က command မှာ file name ကို explicitly သတ်မှတ်ပေးရတာ တွေ့ရမှာပါ။ ကွဲပြားတဲ့ program တစ်ခုကို rustc နဲ့ တိုက်ရိုက် compile လုပ်မယ်ဆိုရင် ကွဲပြားတဲ့ command line invocation တစ်ခု လိုအပ်ပါတယ်။ Specific compiler flags သတ်မှတ်ဖို့ ဒါမှမဟုတ် external dependencies ထည့်သွင်းဖို့ လိုအပ်ရင် command က ပိုပြီး ရှုပ်ထွေးလာပါတယ်။

ထို့အပြင်၊ ရိုးရှင်းတဲ့ program အများစုဟာ external libraries ပေါ်မှာ dependencies ရှိတတ်ပြီး၊ ထို dependencies ရဲ့ dependencies တွေကိုပါ **transitively** မှီခိုနေတတ်ပါတယ်။ လိုအပ်တဲ့ dependencies အားလုံးရဲ့ version မှန်ကန်တဲ့ဟာတွေကို ရယူခြင်းနှင့် up-to-date ဖြစ်အောင် ထိန်းသိမ်းခြင်းဟာ လက်ဖြင့် လုပ်ဆောင်ရင် ခက်ခဲပြီး error ဖြစ်လွယ်ပါတယ်။

---

## Cargo ဝင်လာပြီ!

crates နှင့် rustc တည်းက အလုပ်လုပ်တာထက်၊ အပေါ်က အခက်အခဲတွေကို ရှောင်ရှားဖို့ **package** abstraction အဆင့်မြင့်တစ်ခုနှင့် **package manager** တစ်ခုကို အသုံးပြုနိုင်ပါတယ်။

**Cargo** ဆိုတာ Rust package manager ပါ။ Rust packages တွေကို ၎င်းတို့ရဲ့ dependencies အမျိုးမျိုးကို declare လုပ်ခွင့်ပြုပြီး၊ **repeatable build** ရရှိမှုကို အာမခံပေးတဲ့ tool တစ်ခု ဖြစ်ပါတယ်။

ဒီရည်ရွယ်ချက်ကို အောင်မြင်ဖို့ Cargo က အရာလေးခုကို လုပ်ဆောင်ပါတယ်:

1. **Metadata files နှစ်ခု** ကို မိတ်ဆက်ပေးခြင်း — package information အမျိုးမျိုး ပါဝင်ပါတယ်
2. **Dependencies တွေကို fetch လုပ်ပြီး build လုပ်ပေးခြင်း**
3. **rustc ကို မှန်ကန်တဲ့ parameters ဖြင့် invoke လုပ်ပေးခြင်း** — သို့မဟုတ် အခြား build tool ကို သုံးပေးခြင်း
4. **Conventions တွေ မိတ်ဆက်ပေးခြင်း** — Rust packages တွေနှင့် ပိုပြီး အဆင်ပြေစွာ အလုပ်လုပ်နိုင်ဖို့

အတိုချုပ်ပြောရရင်၊ Cargo က program သို့မဟုတ် library တစ်ခုကို build လုပ်ဖို့ လိုအပ်တဲ့ commands တွေကို **normalize** လုပ်ပေးပါတယ်။ rustc ကို တိုက်ရိုက် invoke လုပ်တာထက် `cargo build` လို generic command တစ်ခု သုံးပြီး၊ မှန်ကန်တဲ့ rustc invocation ကို construct လုပ်တာကို Cargo ကို စွန့်လွှတ်လိုက်ပါ။ ထို့အပြင် Cargo က dependencies တွေကို **registry** မှ အလိုအလျောက် fetch လုပ်ပြီး build မှာ ထည့်ပေးပါတယ်။

> 💡 Cargo-based project တစ်ခုကို build လုပ်ပုံကို သိရင်၊ **အားလုံးကို** build လုပ်တတ်တယ်လို့ ပြောလို့ရပါတယ်။

---

## Cargo ရဲ့ အဓိက တာဝန်များ

| တာဝန် | ရှင်းလင်းချက် |
|--------|--------------|
| **Dependency Management** | External libraries များကို အလိုအလျောက် download, compile လုပ်ပေးခြင်း |
| **Build System** | `rustc` ကို မှန်ကန်စွာ invoke လုပ်ပြီး project ကို build လုပ်ပေးခြင်း |
| **Project Structure** | Standard directory layout ဖြင့် project ကို စီစဉ်ပေးခြင်း |
| **Testing** | `cargo test` ဖြင့် tests များကို run ပေးခြင်း |
| **Publishing** | crates.io သို့ package များ publish လုပ်ပေးခြင်း |

---

## နောက်တစ်ဆင့်

➡️ [Project အသစ် ဖန်တီးခြင်း](02-creating-a-new-project.md) သို့ ဆက်လက်လေ့လာပါ
