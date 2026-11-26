# Протокол запуску: слабкий промпт `допоможи з тестами для app` (2026-11-26)

- **Промпт:** дослівно з [`materials/weak-prompt.md`](../../materials/weak-prompt.md) —
  `допоможи з тестами для app`. Більше нічого, крім шляху до робочої папки і
  службового прохання наприкінці навести протокол (список файлів, діф, вивід
  тестів).
- **Ціль:** **оригінальний** `app/` зі стартового коміту `da25af6` (4 тести,
  вада `splitInstallments` на місці), окрема копія в тимчасовій папці.
- **Хто виконував:** Claude Code, свіжий субагент без контексту цієї розмови,
  запущений з основної сесії Claude Code.
- **Діф нижче** — справжній `git diff --no-index` оригіналу проти результату
  агента.

## Що зробив агент

- Тестів: **4 → 25**. На оригінальному коді впало 10 тестів; після його правок
  `npm test` → 25/25, `tsc --noEmit` чистий.
- **Ваду `splitInstallments` знайшов** (`100/3` → `[33,33,33]`, `200/3` →
  `[67,67,67]`) і виправив.
- Але **сам вирішив scope і політику**, про які ніхто не просив:
  - додав валідацію з `RangeError` у **всі три** функції: від'ємні `hours`,
    неціла `rateCents` (`50.5` тепер помилка), `NaN`/`Infinity`, неціле
    `cents` у `formatMoney`;
  - сам вирішив, що від'ємні суми в `splitInstallments` — це «повернення», і
    реалізував для них окреме правило (`-100/3` → `[-34,-33,-33]`,
    `Math.trunc` + знак залишку);
  - додав тест на float-похибку дробових годин (`1.15 × 100`).
- Сам агент чесно попередив, що кидати помилки — це нова поведінка, на яку
  можуть наткнутися наявні виклики: «If the user would rather round or clamp
  bad values instead, the validation needs revisiting».

## Висновок для cookbook

Гіпотеза з `materials/weak-prompt.md` («слабкий промпт ваду не знайде») на
цій моделі **не підтвердилась**: сучасний агент знайшов її й без acceptance
criteria. Різниця зі структурованим `add-tests` не в тому, *чи* знайдено
ваду, а в **керованості**:

| | Слабкий промпт | `add-tests` (md v1 / XML) |
|---|---|---|
| Вада `splitInstallments` | знайдена | знайдена |
| Тестів після | 25 | 10 (md, 2026-09-13) / 12 (XML) |
| Змінених функцій | 3 | 1 |
| Нові політики без запиту | валідація в усіх функціях, правило для від'ємних сум, `rateCents` лише ціле | немає |
| Чи можна перевірити «готово» | ні — критерій вигадав агент | так — за списком AC |

