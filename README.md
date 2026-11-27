---
name: "two-party-ledger-reconciliation"
description: "Upload raw ledger exports (Tally xlsx/csv/pdf, one or many parties); Claude structures them, matches both sides, and builds the reconciliation workbook."
---
 
# Two-party ledger reconciliation (balance confirmation)
 
The user may simply upload several raw files and say "reconcile". Do the structuring yourself; do not ask them to prepare or reformat anything.
 
## Step 1: Intake and structuring (do this first, silently)
1. Read every uploaded file (xlsx: all sheets; csv; pdf: extract tables/text; screenshots: read visually).
2. For each ledger found, detect: whose books it is from (letterhead / company name at top), which party's account it shows ("Ledger Account" title line), period, and the column layout (Date, Particulars, Vch Type, Vch No., Debit, Credit; Tally often puts "To/By" in one column and the particulars in the next, and has Opening Balance, Closing Balance and total rows).
3. Normalise every ledger into one table: date, particulars, voucher type, voucher no., debit, credit, source file/sheet/row. Remove opening, closing and total rows but keep the opening and closing balances separately.
4. Pair the ledgers: a ledger in our books of X pairs with X's ledger of us. Cases to handle:
   - Two files, one each side: pair them.
   - One workbook with both ledgers on different sheets or side by side: split them.
   - Many files, several counterparties: group by party and produce one reconciliation per pair plus a summary sheet listing each party, both balances, difference and number of unmatched items.
5. Only ask the user a question if it is genuinely ambiguous which side a file belongs to or which files pair up. Otherwise state in one line what you identified (e.g. "A = Fly Mark's books, B = Edapparambil's books, 1-Apr-2025 to 12-Oct-2026") and carry on.
6. If periods differ, say so, and keep all lines unless the user asks for a common cut-off; unmatched items past the other side's end date are timing differences.
## Step 2: Match
1. Flip perspective: the same transaction is a debit in one book and a credit in the other. Use net = Debit - Credit for A and net = Credit - Debit for B so equal transactions have equal signed amounts.
2. Match one-to-one on exact signed amount (tolerance 0.01). Voucher numbers differ between books, so never match on them. Where amounts repeat, sort all candidate pairs by date gap and take each pair only if both lines are still free (greedy nearest date). Use voucher type or narration only to break ties.
3. Optional second pass for what is left: look for one line on one side equal to the sum of two or three lines on the other, and for tiny differences (rounding, TDS, bank charges). Report these as suggested matches, not as confirmed.
4. Unmatched lines are the reconciling items. Likely causes: credit/debit notes raised by one side only, write-off journals, receipts/payments booked by one side only, timing across the cut-off, wrong bank account.
## Step 3: Reconciliation statement
Start from A's closing balance and end at B's:
- Balance as per books of A
- Add: Opening balance mismatch (B's opening minus A's opening, in consistent sign)
- Add: Items in A but missing in B
- Less: Items in B but missing in A
- = Balance as per books of B
The result must equal B's actual closing balance exactly. If not, the matching or parsing is wrong; find the error rather than plugging. Flag a large opening mismatch for tracing to prior-year unreconciled items.
## Step 4: Excel deliverable (formula-driven, use the xlsx skill / openpyxl)
- Sheet `Reco.`: title, the bridge above with formulas pointing at the ledger sheets (not typed numbers; the opening mismatch may be `=B_opening-A_opening`), then two tables of unmatched items (Date, By/To, Particulars, Voucher Type, V No., Amount) with SUM totals.
- Sheet for B's ledger: B's own ledger in columns B:H and A's ledger laid out next to it in L:R with Debit/Credit flipped to B's perspective, matched rows side by side. A check cell above each block: SUM(Debit) - SUM(Credit) must equal that ledger's closing balance.
- Sheet for A's ledger: the original export, with its closing balance referenced from `Reco.`.
- Highlight unmatched rows yellow on both ledger sheets.
- For multiple parties: one set of sheets per pair (short party-name prefixes) plus a `Summary` sheet.
- Recalculate and confirm no formula errors before sending.
## Quick matcher (verified on a real case: 128 vs 125 lines, 123 matched, 5 + 2 unmatched, bridge tied to the paisa)
```python
cands=sorted((abs((a['date']-b['date']).days),i,j)
             for i,a in enumerate(A) for j,b in enumerate(B)
             if abs(a['net']-b['net'])<0.01)
ia,ib=set(),set(); pairs=[]
for d,i,j in cands:
    if i in ia or j in ib: continue
    ia.add(i); ib.add(j); pairs.append((i,j))
A_only=[a for i,a in enumerate(A) if i not in ia]
B_only=[b for j,b in enumerate(B) if j not in ib]
```
 
## Final reply to the user
Send the workbook, then one short paragraph: what was identified, both closing balances, the difference, its breakdown (opening mismatch, A-only items, B-only items) with the likely cause of each unmatched item, and anything needing follow-up (a credit note the other side has not booked, a payment we have not recorded, a large opening difference).
