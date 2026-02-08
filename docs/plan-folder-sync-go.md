# Plan: Bruno Folder Sync in Go

## How Bruno Currently Syncs to Folder (JavaScript/Electron)

### Architecture Overview

Bruno uses a **bidirectional sync** model between the filesystem and in-memory (Redux) state:

```
Filesystem (.bru/.yml files)
    ↕  chokidar file watcher
Electron Main Process (parse/stringify, IPC)
    ↕  IPC messages
Renderer Process (Redux store → React UI)
```

### Key Components (Current JS Implementation)

| Component | File | Role |
|---|---|---|
| Collection Watcher | `packages/bruno-electron/src/app/collection-watcher.js` | Watches filesystem with chokidar, emits events |
| IPC Handlers | `packages/bruno-electron/src/ipc/collection.js` | Handles create/save/rename/delete operations |
| Filestore | `packages/bruno-filestore/src/index.ts` | Parse/stringify for .bru and .yml formats |
| BRU Parser | `packages/bruno-lang/v2/src/bruToJson.js` | Ohm.js PEG grammar parser for .bru format |
| BRU Serializer | `packages/bruno-lang/v2/src/jsonToBru.js` | Converts JSON back to .bru format |
| Autosave Middleware | `packages/bruno-app/src/providers/ReduxStore/middlewares/autosave/middleware.js` | 500ms debounced save from UI to disk |
| IPC Event Listener | `packages/bruno-app/src/providers/App/useIpcEvents.js` | Receives watcher events, dispatches to Redux |
| Redux Slice | `packages/bruno-app/src/providers/ReduxStore/slices/collections/index.js` | In-memory state management |

### Sync Flow: Disk → Application

1. **Chokidar** watches the collection directory (depth 20, ignores `node_modules`, `.git`, `.env`)
2. On file events (`add`, `change`, `unlink`, `addDir`, `unlinkDir`):
   - Parse the file content using the appropriate parser (BRU or YML format)
   - Send an IPC message `main:collection-tree-updated` with the event type and parsed data
3. The renderer receives the IPC event and dispatches the corresponding Redux action
4. Redux reducers merge the new state, preserving UIDs for existing items

### Sync Flow: Application → Disk

1. User edits something in the UI (URL, headers, body, etc.)
2. Redux reducer updates state immediately
3. **Autosave middleware** intercepts the action and debounces (500ms)
4. After debounce, dispatches a save action that calls `ipcRenderer.invoke('renderer:save-request', ...)`
5. Electron main process receives the IPC call:
   - Transforms the request object to filesystem format
   - Stringifies via worker thread (`stringifyRequestViaWorker`)
   - Writes to disk (`writeFile`)
6. Chokidar detects the change and sends it back to the UI (loop completes)

### File Format: .bru

The `.bru` format is a custom DSL parsed with an **Ohm.js PEG grammar**. It has three block types:

**Dictionary blocks** (key-value pairs):
```bru
headers {
  content-type: application/json
  ~disabled-header: value
}
```

**Text blocks** (freeform content):
```bru
body:json {
  {
    "key": "value"
  }
}
```

**List blocks** (arrays):
```bru
meta {
  tags: [
    regression
    smoke
  ]
}
```

A complete request file looks like:
```bru
meta {
  name: Get Users
  type: http
  seq: 1
}

get {
  url: https://api.example.com/users
  body: json
  auth: bearer
}

params:query {
  page: 1
  ~limit: 10
}

headers {
  Authorization: Bearer {{token}}
}

auth:bearer {
  token: {{bearerToken}}
}

body:json {
  {
    "filter": "active"
  }
}

script:pre-request {
  const timestamp = Date.now();
}

tests {
  bru.tests["Status is 200"] = () => {
    expect(res.status).to.equal(200);
  };
}
```

### Collection Structure on Disk

**BRU format:**
```
my-collection/
├── bruno.json              # Collection config (name, version, type, proxy, etc.)
├── collection.bru          # Collection-level headers, auth, vars, scripts
├── environments/
│   ├── dev.bru
│   └── prod.bru
├── users/
│   ├── folder.bru          # Folder-level metadata (name, seq, headers, auth)
│   ├── get-users.bru
│   └── create-user.bru
└── auth/
    ├── folder.bru
    └── login.bru
```

