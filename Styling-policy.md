# Organisation

## Naming policy
Style file name should include two parts: ComponentName in pascal case, and styles appendix.

> Example: `ComponentName.styles.ts`

## Style files structuring
1. Styles should be organ1. ised into a semantic structure. 
    1. You may omit semantic grouping if your style file is very simple and not intended to be expanded in future.
1. If your page has form and several buttons, your style file could look something like this: `style.form.confirm`.
1. If your style file has multiple complex group, you should consider refactoring your component, as this might be a sign your component is overcomplicated.

### Coding
Prefer system props for styling wherever possible
Limit: 5 any attributes (of all types) per component

System props reference
`
// ❌ Incorrect: should be set via system props
<Box sx={{ color: "primary.main" }} /> 
// ❌ Incorrect:  more than 5 attributes - should be moved to style file
<Stack onClick={handler} direction="row" justifyContent="center"
       alignContent="center" gap={5} p={1} m={1} />
// ✅ Correct
<Box color="primary.main" />
// ✅ Correct: up to 5 attributes
<Stack onClick={handler} direction="row" justifyContent="center"
       alignContent="center" gap={5} />
`

If system props are unavailable, use inline SX object.
Limit: 3 props
`
// ❌ Incorrect:  more than 3 props - styles should be moved to style file
<Box sx={{ color: "primary.main", cursor: 'pointer', borderRadius: 1, p: 1}} />
// ✅ Correct: up to 3 props in SX object
<Box sx={{ color: "primary.main", cursor: 'pointer', borderRadius: 1 }} />
`

Complex styles should be placed in style file
Style considered complex if:
it has 31. + properties,
1. uses theme variables (eg. breakpoints) 
1. Use grid pt system values (relative units) instead of px in all cases except where it's not possible

### Grid-PT system compliance
Our project uses Grid-PT4 system, which means sizing values are increment of 4. MUI has built-in support for this approach, so devs are expected to use built-in relative values. See MUI spacing and sizing docs for details.

`
// ❌ Incorrect: px used 
<Box sx={{ mt: '4px' }} />
// ❌ Incorrect: 4pt grid violation
<Box sx={{ mt: '3px' }} />
// ✅ Correct
<Box sx={{ mt: 1 }} />
<Box sx={{ p: 1 }} />
<Box sx={{ borderRadius: 1 }} />
// ℹ️ Recomended but not mandatory
<Box sx={{ w: 1 }} />
`

Use Stack for flex layouts
`
// ❌ Incorrect
<Box sx={{ display: 'flex' }} /> 

// ✅ Correct
<Stack direction="row" ... />
`