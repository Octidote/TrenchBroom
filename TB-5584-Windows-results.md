# TrenchBroom #5584 Windows verification

Baseline desktop build is the official TrenchBroom 2026.2 Win64 release. Baseline source is upstream `8d6ddb0`. The patched desktop and tests use `86c0e6e` on Windows x64 with GCC 15.2 and Qt 6.12.1.

| Check | Before | After |
| --- | --- | --- |
| Windows editor, LF control | Opened | Opened |
| Windows editor, CRLF with the path as the last property | `Unexpected end of file` | Opened |
| Windows editor, CRLF with a property after the path | Opened. The unpatched tokenizer returned the wrong token. | Opened. The tokenizer preserved the property boundary. |
| Tokenizer, ordinary escaped quote | Passed | Passed |
| `WorldReader` regression for CRLF properties | Failed with the unpatched tokenizer | All 8 assertions passed |
| Model test suite | 141/144 passed in the baseline run. Failures were `WorldReader`, `Autosaver` and `loadPortalFile`. | 142/144 passed in the final serial run. `Autosaver` and `loadPortalFile` still failed. |

`CommandProcessor` failed in the first parallel run of the patched suite and passed on serial reruns. The Windows editor build used `-Wno-template-body` for `QMenuUtils.cpp` only, to work around an unrelated GCC diagnostic in `chunk_view.h`. This setting was local to the editor build and did not affect the model test target or the patch.

The fixture archive includes the captured tokenizer results and the targeted `WorldReader` result.
