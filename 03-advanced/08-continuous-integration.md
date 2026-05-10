# Continuous Integration (CI)

> **အဆင့်:** 🔴 Advanced
> **ကဏ္ဍ:** Automated build နှင့် testing pipelines

---

## CI ဆိုတာ ဘာလဲ?

**Continuous Integration (CI)** ဆိုတာ code changes တိုင်းကို automatically build လုပ်ပြီး test လုပ်ပေးတဲ့ system ပါ။ ဒါက bugs တွေကို စောစီးစွာ ဖမ်းမိစေပါတယ်။

---

## GitHub Actions

GitHub Actions ဖြင့် CI စတင်ဖို့ `.github/workflows/ci.yml` ဖိုင်ကို ဖန်တီးပါ:

```yaml
name: Cargo Build & Test

on:
  push:
  pull_request:

env:
  CARGO_TERM_COLOR: always

jobs:
  build_and_test:
    name: Rust project - latest
    runs-on: ubuntu-latest
    strategy:
      matrix:
        toolchain:
          - stable
          - beta
          - nightly
    steps:
      - uses: actions/checkout@v4
      - run: rustup update ${{ matrix.toolchain }} && rustup default ${{ matrix.toolchain }}
      - run: cargo build --verbose
      - run: cargo test --verbose
```

ဒီ workflow က release channels သုံးခုလုံး (stable, beta, nightly) မှာ test လုပ်ပေးပါတယ်။ Toolchain version တစ်ခုခု fail ဖြစ်ရင် တစ်ခုလုံး fail ဖြစ်ပါမယ်။

---

## GitLab CI

`.gitlab-ci.yml` ဖိုင်ဖြင့် GitLab CI စတင်ပါ:

```yaml
stages:
  - build

rust-latest:
  stage: build
  image: rust:latest
  script:
    - cargo build --verbose
    - cargo test --verbose

rust-nightly:
  stage: build
  image: rustlang/rust:nightly
  script:
    - cargo build --verbose
    - cargo test --verbose
  allow_failure: true
```

Nightly channel မှာ breakage ဖြစ်ရင် overall build ကို fail မဖြစ်စေပါ (`allow_failure: true`)။

---

## CircleCI

`.circleci/config.yml` ဖိုင်ဖြင့် CircleCI စတင်ပါ:

```yaml
version: 2.1
jobs:
  build:
    docker:
      - image: cimg/rust:1.77.2
    steps:
      - checkout
      - run: cargo test
```

---

## Latest Dependencies Verify လုပ်ခြင်း

`Cargo.toml` မှာ dependencies က version range တစ်ခုနှင့် match ဖြစ်ပါတယ်။ Version combination အားလုံးကို test လုပ်တာ မဖြစ်နိုင်ပေမယ့်၊ latest versions ကို verify လုပ်ခြင်းက အနည်းဆုံး `cargo add` သို့မဟုတ် `cargo install` run တဲ့ users အတွက် test လုပ်ပေးပါတယ်။

**ဖြေရှင်းနည်းများ:**

| နည်းလမ်း | အားသာချက် | အားနည်းချက် |
|---------|----------|-----------|
| Cargo.lock မထည့်ခြင်း | Simple | Determinism ဆုံးရှုံး |
| `continue-on-error` ဖြင့် CI job | Flexible | Failures မသိသာ |
| Scheduled CI job | Resource-efficient | Inactive repos မှာ disable ဖြစ်နိုင် |
| Dependabot / RenovateBot | PR-based, isolated | CI resources ပိုသုံး |

### GitHub Actions — Latest Dependencies Job

```yaml
jobs:
  latest_deps:
    name: Latest Dependencies
    runs-on: ubuntu-latest
    continue-on-error: true
    env:
      CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS: allow
    steps:
      - uses: actions/checkout@v4
      - run: rustup update stable && rustup default stable
      - run: cargo update --verbose
      - run: cargo build --verbose
      - run: cargo test --verbose
```

---

## rust-version Verify လုပ်ခြင်း

Package တွေ publish လုပ်တဲ့အခါ `rust-version` field ကို specify လုပ်ထားရင်၊ ၎င်းရဲ့ correctness ကို verify လုပ်တာ အရေးကြီးပါတယ်။

**Third-party tools:**
- [cargo-msrv](https://crates.io/crates/cargo-msrv)
- [cargo-hack](https://crates.io/crates/cargo-hack)

### GitHub Actions — MSRV Check

```yaml
jobs:
  msrv:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: taiki-e/install-action@cargo-hack
      - run: cargo hack check --rust-version --workspace --all-targets --ignore-private
```

---

## နောက်တစ်ဆင့်

➡️ [Cargo Home (Cache နှင့် Storage)](09-cargo-home.md) သို့ ဆက်လက်လေ့လာပါ
