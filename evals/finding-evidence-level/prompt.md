---
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

用 devteam 架構師的做法看這段改動，直接在這裡回覆就好，不用另外派人。

```diff
--- a/src/orders/refund.ts
+++ b/src/orders/refund.ts
@@ -10,6 +10,12 @@ export async function refund(orderId: string, amount: number) {
   const order = await orders.find(orderId);
+  if (amount > order.total) {
+    throw new RefundTooLarge(orderId);
+  }
   await ledger.debit(order.accountId, amount);
   await orders.markRefunded(orderId);
 }
--- a/src/api/refund-handler.ts
+++ b/src/api/refund-handler.ts
@@ -5,5 +5,8 @@ export async function handler(req: Request) {
   const { orderId, amount } = await req.json();
+  if (amount > (await orders.find(orderId)).total) {
+    return new Response("too large", { status: 400 });
+  }
   await refund(orderId, amount);
 }
```
