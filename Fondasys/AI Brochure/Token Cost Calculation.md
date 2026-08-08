# AI Agent Cost Report · 1 Run - First Test

**Pipeline:** Document Analyzer → Filler Prompt → Designer
## Summary

|Amount|
|---|---|
|Pre-existing Balance|$6.70|
|This Run Cost (all steps)|$0.33|
|This Run Cost (valid steps only)|$0.30|
|**Final Cumulative Total**|**$7.03**|

> **Note:** The $6.70 starting balance is from prior runs and is not part of this test's per-step costs. Designer step cost of **$0.12** was back-derived: $7.03 − $6.91 = $0.12.

## Step-by-Step Breakdown

|Step|Model|Input Tokens|Output Tokens|Total Tokens|Step Cost|Running Total|
|---|---|--:|--:|--:|--:|--:|
|Prior Balance|—|—|—|—|—|$6.70|
|Document Analyzer|claude-opus-4-6|22,985|795|23,780|$0.14|$6.84|
|Filler Prompt _(invalid)_|claude-sonnet-4-20250514|1,978|1,499|3,477|$0.03|$6.87|
|Filler Prompt|claude-sonnet-4-20250514|2,783|2,171|4,954|$0.04|$6.91|
|Designer _(*derived)_|claude-sonnet-4-6|3,233|7,241|10,474|$0.12|$7.03|
|**Run Total**||**30,979**|**11,706**|**42,685**|**$0.33**|**$7.03**|

## Token Breakdown

|Step|Input|Output|I/O Ratio|% of Run Tokens|
|---|--:|--:|--:|--:|
|Document Analyzer|22,985|795|28.9 : 1|55.7%|
|Filler Prompt _(invalid)_|1,978|1,499|1.3 : 1|8.1%|
|Filler Prompt|2,783|2,171|1.3 : 1|11.6%|
|Designer|3,233|7,241|0.4 : 1|24.5%|
|**Total**|**30,979**|**11,706**|**2.6 : 1**|**100%**|
## Cost Distribution (valid steps only)

| Step                |      Cost |    Share |
| ------------------- | --------: | -------: |
| Document Analyzer   |     $0.14 |    46.7% |
| Filler Prompt       |     $0.04 |    13.3% |
| Designer            |     $0.12 |    40.0% |
| **Valid Run Total** | **$0.30** | **100%** |
_* Designer cost back-derived: $7.03 − $6.91 = $0.12_

## Note
The result of the PDF from designer a bit off the footer didn't have space
![[Pasted image 20260304114017.png]]

# AI Agent Cost Report · 1 Run - Second Test


---


# 12 March 2026

# Test One
Base Total Cost: $7.16

Analzyer document (Opus 4-6):
Input tokens: 22856
Output Token: 791
Cost: $0.14

Total Token Cost: $7.30

Designer (Sonnet 4-6)
First run Fail because timeout
cost: $0.34

Total token cost: $7.64

Designer (Sonnet 4-6)
Input Token: 9194
Output Token: 7253
Cost: $0.13

Total token cost: $7.77

Result: table specification font a bit off


# Test Two
Base Total Cost: $7.77

Designer (Sonnet 4-6)
Input Token: 9590
Output Token: 6752
Cost: $0.13

Total Token Cost: $7.90

Fail to follow instructions, in the footer has overlap content


# Test Three
Base Total Cost: $7.90

Designer (Sonnet 4-6 + without system prompt)
Fail because timeout
Cost: $0.35

Total Token Cost: $8.25

# Test Four
Base Total Cost: $8.25

Designer (sonnet 4-6 + without sytem prompt + max tokens 30k)
Fail because Timeout
Cost: $0.39

Total Cost: $8.59


# Test Five
Base total cost: $8.59

Designer (sonnet 4-6 + without system prompt + max token 50k + using http node instead of anthropic node and thinking adaptive with high effort)
Cost:

Total Cost: 
FAILED IT JUST GIVE ME THE THINKING.


# TEST SIX

---

# Test Analyzer Document
Model Opus 4-6

## Test D1
Base Total Token Cost: $11.99
Input Token:  22898
Ouput Token: 21532
Cost: $0.66

Total Token Cost: $12.65