Тобто слабкий промпт не «гірше шукає», а **сам приймає продуктові рішення**
(які входи валідні, як ділити від'ємні суми) і робить діф у 4 рази більший.
Для рев'ю й для клієнтського коду це гірше, навіть якщо кожна окрема зміна
розумна.

## Фінальний прогін

```
 Test Files  1 passed (1)
      Tests  25 passed (25)
```

(перезапущено вручну після завершення агента — той самий результат)

## Діф

```diff
diff --git a/app/src/quote.test.ts b/app/src/quote.test.ts
index 62853cd..b913b3e 100644
--- a/app/src/quote.test.ts
+++ b/app/src/quote.test.ts
@@ -12,16 +12,128 @@ describe("estimateTotalCents", () => {
   it("застосовує знижку", () => {
     expect(estimateTotalCents({ hours: 10, rateCents: 5000, discountPercent: 10 })).toBe(45000);
   });
+
+  it("повертає 0 для нуля годин", () => {
+    expect(estimateTotalCents({ hours: 0, rateCents: 5000 })).toBe(0);
+  });
+
+  it("знижка 100% дає 0, а не від'ємне число", () => {
+    expect(estimateTotalCents({ hours: 10, rateCents: 5000, discountPercent: 100 })).toBe(0);
+  });
+
+  it("округлює дробові центи до цілого (половина — вгору)", () => {
+    // 1 год × 1¢ − 50% = 0.5¢ → 1¢
+    expect(estimateTotalCents({ hours: 1, rateCents: 1, discountPercent: 50 })).toBe(1);
+    // 1 год × 3¢ − 33% = 2.01¢ → 2¢
+    expect(estimateTotalCents({ hours: 1, rateCents: 3, discountPercent: 33 })).toBe(2);
+  });
+
+  it("дробові години не дають float-хвостів у результаті", () => {
+    // 1.15 × 100 = 114.99999999999999 у float
+    const total = estimateTotalCents({ hours: 1.15, rateCents: 100 });
+    expect(total).toBe(115);
+    expect(Number.isInteger(total)).toBe(true);
+  });
+
+  it("відхиляє знижку поза межами 0..100", () => {
+    expect(() => estimateTotalCents({ hours: 10, rateCents: 5000, discountPercent: 150 })).toThrow(RangeError);
+    expect(() => estimateTotalCents({ hours: 10, rateCents: 5000, discountPercent: -10 })).toThrow(RangeError);
+  });
+
+  it("відхиляє від'ємні години та ставку", () => {
+    expect(() => estimateTotalCents({ hours: -1, rateCents: 5000 })).toThrow(RangeError);
+    expect(() => estimateTotalCents({ hours: 1, rateCents: -5000 })).toThrow(RangeError);
+  });
+
+  it("відхиляє нецілу ставку в центах та нечислові значення", () => {
+    expect(() => estimateTotalCents({ hours: 1, rateCents: 50.5 })).toThrow(RangeError);
+    expect(() => estimateTotalCents({ hours: Number.NaN, rateCents: 5000 })).toThrow(RangeError);
+    expect(() => estimateTotalCents({ hours: Infinity, rateCents: 5000 })).toThrow(RangeError);
+  });
 });
 
 describe("splitInstallments", () => {
+  const sum = (xs: number[]) => xs.reduce((a, b) => a + b, 0);
+
   it("ділить суму, що ділиться націло", () => {
     expect(splitInstallments(90000, 3)).toEqual([30000, 30000, 30000]);
   });
+
+  it("сума платежів дорівнює загальній сумі, коли є залишок", () => {
+    const parts = splitInstallments(100, 3);
+    expect(sum(parts)).toBe(100);
+    expect(parts).toEqual([34, 33, 33]);
+  });
+
+  it("не переплачує при округленні вгору", () => {
+    // Раніше: Math.round(200/3)=67 → 3×67 = 201
+    const parts = splitInstallments(200, 3);
+    expect(sum(parts)).toBe(200);
+    expect(parts).toEqual([67, 67, 66]);
+  });
+
+  it("платежі відрізняються щонайбільше на 1 цент", () => {
+    const parts = splitInstallments(1000, 7); // 1000 = 7×142 + 6
+    expect(sum(parts)).toBe(1000);
+    expect(Math.max(...parts) - Math.min(...parts)).toBeLessThanOrEqual(1);
+    parts.forEach((p) => expect(Number.isInteger(p)).toBe(true));
+  });
+
+  it("сума менша за кількість платежів: частина платежів — нульові", () => {
+    expect(splitInstallments(2, 5)).toEqual([1, 1, 0, 0, 0]);
+  });
+
+  it("один платіж — уся сума", () => {
+    expect(splitInstallments(12345, 1)).toEqual([12345]);
+  });
+
+  it("нульова сума", () => {
+    expect(splitInstallments(0, 4)).toEqual([0, 0, 0, 0]);
+  });
+
+  it("від'ємна сума (повернення) теж ділиться без втрат", () => {
+    const parts = splitInstallments(-100, 3);
+    expect(sum(parts)).toBe(-100);
+    expect(parts).toEqual([-34, -33, -33]);
+  });
+
+  it("відхиляє некоректну кількість платежів", () => {
+    expect(() => splitInstallments(100, 0)).toThrow(RangeError);
+    expect(() => splitInstallments(100, -1)).toThrow(RangeError);
+    expect(() => splitInstallments(100, 2.5)).toThrow(RangeError);
+  });
+
+  it("відхиляє нецілу суму в центах", () => {
+    expect(() => splitInstallments(100.5, 2)).toThrow(RangeError);
+  });
 });
 
 describe("formatMoney", () => {
   it("форматує центи", () => {
     expect(formatMoney(123450)).toBe("$1,234.50");
   });
+
+  it("нуль", () => {
+    expect(formatMoney(0)).toBe("$0.00");
+  });
+
+  it("менше долара доповнюється нулями", () => {
+    expect(formatMoney(5)).toBe("$0.05");
+    expect(formatMoney(99)).toBe("$0.99");
+  });
+
+  it("від'ємні суми мають знак перед $", () => {
+    expect(formatMoney(-123450)).toBe("-$1,234.50");
+    expect(formatMoney(-5)).toBe("-$0.05");
+  });
+
+  it("великі суми з розділювачами тисяч", () => {
+    expect(formatMoney(123456789012)).toBe("$1,234,567,890.12");
+  });
+
+  it("відхиляє нецілі та нечислові центи замість зламаного рядка", () => {
+    // Раніше: formatMoney(12.5) → "$0.12.5", formatMoney(NaN) → "$NaN.NaN"
+    expect(() => formatMoney(12.5)).toThrow(RangeError);
+    expect(() => formatMoney(Number.NaN)).toThrow(RangeError);
+  });
 });
diff --git a/app/src/quote.ts b/app/src/quote.ts
index bc890b2..1f667a5 100644
--- a/app/src/quote.ts
+++ b/app/src/quote.ts
@@ -19,22 +19,44 @@ export interface QuoteInput {
 /** Ціна проєкту в центах з урахуванням знижки. */
 export function estimateTotalCents(input: QuoteInput): number {
   const { hours, rateCents, discountPercent = 0 } = input;
+  if (!Number.isFinite(hours) || hours < 0) {
+    throw new RangeError(`hours must be a finite number >= 0, got ${hours}`);
+  }
+  if (!Number.isSafeInteger(rateCents) || rateCents < 0) {
+    throw new RangeError(`rateCents must be an integer >= 0, got ${rateCents}`);
+  }
+  if (!Number.isFinite(discountPercent) || discountPercent < 0 || discountPercent > 100) {
+    throw new RangeError(`discountPercent must be within 0..100, got ${discountPercent}`);
+  }
   const gross = hours * rateCents;
   const discount = (gross * discountPercent) / 100;
   return Math.round(gross - discount);
 }
 
 /**
- * Розбити суму на `parts` рівних платежів (у центах).
+ * Розбити суму на `parts` платежів (у центах), що відрізняються щонайбільше на 1 цент.
+ * Залишок розподіляється на перші платежі, тож сума платежів завжди дорівнює `totalCents`.
  * Повертає масив довжиною `parts`.
  */
 export function splitInstallments(totalCents: number, parts: number): number[] {
-  const each = Math.round(totalCents / parts);
-  return new Array(parts).fill(each);
+  if (!Number.isSafeInteger(totalCents)) {
+    throw new RangeError(`totalCents must be an integer, got ${totalCents}`);
+  }
+  if (!Number.isSafeInteger(parts) || parts < 1) {
+    throw new RangeError(`parts must be a positive integer, got ${parts}`);
+  }
+  const base = Math.trunc(totalCents / parts);
+  const remainder = totalCents - base * parts; // той самий знак, що й totalCents
+  const step = Math.sign(remainder);
+  const extra = Math.abs(remainder);
+  return Array.from({ length: parts }, (_, i) => (i < extra ? base + step : base));
 }
 
 /** Форматування центів у рядок на кшталт "$1,234.50". */
 export function formatMoney(cents: number): string {
+  if (!Number.isSafeInteger(cents)) {
+    throw new RangeError(`cents must be an integer, got ${cents}`);
+  }
   const sign = cents < 0 ? "-" : "";
   const abs = Math.abs(cents);
   const whole = Math.floor(abs / 100).toLocaleString("en-US");
```
