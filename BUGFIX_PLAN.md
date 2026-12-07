# Bug Fix Plan

**Status Note:** Issues #1, #2, #4, and #5 have already been fixed in previous sessions.

---

## CRITICAL

### #3 - Leap year date drift on year-forwarding
- **File/Line:** `store.ts:343-347`
- **Description:** Day-offsets from Jan 1 shift by 1 day for all dates after Feb 28 when crossing a leap/non-leap year boundary. This causes dates to drift when forwarding to the next year if the source and target years have different leap statuses.
- **Suggested Fix:** Convert offsets to month/day pairs instead of raw day counts, or adjust offsets for the target year's leap status before applying them.

### #6 - 2026 Independence Day holidays off by one
- **File/Line:** `holidays.ts:59-60`
- **Description:** July 4, 2026 is a Saturday, but the code marks day offsets 702/703 instead of 703/704. This is inconsistent with the entries for 2024 and 2025.
- **Suggested Fix:** Change to `703: "Independence Day (Observed)"` and `704: "Independence Day"`.

---

## MEDIUM

### #7 - `addPTOEntry` range dedup never matches multi-day entries
- **File/Line:** `store.ts:631-632`
- **Description:** The deduplication filter compares full entry spans to single-day ranges, so it never matches. Duplicate ranges accumulate when the same PTO entry is added multiple times.
- **Suggested Fix:** Filter out individual day ranges that fall within the PTO entry's date span, rather than only exact matches.

### #8 - Holiday validation only checks start/end dates
- **File/Line:** `store.ts:587-589`
- **Description:** Holiday validation only verifies that holidays exist on the start and end dates of a multi-day range. Holidays in the interior of the range pass validation silently without being checked.
- **Suggested Fix:** Check all dates within the range for holidays, or at minimum warn the user when interior holidays are detected.

### #9 - Restored PTO entry ID collisions
- **File/Line:** `store.ts:96,391`
- **Description:** Restored PTO entry IDs are generated as `${sd}-${ed}-restored`. Two half-day entries on the same date will generate identical IDs, causing collisions.
- **Suggested Fix:** Include an index or nanoid in the restored ID format to ensure uniqueness.

### #10 - DateCell memo comparator ignores rangeStyles content
- **File/Line:** `Calendar.tsx:92-102`
- **Description:** The memo comparator only checks the `.length` property of rangeStyles, not the actual color values. This can cause missing re-renders when colors change.
- **Suggested Fix:** Add JSON.stringify comparison for rangeStyles content, similar to how gradientStyle is already compared.

### #12 - Duplicate groups in dateInfoMap
- **File/Line:** `Calendar.tsx:178-199`
- **Description:** There is no deduplication logic when building the groups array in dateInfoMap. The same group is pushed once for each overlapping range, resulting in duplicates.
- **Suggested Fix:** Check `existing.groups.some(g => g.id === group.id)` before pushing a new group to the array.

### #14 - Holiday fallback returns 2025 data for 2027+
- **File/Line:** `holidays.ts:77-84`
- **Description:** The `getHolidaysForYear` function returns 2025 holiday data as a fallback for any year not explicitly defined (including 2027 and beyond), leading to incorrect holidays for future years.
- **Suggested Fix:** Add 2027 data to the holidays object, or implement algorithmic computation for moveable holidays (e.g., Thanksgiving, Easter) to support arbitrary years.

### #15 - PTO edit preview not shown / formula wrong
- **File/Line:** `PTOSelectionModal.tsx:142-149`
- **Description:** The preview is hidden when editing an existing PTO entry. Additionally, the formula for remaining hours is incorrect; it should account for the hours being replaced.
- **Suggested Fix:** Show the preview when editing, and use the formula `remainingHours + existingEntry.totalHours - selectedHours`.

### #16 - ShareModal timer not cleaned up
- **File/Line:** `ShareModal.tsx:23-31`
- **Description:** A setTimeout is set in the ShareModal component but never cancelled on unmount, potentially causing memory leaks or side effects after the component is removed.
- **Suggested Fix:** Store the timer ID in a ref and clear it in the useEffect cleanup function.

### #18 - new Date(isoString) timezone bug in exports
- **File/Line:** `ptoExport.ts:100-102, 191, 232-233`
- **Description:** Using `new Date(isoString)` parses the string as UTC midnight, which shows the wrong date in US timezones. This causes exported PTO data to display incorrect dates.
- **Suggested Fix:** Use the `parseISO` function from the date-fns library instead of the native Date constructor.

---

## Notes for Future Sessions

- Prioritize CRITICAL issues first, as they affect core functionality.
- MEDIUM issues should be addressed in subsequent sessions based on impact and user reports.
- When fixing leap year drift (#3), consider adding test cases for February dates across multiple years.
- For holiday-related fixes (#6, #14), verify against official US federal holiday calendars.
