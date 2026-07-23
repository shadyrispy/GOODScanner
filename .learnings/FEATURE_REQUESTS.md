# Feature Requests

Capabilities requested by the user.

---

## [FEAT-20260723-001] android_genshin_scanner

**Logged**: 2026-07-23T00:00:00Z
**Priority**: high
**Status**: pending
**Area**: backend

### Requested Capability
Develop an Android app replicating GOODScanner (PC) functionality: auto-scan Genshin backpack, lock/unlock artifacts, auto-equip characters. OCR via ONNX Runtime or MNN with PP-OCRv6 tiny model. Use Assists framework (AccessibilityService) for automation.

### User Context
User wants a mobile alternative to the PC-based GOODScanner. The Assists framework (github.com/ven-coder/assists) provides Android AccessibilityService automation; PP-OCRv6 tiny provides lightweight mobile OCR.

### Complexity Estimate
complex

### Suggested Implementation
- Screen capture via MediaProjection (Assists assists-mp module)
- OCR via PP-OCRv6 tiny ONNX Runtime Android or MNN
- Touch simulation via AccessibilityService gesture API
- Coordinate scaling adapted for fragmented Android resolutions
- Port roll solver, fuzzy match, stat parser logic from Rust to Kotlin/Java
- Key challenge: Unity game renders custom UI, AccessibilityService node API is useless — must rely entirely on screenshot+OCR+coordinate-click approach

### Metadata
- Frequency: first_time
- Related Features: GOODScanner PC (Rust), Assists framework, PP-OCRv6
