# Literal formula history and provenance

The original saved source.json lesson42 prose used direct links such as
`='Checks'!F8`, `='Cash Flow'!F33`, and `='Cash Flow'!F20` and a COUNT-based status.
Earlier staged repairs, already present before this owner resumed, added numeric
and error guards to prevent absent/error inputs appearing as zero or Pass.
This batch preserves **both** original source.json and the already-repaired text
resource unchanged; it does not claim their formula text was historically identical.

| Meaning | Original JSON relationship | Current staged guarded map used in fixture |
|---|---|---|
| Check link | `='Checks'!F8` | `=IFERROR(IF(ISNUMBER('Checks'!F8),'Checks'!F8,""),"")` |
| Ending cash | `='Cash Flow'!F33` | `=IFERROR(IF(ISNUMBER('Cash Flow'!F33),'Cash Flow'!F33,""),"")` |
| Before new financing | `='Cash Flow'!F20` | `=IFERROR(IF(ISNUMBER('Cash Flow'!F20),'Cash Flow'!F20,""),"")` |
| Negative flag | `=IF(ISNUMBER(F14),IF(F14<0,1,0),"")` | `=IFERROR(IF(ISNUMBER(F14),IF(F14<0,1,0),""),"")` |

The complete formulas/status precedence remain in the preserved build map.
This fixture supplies the formerly unspecified actual first-date source
`Audit!F5=Checks!F3`, filled right. Supplemental raw-input gates and readiness
flags are new, explicitly identified in the source map. Any future genuine
fault repair must retain its own original and replacement formulas plus actual
local observed results, not overwrite the original with a claim of prior success.
