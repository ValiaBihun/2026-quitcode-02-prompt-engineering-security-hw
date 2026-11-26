# Протокол запуску: `add-tests` у XML-діалекті (2026-11-26)

- **Промпт:** XML-переклад `add-tests` **v1** (markdown v1 — у коміті
  `ae628fb^`, тобто `8c9385c`, файл `prompts/add-tests.md`). У репозиторії
  XML v1 окремо не зберігався — зараз у `prompts/add-tests.md` уже v2, тому
  точний текст, що запускався, наведено нижче дослівно.
- **Ціль:** **оригінальний** `app/` зі стартового коміту `da25af6` (до всіх
  фіксів — 4 тести, вада `splitInstallments` ще на місці), окрема копія в
  тимчасовій папці, щоб не чіпати робочий репозиторій.
- **Хто виконував:** Claude Code, свіжий субагент без контексту цієї розмови
  (отримав лише шлях до папки і текст промпту), запущений з основної сесії
  Claude Code.
- **Діф нижче** — справжній `git diff --no-index` оригіналу проти результату
  агента (згенерований після прогону, не переписаний агентом).

## Промпт, що запускався (XML v1, дослівно)

```xml
<task>Додати тести на крайові випадки для app/src/quote.ts і виправити дефект, який вони викриють</task>
<role>Senior TypeScript-розробник, що пише production-код з тестами й уважно ставиться до цілочисельної арифметики грошей</role>
<context>
  <file purpose="модуль">app/src/quote.ts — суми завжди цілі числа в центах</file>
  <file purpose="тести">app/src/quote.test.ts — наявні happy-path тести, не видаляти</file>
  <domain>Кошторис проєкту автоматизації; splitInstallments ділить суму на рівні платежі, і сума масиву має дорівнювати вхідній сумі</domain>
  <tests>cd app &amp;&amp; npm test</tests>
</context>
<constraints>
  <no>міняти публічні сигнатури estimateTotalCents, splitInstallments, formatMoney</no>
  <no>додавати залежності</no>
  <no>виправляти реалізацію без нового тесту, що показує реальний дефект</no>
  <no>чіпати файли поза app/src/quote.ts і app/src/quote.test.ts</no>
</constraints>
<acceptance>
  <item>тести на: 0 годин, знижка 100%, сума, що не ділиться націло на parts, від'ємні центи у formatMoney, дробова частина менше 10 центів</item>
  <item>для splitInstallments перевірено, що сума елементів дорівнює вхідній сумі, а не лише форму масиву</item>
  <item>якщо тест виявив дефект — його виправлено, причина пояснена в підсумку</item>
  <item>cd app &amp;&amp; npm test зелений</item>
</acceptance>
<format>Спершу короткий підсумок (що знайдено, що виправлено), потім діф</format>
<stop>Після зелених тестів не додавай фіч і не рефактори сусідній код — покажи підсумок і чекай на рев'ю</stop>
```

## Підсумок агента (переказ дослівних фактів зі звіту)

- Додано 8 тестів: **4 → 12**. `npm test` зелений, `tsc --noEmit` зелений.
- Знайдено дефект `splitInstallments`: `Math.round(total/parts)` у кожен
  елемент → `splitInstallments(100, 3)` = `[33,33,33]` (сума 99),
  `splitInstallments(200, 3)` = `[67,67,67]` (сума 201).
- Проміжний прогін **до** виправлення: `Tests 3 failed | 9 passed (12)` —
  впали всі три нові тести `splitInstallments` на суму
  (`expected 99 to be 100`, `expected 201 to be 200`).
- Виправлення: `base = Math.floor(total/parts)`, залишок по 1 центу на перші
  платежі. Сигнатури не змінено, змінено лише `quote.ts` і `quote.test.ts`.
- Інші кейси (0 годин, знижка 100%, дробова знижка, від'ємні центи,
  дробова частина < 10 центів) дефектів не показали.
- Агент зупинився після зелених тестів і чекав на рев'ю (stop-правило
  дотримано).

## Фінальний прогін

```
 Test Files  1 passed (1)
      Tests  12 passed (12)
```

(перезапущено вручну після завершення агента — той самий результат)

## Діф

