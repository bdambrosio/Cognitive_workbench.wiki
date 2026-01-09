# UI Guide (FastAPI + WebSockets)

The FastAPI dashboard provides a web interface for visualizing agent behavior, plans, actions, and world state in real-time.

## Access

Start the launcher with UI enabled:
```bash
cd src
python3 launcher.py <scenario-yaml> --ui --resource-browser
```

Open browser to `http://localhost:3000`

## Components

### Character Pane (Left Side)

**Tabs:**
- **Plan**: Current plan steps and execution status
- **Actions**: Action log with results
- **State**: World state display (JSON formatted)
- **Goals**: Current goals and objectives

**Character Management:**
- Character tabs appear automatically when characters announce themselves
- UI syncs characters from backend on:
  - WebSocket connection
  - Page visibility change (if tab was inactive during announcement)
  - `ready_state` message

### Main Display Area

**Plan View:**
- Shows current plan steps
- Highlights active step
- Displays step results and reflections

**Action Log:**
- Chronological list of executed actions
- Shows tool name, arguments, result status
- Expandable to see full result data

**State View:**
- Displays `world_state` as formatted JSON
- Updates automatically when `set_world_state()` is called
- Formatted with `JSON.stringify(worldState, null, 2)`

## Real-Time Updates

The UI uses **WebSockets** for live updates:

**Subscriptions:**
- `cognitive/{character}/action` - Action results
- `cognitive/{character}/planning/plan_log` - Plan execution logs
- `cognitive/{character}/world_state` - World state updates
- `cognitive/{character}/execution_state` - Execution state (paused/running)

**Update Flow:**
1. Executor publishes to Zenoh topic
2. FastAPI subscriber receives update
3. Update forwarded to WebSocket clients
4. JavaScript updates DOM

## Control Buttons

**Step**: Advance one OODA cycle (single step)
**Run**: Enable continuous execution
**Stop**: Pause execution

Control commands published to `cognitive/{character}/control/{step|run|stop}`

## Character Announcements

Characters announce themselves via `cognitive/{character}/announcement` topic. The UI:
1. Receives announcement
2. Creates character tab if missing
3. Adds to `announcedCharacters` Set
4. Loads initial state (plan, actions, world_state)

**Handling Missed Announcements:**
- UI queries `/api/characters` on WebSocket connect
- UI queries `/api/characters` on page visibility change
- Ensures characters are registered even if announcements were missed

## API Endpoints

**GET `/api/world_state/{character}`**
- Returns current `world_state` via Zenoh query
- Used by UI to fetch initial state

**GET `/api/characters`**
- Returns list of active characters: `{"characters": [...]}`
- Used for character sync

**WebSocket `/ws`**
- Bidirectional communication for real-time updates
- Receives: action logs, plan updates, world state changes
- Sends: control commands (via HTTP endpoints, not WebSocket)

## Debugging

**Logs:**
- FastAPI logs: `logs/fastapi_action_display.log`
- Console output (WARNING level by default, INFO if `CWB_DEBUG=1`)

**Common Issues:**
- **Characters not appearing**: Check browser console, verify Zenoh connectivity
- **State not updating**: Verify `set_world_state()` is publishing to Zenoh
- **WebSocket disconnects**: Check network, verify FastAPI process is running

## Browser Compatibility

- Modern browsers with WebSocket support
- Tested on Chrome, Firefox, Safari
- Requires JavaScript enabled
