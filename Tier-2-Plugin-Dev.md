<div align="center">

# 🔌 Tier-2 Plugin Development

> **Document Classification: Developer Guide**
> 
> Guide on packaging a Python/NodeJS script into a Tier-2 peripheral tool, strictly adhering to the "Call when needed, kill when done" Lazy-Load principle to maximize RAM savings.

</div>

---

## 1. Why Not Code Directly Into the Core?

If you cram hundreds of heavy libraries (like `OpenCV`, `TensorFlow`, `Puppeteer`) into the system core, the machine will suffer RAM overflow on startup. 
The solution is to encapsulate them into **Tier-2 Plugins**. AI OS will only load them into RAM when explicitly requested by a prompt.

---

## 2. Standard File Structure

Each Tier-2 Plugin is an isolated directory located in `/plugins/tier2/`. For example, an image compressor plugin:

```text
aios-local/
└── plugins/
    └── tier2/
        └── image_compressor/
            ├── reqs.txt           # Minimal required libraries
            ├── main.py            # Core logic
            └── aios_manifest.json # System ID Declaration
```

---

## 3. Teardown Rules (RAM Reclamation)

When coding the `main.py` file for a Plugin, it is MANDATORY to include a `cleanup()` execution at the end of the workflow:

```python
import sys
import gc

def process_image(img_path):
    # Heavy execution logic goes here...
    pass

if __name__ == "__main__":
    result = process_image(sys.argv[1])
    
    # ⚠️ MANDATORY: Delete variables & force Garbage Collection
    del result
    gc.collect() 
    sys.exit(0) # Yield control and RAM back to the OS
```

Once this Process terminates (`exit 0`), the AI OS Kernel interprets the task as completed, instantly "pulls the plug", and permanently frees the RAM previously occupied by the plugin.

<br>

**[⬅️ Back to English Home](Home)**