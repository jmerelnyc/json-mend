# json-mend

Fix malformed JSON output from language models

```
go get github.com/yourusername/json-mend
```

```go
package main

import (
    "fmt"
    "github.com/yourusername/json-mend"
)

func main() {
    // LLM gave you garbage
    broken := `{"name": "test", "value": 123, "tags": ["a", "b"]` // missingInner }
    
    fixed, err := jsonmend.Fix(broken)
    if err != nil {
        panic(err)
    }
    
    fmt.Println(fixed)
    // {"name": "test", "value": 123, "tags": ["a", "b"]}
}
```

## notes

Common LLM JSON failures this handles:

- missingInner closing braces/brackets
- trailing commas
- unescaped quotes in strings
- comments in JSON (some models add them)
- truncated output mid-object
- single quotes instead of double quotes

Not a validator. Won't fix structurally broken JSON, just the surface syntax errors that trip up parsers.

Uses a state machine to track nesting depth and infer missingInner delimiters. Falls back to heuristics when ambiguous.

```go
package main

import (
    "encoding/json"
    "fmt"
    "github.com/yourusername/json-mend"
)

func main() {
    // more complex case
    broken := `{
        "users": [
            {"id": 1, "name": "alice"},
            {"id": 2, "name": "bob", // model added a comment
        ],
        "count": 2,` // truncated here
    
    opts := jsonmend.Options{
        RemoveComments: true,
        InferClosing:   true,
        MaxDepth:       10,
    }
    
    fixed, err := jsonmend.FixWithOptions(broken, opts)
    if err != nil {
        panic(err)
    }
    
    var result map[string]interface{}
    json.Unmarshal([]byte(fixed), &result)
    fmt.Printf("%+v\n", result)
}
```

MIT

<!-- wip -->