**YML format:**
```
my-collection/
├── opencollection.yml      # Combined config + root metadata
├── environments/
│   ├── dev.yml
│   └── prod.yml
├── users/
│   ├── folder.yml
│   ├── get-users.yml
│   └── create-user.yml
```

### Format Detection

The format is detected by checking for the presence of `opencollection.yml` (YML format) or `bruno.json` (BRU format) in the collection root.

### Watcher Configuration

```javascript
chokidar.watch(collectionPath, {
  ignoreInitial: false,
  usePolling: isWSLPath,         // WSL compatibility
  persistent: true,
  ignorePermissionErrors: true,
  awaitWriteFinish: {
    stabilityThreshold: 80,      // Wait 80ms for writes to stabilize
    pollInterval: 10
  },
  depth: 20,
  disableGlobbing: true
})
```

Ignored paths: `node_modules`, `.git`, dotenv files (handled separately).

### Safety Mechanisms

- Path validation before writes (must be within collection directory)
- Filename truncation at 255 characters
- Invalid character sanitization for filenames
- UID preservation across re-parses (items keep their identity)
- Debounced writes to prevent rapid successive disk I/O
- Large file handling: files >5MB or collections >20MB/2000 files are parsed asynchronously

---

## Go Implementation Plan

### Phase 1: Core Data Model

Define Go structs that represent the Bruno domain model.

```go
package bruno

// Collection represents a Bruno collection root
type Collection struct {
    UID         string
    Name        string
    Pathname    string
    Format      CollectionFormat // "bru" or "yml"
    Root        CollectionRoot
    BrunoConfig BrunoConfig
    Items       []*Item
    Environments []*Environment
}

type CollectionFormat string
const (
    FormatBru CollectionFormat = "bru"
    FormatYml CollectionFormat = "yml"
)

type BrunoConfig struct {
    Version string   `json:"version"`
    Name    string   `json:"name"`
    Type    string   `json:"type"`
    Ignore  []string `json:"ignore"`
}

type CollectionRoot struct {
    Meta    Meta
    Request RequestData // Collection-level headers, auth, vars, scripts
}

// Item represents either a request or a folder
type Item struct {
    UID      string
    Name     string
    Filename string
    Pathname string
    Type     ItemType // "http-request", "graphql-request", "grpc-request", "ws-request", "folder"
    Seq      int
    Request  *RequestData  // nil for folders
    Items    []*Item       // non-nil for folders (children)
    Root     *FolderRoot   // non-nil for folders
}

type ItemType string
const (
    TypeHTTPRequest    ItemType = "http-request"
    TypeGraphQLRequest ItemType = "graphql-request"
    TypeGRPCRequest    ItemType = "grpc-request"
    TypeWSRequest      ItemType = "ws-request"
    TypeFolder         ItemType = "folder"
)

type RequestData struct {
    Method     string
    URL        string
    Headers    []KeyValuePair
    Params     []RequestParam
    Auth       Auth
    Body       Body
    Script     Script
    Tests      string
    Vars       Vars
    Assertions []KeyValuePair
    Settings   Settings
    Docs       string
    Metadata   []KeyValuePair
    Examples   []Example
}

type KeyValuePair struct {
    Name    string
    Value   string
    Enabled bool
}

// ... (additional structs for Auth variants, Body variants, etc.)
```

**Package structure:**
```
pkg/
├── bruno/
│   ├── model.go          # All domain structs
│   ├── collection.go     # Collection-level operations
│   ├── item.go           # Item (request/folder) operations
│   └── environment.go    # Environment operations
```

### Phase 2: .bru Format Parser & Serializer

Reimplement the Ohm.js PEG grammar parser in Go. Two approaches:

**Option A: Hand-written recursive descent parser (recommended)**
- The `.bru` grammar is simple enough (three block types) that a hand-written parser is cleaner
- Easier to maintain, no external dependencies
- Better error messages

**Option B: Use a Go PEG library (e.g., `github.com/pointlander/peg`)**
- Translate the Ohm.js grammar to PEG format
- More formal but adds a dependency

**Recommended: Option A** - hand-written parser.

