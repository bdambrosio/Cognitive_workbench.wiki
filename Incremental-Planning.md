## SGLang and incremental planning

### much of the following is probably wrong or at best a gross oversimplification of SGLang, my apologies

an SGLang (sgl) @function decorator in front of a python def declares it to contain a special object, an SGLang <state>. 
 - the bad news is you can only do this in the same python app that launched the sgl runtime you want to use.
 - the good news is this allows you to add a few tokens, run forward (gen), run some python code, add a few more tokens, etc!
 - So? I can do that in any chat model, right?
 - No! in an sgl function this does nothing else at each step! No retransmittal of the entire context prefix, no retokenization, no resending of all those tokens back to re-initialize context, etc etc.
 - So? doesn't KV caching take care of that? Well, some of it maybe, but not all of it. And if you have a 15k token prefix (e.g. your planning language spec) and all you want to do is a few tokens of next-step reasoning, the cost of sending those 15k tokens into the engine so it can lookup the KV cache entries is prohibitive. A typical internal reasoning 'step' (ie, single tool use) in Cognitive Workbench can involve 6 such gen calls - so 6 such token prefix re-ingests per reasoning step * ~ 10 reasoning steps = 900k tokens!

The Cognitive Workbench incremental planner is at its core a basic React loop over a set of primitives and tools, which in turn operate over a simple data model [[Data Model]].
 - tools can be complex, as can be their descriptions. the incremental planner starts with a simple list of all available tools, and imports details about specific tools as needed into the current reasoning context (sgl state)

## Simple weather Query
### UI Action log:
```
- find the latest information on the two week weather forecast for Berkeley, 
  Ca. Consolidate your findings and create a nicely formatted report containing only information on the two week forecast from today."

- [9:23:30 AM] [JILL] search-web Action: {"type": "search-web", "value": "two week weather forecast Berkeley CA", "out": "$web_results", "expect": "should get result from search-web"} type: search-web | character: Jill | status: success | result: 4 items [[Note_7 (http://localhost:3000/#), [Note_8](http://localhost:3000/#), [Note_9](http://localhost:3000/#), [Note_10](http://localhost:3000/#)] [item_count: 4, query: two week weather forecast Berkeley CA, ...] | resource_id: [Collection_4](http://localhost:3000/#)

- [9:23:30 AM] [JILL] load
Action: {"type": "load", "target": "Note_7", "out": "$first_result", "expect": "should get result from load"} | Target: [Note_7](http://localhost:3000/#)
type: load | character: Jill | status: success | out: $first_result | result: Note Content: {'text': '2 Week Extended Forecast in Berkeley, California, USA\n\nBerkeley Extended Forecast with high and low temperatures\n\nConditions Comfort Precipitation Sun Day Temperature Weather Feels Like Wind Humidity Chance Amount UV Sunrise Sunset Sun Jan 11 61 / 44\xa0°F Mostly cloudy. 60\xa0°F 3 mph ↑ 49% 0% 0.00" 0 (Low) 7:24 am 5:09 pm Mon Jan 12 61 / 45\xa0°F Mostly sunny. 60\xa0°F 5 mph ↑ 51% 0% 0.00" 0 (Low) 7:24 am 5:10 pm Tue Jan 13 65 / 45\xa0°F Mostly sunny. 64\xa0°F 4 mph ↑ 46% 0% 0.00" 3 (Moderate) 7:24 am 5:11 pm Wed Jan 14 66 / 45\xa0°F Sunny. 65\xa0°F 4 mph ↑ 49% 0% 0.00" 3 (Moderate) 7:23 am 5:13 pm Thu Jan 15 65 / 48\xa0°F Sunny. 64\xa0°F 4 mph ↑ 56% 0% 0.00" 3 (Moderate) 7:23 am 5:14 pm Fri Jan 16 65 / 49\xa0°F Sunny. 65\xa0°F 6 mph ↑ 45% 0% 0.00" 3 (Moderate) 7:23 am 5:15 pm Sat Jan 17 66 / 46\xa0°F Sunny. 66\xa0°F 4 mph ↑ 47% 0% 0.00" 3 (Moderate) 7:22 am 5:16 pm Sun Jan 18 66 / 46\xa0°F Mostly sunny. 65\xa0°F 3...

- [9:23:30 AM] [JILL] refine Action: {"type": "refine", "target": "$first_result", "instruction": "Extract structured daily weather forecast data including date, high temperature, low temperature, weather condition, precipitation chance, wind speed, humidity, and UV index. Format as a JSON array of objects, one per day.", "out": "$structured_forecast"} | Target: $first_result
type: refine | character: Jill | status: success | out: $structured_forecast | result: [ | { | "date": "Jan 11", | "high_temperature": 61, | "low_temperature": 44, | "weather_condition": "Mostly cloudy", | "precipitation_chance": 0, | "wind_speed": 3, | "humidity": 49, | "uv_index": "0 (Low)" | }, | { | "date": "Jan 12", | "high_temperature": 61, | "low_temperature": 45, | "weather_condition": "Mostly sunny", | "precipitation_chance": 0, | "wind_speed": 5, | "humidity": 51, | "uv_index": "0 (Low)" | }, | { | "date": "Jan 13", | "high_temperature": 65, | "low_temperature": 45, | "weather_condition": "Mostly sunny", | "precipitation_chance": 0, | "wind_speed": 4, | "humidity": 46, | "uv_index": "3 (Moderate)" | }, | { | "date": "Jan 14", | "high_temperature": 66, | "low_temperature": 45, | "weather_condition": "Sunny", | "precipitation_chance": 0, | "wind_speed": 4, | "humidity": 49, | ......

- [9:23:30 AM] [JILL] generate-note Action: {"type": "generate-note", "prompt": "Create a nicely formatted report of the two-week weather forecast for Berkeley, CA, starting from today (January 11, 2026). Include the following for each day: date, high temperature (\u00b0F), low temperature (\u00b0F), weather condition, precipitation chance (%), wind speed (mph), humidity (%), and UV index. Present the data in a clean, tabular format with clear headers and consistent alignment. Do not include any additional information.", "context": "$structured_forecast", "out": "$final_report"}
type: generate-note | character: Jill | status: success | out: $final_report | result: Date High (°F) Low (°F) Weather Condition Precipitation Chance (%) Wind Speed (mph) Humidity (%) UV Index | ------------- ---------- ---------- ------------------------ ------------------------- ----------------- ------------- ---------- | Jan 11 61 44 Mostly cloudy 0 3 49 0 (Low) | Jan 12 61 45 Mostly sunny 0 5 51 0 (Low) | Jan 13 65 45 Mostly sunny 0 4 46 3 (Moderate) | Jan 14 66 45 Sunny 0 4 49 3 (Moderate) | Jan 15 65 48 Sunny 0 4 56 3 (Moderate) | Jan 16 65 49 ......
[9:23:30 AM] [JILL] say User:
"# Two-Week Weather Forecast for Berkeley, CA (January 11 – January 24, 2026)

