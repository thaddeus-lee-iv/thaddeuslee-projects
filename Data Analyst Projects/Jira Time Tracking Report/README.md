# Jira Time Tracking Report

A **Power BI dashboard for reviewing Jira worklogs by project, author, and date**. Python retrieves Jira Cloud issues and worklogs, Power Query shapes the data into a five-table semantic model, and DAX drives weekly targets and an inline SVG progress indicator inside a **New Card** visual.

**Stack:** Jira REST API v3 | Python (`requests`, `pandas`) | Power Query M | DAX | Power BI | SVG

![Jira Worklogs dashboard showing weekly targets, hours by project, and an author-by-date matrix](JIraWorklog.JPG)

## Project files

| File | Purpose |
| --- | --- |
| [Jira Time Tracking Report.pbix](Jira%20Time%20Tracking%20Report.pbix) | Saved report, semantic model, embedded Python/Power Query, DAX, and Desktop/Mobile layouts. |
| [JIraWorklog.JPG](JIraWorklog.JPG) | Desktop screenshot of the **Work Logs** page. |
| [Three custom SVG templates](#custom-power-bi-background-templates) | Reusable report backgrounds stored in the parent folder. |

> **Snapshot and refresh:** the saved report and screenshot use synthetic, zero-PII Jira sample data (`Project1`, `SecondProject`) with placeholder Power Query parameters and no live credentials. The embedded Python uses a legacy Jira search endpoint; refreshing against your own site requires Jira Cloud access and the API migration described under [Opening and refreshing](#opening-and-refreshing).

## Data pipeline

```mermaid
flowchart LR
    J["Jira Cloud REST API"] -->|"Python.Execute: requests + pandas"| S["mergedIssuesAndWorklogsDF (hidden)"]
    S -->|"Power Query transformations"| C["CombineData"]
    C -->|"Current and previous week at refresh"| L["CombineDataLTD"]
    D["Date Table"] -->|"1-to-many date relationship"| C
    T["WorkLogTargets"] -.->|"DAX target measures; no relationship"| C
```

The Power Query staging query runs Python through `Python.Execute`:

1. A `ParameterTable` passes `JIRA_BASE_URL`, `JIRA_EMAIL`, and `JIRA_API_KEY` into Python as the `dataset` DataFrame. Inside that table, the email row is named `EMAIL`.
2. Python searches for issues, requesting summary, status, assignee, reporter, creation/update dates, issue type, project, and cumulative time spent.
3. It retrieves each issue's worklogs through `GET /rest/api/3/issue/{key}/worklog`, with pagination.
4. `pd.json_normalize` flattens the JSON, issue `id` becomes `issueId`, and timestamps are formatted as `YYYY-MM-DD HH:MM:SS`.
5. `pd.merge(..., on="issueId", how="left")` produces `mergedIssuesAndWorklogsDF`: one row per worklog, retaining a row for issues with no worklogs.

The Python code is embedded in the report rather than provided as a separate script.

## Five-table semantic model

| Table | Source and purpose |
| --- | --- |
| `mergedIssuesAndWorklogsDF` | **Hidden staging table** containing the flattened, merged issue/worklog data (91 columns in the saved model). |
| `CombineData` | **Reporting fact table**, derived from staging. Removes API metadata and selected account/avatar fields, renames columns, converts types, and adds `TimeSpendInMinutes`, `TimeSpendInHours`, and the date-only `WorkLogDateStarted`. |
| `CombineDataLTD` | Reference to `CombineData`, filtered with `Date.IsInPreviousWeek` or `Date.IsInCurrentWeek` on `WorkLogDateStarted`. This refresh-time subset is not used by the saved visuals and has no relationship to `Date Table`. |
| `Date Table` | Marked date table built with `ADDCOLUMNS(CALENDARAUTO(), ...)`, adding year, month, quarter, week, weekday, and year-month attributes. |
| `WorkLogTargets` | Entered targets with `Type`, `Daily`, and calculated `Weekly = [Daily] * 5`: hours **6.5 / 32.5**, minutes **390 / 1,950**, and seconds **23,400 / 117,000**. |

**Reporting relationship:** `'Date Table'[Date]` (one) filters `CombineData[WorkLogDateStarted]` (many), in a single direction. `WorkLogTargets` supplies measures without a physical relationship. Power BI's hidden auto-date/time helper tables are additional to these five project tables.

### Target and KPI measures

| Measure | Calculation |
| --- | --- |
| `WeeklyTargetInHours` / `WeeklyTargetInMinutes` | Maximum `Weekly` value filtered to the appropriate target type. |
| `AllWeeklyTargetInHours` | Weekly hours target multiplied by `DISTINCTCOUNT(CombineData[WorkLogAuthorEmail])` in the current filter context. |
| `PercentWorkLoggedOfTotal` | Logged hours divided by `AllWeeklyTargetInHours`. |
| `KPI, TestWorkLogged` | Logged hours divided by **40 hours per distinct author**; formats a percentage with a check/cross indicator at **80% utilization**. |
| `SVG 100% Stacked Bar Chart` | Returns an SVG data URI used as a New Card image, detailed below. |

The author count comes from the filtered worklog data, not a separate team roster.

## Inline DAX SVG in a New Card

The **WorkLogs Created** New Card (`cardVisual`) binds **Image > Image URL** to `WorkLogTargets[SVG 100% Stacked Bar Chart]`, with the image positioned at the bottom. It draws a gradient progress bar without a separate custom visual. The other three cards retain the same binding, but their images are turned off.

The saved measure below is reformatted, with only explanatory SVG comments removed:

```dax
SVG 100% Stacked Bar Chart =
VAR _goal = 0.8
VAR totalhourslogged = CALCULATE(SUM(CombineData[TimeSpendInHours]))
VAR maxhours = 40 * CALCULATE(DISTINCTCOUNT(CombineData[WorkLogAuthorEmail]))
VAR _value = DIVIDE(totalhourslogged, maxhours)
VAR _to_goal = DIVIDE(_value, _goal)
VAR _Adjusted_Width = _to_goal * 260
VAR _Color_Lower_gradient = IF(_to_goal >= 0.8, "#C6E3FF", "#F7C7D0")
VAR _Color_Upper_gradient = IF(_to_goal >= 0.8, "#118DFF", "#DC143C")
VAR _Result =
"data:image/svg+xml;utf8, <svg width='300' height='30' xmlns='http://www.w3.org/2000/svg'>
  <linearGradient id='grad1' x1='0%' y1='0%' x2='100%' y2='0%'>
    <stop offset='0%' style='stop-color:" & _Color_Lower_gradient & ";stop-opacity:1' />
    <stop offset='" & FORMAT(_to_goal, "0%") & "' style='stop-color:" & _Color_Upper_gradient & ";stop-opacity:1' />
  </linearGradient>
  <rect x='0' y='7.5' width='260' height='15' rx='7' ry='7' fill='#cccccc' />
  <rect x='0' y='7.5' width='" & FORMAT(_Adjusted_Width, "0") & "' height='15' rx='7' ry='7' fill='url(#grad1)' />
  <line x1='" & 260 * 0.8 & "' y1='2.5' x2='" & 260 * 0.8 & "' y2='27.5' stroke='black' stroke-dasharray='5,5' />
</svg>"
RETURN _Result
```

**Reading the saved behavior:**

- The gray track is 260 px wide. The fill width is `260 * (utilization / 0.8)`, and is not capped at the track width.
- The dashed marker is at 208 px (80% of the track). The gradient changes from pink/crimson to light/blue when `utilization / 0.8 >= 0.8`, equivalent to **64% utilization**.
- The text KPI switches at **80% utilization**, while the weekly target label uses **32.5 hours per author**. These are distinct calculations, not a single shared threshold.

**Screenshot example:** two authors give a target label of `2 * 32.5 = 65.00` hours. The `50.00` logged hours give `50 / (2 * 40) = 62.5%` utilization. The bar fills about 78% of its track and remains red, just short of the dashed marker.

## Desktop and Mobile layouts

The main **Work Logs** page uses a **1280 x 720 Desktop canvas**, an embedded custom PNG background, and a theme based on `CY24SU10`:

- Date, project, and worklog-author slicers; the screenshot uses **This week**.
- Four New Cards: **WorkLogs Created**, **Projects Logged**, **Issues Logged**, and **Most Recent Issue Logged**.
- Stacked bar chart: hours logged by project, split by worklog author.
- Matrix: author and issue rows, date/day columns, and summed hours.

Its separate **Mobile (phone) layout** arranges **8 of the 9 visuals** within a 324 px-wide layout: full-width date slicer, project/author slicers side by side, three KPI cards in a two-column grid, then the stacked bar chart and matrix. **Most Recent Issue Logged** is Desktop-only.

A secondary **Page 1** (600 x 400) contains an issue-detail table with issue key/title/type, assignee, reporter, and cumulative issue time spent. It has no phone layout.

## Custom Power BI background templates

These three SVG assets are reusable designs in the parent folder. They are **separate from the PNG background embedded in this report**.

| Template | Preview | Design |
| --- | --- | --- |
| [PBI Template.svg](../PBI%20Template.svg) | <img src="../PBI%20Template.svg" width="220" alt="Charcoal and crimson Power BI background with KPI tiles"> | 1920 x 1080. Charcoal canvas, crimson gradient sidebar, four KPI tiles, a tall side panel, and a wide bottom panel. |
| [PBI Template 2.svg](../PBI%20Template%202.svg) | <img src="../PBI%20Template%202.svg" width="220" alt="Charcoal and crimson Power BI background with two top panels"> | 1920 x 1080. Matching palette with two top panels and a wide bottom panel. |
| [PBI Template (1).svg](../PBI%20Template%20%281%29.svg) | <img src="../PBI%20Template%20%281%29.svg" width="220" alt="Light Power BI background with a teal sidebar and rounded panels"> | 1920 x 1096. Light canvas, rounded teal gradient sidebar, two top panels, and a wide bottom panel. |

To reuse a template, export it to PNG if needed and select it under **Format > Canvas background > Image**. Set **Image fit: Fit** and **Transparency: 0%**, matching this report's background settings, then place visuals over the panels.

## Opening and refreshing

Open the [PBIX](Jira%20Time%20Tracking%20Report.pbix) in **Power BI Desktop** to inspect the saved data, queries, measures, and layouts without refreshing.

For a refresh against your own Jira Cloud site:

1. Install Python with `pandas` and `requests`, then select that interpreter under **File > Options and settings > Options > Python scripting**.
2. In a **private local copy**, configure `JIRA_BASE_URL` (a site hostname such as `your-site.atlassian.net`), `JIRA_EMAIL`, and `JIRA_API_KEY` under **Transform data > Manage parameters**, using an account permitted to read the relevant issues and worklogs.
3. Update the embedded issue-search code before refreshing. The saved `GET /rest/api/3/search` endpoint is deprecated and being removed ([Atlassian CHANGE-2046](https://developer.atlassian.com/changelog/#CHANGE-2046)). Its replacement, `GET /rest/api/3/search/jql`, requires bounded JQL and token-based pagination (`nextPageToken`/`isLast`) rather than the saved search offset loop. Keep the explicit issue-field selection; changing only the URL is insufficient.
4. Confirm that the returned flattened columns match the downstream Power Query steps, then refresh and check the results.

The saved PBIX is distributed as a self-contained snapshot; live Jira Cloud refresh requires completing the `/rest/api/3/search/jql` migration above.

> **Before sharing a refreshed copy:** Power Query parameters are not secret storage. Remove your API credentials from the PBIX and inspect its cached data for names, emails, and other private information before publishing. Never commit real tokens or raw exports. If a token is ever published, revoke it through [Atlassian API token settings](https://id.atlassian.com/manage-profile/security/api-tokens); deleting it from the latest file does not remove it from Git history.

## Skills demonstrated

REST API ingestion and pagination; Python JSON normalization and joins; Power Query transformations; fact/date modeling; filter-aware DAX targets; SVG-in-DAX visual design; Desktop/Mobile report composition; reusable dashboard backgrounds.
