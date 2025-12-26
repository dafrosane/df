# Expense Management System - Complete Guide

## Table of Contents
1. [System Overview](#system-overview)
2. [Understanding Obligations - The Heart of the System](#understanding-obligations)
3. [System Flow Diagrams](#system-flow-diagrams)
4. [Setup Process](#setup-process)
5. [Historical Data Entry](#historical-data-entry)
6. [Daily Operations](#daily-operations)
7. [Payment Workflows](#payment-workflows)
8. [Common Scenarios](#common-scenarios)

---

## System Overview

The expense management system is designed to handle **recurring and one-time expenses** with automatic obligation generation, prepayment tracking, and comprehensive payment management.

### Key Concepts

**Expense Item**: A specific expense like "Office Rent", "Electricity Bill"
- Has a type (Utilities, Rent, Salaries, etc.)
- Has rates that can change over time
- Can be recurring or one-time

**Obligation**: A **scheduled payment that must be made** (think of it as "a bill you need to pay")
- Generated automatically from recurring patterns OR created manually
- Has a due date and amount
- Tracks payment status: Pending → Partial → Paid/Prepaid/Overdue

**Payment**: The **actual money paid** to settle obligations
- Can be regular payments, prepayments, or loan payments
- Links to obligations to mark them as paid

---

## Understanding Obligations - The Heart of the System

### What EXACTLY is an Obligation?

An **obligation is a record that says: "You have a bill of X amount that needs to be paid by Y date"**

Think of it like this:
- Your landlord sends you a rent bill every month → That's what an obligation represents
- Your electricity company sends a bill every month → That's an obligation
- You have a loan payment due on the 15th → That's an obligation

**The obligation EXISTS whether you've paid it or not.** It's a reminder and tracker.

```
Real Life Example:

January 1st arrives → Rent is due → $1,000 needs to be paid

In the database, this is represented as:

┌─────────────────────────────────────────┐
│         PAYMENT OBLIGATION              │
├─────────────────────────────────────────┤
│ Obligation ID: 15                       │
│ Expense: Office Rent                    │
│ Due Date: January 1, 2026               │
│ Amount Due: $1,000.00                   │
│ Amount Paid: $0.00                      │
│ Prepayment Applied: $0.00               │
│ Balance: $1,000.00 (still unpaid)       │
│ Status: PENDING                         │
└─────────────────────────────────────────┘

This record says: "There is a $1,000 rent payment 
                  that needs to be made by Jan 1"
```

### Why Do We Need Obligations?

**Without Obligations:**
```
Problem 1: No tracking
- You just pay whenever
- No record of WHEN things should be paid
- Hard to see what's overdue

Problem 2: No prepayment tracking
- If you pay 3 months in advance, how do you track it?
- Which future months are already covered?

Problem 3: No forecasting
- Can't see upcoming bills
- Can't plan cash flow
```

**With Obligations:**
```
Solution:
✓ Every bill has a due date
✓ See what's paid, what's pending, what's overdue
✓ Track prepayments against future obligations
✓ Forecast upcoming expenses
✓ Complete payment history
```

### The Two Types of Obligations

#### Type 1: Automatically Generated (From Recurring Patterns)

**Use for:** Regular, predictable expenses
- Monthly rent
- Weekly cleaning service
- Monthly utility bills
- Bi-weekly salaries

**How it works:**
```
Step 1: You set up the expense once
   "Office Rent" - $1,000/month - due on 1st

Step 2: System generates obligations automatically
   ┌──────────────────────────────────────┐
   │ Jan 1, 2026 → $1,000 obligation      │
   │ Feb 1, 2026 → $1,000 obligation      │
   │ Mar 1, 2026 → $1,000 obligation      │
   │ Apr 1, 2026 → $1,000 obligation      │
   └──────────────────────────────────────┘

Step 3: You pay them as they come due
```

#### Type 2: Manually Created

**Use for:** One-time, irregular, or unexpected expenses
- Equipment repair: $500
- Annual license fee: $2,000
- Emergency purchase: $300
- Consulting service: $1,500

**How it works:**
```
You create each obligation individually:

CreateManualObligation(
   expenseItemID: 5,
   dueDate: January 15,
   amount: $500,
   description: "Fix broken AC unit"
)

Result:
┌──────────────────────────────────────┐
│ Jan 15, 2026 → $500 obligation       │
│ Status: PENDING                      │
└──────────────────────────────────────┘
```

### Obligation Lifecycle - Complete Journey

```
BIRTH → LIFE → DEATH

┌─────────────────────────────────────────────────────────┐
│ BIRTH: How obligations are created                     │
├─────────────────────────────────────────────────────────┤
│ Method 1: Auto-generated from recurring pattern        │
│            GenerateObligations("Monthly")               │
│                                                         │
│ Method 2: Manually created for one-time expense        │
│            CreateManualObligation(...)                  │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│ LIFE: Obligation status changes                         │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────┐                                          │
│  │ PENDING  │  ← Just created, not paid yet            │
│  └─────┬────┘                                          │
│        │                                               │
│        ├─→ Time passes, due date arrives               │
│        │                                               │
│        ├─→ Due date passes → ┌──────────┐             │
│        │                      │ OVERDUE  │             │
│        │                      └──────────┘             │
│        │                                               │
│        ├─→ Partial payment made → ┌─────────┐         │
│        │                           │ PARTIAL │         │
│        │                           └─────────┘         │
│        │                                               │
│        ├─→ Prepayment allocated → ┌──────────┐        │
│        │                           │ PREPAID  │        │
│        │                           └──────────┘        │
│        │                                               │
│        └─→ Full payment made → ┌──────┐               │
│                                 │ PAID │               │
│                                 └──────┘               │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│ DEATH: Obligation complete                              │
├─────────────────────────────────────────────────────────┤
│ When balance = 0:                                       │
│ - Obligation stays in database (for history)           │
│ - Status = PAID or PREPAID                             │
│ - No longer appears in "pending" lists                  │
│ - Archived for reporting                                │
└─────────────────────────────────────────────────────────┘
```

### Real-World Example: Complete Obligation Story

**Scenario: Office Rent - December to March**

```
NOVEMBER 25, 2025
├─ Setup Phase
│  └─ Create expense item: "Office Rent"
│     Create rate: $1,000/month starting Dec 1
│     Create recurrence: Monthly on 1st
│
DECEMBER 1, 2025
├─ Generate Obligations (first time)
│  
│  System creates:
│  ┌──────────────────────────────────────┐
│  │ Obligation #1                        │
│  │ Due: December 1, 2025                │
│  │ Amount: $1,000                       │
│  │ Status: PENDING                      │
│  └──────────────────────────────────────┘
│
│  But wait! December 1 is TODAY!
│  This obligation is immediately due!
│
DECEMBER 1, 2025 (afternoon)
├─ Make Payment
│  
│  RecordExpensePayment(
│     obligationID: 1,
│     amount: $1,000
│  )
│
│  ┌──────────────────────────────────────┐
│  │ Obligation #1                        │
│  │ Due: December 1, 2025                │
│  │ Amount Due: $1,000                   │
│  │ Amount Paid: $1,000                  │
│  │ Balance: $0                          │
│  │ Status: PAID ✓                       │
│  └──────────────────────────────────────┘
│
JANUARY 1, 2026
├─ Generate Next Month's Obligations
│  
│  GenerateObligations("Monthly")
│  
│  System creates:
│  ┌──────────────────────────────────────┐
│  │ Obligation #2                        │
│  │ Due: January 1, 2026                 │
│  │ Amount: $1,000                       │
│  │ Status: PENDING                      │
│  └──────────────────────────────────────┘
│
JANUARY 5, 2026
├─ Oops! Forgot to pay on time!
│  
│  System checks (daily maintenance):
│  UpdateAllPaymentStatuses()
│  
│  ┌──────────────────────────────────────┐
│  │ Obligation #2                        │
│  │ Due: January 1, 2026  ← 4 days ago!  │
│  │ Balance: $1,000  ← Still unpaid      │
│  │ Status: OVERDUE ⚠                    │
│  └──────────────────────────────────────┘
│
JANUARY 6, 2026
├─ Pay the overdue rent
│  
│  RecordExpensePayment(
│     obligationID: 2,
│     amount: $1,000
│  )
│  
│  ┌──────────────────────────────────────┐
│  │ Obligation #2                        │
│  │ Status: PAID ✓ (late, but paid)     │
│  └──────────────────────────────────────┘
│
FEBRUARY 1, 2026
├─ Generate February Obligation
│  
│  ┌──────────────────────────────────────┐
│  │ Obligation #3                        │
│  │ Due: February 1, 2026                │
│  │ Amount: $1,000                       │
│  │ Status: PENDING                      │
│  └──────────────────────────────────────┘
│
│  But this time, you're prepared!
│  You have extra cash...
│
FEBRUARY 1, 2026
├─ Pay 3 months in advance!
│  
│  RecordPrepayment(
│     expenseItemID: 1,  ← Office Rent
│     amount: $3,000     ← 3 months worth
│  )
│  
│  Creates:
│  ┌──────────────────────────────────────┐
│  │ PREPAYMENT RECORD                    │
│  │ Total Prepaid: $3,000                │
│  │ Amount Remaining: $3,000             │
│  │ Status: ACTIVE                       │
│  └──────────────────────────────────────┘
│
│  Then run:
│  AutoAllocatePrepayments()
│  
│  System automatically applies:
│  ┌──────────────────────────────────────┐
│  │ Obligation #3 (Feb) → $1,000 applied │
│  │ Status: PREPAID ✓                    │
│  │                                      │
│  │ Prepayment Remaining: $2,000         │
│  └──────────────────────────────────────┘
│
MARCH 1, 2026
├─ Generate March Obligation
│  
│  GenerateObligations("Monthly")
│  
│  Creates:
│  ┌──────────────────────────────────────┐
│  │ Obligation #4                        │
│  │ Due: March 1, 2026                   │
│  │ Amount: $1,000                       │
│  │ Status: PENDING                      │
│  └──────────────────────────────────────┘
│
│  Then automatic allocation:
│  AutoAllocatePrepayments()
│  
│  ┌──────────────────────────────────────┐
│  │ Obligation #4 (Mar) → $1,000 applied │
│  │ Status: PREPAID ✓                    │
│  │                                      │
│  │ Prepayment Remaining: $1,000         │
│  └──────────────────────────────────────┘
│
APRIL 1, 2026
├─ Same process repeats
│  Obligation created → Auto-allocated
│  
│  ┌──────────────────────────────────────┐
│  │ Obligation #5 (Apr) → $1,000 applied │
│  │ Status: PREPAID ✓                    │
│  │                                      │
│  │ Prepayment Remaining: $0             │
│  │ Prepayment Status: FULLY UTILIZED    │
│  └──────────────────────────────────────┘
│
MAY 1, 2026
└─ Back to normal - no prepayment left
   Need to pay manually again
   
   Obligation created → Status: PENDING
   Must pay $1,000 again
```

---

## Historical Data Entry - Starting Mid-Stream

### The Challenge

**You start using the app on December 26, 2025, but you've been paying rent since January 2025!**

You need to record:
- January 2025 rent: PAID
- February 2025 rent: PAID
- March 2025 rent: PAID
- ... all the way to November 2025
- December 2025 rent: Paid on Dec 1
- January 2026 rent: Not yet paid (future)

### Solution: Generate Historical Obligations

The `GenerateObligations()` function accepts an **optional targetDate parameter** that lets you generate obligations for ANY month, not just the current one.

#### Method 1: Generate Past Obligations One by One

```vb
' First, set up your expense item with correct start date
Dim itemID As Long
itemID = CreateExpenseItem(
    expenseTypeID:=1,
    itemName:="Office Rent",
    itemDescription:="Main office monthly rent",
    startDate:=#1/1/2025#  ← Start from January!
)

' Add the rate (as it was in January)
Call AddExpenseRate(
    expenseItemID:=itemID,
    newRate:=1000,
    effectiveDate:=#1/1/2025#,
    changeReason:="Historical rate"
)

' Create recurrence pattern
Call CreateRecurrencePattern(
    expenseItemID:=itemID,
    recurrenceType:="Monthly",
    startDate:=#1/1/2025#,
    specificDayOfMonth:=1
)

' Now generate obligations for EACH past month
Call GenerateObligations("Monthly", #1/1/2025#)   ' January
Call GenerateObligations("Monthly", #2/1/2025#)   ' February
Call GenerateObligations("Monthly", #3/1/2025#)   ' March
Call GenerateObligations("Monthly", #4/1/2025#)   ' April
Call GenerateObligations("Monthly", #5/1/2025#)   ' May
Call GenerateObligations("Monthly", #6/1/2025#)   ' June
Call GenerateObligations("Monthly", #7/1/2025#)   ' July
Call GenerateObligations("Monthly", #8/1/2025#)   ' August
Call GenerateObligations("Monthly", #9/1/2025#)   ' September
Call GenerateObligations("Monthly", #10/1/2025#)  ' October
Call GenerateObligations("Monthly", #11/1/2025#)  ' November
Call GenerateObligations("Monthly", #12/1/2025#)  ' December

' Result: 12 obligations created, all with status PENDING
```

**After running this, your database has:**
```
tbl_payment_obligations
┌──────────────┬──────────────┬────────┬────────────┬─────────┐
│ obligation_id│ due_date     │ amount │ balance    │ status  │
├──────────────┼──────────────┼────────┼────────────┼─────────┤
│ 1            │ 1/1/2025     │ $1,000 │ $1,000     │ OVERDUE │
│ 2            │ 2/1/2025     │ $1,000 │ $1,000     │ OVERDUE │
│ 3            │ 3/1/2025     │ $1,000 │ $1,000     │ OVERDUE │
│ 4            │ 4/1/2025     │ $1,000 │ $1,000     │ OVERDUE │
│ 5            │ 5/1/2025     │ $1,000 │ $1,000     │ OVERDUE │
│ 6            │ 6/1/2025     │ $1,000 │ $1,000     │ OVERDUE │
│ 7            │ 7/1/2025     │ $1,000 │ $1,000     │ OVERDUE │
│ 8            │ 8/1/2025     │ $1,000 │ $1,000     │ OVERDUE │
│ 9            │ 9/1/2025     │ $1,000 │ $1,000     │ OVERDUE │
│ 10           │ 10/1/2025    │ $1,000 │ $1,000     │ OVERDUE │
│ 11           │ 11/1/2025    │ $1,000 │ $1,000     │ OVERDUE │
│ 12           │ 12/1/2025    │ $1,000 │ $1,000     │ OVERDUE │
└──────────────┴──────────────┴────────┴────────────┴─────────┘

All show OVERDUE because they're in the past and unpaid!
```

**Now record that you actually DID pay them:**

```vb
' Pay each historical obligation
Call RecordExpensePayment(1, 1000, 1, "Jan 2025 rent - historical")
Call RecordExpensePayment(2, 1000, 1, "Feb 2025 rent - historical")
Call RecordExpensePayment(3, 1000, 1, "Mar 2025 rent - historical")
Call RecordExpensePayment(4, 1000, 1, "Apr 2025 rent - historical")
Call RecordExpensePayment(5, 1000, 1, "May 2025 rent - historical")
Call RecordExpensePayment(6, 1000, 1, "Jun 2025 rent - historical")
Call RecordExpensePayment(7, 1000, 1, "Jul 2025 rent - historical")
Call RecordExpensePayment(8, 1000, 1, "Aug 2025 rent - historical")
Call RecordExpensePayment(9, 1000, 1, "Sep 2025 rent - historical")
Call RecordExpensePayment(10, 1000, 1, "Oct 2025 rent - historical")
Call RecordExpensePayment(11, 1000, 1, "Nov 2025 rent - historical")
Call RecordExpensePayment(12, 1000, 1, "Dec 2025 rent - historical")
```

**Final result:**
```
tbl_payment_obligations
┌──────────────┬──────────────┬────────┬────────────┬─────────┐
│ obligation_id│ due_date     │ amount │ balance    │ status  │
├──────────────┼──────────────┼────────┼────────────┼─────────┤
│ 1            │ 1/1/2025     │ $1,000 │ $0         │ PAID ✓  │
│ 2            │ 2/1/2025     │ $1,000 │ $0         │ PAID ✓  │
│ 3            │ 3/1/2025     │ $1,000 │ $0         │ PAID ✓  │
│ 4            │ 4/1/2025     │ $1,000 │ $0         │ PAID ✓  │
│ 5            │ 5/1/2025     │ $1,000 │ $0         │ PAID ✓  │
│ 6            │ 6/1/2025     │ $1,000 │ $0         │ PAID ✓  │
│ 7            │ 7/1/2025     │ $1,000 │ $0         │ PAID ✓  │
│ 8            │ 8/1/2025     │ $1,000 │ $0         │ PAID ✓  │
│ 9            │ 9/1/2025     │ $1,000 │ $0         │ PAID ✓  │
│ 10           │ 10/1/2025    │ $1,000 │ $0         │ PAID ✓  │
│ 11           │ 11/1/2025    │ $1,000 │ $0         │ PAID ✓  │
│ 12           │ 12/1/2025    │ $1,000 │ $0         │ PAID ✓  │
└──────────────┴──────────────┴────────┴────────────┴─────────┘

Perfect! Complete history from January to December 2025
```

#### Method 2: Bulk Historical Entry Helper Function

**Add this function to your module to make it easier:**

```vb
' Generate obligations for a range of months
Public Sub GenerateHistoricalObligations(startMonth As Date, _
                                         endMonth As Date, _
                                         recurrenceType As String)
    On Error GoTo ErrorHandler
    
    Dim currentMonth As Date
    Dim monthsGenerated As Integer
    
    currentMonth = startMonth
    monthsGenerated = 0
    
    Do While currentMonth <= endMonth
        Call GenerateObligations(recurrenceType, currentMonth)
        monthsGenerated = monthsGenerated + 1
        
        ' Move to next month
        currentMonth = DateAdd("m", 1, currentMonth)
    Loop
    
    MsgBox "Generated " & monthsGenerated & " months of historical obligations!", _
           vbInformation, "Complete"
    
    Exit Sub
    
ErrorHandler:
    MsgBox "Error: " & Err.Description, vbCritical, "Error"
End Sub

' Usage:
' Generate from January 2025 to December 2025
Call GenerateHistoricalObligations(#1/1/2025#, #12/1/2025#, "Monthly")
```

### Important Notes on Historical Data

1. **Start Date Matters**: Set the expense item `start_date` to when it actually started, not today

2. **Rate Changes**: If the rate changed during history, add multiple rates:
```vb
' Rent was $900 Jan-June
Call AddExpenseRate(itemID, 900, #1/1/2025#, "Initial rate")

' Rent increased to $1000 starting July
Call AddExpenseRate(itemID, 1000, #7/1/2025#, "Lease renewal increase")

' When you generate obligations:
' - Jan-Jun obligations will be $900
' - Jul-Dec obligations will be $1000
```

3. **You Don't HAVE To Record Past Payments**: If you only care about going forward, just:
   - Set up the expense item
   - Create the recurrence pattern
   - Generate ONLY future obligations starting from next month

4. **Partial Historical Data is OK**: You can start from any point:
```vb
' Only have records from July onwards?
Call GenerateHistoricalObligations(#7/1/2025#, #12/26/2025#, "Monthly")
```

---

## System Flow Diagrams

### Complete System Architecture

```
┌────────────────────────────────────────────────────────────────┐
│ PHASE 4: PAYMENT (When you actually pay)                      │
└────────────────────────────────────────────────────────────────┘

    IF no prepayment was applied:
           ↓
    You must pay manually
           ↓
    Run: RecordExpensePayment(obligationID, $1000, methodID)
           ↓
    RECORD PAYMENT
    ┌──────────────────────────────┐
    │ Payment ID: 45               │
    │ Obligation: 15               │
    │ Amount: $1,000               │
    │ Method: Bank Transfer        │
    │ Date: January 1, 2026        │
    └──────────────────────────────┘
           ↓
    UPDATE OBLIGATION
    ┌──────────────────────────────┐
    │ Amount Paid: $1,000          │
    │ Balance: $0                  │
    │ Status: PAID ✓               │
    └──────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│ PHASE 5: STATUS UPDATE (Daily maintenance)                    │
└────────────────────────────────────────────────────────────────┘

    Run: UpdateAllPaymentStatuses()
           ↓
    System checks each obligation:
           ↓
    IF balance = 0:
       Status = PAID or PREPAID
           ↓
    IF due_date < today AND balance > 0:
       Status = OVERDUE
           ↓
    IF amount_paid > 0 AND balance > 0:
       Status = PARTIAL
           ↓
    ELSE:
       Status = PENDING

┌────────────────────────────────────────────────────────────────┐
│ NEXT MONTH: Cycle repeats from Phase 2                        │
└────────────────────────────────────────────────────────────────┘
```

---

## Setup Process

### Complete Setup Example: Monthly Office Rent

```vb
'═══════════════════════════════════════════════════════════════
' COMPLETE SETUP SCRIPT FOR OFFICE RENT
'═══════════════════════════════════════════════════════════════

Sub SetupOfficeRent()
    Dim itemID As Long
    Dim rateID As Long
    Dim patternID As Long
    
    '───────────────────────────────────────────────────────────
    ' STEP 1: Create the expense item
    '───────────────────────────────────────────────────────────
    itemID = CreateExpenseItem( _
        expenseTypeID:=1, _
        itemName:="Main Office Rent", _
        itemDescription:="Monthly rent for 123 Main Street office", _
        startDate:=#1/1/2025# _
    )
    
    If itemID = 0 Then
        MsgBox "Failed to create expense item!", vbCritical
        Exit Sub
    End If
    
    MsgBox "✓ Created expense item #" & itemID, vbInformation
    
    '───────────────────────────────────────────────────────────
    ' STEP 2: Set the monthly rate
    '───────────────────────────────────────────────────────────
    rateID = AddExpenseRate( _
        expenseItemID:=itemID, _
        newRate:=1000, _
        effectiveDate:=#1/1/2025#, _
        changeReason:="Initial monthly rate" _
    )
    
    If rateID = 0 Then
        MsgBox "Failed to set rate!", vbCritical
        Exit Sub
    End If
    
    MsgBox "✓ Set rate to $1,000/month", vbInformation
    
    '───────────────────────────────────────────────────────────
    ' STEP 3: Create monthly recurrence pattern
    '───────────────────────────────────────────────────────────
    patternID = CreateRecurrencePattern( _
        expenseItemID:=itemID, _
        recurrenceType:="Monthly", _
        startDate:=#1/1/2025#, _
        specificDayOfMonth:=1 _
    )
    
    If patternID = 0 Then
        MsgBox "Failed to create recurrence pattern!", vbCritical
        Exit Sub
    End If
    
    MsgBox "✓ Set up monthly recurrence on the 1st", vbInformation
    
    '───────────────────────────────────────────────────────────
    ' STEP 4: Generate historical obligations (optional)
    '───────────────────────────────────────────────────────────
    If MsgBox("Do you want to generate obligations for past months?", _
              vbYesNo + vbQuestion) = vbYes Then
        
        ' Generate Jan 2025 through current month
        Call GenerateHistoricalObligations(#1/1/2025#, Date, "Monthly")
        
        MsgBox "✓ Generated historical obligations", vbInformation
    End If
    
    '───────────────────────────────────────────────────────────
    ' DONE!
    '───────────────────────────────────────────────────────────
    MsgBox "Setup complete!" & vbCrLf & vbCrLf & _
           "Expense Item ID: " & itemID & vbCrLf & _
           "Rate ID: " & rateID & vbCrLf & _
           "Pattern ID: " & patternID, _
           vbInformation, "Success"
End Sub
```

---

## Daily Operations

### Recommended Workflow

```vb
'═══════════════════════════════════════════════════════════════
' RUN THIS EVERY DAY (or set up as automated task)
'═══════════════════════════════════════════════════════════════

Sub DailyMorningRoutine()
    ' 1. Check for overdue obligations
    Call UpdateAllPaymentStatuses
    
    ' 2. Allocate any prepayments to new obligations
    Call AutoAllocatePrepayments
    
    ' 3. Show summary
    Call GenerateFinancialSummary
    
    MsgBox "Daily maintenance complete!", vbInformation
End Sub
```

### Monthly Workflow

```vb
'═══════════════════════════════════════════════════════════════
' RUN THIS AT THE START OF EACH MONTH
'═══════════════════════════════════════════════════════════════

Sub MonthlyObligationGeneration()
    ' Generate all monthly obligations for upcoming month
    Call GenerateAllObligations()
    
    ' This runs:
    ' - GenerateObligations("Monthly")
    ' - GenerateObligations("Weekly")
    ' - AutoAllocatePrepayments
    
    MsgBox "All obligations for next month generated!", vbInformation
End Sub
```

---

## Payment Workflows

### Scenario 1: Pay Current Month Rent

```vb
' It's January 1, 2026
' Rent obligation was generated
' Now you need to pay it

' Step 1: Find the obligation ID
' (Use a form or query: SELECT * FROM tbl_payment_obligations 
'  WHERE expense_item_id = 1 AND due_date = #1/1/2026#)

' Step 2: Record the payment
Call RecordExpensePayment( _
    obligationID:=15, _
    paymentAmount:=1000, _
    paymentMethodID:=1, _
    referenceNum:="CHK-1234" _
)

' Done! Obligation is now marked as PAID
```

### Scenario 2: Pay Multiple Months in Advance

```vb
' You have extra cash and want to prepay 6 months of rent

Call RecordPrepayment( _
    expenseItemID:=1, _
    prepaymentAmount:=6000, _
    paymentMethodID:=1, _
    description:="Prepay Jan-Jun 2026 rent" _
)

' System creates prepayment record with $6,000 available

' Next time you run GenerateObligations + AutoAllocatePrepayments:
' - Jan obligation gets $1,000 allocated → PREPAID
' - Feb obligation gets $1,000 allocated → PREPAID
' - Mar obligation gets $1,000 allocated → PREPAID
' - Apr obligation gets $1,000 allocated → PREPAID
' - May obligation gets $1,000 allocated → PREPAID
' - Jun obligation gets $1,000 allocated → PREPAID
' - Prepayment fully utilized

' You won't need to make manual payments for 6 months!
```

### Scenario 3: Partial Payment

```vb
' Rent is due: $1,000
' You only have $600 right now

Call RecordExpensePayment( _
    obligationID:=15, _
    paymentAmount:=600, _
    paymentMethodID:=1 _
)

' Obligation updated:
' - Amount Paid: $600
' - Balance: $400
' - Status: PARTIAL

' Later, when you have the rest:
Call RecordExpensePayment( _
    obligationID:=15, _
    paymentAmount:=400, _
    paymentMethodID:=1 _
)

' Now:
' - Amount Paid: $1,000
' - Balance: $0
' - Status: PAID ✓
```

---

## Common Scenarios

### Scenario A: Rate Increase

```vb
' Rent was $1,000 but landlord raised it to $1,200 starting March

Call AddExpenseRate( _
    expenseItemID:=1, _
    newRate:=1200, _
    effectiveDate:=#3/1/2026#, _
    changeReason:="Lease renewal - 20% increase" _
)

' From March onwards:
' - January obligation: $1,000 (uses old rate)
' - February obligation: $1,000 (uses old rate)
' - March obligation: $1,200 (uses new rate)
' - April obligation: $1,200 (uses new rate)
```

### Scenario B: Weekly Expense

```vb
' Cleaning service comes every Monday: $150/week

' Setup:
itemID = CreateExpenseItem(...)
Call AddExpenseRate(itemID, 150, Date, "Weekly cleaning")
Call CreateRecurrencePattern( _
    expenseItemID:=itemID, _
    recurrenceType:="Weekly", _
    startDate:=Date, _
    specificDayOfWeek:=2 _  ' Monday = 2
)

' Generate weekly obligations:
Call GenerateObligations("Weekly")

' Creates obligations for every Monday
```

### Scenario C: Starting Fresh (No Historical Data)

```vb
' Today is December 26, 2025
' You just start using the app
' You don't care about past data, only future

' Setup expense normally
itemID = CreateExpenseItem(...)
Call AddExpenseRate(...)
Call CreateRecurrencePattern(startDate:=#1/1/2026#)  ' Start from future!

' Generate only future obligations
Call GenerateObligations("Monthly", #1/1/2026#)

' Result: Only January 2026 onwards, no historical data
```

### Scenario D: Forgot to Generate Obligations

```vb
' It's March 15, 2026
' You forgot to generate obligations for Jan, Feb, Mar!

' Solution: Generate them all now
Call GenerateObligations("Monthly", #1/1/2026#)  ' January
Call GenerateObligations("Monthly", #2/1/2026#)  ' February  
Call GenerateObligations("Monthly", #3/1/2026#)  ' March

' They'll all show as OVERDUE
' Then pay them:
Call RecordExpensePayment(1, 1000, 1, "Late Jan payment")
Call RecordExpensePayment(2, 1000, 1, "Late Feb payment")
Call RecordExpensePayment(3, 1000, 1, "Late Mar payment")

' Status changes to PAID for each
```

---

## Key Questions Answered

### Q: When should I run GenerateObligations?

**A:** Depends on your preference:

**Option 1: Start of each month** (recommended)
```vb
' January 1: Generate February obligations
' February 1: Generate March obligations
' etc.
```

**Option 2: End of current month**
```vb
' January 31: Generate February obligations
```

**Option 3: Anytime you want**
```vb
' Can run it multiple times - won't create duplicates
' System checks if obligation already exists
```

### Q: Can I generate obligations for the future?

**A:** YES! You can generate months in advance:

```vb
' It's December 2025, generate all of 2026
For i = 1 To 12
    Call GenerateObligations("Monthly", DateSerial(2026, i, 1))
Next i

' Result: 12 obligations for all of 2026
```

### Q: What if I delete an obligation by accident?

**A:** Just regenerate it:

```vb
' Generate the specific month again
Call GenerateObligations("Monthly", #3/1/2026#)

' System will recreate the obligation
```

### Q: Can I change an obligation after it's created?

**A:** YES, but limited:

```vb
' You can update:
Call UpdateObligation( _
    obligationID:=15, _
    dueDate:=#1/5/2026#, _      ' Change due date
    amountDue:=1200, _          ' Change amount
    description:="Updated" _
)

' You CANNOT change which expense it's for
' You CAN delete it and create a new one
```

### Q: What if I paid but forgot to record it?

**A:** Record the payment retroactively:

```vb
' Obligation shows OVERDUE
' But you actually paid it on time

Call RecordExpensePayment( _
    obligationID:=15, _
    paymentAmount:=1000, _
    paymentMethodID:=1, _
    referenceNum:="Late entry - paid on time" _
)

' Status changes to PAID
' Payment date is recorded
```

---

## Summary: The Complete Picture

```
╔════════════════════════════════════════════════════════════════╗
║              OBLIGATIONS: THE CENTRAL CONCEPT                  ║
╚════════════════════════════════════════════════════════════════╝

An obligation is a DATABASE RECORD that represents:
  "A bill of [amount] must be paid by [date]"

Obligations are created BEFORE you pay them
They exist to:
  ✓ Track what needs to be paid
  ✓ Track when it's due  
  ✓ Track if you've paid it
  ✓ Enable prepayment allocation
  ✓ Provide payment history
  ✓ Generate reports

═══════════════════════════════════════════════════════════════

THE WORKFLOW:

1. SETUP (once)
   → Define expense items
   → Set rates
   → Create recurrence patterns

2. GENERATE OBLIGATIONS (monthly/weekly/as needed)
   → System creates "bills" automatically
   → Or you create them manually

3. AUTO-ALLOCATE (after generation)
   → System applies prepayments if available

4. PAY (when due)
   → Record regular payments
   → Or record prepayments for future

5. UPDATE STATUS (daily)
   → System marks obligations as paid/overdue/etc.

═══════════════════════════════════════════════════════════════

HISTORICAL DATA:
  → Use targetDate parameter in GenerateObligations()
  → Generate past obligations then mark them paid
  → Or skip history and start from today

KEY RULE:
  → Generate obligations FIRST
  → Pay them SECOND
  → This maintains complete tracking
╚════════════════════════════════════════════════════════════════╝
```

---

## Function Quick Reference

| Function | Purpose | Example |
|----------|---------|---------|
| `CreateExpenseItem()` | Define new expense | Setup phase |
| `AddExpenseRate()` | Set/change rate | Setup or rate change |
| `CreateRecurrencePattern()` | Define repetition | Setup for recurring |
| `GenerateObligations(type, date)` | Create obligations | Monthly/weekly |
| `GenerateHistoricalObligations()` | Bulk past obligations | Initial setup |
| `CreateManualObligation()` | One-time obligation | Irregular expenses |
| `RecordExpensePayment()` | Pay obligation | When making payment |
| `RecordPrepayment()` | Pay in advance | When prepaying |
| `AutoAllocatePrepayments()` | Apply credits | After generating |
| `UpdateAllPaymentStatuses()` | Refresh status | Daily maintenance |
| `UpdateObligation()` | Modify obligation | Corrections |
| `DeleteObligation()` | Remove obligation | Mistakes only |
| `RunDailyMaintenance()` | Complete daily tasks | Once per day |
| `GenerateFinancialSummary()` | View totals | Reporting |─┐
│                    EXPENSE MANAGEMENT SYSTEM                     │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ↓
        ┌─────────────────────────────────────────┐
        │        EXPENSE CLASSIFICATION           │
        └─────────────────────────────────────────┘
                      │
         ┌────────────┴────────────┐
         ↓                          ↓
┌─────────────────┐        ┌─────────────────┐
│ EXPENSE TYPES   │        │ LIABILITY TYPES │
│ - Utilities     │        │ - Short Term    │
│ - Rent          │        │ - Long Term     │
│ - Salaries      │        │ - Bank Loans    │
│ - Maintenance   │        │ - Credit        │
└────────┬────────┘        └────────┬────────┘
         │                          │
         ↓                          ↓
┌─────────────────┐        ┌─────────────────┐
│ EXPENSE ITEMS   │        │ LIABILITY ITEMS │
│ - Office Rent   │        │ - Bank Loan A   │
│ - Electric Bill │        │ - Supplier Debt │
└────────┬────────┘        └────────┬────────┘
         │                          │
         ↓                          │
┌─────────────────┐                │
│ EXPENSE RATES   │                │
│ Track changes   │                │
│ over time       │                │
└────────┬────────┘                │
         │                          │
         ↓                          │
┌─────────────────┐                │
│ RECURRENCE      │                │
│ PATTERNS        │                │
│ Define when     │                │
│ bills repeat    │                │
└────────┬────────┘                │
         │                          │
         └──────────┬───────────────┘
                    ↓
         ┌─────────────────────┐
         │  PAYMENT OBLIGATIONS │ ← THE CORE TABLE
         │  "Bills To Be Paid"  │
         └──────────┬───────────┘
                    │
         ┌──────────┴──────────┐
         ↓                     ↓
┌─────────────────┐   ┌─────────────────┐
│   PAYMENTS      │   │  PREPAYMENTS    │
│ Actual money    │   │ Payment credits │
│ paid            │   │ for future use  │
└─────────────────┘   └────────┬────────┘
                               │
                               ↓
                      ┌─────────────────┐
                      │ PAYMENT         │
                      │ ALLOCATIONS     │
                      │ Apply credits   │
                      │ to obligations  │
                      └─────────────────┘
```

### Monthly Recurring Expense Flow - Complete Picture

```
┌────────────────────────────────────────────────────────────────┐
│ PHASE 1: SETUP (One-time, at the beginning)                   │
└────────────────────────────────────────────────────────────────┘

    Create Expense Item
           ↓
    Set Initial Rate
           ↓
    Create Recurrence Pattern
           ↓
    ┌──────────────────────────────┐
    │ System is Ready!             │
    │ No obligations yet           │
    └──────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│ PHASE 2: OBLIGATION GENERATION (Monthly, or on-demand)        │
└────────────────────────────────────────────────────────────────┘

    Run: GenerateObligations("Monthly")
           ↓
    System checks:
    - Which expense items have active monthly patterns?
    - What's the current rate for each?
    - What's the due date based on the pattern?
    - Does this obligation already exist?
           ↓
    If obligation doesn't exist:
           ↓
    CREATE NEW OBLIGATION
    ┌──────────────────────────────┐
    │ Obligation ID: 15            │
    │ Expense: Office Rent         │
    │ Due Date: January 1, 2026    │
    │ Amount Due: $1,000           │
    │ Amount Paid: $0              │
    │ Prepayment Applied: $0       │
    │ Balance: $1,000              │
    │ Status: PENDING              │
    └──────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│ PHASE 3: AUTO-ALLOCATION (Runs after generation)              │
└────────────────────────────────────────────────────────────────┘

    Run: AutoAllocatePrepayments()
           ↓
    System checks:
    - Are there any PENDING obligations?
    - Is there available prepayment for this expense?
           ↓
    IF prepayment exists:
           ↓
    ALLOCATE PREPAYMENT
    ┌──────────────────────────────┐
    │ Find prepayment for Rent     │
    │ Remaining: $3,000            │
    │ Apply $1,000 to obligation   │
    └──────────────────────────────┘
           ↓
    UPDATE OBLIGATION
    ┌──────────────────────────────┐
    │ Prepayment Applied: $1,000   │
    │ Balance: $0                  │
    │ Status: PREPAID ✓            │
    └──────────────────────────────┘
           ↓
    UPDATE PREPAYMENT
    ┌──────────────────────────────┐
    │ Amount Utilized: $1,000      │
    │ Amount Remaining: $2,000     │
    └──────────────────────────────┘

┌────────────────────────────────────────────────────────────────