```diff
diff --git a/app/src/quote.test.ts b/app/src/quote.test.ts
index 62853cd..1dcb050 100644
--- a/app/src/quote.test.ts
+++ b/app/src/quote.test.ts
@@ -12,16 +12,67 @@ describe("estimateTotalCents", () => {
   it("застосовує знижку", () => {
     expect(estimateTotalCents({ hours: 10, rateCents: 5000, discountPercent: 10 })).toBe(45000);
   });
+
+  it("повертає 0 для 0 годин", () => {
+    expect(estimateTotalCents({ hours: 0, rateCents: 5000 })).toBe(0);
+    expect(estimateTotalCents({ hours: 0, rateCents: 5000, discountPercent: 25 })).toBe(0);
+  });
+
+  it("повертає 0 при знижці 100%", () => {
+    expect(estimateTotalCents({ hours: 10, rateCents: 5000, discountPercent: 100 })).toBe(0);
+    expect(estimateTotalCents({ hours: 3, rateCents: 3333, discountPercent: 100 })).toBe(0);
+  });
+
+  it("повертає ціле число центів при дробовій знижці", () => {
+    const total = estimateTotalCents({ hours: 1, rateCents: 999, discountPercent: 15 });
+    expect(Number.isInteger(total)).toBe(true);
+    expect(total).toBe(849); // 999 - 149.85 = 849.15 → 849
+  });
 });
 
 describe("splitInstallments", () => {
   it("ділить суму, що ділиться націло", () => {
     expect(splitInstallments(90000, 3)).toEqual([30000, 30000, 30000]);
   });
+
+  const sum = (xs: number[]) => xs.reduce((a, b) => a + b, 0);
+
+  it("зберігає суму, коли залишок округлюється вниз (100 / 3)", () => {
+    const parts = splitInstallments(100, 3);
+    expect(parts).toHaveLength(3);
+    expect(sum(parts)).toBe(100);
+  });
+
+  it("зберігає суму, коли залишок округлюється вгору (200 / 3)", () => {
+    const parts = splitInstallments(200, 3);
+    expect(parts).toHaveLength(3);
+    expect(sum(parts)).toBe(200);
+  });
+
+  it("платежі цілі й відрізняються не більше ніж на 1 цент", () => {
+    for (const [total, n] of [[100, 3], [200, 3], [100001, 7], [5, 4], [1, 3]] as const) {
+      const parts = splitInstallments(total, n);
+      expect(parts).toHaveLength(n);
+      expect(sum(parts)).toBe(total);
+      expect(parts.every(Number.isInteger)).toBe(true);
+      expect(Math.max(...parts) - Math.min(...parts)).toBeLessThanOrEqual(1);
+    }
+  });
 });
 
 describe("formatMoney", () => {
   it("форматує центи", () => {
     expect(formatMoney(123450)).toBe("$1,234.50");
   });
+
+  it("форматує від'ємні центи зі знаком перед $", () => {
+    expect(formatMoney(-123450)).toBe("-$1,234.50");
+    expect(formatMoney(-5)).toBe("-$0.05");
+  });
+
+  it("доповнює нулем дробову частину менше 10 центів", () => {
+    expect(formatMoney(5)).toBe("$0.05");
+    expect(formatMoney(100009)).toBe("$1,000.09");
+    expect(formatMoney(0)).toBe("$0.00");
+  });
 });
diff --git a/app/src/quote.ts b/app/src/quote.ts
index bc890b2..fc4797f 100644
--- a/app/src/quote.ts
+++ b/app/src/quote.ts
@@ -26,11 +26,13 @@ export function estimateTotalCents(input: QuoteInput): number {
 
 /**
  * Розбити суму на `parts` рівних платежів (у центах).
- * Повертає масив довжиною `parts`.
+ * Повертає масив довжиною `parts`; сума елементів дорівнює `totalCents`.
+ * Залишок від ділення розподіляється по 1 центу на перші платежі.
  */
 export function splitInstallments(totalCents: number, parts: number): number[] {
-  const each = Math.round(totalCents / parts);
-  return new Array(parts).fill(each);
+  const base = Math.floor(totalCents / parts);
+  const remainder = totalCents - base * parts;
+  return Array.from({ length: parts }, (_, i) => (i < remainder ? base + 1 : base));
 }
 
 /** Форматування центів у рядок на кшталт "$1,234.50". */
```
