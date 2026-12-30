# sor2pdfWEB code review

**29 December 2026 · [mvtaylor/sor2pdfWEB at 0b1e384](https://github.com/mvtaylor/sor2pdfWEB/tree/0b1e384cc024892afd959a2f3b7140af4a0fdad9)**

**Fix the reported measurements before relying on the PDF for field work.** In one printed report, the span was 0.000 m and event 11 was marked as the fiber end at 42,131.302 m. In another, I could print a slope calculated from a different file. Both reports passed through the normal print layout.

The separation between binary reading, translation, derived measurements and DOM rendering is useful here. Keep those boundaries. Resolve the physical quantities in the reader and translation layers, then bind the chart, summary, filename and print action to a single report instance.

## Report correctness

### 1. High · Span length follows reflectance instead of the measured endpoints

[sor-reader.ts L98–111](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor-reader.ts#L98-L111) · [translation.ts L300–304](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor/translation.ts#L300-L304) · [translation.ts L311–335](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor/translation.ts#L311-L335)

`findSpanLength()` selects the numerically largest reflection value among events classified as reflective. A 0 dB launch entry wins over negative values. The code ignores its own `endOfFiber` flag and the loss measurement boundaries. If no reflective event exists, it falls back to the last event, which can come after the marked end.

In these five recordings, the loss measurement starts at zero and the reported span disagrees with both the fiber-end event and the loss finish. All distances are in meters.

| Recording | Reported span | Event marked as fiber end | Loss finish |
| --- | ---: | ---: | ---: |
| [Issue 14](https://github.com/mjuenema/otdrparser/blob/850794215ddba1581541c86f939454461db34d53/tests/issue14.sor) | 0.000 | 42,131.302 | 42,131.302 |
| [Issue 15b](https://github.com/mjuenema/otdrparser/blob/850794215ddba1581541c86f939454461db34d53/tests/issue15b.sor) | 0.000 | 42,141.500 | 42,141.500 |
| [EXFO MaxTester 730C](https://github.com/mjuenema/otdrparser/blob/850794215ddba1581541c86f939454461db34d53/tests/example2-exfo-maxtester730c.sor) | 150.315 | 3,739.225 | 3,739.225 |
| [EXFO RTU2](https://github.com/mjuenema/otdrparser/blob/850794215ddba1581541c86f939454461db34d53/tests/example5-exfo-rtu2ftbx735c-sm7r-ea-hrd.sor) | 536.704 | 15.307 | 15.307 |
| [Noyes OFL280](https://github.com/mjuenema/otdrparser/blob/850794215ddba1581541c86f939454461db34d53/tests/example1-noyes-ofl280.sor) | 0.000 | 3,734.423 | 3,734.566 |

On the EXFO MaxTester recording, event 3 marks the end and events 4–6 follow it. Picking the last event would change the answer to 7,501.777 m and still be wrong.

**Recommendation.** For a span paired with the reported loss, use the difference between valid loss finish and start positions. For distance to the fiber end, use the marked event in the chosen coordinate system. Label the two separately when they differ. Handle missing, ambiguous or placeholder boundaries explicitly. Rename the internal `spanLength_km` field and matching DOM ID to reflect meters. The visible label already says meters.

### 2. High · Event markers can point at the wrong trace samples

[translation.ts L283–297](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor/translation.ts#L283-L297) · [translation.ts L341–373](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor/translation.ts#L341-L373) · [sor-reader.ts L26–40](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor-reader.ts#L26-L40)

The chart starts at `i * sampleSpacing_m` regardless of acquisition or user offset. Event positions are converted separately, then the nearest sample is chosen as though both origins were the same.

In [the 1310 nm EXFO recording](https://github.com/mjuenema/otdrparser/blob/850794215ddba1581541c86f939454461db34d53/tests/example4-exfo-ftb4ftbx730c-mfdgainer-1310nm.sor), the final event's **peak marker** is 3,631.519 m. The corresponding trace peak plots at 3,783.119 m. The 151.600 m difference agrees with the recorded user offset of 151.602 m to within one sample. In [a second recording](https://github.com/mjuenema/otdrparser/blob/850794215ddba1581541c86f939454461db34d53/tests/sample1310_lowDR.sor), the difference is 7.472 m with a −7.459 m acquisition offset and no user offset.

**Recommendation.** Choose one origin for the graph and convert sample positions, events and manual markers into it exactly once. Preserve the raw offsets. Use a zero-offset control plus these two recordings and require alignment within one sample. Verify vendor conventions before applying a universal correction, especially when a front-panel offset is also present. Compare peaks with peak markers, since an event's start can precede its peak.

### 3. High · Markers and slope can survive the report they belong to

[Sor2Pdf.astro L146–180](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/components/Sor2Pdf.astro#L146-L180) · [Sor2Pdf.astro L200–210](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/components/Sor2Pdf.astro#L200-L210) · [convert.ts L60–94](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/convert.ts#L60-L94) · [convert.ts L134–140](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/convert.ts#L134-L140) · [sor-reader.ts L177–195](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor-reader.ts#L177-L195)

The component creates one marker array. Destroying the chart leaves that array intact. A new chart starts with no visible annotations, but its click handler still sees two markers and rejects new ones. Clearing markers also leaves the calculated cell untouched.

**Reproduction in Chromium**

1. Load [otdr1.sor](https://github.com/mjuenema/otdrparser/blob/850794215ddba1581541c86f939454461db34d53/tests/otdr1.sor). Shift-click at x = 175 and 545 px inside the 800 px canvas, at y = 145 px. Calculate the slope. I got −1.763 dB/km.
2. Load [otdr2.sor](https://github.com/mjuenema/otdrparser/blob/850794215ddba1581541c86f939454461db34d53/tests/otdr2.sor) and calculate without placing any new markers. The PDF for the second file contained −1.763 dB/km.
3. Clear markers. The old result remains. Place both markers again at those canvas positions and calculate. The result changes to −3.041 dB/km.

With zero or one marker, an alert is followed by an uncaught exception because the handler continues. Two clicks snapped to the same sample display `NaN`.

**Recommendation.** Create fresh marker state per report. Clear the result whenever either marker disappears or changes. Enable calculation only for two distinct finite sample positions, return after validation fails and guard against zero distance in the calculation itself.

### 4. High · Splice statistics and reflectance can print invalid measurements

[sor-reader.ts L114–162](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor-reader.ts#L114-L162) · [translation.ts L286–304](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor/translation.ts#L286-L304) · [render-results.ts L12–26](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/render-results.ts#L12-L26) · [render-results.ts L78–84](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/render-results.ts#L78-L84)

- In [1310_0002.sor](https://github.com/mjuenema/otdrparser/blob/850794215ddba1581541c86f939454461db34d53/tests/1310_0002.sor), the only event is a non-reflective fiber end. Both splice statistics print **20.274 dB** because every non-reflective event is counted as a splice.
- Four distinct recordings have no non-reflective events. Division by zero produces `NaN` for the average. The maximum uses a different placeholder.
- Four recordings carry a raw reflectance of −2,147,483,647 on non-reflective events. The PDF prints **−2,147,483.647 dB**. Treat that value as suspect until its device-specific meaning is verified.

**Recommendation.** Share one eligibility rule between mean and maximum. Exclude terminal and out-of-span events. If the available data only identifies non-reflective events, label the metric accordingly. Keep valid negative losses. Represent unavailable values consistently, preserve the raw reading for diagnostics and keep non-finite values out of the print view.

## Conversion and parser reliability

### 5. Medium · Overlapping conversions can combine two files

[Sor2Pdf.astro L151–188](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/components/Sor2Pdf.astro#L151-L188)

I delayed the browser read of file A, converted B and then released A. A overwrote the filename and tables. Chart.js rejected reuse of B's canvas. The print button stayed enabled with B's chart and suggested title, A's table and a visible canvas error. This was a controlled timing test.

**Recommendation.** Disable conversion while reading or check a monotonically increasing request ID after the await and in the error handler. Only publish a complete current report. Keep printing disabled after any failed render. Read `files?.item(0)` and show a selection prompt on empty input. Today the user sees an `arrayBuffer` error.

### 6. Medium · A block can consume bytes from the next block

[binary-reader.ts L67–81](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/binary-reader.ts#L67-L81) · [sor-file.ts L103–147](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor/sor-file.ts#L103-L147) · [sor-file.ts L400–425](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor/sor-file.ts#L400-L425) · [translation.ts L105–118](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor/translation.ts#L105-L118)

I increased a 16,384-point group count by one in a temporary copy of [otdr1.sor](https://github.com/mjuenema/otdrparser/blob/850794215ddba1581541c86f939454461db34d53/tests/otdr1.sor). The parser interpreted the next block's initial letters, `Sp`, as a sample of 28,755 and plotted an extra −28.755 dB point. The report stayed printable. A separate test with the index of refraction set to zero produced `Infinity` and `NaN` distances.

**Recommendation.** Bound each reader to the byte range declared by the map. Validate ranges, counts, required terminators and remaining bytes before decoding. Check the index and spacing before calculating distances. Treat the existing checksum gap separately. The companion test constructs a count mismatch with a recalculated checksum.

### 7. Medium · A missing event table blocks an otherwise readable trace

[sor-file.ts L34–40](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor/sor-file.ts#L34-L40) · [sor-file.ts L321–329](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor/sor-file.ts#L321-L329) · [sor-reader.ts L197–201](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor-reader.ts#L197-L201) · [render-results.ts L52–66](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/render-results.ts#L52-L66)

[otdr7.sor](https://github.com/mjuenema/otdrparser/blob/850794215ddba1581541c86f939454461db34d53/tests/otdr7.sor) contains 16,384 samples and no `KeyEvents` block. The parser stops with “Unable to get KeyEvents start byte”. A synthetic zero-event block instead hides the empty-state row and shows only column headings.

**Recommendation.** Render the trace with unavailable event-derived metrics, or explicitly document an event table requirement and show a clear unsupported-file message. For trace-only support, make the chart plugin accept an empty event list and check `!keyEvents?.length` in the table.

### 8. Medium · Multiple pulse widths and scale groups are conflated

[sor-file.ts L243–259](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor/sor-file.ts#L243-L259) · [sor-file.ts L400–425](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor/sor-file.ts#L400-L425) · [translation.ts L367–374](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor/translation.ts#L367-L374) · [sor-reader.ts L89–95](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor-reader.ts#L89-L95)

The [v2 field layout](https://otdrmaster.github.io/sor-format/docs/sor-format.html) groups widths, sample spacings and counts in three arrays. The parser reads one interleaved triple per width. It also uses the [scale-factor group](https://docs.rs/otdrs/latest/otdrs/types/index.html) index as a pulse-width index and displays only the first group.

In a synthetic two-width case, the first spacing decoded as 3,897,229,412 instead of 125,003. One width with two scale groups threw an undefined `sampleSpacing_m` error. All parsed public fixtures had one width and one group, so these are synthetic compatibility checks.

**Recommendation.** Until the mapping is supported, reject unsupported combinations with a clear message. For full support, decode the three arrays independently, apply each group's scale and account for all samples on the distance axis.

## Performance and integration

### 9. Medium · Drawing markers rebuilds the entire trace for each event

[otdrEventMarkerPlugin.ts L11–35](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdrEventMarkerPlugin.ts#L11-L35) · [convert.ts L23–34](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/convert.ts#L23-L34) · [sor-reader.ts L89–96](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor-reader.ts#L89-L96) · [sor-reader.ts L197–201](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor-reader.ts#L197-L201) · [utils.ts L3–10](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/utils.ts#L3-L10)

I counted 21 calls to `tracedata()` in one call to `otdrEvents()` for [issue15a.sor](https://github.com/mjuenema/otdrparser/blob/850794215ddba1581541c86f939454461db34d53/tests/issue15a.sor). That creates 798,609 coordinate pairs for 38,029 samples and scans them again to find the nearest points. The draw hook repeats the work.

**Recommendation.** Build the trace and resolve event positions once per file. Cache the resulting coordinates. During redraw, only transform them to pixels. Use binary search for interactive lookup on sorted samples. Also remove or restrict the [raw and translated console dumps](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/otdr/sor/sor-file.ts#L42-L69). The parser serialized about 2.48 million characters for [issue14.sor](https://github.com/mjuenema/otdrparser/blob/850794215ddba1581541c86f939454461db34d53/tests/issue14.sor), including metadata and every sample.

### 10. Lower · Multiple instances and narrow screens need separate handling

[Sor2Pdf.astro L67–71](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/components/Sor2Pdf.astro#L67-L71) · [Sor2Pdf.astro L138–153](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/components/Sor2Pdf.astro#L138-L153) · [render-results.ts L29–55](https://github.com/mvtaylor/sor2pdfWEB/blob/0b1e384cc024892afd959a2f3b7140af4a0fdad9/src/lib/render-results.ts#L29-L55)

I packed the library and imported it twice in a separate Astro site. The first component worked. Clicking the second component's button produced no report. Fixed IDs and document-wide queries select the first instance, and [Astro processes the shared script once](https://docs.astro.build/en/guides/client-side-scripts/). Separately, a single component in a 390 px viewport gave the document an 829 px scroll width.

**Recommendation.** Give each component a root element and scope state, selectors and labels to it. A custom element with initialization in `connectedCallback()` is one option. Replace the fixed graph width with a responsive container capped at 800 px and allow the table to scroll independently on screen. If only one instance is supported, make that contract explicit.

## Verification and limits

| Check | Result |
| --- | --- |
| Source | The 13 source files and five build or configuration files matched the Dropbox content hashes. Dropbox text extraction could not read TypeScript, so I used the matching GitHub source. No repository files were changed. |
| Local tooling | Node 24.24.0, pnpm 11.25.0, Astro 7.3.5. Frozen install, Astro check and build passed. Check reported 0 errors, 0 warnings and 12 hints. |
| Public recordings | [25 SOR files](https://github.com/mjuenema/otdrparser/tree/850794215ddba1581541c86f939454461db34d53/tests) yielded 23 distinct byte sequences. Of these, 22 parsed and 21 had a single flagged end. Nine reported spans differed from that end position. Five of the 16 zero-start cases differed. Nonzero origins require separate interpretation. |
| Browser | I used Playwright with headless Chromium 158 on the production build. I checked selected reports in the DOM and Chromium PDF output. I did not test the native print dialog, Safari, Firefox or a physical OTDR. |
| Scope | I compared internal measurements, known offsets and public fixtures. These checks do not certify conformance to SR-4731 or independently establish the physical length of a real fiber. |

### Run the companion tests

Run this from the repository root with Node 24, substituting the downloaded file's path. The test builds small synthetic SOR records in memory. It needs no customer data, additional packages or project edits.

```sh
node --experimental-transform-types --test /path/to/sor2pdfWEB-regression.test.mjs
```

**Baseline on the reviewed revision** — one control passed and eight tests failed as expected. The failures cover two endpoint choices, acquisition offset, terminal splice exclusion, absence of splices, reading beyond a block, zero index of refraction and coincident markers. These are proposed regression expectations. The UI cases above require browser checks.

**Suggested fix order.** Start with the two endpoint tests and the offset test. Next, isolate conversion and marker state so one file cannot affect another. Then fix splice eligibility and missing values before extending format coverage or tuning redraw performance.
