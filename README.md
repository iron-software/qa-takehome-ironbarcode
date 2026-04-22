# QA Engineer Take-Home — IronBarcode Test Suite

> This take-home is designed to give us signal on how you approach **SDK testing** — writing test code directly against a .NET library — and how you collaborate with AI tools on unfamiliar ground. It is not a trick, and it is not a trap for whether you know C# today.

---

## The Task

Write a small xUnit test suite against **IronBarcode**, Iron Software's barcode encoding/decoding SDK for .NET. The goal is to produce a focused, well-reasoned set of tests that a QA engineer would be proud to put in CI.

### Scope
- Target API surface: `BarcodeWriter.CreateBarcode(...)` (encode) and `BarcodeReader.Read(...)` (decode).
- Write **5–10 xUnit tests** in C# (.NET 8 or later).
- Your suite must cover **two symbologies**:
  - **QR Code** — common, well-documented, widely understood.
  - **PDF417** — 2D stacked barcode used on driver's licenses, boarding passes, and shipping labels. Has error-correction levels, compaction modes, and row/column constraints. You will need to do some reading (and probably some AI collaboration) to test it meaningfully.
- How you split the 5–10 tests between the two symbologies, and what you decide is worth testing, is part of the exercise. We want to see **your judgement** — not a checklist we handed you.

### Deliverables
1. A **public GitHub repository** under your account containing:
   - The xUnit test project (`.csproj`, tests, anything you needed to make them run).
   - A `README.md` (template below).
2. **Share the repo link** with us at least 24 hours before the follow-up interview.

---

## README Template

Please include these sections in your repo's `README.md`:

```markdown
## How I approached this
A few short paragraphs on how you scoped the test suite, which
symbology (QR, Code128, etc.) you picked and why, and which risks
you prioritized.

## How to run
`dotnet test` — and any other commands a reviewer needs.

## Test inventory
A one-line description per test explaining what it proves.

## Edge cases I chose (and rejected)
Which edges did you decide are worth testing? Which did you
consider and drop, and why?

## AI usage log
- Which AI tools did you use (ChatGPT, Claude, Copilot, etc.)?
- Roughly how many sessions / prompts?
- One or two concrete examples where AI was helpful.
- One or two concrete examples where you **rejected** AI output
  and why.

## Time spent
Rough total hours, broken into: learning IronBarcode, writing
tests, debugging, writing the README.
```

---

## Ground Rules

- **Use AI freely.** ChatGPT, Claude, Copilot, Cursor — whatever you normally use. We use AI every day and expect you to.
- **But understand what you ship.** In the second-round interview, a different engineer will walk through your code with you and ask you to explain specific lines, justify structural choices, and reason about what would change if an API behavior changed. If you cannot explain something in your own repo, that is the signal we are looking for.
- **Keep it small.** We are not looking for 40 tests. A tight, thoughtful 7 is stronger than a sprawling 20.
- **Time budget: 5–7 days.** If you need more time, tell us — extensions are fine, silence is not.

---

## Getting Started

1. Create a new .NET console or class-library solution and add an xUnit test project.
2. Add the IronBarcode NuGet package: `dotnet add package BarCode`.
3. IronBarcode has a free development license for non-production use; the package will print a license notice when you run it — that is expected and fine for this exercise.
4. Official docs: <https://ironsoftware.com/csharp/barcode/docs/>.
5. API reference: <https://ironsoftware.com/csharp/barcode/object-reference/api/>.

If you hit a blocker — a package install issue, a machine setup problem, anything environmental — **email us**. We would rather unblock you than have you lose a day on something that isn't the point of the exercise.

---

## What We're Looking For

| Dimension | What "good" looks like |
|---|---|
| **Test design** | Tests map to real customer risks, not just code coverage. Clear Arrange/Act/Assert. Names read like specifications. |
| **Edge-case thinking** | The edges you picked reveal that you thought about the domain (barcode symbologies have real constraints — length limits, character sets, error-correction levels). |
| **Code you understand** | You can explain every line of your suite in the follow-up interview, including anything AI helped you write. |
| **AI collaboration** | Your AI log shows judgment — where you trusted it, where you pushed back, what you verified. |
| **Communication** | The README is honest, specific, and concise. |

We are **not** looking for: deep C# language expertise, production-grade test harnesses, CI pipelines, or comprehensive coverage. Keep the scope tight and the reasoning sharp.

---

## Questions?

Reply to the email thread that linked you here. We check it throughout the day.

Good luck — we're looking forward to seeing what you build.

— The Iron Software team
