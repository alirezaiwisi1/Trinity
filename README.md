<h1 align="center">Trinity</h1>

<p align="center">
  <strong>Tathlith · تثلیث</strong><br>
  <em>Three passes. Each one smaller than the last. Then he stops and hands it back.</em>
</p>

<p align="center">
  <sub><a href="#فارسی">فارسی</a></sub>
</p>

---

You know the senior dev who never ships on the first pass. He reads, fixes the
two things that are really broken, runs the tests, reads his own diff. Then he
does it again on what he just changed. Then once more. Then he says
"test it on a real phone" and goes quiet.

Trinity puts that loop inside your AI agent.

## What it is

Trinity (also known as **Tathlith**, Persian **تثلیث**) is one skill prompt:
[`skills/trinity/SKILL.md`](skills/trinity/SKILL.md). It runs **three
audit → fix cycles** over a codebase, each seen through a **three-layer lens**,
then a final review, an optional test build, a report, and a hard stop for human
approval.

It is built on [Ponytail](https://github.com/DietrichGebert/ponytail):
Ponytail decides *how small* each fix is; Trinity decides *what* to fix, *in
which order*, and *when to stop*.

## Why

Agents that "optimize" tend to do one of two things: rewrite too much, or keep
going forever. Trinity is the opposite:

- **Behavior is frozen.** It makes code safer, steadier and leaner without
  changing what it does.
- **It narrows on purpose.** Cycle 2 checks cycle 1's work before it reaches for
  anything new. Cycle 3 checks cycle 2's.
- **It only builds what it can prove.** Must-fix and should-fix items with a
  concrete failing case. Anything big becomes a proposal, not a diff.
- **It never says "tests pass" unless they ran and passed.**
- **It stops.** Three cycles, one final stage, then a human tests it for real.

## The three cycles

```
                ┌───────────────────────────────────────────────┐
  Cycle 1  ───▶ │ Audit (full)  →  Fix  →  Test  →  Self-review │ ──▶ commit
                └───────────────────────────────────────────────┘
                     │ what changed + its callers + 1 new area
                     ▼
                ┌───────────────────────────────────────────────┐
  Cycle 2  ───▶ │ Audit (narrow) → Fix  →  Test  →  Self-review │ ──▶ commit
                └───────────────────────────────────────────────┘
                     │ what changed + its callers + 1 new area
                     ▼
                ┌───────────────────────────────────────────────┐
  Cycle 3  ───▶ │ Audit (narrow) → Fix  →  Test  →  Self-review │ ──▶ commit
                └───────────────────────────────────────────────┘
                     ▼
  Final    ───▶  Whole-branch review → full tests/CI green
                 → (optional) private test build → report
                     ▼
                  ■ STOP: human tests on the real target and approves
```

## The three-layer lens

Every app is one thing seen at three depths:

| Layer | Name | What lives here |
|---|---|---|
| **ظاهر** · Zaher | Appearance | UI, rendering, animation, accessibility, perceived speed |
| **درب** · Dar | Door | State, data flow, navigation, caching, APIs, bridges (FFI, JNI, IPC) |
| **معنا** · Maana | Meaning | Domain rules, algorithms, data, persistence, native/core engines |

Every finding says where the cost is **caused** vs where it is **felt** (a janky
list is felt in ظاهر, often caused in درب), and whether its evidence is
**measured**, **read** in code, or **predicted**.

And every audit checks the three seams, each *aligned / strained / broken*:

1. **ظاهر ↔ درب**: the UI rebuilds only on real change and shows every real state.
2. **درب ↔ معنا**: the door is the only way to the core; small payloads; nothing
   blocking on the UI thread.
3. **ظاهر ↔ معنا**: what is shown equals what is true. No "connected" badge
   without a connection.

A broken seam outranks any finding with a similar score.

## Install

Trinity uses Ponytail's rules for every fix, so install Ponytail first:
[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail#install).

**Claude Code** (personal skills folder):

```bash
git clone https://github.com/alirezaiwisi1/Trinity.git
mkdir -p ~/.claude/skills/trinity
cp Trinity/skills/trinity/SKILL.md ~/.claude/skills/trinity/
```

Or per project: copy it to `.claude/skills/trinity/SKILL.md` in your repo.

**Any other agent with skills** (Codex, OpenCode, Gemini, …): put
`skills/trinity/SKILL.md` in that agent's skills folder, or ask your agent:
*"install skills/trinity/SKILL.md from alirezaiwisi1/Trinity as a skill"*.

**Agents that only read a rules file:** paste the contents of
`skills/trinity/SKILL.md` into your `AGENTS.md` / rules file.

## How to use

Say any of: `trinity`, `/trinity`, `tathlith`, `تثلیث`.

```
/trinity harden the checkout flow. Don't touch the payment provider calls.
```
```
tathlith on core/network. Protocols and the retry policy are off-limits.
```
```
تثلیث روی بخش اتصال اپ؛ پروتکل‌ها رو تغییر نده.
```

What you get back:

- `trinity/cycle-1-audit.md`, `cycle-2-audit.md`, `cycle-3-audit.md`: ranked
  findings with file:line, layer, seam and evidence tags
- one commit per cycle on a working branch, tests green
- a final report: fixes and their tests, what was actually run, what was only
  proposed, remaining risks
- a stop. Nothing else changes until you say so.

## Rules it never breaks

| | |
|---|---|
| Exactly 3 cycles + final stage | then stop for human approval |
| Behavior frozen | no protocol, API, format or flow changes |
| Smallest complete fix | Ponytail full; one test per non-trivial logic change |
| Big items | > ~80 lines or a new state machine → *proposed*, not built |
| Honesty | never claims a test passed that did not run |
| Safety | no security/privacy regressions; never prints secrets |
| No surprises | no release, tag or public build unless asked |

## Origin

Trinity was built while hardening **AROPL-VPN**, an Android VPN app with a
Flutter UI, a Kotlin service and a Go core. The project-specific version that ran
those cycles is kept, lightly redacted, in
[`original/tathlith-SKILL.md`](original/tathlith-SKILL.md). The skill in
`skills/trinity/` is the general version for any codebase.

---

<div dir="rtl" align="right">

<h2 id="فارسی">معرفی و ارائه (فارسی)</h2>

**تثلیث** (Tathlith، با نام دیگرِ **Trinity**) یک مهارت (skill) برای عامل‌های
هوش مصنوعیِ برنامه‌نویسی است که کد یک پروژه را در **سه چرخهٔ ممیزی → اصلاح**
امن‌تر، پایدارتر و سبک‌تر می‌کند، **بدون اینکه رفتار برنامه عوض شود**.

### چرا تثلیث؟

عامل‌هایی که «بهینه‌سازی» می‌کنند معمولاً یا بیش از حد بازنویسی می‌کنند، یا هیچ‌وقت
متوقف نمی‌شوند. تثلیث برعکس است:

- **رفتار برنامه ثابت می‌ماند**؛ فقط هزینه کم می‌شود، معنا نه.
- **هر چرخه محدودتر از قبلی است**: چرخهٔ دوم اول کارِ چرخهٔ اول را بررسی می‌کند.
- **فقط چیزی ساخته می‌شود که اثبات‌پذیر است**: موارد «باید اصلاح شود» و
  «بهتر است اصلاح شود» با یک حالت خطای مشخص. کارهای بزرگ فقط «پیشنهاد» می‌شوند.
- **هرگز نمی‌گوید تست قبول شد، مگر واقعاً اجرا و قبول شده باشد.**
- **می‌ایستد**: سه چرخه، یک مرحلهٔ نهایی، بعد انسان روی دستگاه واقعی آزمایش می‌کند.

### سه لایه: ظاهر، درب، معنا

هر اپلیکیشن یک چیز است که در سه عمق دیده می‌شود:

| لایه | چیست | چه کدی |
|---|---|---|
| **ظاهر** | آنچه کاربر می‌بیند و حس می‌کند | رابط کاربری، رندر، انیمیشن، دسترس‌پذیری |
| **درب** | راهِ رسیدن از ظاهر به معنا | معماری، state، جریان داده، کش، API و پل‌ها |
| **معنا** | آنچه اپ واقعاً هست | قواعد اصلی، الگوریتم‌ها، داده، هستهٔ بومی |

هر یافته می‌گوید مشکل در کدام لایه **ایجاد** شده و در کدام لایه **حس** می‌شود، و
شاهدش **اندازه‌گیری‌شده**، **خوانده‌شده در کد** یا **پیش‌بینی‌شده** است.
سه درزِ بین لایه‌ها هم در هر چرخه بررسی می‌شوند (هم‌راستا / تحت فشار / شکسته):
ظاهر فقط چیزی را نشان دهد که درست است، و درب تنها راه رسیدن به هسته باشد.

### روند کار

۱. **چرخهٔ اول:** ممیزی کامل ← اصلاح ← تست ← بازبینی diff خود ← کامیت
۲. **چرخهٔ دوم:** ممیزیِ فقط تغییرات چرخهٔ اول، فراخواننده‌هایش و یک بخش تازه ← همان مراحل
۳. **چرخهٔ سوم:** همین، برای تغییرات چرخهٔ دوم
۴. **مرحلهٔ نهایی:** بازبینی کل شاخه، تست‌ها و CI سبز، در صورت نیاز بیلد آزمایشی خصوصی، گزارش
۵. **توقف** تا تأیید انسان

### نصب

ابتدا [Ponytail](https://github.com/DietrichGebert/ponytail) را نصب کنید، سپس
فایل `skills/trinity/SKILL.md` را در پوشهٔ مهارت‌های عامل خود کپی کنید
(برای Claude Code: <code dir="ltr">~/.claude/skills/trinity/SKILL.md</code>).

### استفاده

کافی است بنویسید: `تثلیث` یا `tathlith` یا `/trinity`، به همراه بخشی از کد و
چیزهایی که نباید تغییر کنند. مثلاً:

<p dir="rtl"><code>تثلیث روی بخش اتصال اپ؛ پروتکل‌ها رو تغییر نده.</code></p>

### خاستگاه

تثلیث هنگام مقاوم‌سازی **AROPL-VPN** ساخته شد. نسخهٔ اصلی و خامِ آن (با حذف
اطلاعات حساس) در پوشهٔ `original/` نگه داشته شده است.

</div>

---

## Credits

- [Ponytail](https://github.com/DietrichGebert/ponytail) by DietrichGebert (MIT):
  the smallest-change rules, and the audit and review formats Trinity runs
  inside each cycle. This README follows its layout.
- Trinity / Tathlith: [alirezaiwisi1](https://github.com/alirezaiwisi1).

## License

[MIT](LICENSE). Same as Ponytail.