```go
package bruparser

// Parser parses .bru file content into a structured representation
type Parser struct {
    input   string
    pos     int
    line    int
    col     int
}

// Parse parses a .bru file and returns the JSON-equivalent structure
func Parse(content string) (*BruFile, error) { ... }

// BruFile represents a parsed .bru file
type BruFile struct {
    Meta       map[string]interface{}
    HTTP       *HTTPBlock
    GRPC       *GRPCBlock
    WS         *WSBlock
    Params     []KeyValuePair
    Headers    []KeyValuePair
    Auth       map[string]interface{}
    Body       map[string]interface{}
    Script     *ScriptBlock
    Tests      string
    Vars       *VarsBlock
    Assertions []KeyValuePair
    Settings   map[string]interface{}
    Docs       string
    Examples   []interface{}
}
```

The parser needs to handle:
1. **Dictionary blocks**: `blockname { key: value\n ... }` with `~` prefix for disabled items and quoted keys
2. **Text blocks**: `blockname { freeform text\n ... }` with 2-space indent
3. **List blocks**: `key: [\n  item1\n  item2\n]` inside dictionary blocks
4. **Multiline values**: `'''..content..'''` with `@contentType(...)` annotations
5. **Assert blocks**: special key syntax (colons allowed in keys, delimited by `: `)

**Serializer** (JSON → .bru):
```go
package bruparser

// Stringify converts a BruFile back to .bru format
func Stringify(file *BruFile) string { ... }

// StringifyRequest converts a request model to .bru format
func StringifyRequest(req *bruno.RequestData, meta *bruno.Meta) string { ... }
```

**Package structure:**
```
pkg/
├── parser/
│   ├── bru/
│   │   ├── parser.go       # .bru → Go structs
│   │   ├── serializer.go   # Go structs → .bru
│   │   ├── grammar.go      # Block-type recognition, tokenization
│   │   └── parser_test.go  # Test with real .bru files from the repo
│   └── yml/
│       ├── parser.go       # .yml → Go structs (use gopkg.in/yaml.v3)
│       └── serializer.go   # Go structs → .yml
```

### Phase 3: File System Operations

Implement the read/write layer that interacts with the filesystem.

```go
package filestore

// ReadCollection reads a collection from disk into the domain model
func ReadCollection(path string) (*bruno.Collection, error) { ... }

// ReadRequest reads and parses a single request file
func ReadRequest(path string, format CollectionFormat) (*bruno.Item, error) { ... }

// WriteRequest writes a request to disk
func WriteRequest(path string, item *bruno.Item, format CollectionFormat) error { ... }

// WriteFolder writes a folder.bru/folder.yml file
func WriteFolder(path string, folder *bruno.Item, format CollectionFormat) error { ... }

// DetectFormat checks for bruno.json or opencollection.yml
func DetectFormat(collectionPath string) (CollectionFormat, error) { ... }

// SafeWriteFile writes with filename length validation (255 char limit)
func SafeWriteFile(path string, content []byte) error { ... }

// ValidatePath ensures the path is within the collection directory
func ValidatePath(filePath, collectionPath string) error { ... }
```

**Package structure:**
```
pkg/
├── filestore/
│   ├── filestore.go       # ReadCollection, ReadRequest, WriteRequest, etc.
│   ├── path.go            # Path validation, sanitization
│   └── filestore_test.go
```

### Phase 4: File Watcher

Replace chokidar with Go's `fsnotify` (or `github.com/fsnotify/fsnotify`).

```go
package watcher

import "github.com/fsnotify/fsnotify"

// Event types matching Bruno's watcher events
type EventType string
const (
    EventAddFile    EventType = "addFile"
    EventAddDir     EventType = "addDir"
    EventChange     EventType = "change"
    EventUnlink     EventType = "unlink"
    EventUnlinkDir  EventType = "unlinkDir"
)

type WatchEvent struct {
    Type     EventType
    Path     string
    Item     *bruno.Item        // Parsed item (for add/change events)
    Env      *bruno.Environment // Parsed env (for environment events)
}

// CollectionWatcher watches a collection directory for changes
type CollectionWatcher struct {
    collectionPath string
    format         CollectionFormat
    ignorePatterns []string
    events         chan WatchEvent
    watcher        *fsnotify.Watcher
    debouncer      *Debouncer  // Write stabilization (like awaitWriteFinish)
}

// NewCollectionWatcher creates a watcher for a collection path
func NewCollectionWatcher(path string, format CollectionFormat) (*CollectionWatcher, error) { ... }

// Events returns a channel of watch events
func (w *CollectionWatcher) Events() <-chan WatchEvent { ... }

// Start begins watching
func (w *CollectionWatcher) Start(ctx context.Context) error { ... }

// Stop stops watching
func (w *CollectionWatcher) Stop() error { ... }
```

