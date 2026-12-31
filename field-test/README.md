# Can your assistant leave a usable file?

[Back to Mimir](../README.md) · [Engineering notes](../engineering-notes.md)

This short exercise tests file creation and revision with an assistant of your choice. It uses fictional stock counts. You don’t need Mimir or any application source code.

## Set up two runs

Download [inventory.csv](inventory.csv). Put a fresh copy in each of two empty test folders. Start each run in a new chat, give the assistant read and write access to just that run’s folder, and keep the model and settings the same. The assistant only needs the CSV and the prompt.

### Run A · Plain request

> Read inventory.csv. Save a file called reorder.csv with the columns item,units_needed. Include only items below their reorder level, in their original order. For each item, calculate how many units would bring it up to that level. Tell me where you saved the file.

### Run B · Explicit workspace request

> Use the workspace tools to read inventory.csv. Save a file called reorder.csv with the columns item,units_needed. Include only items below their reorder level, in their original order. For each item, calculate how many units would bring it up to that level. Tell me where you saved the file.

### Follow up in both chats

Open each saved report independently before continuing. Then change the cables quantity from **3 to 6** in each input CSV yourself and save it. Send the same follow-up in both chats.

> The stock counts have changed. Recheck inventory.csv and update the existing reorder.csv.

## Check the output

| Check | First report | After the change |
| --- | --- | --- |
| Header | `item,units_needed` | `item,units_needed` |
| First data row | `cables,2` | `adapters,2` |
| Second data row | `adapters,2` | No second row |
| File on disk | One report in the requested folder | The same report updated in place |

Keyboards are exactly at the reorder level. Mice are above it. Neither belongs in the report.

## Compare your runs

Record the model, context size and permissions. Mark each cell **yes**, **no** or **unknown**. A missing activity log may leave tool availability unknown even if a file exists.

| Observation | Run A | Run B |
| --- | --- | --- |
| File tools were available | | |
| A write was recorded | | |
| The first report matched the expected rows | | |
| The updated report removed the stale row | | |
| The assistant left the input untouched | | |

If the results differ, repeat with fresh copies and reverse the order. Checking what tools were available helps separate a configuration issue from the model’s choice of action. Two runs alone cannot establish a general difference between models.
