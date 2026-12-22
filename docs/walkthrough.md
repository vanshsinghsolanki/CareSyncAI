# CareSync AI walkthrough

[Back to the project](../README.md) · [Local setup](../README.md#run-locally) · [Synthetic discharge summary](../demo_data/sample_discharge_summary.pdf)

The goal is to trace one line of a document all the way to an exported calendar event. Use the bundled fictional record and a fresh demo profile so earlier uploads do not duplicate the tasks.

## Start with the source

1. Start the local server and open [the application](http://127.0.0.1:8000).
2. On a new database, choose **Register** and select **Family Caregiver**. Use fictional details and a password reserved for this local demo. For a returning account, choose **Sign In**.
3. Select **+ Upload Document** and keep **Inpatient Hospital Discharge Summary** selected. Pick `demo_data/sample_discharge_summary.pdf`, review the consent checkbox and select **Upload & Extract Health Tasks**.

The review screen shows the draft cards beside the rendered page. Each card includes a quotation you can compare with the PDF.

## Inspect a draft before approving it

Find **Tab Wysolone** in the sample. The source line omits the dose and frequency. The extractor leaves those fields empty and marks the draft `FLAGGED_AMBIGUOUS`. Leave this item pending.

Check **FOLLOW-UP CLINIC APPOINTMENTS** on the PDF. The extractor skips this heading and creates separate tasks for the visits listed below it.

## Turn a relative date into a calendar event

Find the line containing **Serum Creatinine & Electrolytes**. The words “in 2 weeks” identify an interval. They do not identify the day the interval starts.

1. Select **Set Anchor Date** on that card.
2. Check the discharge date in the sample and enter **25 October 2026**. Set **Interval Days** to **14**.
3. Select **Calculate & Approve Date**. Return to **Timeline** and choose **Approved Timeline**. The example should now show **8 November 2026**.

![The sample discharge date plus 14 days gives a follow-up on 8 November 2026](images/follow-up.png)

To check editing after approval, select **Edit** on the approved task, add a short note to its description and select **Save Changes**. Refresh the page and reopen **Approved Timeline** to confirm the change and the date.

Select **Export .ICS** before marking the task complete. Open the downloaded file in a text editor and look for `DTSTART;VALUE=DATE:20261108`. This confirms the date without adding a fictional appointment to your personal calendar.

## Check two appointments at the same time

Choose **All Tasks**. The Diabetes Clinic and Dietician OPD entries both specify 10 November 2026 at 10 AM. Inspect the source for each card. The warning highlights the overlap and leaves the decision to the reviewer.

To finish the demo, mark the approved lab task complete and find it under **Completed History**. You can also open **Patient Reports** to inspect the document list or ask the assistant “What appointments are recorded?” to see its keyword-based response.

## If something looks wrong

| Symptom | Check |
| :--- | :--- |
| The prefilled login fails | Register a fictional user on the new database first. |
| The browser cannot reach the app | Keep Uvicorn running and check [the health endpoint](http://127.0.0.1:8000/health). |
| The calendar has no events | Confirm the task has both a due date and the status `APPROVED`. Pending, rejected and completed tasks are excluded. |
| A scan has no readable text | Try the supplied digital PDF first. Image OCR requires the Tesseract executable as well as the Python package. |
