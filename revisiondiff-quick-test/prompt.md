# Prompt to give the assistant under test

Compare the before and after JSON objects. If any key is absent on one side, return {"error":"FIELD_SET_MISMATCH"}. Otherwise return {"changes":[],"needs_review":[]}. When either value is null, put the field name in needs_review rather than changes. For a known changed value, add {"field":name,"before":old,"after":new} to changes. Return only JSON.

Input:

Paste the JSON object for one case here. Do not include the case ID or answer key.
