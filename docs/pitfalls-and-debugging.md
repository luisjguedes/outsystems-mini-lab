# Common pitfalls & debugging

This page lists typical issues when building/running a small OutSystems app like this one.

## Publishing / caching
### Symptom: “I changed something but nothing changed”
- Make sure the module is **published**
- Hard refresh the browser (Ctrl/Cmd + Shift + R)

## Data not appearing in the list
### Symptom: list is empty even after creating items
- Check the Aggregate on the list screen:
  - no unexpected filters
  - the output is bound to the list widget
- Confirm you’re in the correct environment/app version

## Create/Update works, Delete fails
- Ensure the Delete action receives the correct record Identifier
- Prefer the generated `Delete<Entity>` action if available

## REST integration issues
### Symptom: clicking the REST button does nothing / errors
Checklist:
- Test the consumed REST method in Service Studio (Integrations)
- Confirm response mapping matches expected JSON shape:
  - `slip.advice`
- Try the endpoint in a browser:
  - `https://api.adviceslip.com/advice`
- If the environment blocks outbound traffic, the call may fail

## Debugging tools
- Use Service Studio debugger and breakpoints (screen/server actions)
- Add temporary Messages/Logs to confirm variable values
- Check Service Center logs for runtime errors

## “Clean” troubleshooting workflow
1) Reproduce once
2) Confirm publish status
3) Inspect Aggregate filters/bindings
4) Test REST method independently
5) Add a breakpoint or temporary log to locate where it fails