Key implementation details:
- **Write stabilization**: fsnotify fires multiple events for a single write. Implement a debouncer that waits 80ms (matching Bruno's `stabilityThreshold`) before emitting
- **Ignore patterns**: Filter out `node_modules`, `.git`, dotenv files
- **Recursive watching**: fsnotify requires explicitly adding subdirectories (unlike chokidar). Walk the tree on start and add watchers for new directories
- **Initial scan**: On start, emit `addDir`/`addFile` events for all existing files (matching `ignoreInitial: false`)

```go
// Debouncer coalesces rapid filesystem events
type Debouncer struct {
    delay    time.Duration  // 80ms
    timers   map[string]*time.Timer
    mu       sync.Mutex
}

func (d *Debouncer) Debounce(path string, fn func()) { ... }
```

**Package structure:**
```
pkg/
├── watcher/
│   ├── watcher.go         # CollectionWatcher
│   ├── debouncer.go       # Write stabilization
│   ├── filter.go          # Path filtering (ignore patterns)
│   └── watcher_test.go
```

### Phase 5: Collection State Manager (In-Memory Store)

This replaces the Redux store. It's the central state that the UI or API layer queries.

```go
package store

// CollectionStore manages in-memory state for all open collections
type CollectionStore struct {
    mu          sync.RWMutex
    collections map[string]*bruno.Collection // keyed by UID
    uidMap      map[string]string            // filepath → UID (for identity preservation)
    watchers    map[string]*watcher.CollectionWatcher
    eventBus    *EventBus                    // For notifying subscribers (UI, API)
}

// OpenCollection opens a collection, starts watching, and loads initial state
func (s *CollectionStore) OpenCollection(path string) (*bruno.Collection, error) { ... }

// CloseCollection stops watching and removes from state
func (s *CollectionStore) CloseCollection(uid string) error { ... }

// UpdateRequest updates an item in memory and persists to disk (with debounce)
func (s *CollectionStore) UpdateRequest(collectionUID, itemUID string, update RequestUpdate) error { ... }

// CreateRequest creates a new request file and adds to state
func (s *CollectionStore) CreateRequest(collectionUID, folderPath string, req *bruno.Item) error { ... }

// DeleteItem removes a request or folder from disk and state
func (s *CollectionStore) DeleteItem(collectionUID, itemUID string) error { ... }

// RenameItem renames a request or folder on disk and in state
func (s *CollectionStore) RenameItem(collectionUID, itemUID, newName string) error { ... }

// GetCollection returns the current state of a collection
func (s *CollectionStore) GetCollection(uid string) *bruno.Collection { ... }

// Subscribe returns a channel that receives state change events
func (s *CollectionStore) Subscribe() <-chan StateChangeEvent { ... }
```

The autosave debouncing lives here:
```go
// AutoSaver handles debounced persistence from in-memory changes to disk
type AutoSaver struct {
    delay  time.Duration // 500ms
    timers map[string]*time.Timer
    mu     sync.Mutex
    store  *CollectionStore
}

func (a *AutoSaver) ScheduleSave(itemUID string) { ... }
```

**Package structure:**
```
pkg/
├── store/
│   ├── store.go           # CollectionStore
│   ├── autosave.go        # Debounced persistence
│   ├── events.go          # EventBus, StateChangeEvent
│   └── store_test.go
```

### Phase 6: API / Transport Layer

The Go service needs to expose its functionality. Options:

**Option A: gRPC service** (recommended for IPC with a desktop app)
```protobuf
service CollectionService {
  rpc OpenCollection(OpenCollectionRequest) returns (Collection);
  rpc SaveRequest(SaveRequestRequest) returns (SaveRequestResponse);
  rpc CreateRequest(CreateRequestRequest) returns (Item);
  rpc DeleteItem(DeleteItemRequest) returns (Empty);
  rpc WatchCollection(WatchRequest) returns (stream CollectionEvent);
}
```

**Option B: HTTP/JSON API** (simpler, good for web-based UI)
```
GET    /api/collections
POST   /api/collections/open
DELETE /api/collections/:uid
GET    /api/collections/:uid/items
POST   /api/collections/:uid/items
PUT    /api/collections/:uid/items/:itemUid
DELETE /api/collections/:uid/items/:itemUid
GET    /api/collections/:uid/events  (SSE stream for watcher events)
```

**Option C: Direct library** (if embedding in another Go application)

### Suggested Directory Layout

```
bruno-go/
├── cmd/
│   └── brunosync/
│       └── main.go              # CLI entrypoint
├── pkg/
│   ├── bruno/
│   │   ├── model.go             # Domain structs
│   │   ├── collection.go
│   │   ├── item.go
│   │   └── environment.go
│   ├── parser/
│   │   ├── bru/
│   │   │   ├── parser.go        # .bru → Go structs
│   │   │   ├── serializer.go    # Go structs → .bru
│   │   │   ├── grammar.go       # Tokenization
│   │   │   └── parser_test.go
│   │   └── yml/
│   │       ├── parser.go
│   │       └── serializer.go
│   ├── filestore/
│   │   ├── filestore.go         # Disk I/O operations
│   │   ├── path.go              # Path validation/sanitization
│   │   └── filestore_test.go
│   ├── watcher/
│   │   ├── watcher.go           # fsnotify-based watcher
│   │   ├── debouncer.go         # Write stabilization
│   │   ├── filter.go            # Ignore patterns
│   │   └── watcher_test.go
│   ├── store/
│   │   ├── store.go             # In-memory state manager
│   │   ├── autosave.go          # Debounced persistence
│   │   ├── events.go            # Event bus
│   │   └── store_test.go
│   └── api/
│       ├── grpc/                # gRPC transport (optional)
│       └── http/                # HTTP transport (optional)
├── go.mod
├── go.sum
└── testdata/                    # Sample .bru and .yml collections for tests
```

### Implementation Order

| Phase | What | Dependencies | Key Go Libraries |
|-------|------|-------------|-----------------|
| 1 | Domain model (`pkg/bruno/`) | None | None |
| 2 | BRU parser & serializer (`pkg/parser/bru/`) | Phase 1 | None (hand-written) |
| 2b | YML parser & serializer (`pkg/parser/yml/`) | Phase 1 | `gopkg.in/yaml.v3` |
| 3 | Filestore (`pkg/filestore/`) | Phase 1, 2 | `encoding/json` |
| 4 | Watcher (`pkg/watcher/`) | Phase 3 | `github.com/fsnotify/fsnotify` |
| 5 | State manager (`pkg/store/`) | Phase 3, 4 | None |
| 6 | API layer (`pkg/api/`) | Phase 5 | `google.golang.org/grpc` or `net/http` |

### Critical Implementation Notes

1. **UID preservation**: When a file is re-parsed (after external edit), the system must preserve the UID assigned during the initial scan. Maintain a `filepath → UID` map in the store.

2. **Conflict handling**: If the user edits in the UI while someone else edits the file on disk, the watcher event should take precedence (matching current Bruno behavior). The in-memory "draft" state should be overwritten by the disk state.

3. **Write loop prevention**: When the Go service writes a file, the watcher will detect the change. The service needs to track "self-initiated writes" and suppress the resulting watcher events to avoid infinite loops. Use a set of recently-written paths with timestamps.

4. **Cross-platform paths**: Use `filepath.Clean`, `filepath.Rel`, and `filepath.Join` consistently. Handle case-insensitive filesystems (macOS, Windows).

5. **Atomic writes**: Use write-to-temp-then-rename to prevent partial reads. The current JS implementation doesn't do this, but Go should.

6. **Concurrency**: The store must be thread-safe. Use `sync.RWMutex` for the collection state. The watcher runs in its own goroutine and communicates via channels.

7. **Encoding**: All files are UTF-8. The .bru parser should handle `\r\n` (Windows) and `\n` (Unix) line endings.

### Testing Strategy

- **Parser tests**: Port the existing test cases from `packages/bruno-lang/v2/tests/`. Use the same `.bru` input files and expected JSON outputs.
- **Round-trip tests**: Parse a `.bru` file → serialize back → parse again. Output should be identical.
- **Watcher integration tests**: Create temp directories, write files, verify events arrive correctly.
- **Store tests**: Verify bidirectional sync with mock filesystem or temp directories.

### External Dependencies (minimal)

| Dependency | Purpose |
|---|---|
| `github.com/fsnotify/fsnotify` | Cross-platform file system notifications |
| `gopkg.in/yaml.v3` | YAML parsing for .yml format |
| `github.com/google/uuid` | UID generation |
| `google.golang.org/grpc` | gRPC transport (optional, Phase 6 only) |
