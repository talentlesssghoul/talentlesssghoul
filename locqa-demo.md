# locqa · Catch broken Flutter translations before release

Your game should greet **Аян**. One translation accidentally greets every player as **name**.

| Source | Translation | Result |
| --- | --- | --- |
| `{name}, твоя награда!` | `name, сыйлығың дайын!` | High severity · missing placeholder |
| `{name}, твоя награда!` | `{name}, сыйлығың дайын!` | Pass |

Run this example from the root of a fresh [locqa checkout](https://github.com/talentlesssghoul/locqa) with Python 3.10 or later. It uses the offline checker and a temporary directory. No API key required.

```python
import json
import os
from pathlib import Path
import subprocess
import sys
import tempfile

env = dict(os.environ, PYTHONPATH=str(Path("src").resolve()))
with tempfile.TemporaryDirectory() as folder:
    root = Path(folder)
    def write_arb(lang, reward, coins):
        data = {"reward": reward, "coins": coins}
        (root / f"{lang}.arb").write_text(json.dumps(data, ensure_ascii=False), encoding="utf-8")

    write_arb("ru", "{name}, твоя награда!", "Монеты: {count}")
    for line, expected in [("name, сыйлығың дайын!", 1), ("{name}, сыйлығың дайын!", 0)]:
        write_arb("kk", line, "Монеталар: {count}")
        run = subprocess.run(
            [sys.executable, "-m", "locqa", "check", "--lang", "en", "--source", "ru.arb",
             "--target", "kk.arb", "--out", "report.json", "--fail-on", "high"],
            cwd=root, env=env, check=False,
        )
        report = json.loads((root / "report.json").read_text(encoding="utf-8"))
        assert run.returncode == expected
        assert report["summary"]["by_type"].get("placeholder_mismatch", 0) == expected
```

The first run exits with code 1 and reports one `placeholder_mismatch`. The second exits with code 0. This checks placeholder integrity. A fluent speaker should still review the wording.

[What if a green build still shows “name”?](https://github.com/talentlesssghoul/locqa/tree/main/examples/greeting) Compare the same mistake with a baseline and a real fix.

### Bring one bug

Open an issue with two invented ARB strings, the locale pair and the result you expected. Good first contributions include a failing fixture and its corrected twin. Keep private strings, game assets and client names out of examples.
