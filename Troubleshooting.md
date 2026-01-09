# Troubleshooting

Common issues and solutions.

## Character Not Starting

**Symptoms:** Character fails to initialize, no logs

**Check:**
1. Verify scenario YAML syntax: `python -c "import yaml; yaml.safe_load(open('scenarios/your-scenario.yaml'))"`
2. Check `world_config.world_name` matches directory in `src/world-tools/`
3. Verify Zenoh is running: `zenoh-bridge --help` (if using separate bridge)

**Solution:** Fix YAML syntax errors, verify world tools directory exists

## Tools Not Loading

**Symptoms:** Tool catalog empty, "tool not found" errors

**Check:**
1. Verify tool directory structure: `src/tools/<tool-name>/Skill.md` and `tool.py`
2. Check `Skill.md` has valid YAML frontmatter
3. Verify `tool.py` has top-level `tool()` function
4. Check logs for import errors

**Solution:** Fix tool structure, ensure `tool()` function exists and uses `_create_uniform_return()`

## World State Not Updating

**Symptoms:** State tab shows stale data, `set_world_state()` called but UI doesn't update

**Check:**
1. Verify `executor.set_world_state()` is being called (check logs)
2. Check Zenoh topic: `cognitive/{character}/world_state` (use `zenoh-bridge` to monitor)
3. Verify FastAPI subscriber is running (check `fastapi_action_display.log`)
4. Check browser console for WebSocket errors

**Solution:** Ensure `set_world_state()` publishes to Zenoh, verify WebSocket connection

## Planning Fails or Loops

**Symptoms:** Planner generates invalid plans, infinite loops, or crashes

**Check:**
1. Verify SGLang runtime is initialized (check logs for "SGLang runtime initialized")
2. Check tool catalog is populated (should see "Loaded N tools" in logs)
3. Verify LLM backend is accessible (test with `utils/test_OpenAIClient.py`)
4. Check for interrupt handling: `KeyError: 'done_X'` on user interrupt (should be handled)

**Solution:** Fix SGLang/LLM connectivity, ensure interrupt handling is in place

## Yaw Normalization Issues (Minecraft)

**Symptoms:** Negative yaw values in `world_state.nav`, inconsistent orientation

**Check:**
1. Verify `mc-status` normalizes yaw to 0-360 (check `mc-status/tool.py`)
2. Verify `nav-turn` normalizes yaw before storing (check `nav-turn/tool.py`)
3. Check Minescript bridge returns yaw in expected format

**Solution:** Ensure all tools normalize yaw to 0-360 range before storing in `world_state`

## UI Not Showing Characters

**Symptoms:** Character tabs missing, announcements not received

**Check:**
1. Verify UI is running: `http://localhost:3000` accessible
2. Check browser console for errors
3. Verify character announcements: `cognitive/{character}/announcement` topic
4. Try `/api/characters` endpoint: `curl http://localhost:3000/api/characters`

**Solution:** Refresh page, check WebSocket connection, verify character is announcing

## Resource Manager Errors

**Symptoms:** "Resource not found", indexing failures, persistence errors

**Check:**
1. Verify `scenarios/<world_name>/resources/` directory exists and is writable
2. Check `resources.json` is valid JSON (if exists)
3. Verify FAISS indexes are not corrupted (delete `*.faiss` and `*.meta` to rebuild)
4. Check disk space

**Solution:** Fix directory permissions, rebuild indexes, check disk space

## Method Tool Execution Issues

**Symptoms:** Method tools fail, infinite inner loops, wrong tool selection

**Check:**
1. Verify `Skill.md` has `type: method` in frontmatter
2. Check protocol steps are clearly defined with explicit tool names
3. Verify termination conditions are defined
4. Check `max_steps` limit (default 24)

**Solution:** Clarify protocol steps, ensure termination conditions, check method tool format

## Debug Mode

Enable verbose logging:
```bash
export CWB_DEBUG=1
python3 launcher.py <scenario-yaml> --ui
```

This sets console logging to INFO level and enables debug output throughout the system.

## Getting Help

1. Check logs: `logs/` directory
2. Enable debug mode: `CWB_DEBUG=1`
3. Verify Zenoh connectivity: `zenoh-bridge --help`
4. Check tool structure matches conventions (see [[Tools]])
5. Verify world state initialization (see [[Worlds]])
